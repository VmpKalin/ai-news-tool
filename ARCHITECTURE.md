# News Digest Bot Architecture

This document describes how the project is built, what components it has, how data flows between them, and what exactly happens from starting the daemon to receiving a post in Telegram.

---

## 1. What it is

A long-lived daemon on Node.js + TypeScript that:

1. Once a day (on a cron schedule) pulls fresh news from Inoreader
2. Vectorizes it via Voyage AI embeddings
3. Finds the items most relevant to the user via cosine similarity with the interest profile
4. Translates the top-K into Ukrainian via Claude
5. Generates a short digest in Ukrainian via Claude
6. Sends each news item as a separate Telegram message with interactive buttons
7. Handles button callbacks: deep analysis, generating a post in the user's style, deletion

Alongside this piece runs an HTTP server with health/docs/manual-trigger endpoints and a Telegraf bot that listens for callback_query.

---

## 2. High-level diagram

```
                            ┌───────────────────┐
                            │    Daemon process │
                            │    (src/index.ts) │
                            └─────────┬─────────┘
                                      │ starts 3 subsystems
          ┌───────────────────────────┼───────────────────────────┐
          │                           │                           │
          ▼                           ▼                           ▼
   ┌──────────────┐            ┌─────────────┐             ┌──────────────┐
   │  Scheduler   │            │ HttpServer  │             │  TelegramDelivery│
   │ (node-cron)  │            │ (node:http) │             │   (Telegraf)    │
   └──────┬───────┘            └──────┬──────┘             └────────┬────────┘
          │ tick                      │ POST /digest/run            │ callback_query
          ▼                           ▼                             ▼
   ┌─────────────────────────────────────────────────────────┐     ┌──────────────────┐
   │              runOnce(pipelineRunner)                    │     │ CallbackHandler  │
   │              (src/runState.ts — mutex)                  │     │ deep / post / del│
   └──────────────────────┬──────────────────────────────────┘     └──────┬──────────┘
                          │                                               │
                          ▼                                               │
   ┌─────────────────────────────────────────────────────────┐             │
   │                    runPipeline(deps)                    │             │
   │  fetch → embed → search → translate → summarize → save  │             │
   │         → telegram.sendDigest                           │             │
   └──────────────────────┬──────────────────────────────────┘             │
                          │                                               │
                          ▼                                               │
                   ┌─────────────┐                                        │
                   │ArticleStore │◄───────────────────────────────────────┘
                   │(in-memory)  │       getByAlias(id)
                   └─────────────┘
```

The three subsystems (Scheduler, HttpServer, TelegramDelivery) work independently. The pipeline runs through a shared mutex (`runState.runOnce`), so cron and HTTP do not collide. CallbackHandler reads from `ArticleStore` independently of the pipeline.

---

## 3. File structure

```
src/
├── config.ts                      # env variables, fail-fast validation, typed AppConfig
├── index.ts                       # entry point: starts all subsystems, graceful shutdown
├── pipeline.ts                    # orchestrator of all news processing steps
├── runState.ts                    # in-memory mutex + lastRun + latestDigest
├── scheduler.ts                   # wrapper around node-cron
├── server.ts                      # HTTP API (native node:http)
├── docs.ts                        # OpenAPI spec + Scalar HTML
│
├── models/
│   └── NewsItem.ts                # interfaces: NewsItem, NewsItemWithVector, ScoredNewsItem
│
├── ingestion/
│   ├── inoreaderFetcher.ts        # real Inoreader client with token auto-refresh
│   ├── mockFetcher.ts             # reads data/mockNews.json (fallback, not in pipeline)
│   └── embedder.ts                # Voyage AI embeddings, batch, document/query input_type
│
├── retrieval/
│   ├── userProfile.ts             # hardcoded interests text + embedQuery helper
│   └── searcher.ts                # cosine similarity, returns top-K
│
├── generation/
│   ├── summarizer.ts              # Claude → overall digest in Ukrainian
│   ├── articleTranslator.ts       # Claude → translates title+description to UK
│   ├── articleAnalyzer.ts         # Claude → 4-section deep analysis of an article
│   └── postGenerator.ts           # Claude → post in the user's style from writingStyle.md
│
├── store/
│   └── articleStore.ts            # Map<alias, NewsItem>, SHA-256 truncated alias
│
└── delivery/
    ├── telegram.ts                # Telegraf v4 bot, sendDigest, 2-row keyboard
    └── callbackHandler.ts         # routes deep / post / del, attaches reply keyboards

data/
├── mockNews.json                  # 10+ mock news items for offline development
└── writingStyle.md                # description of the user's style for PostGenerator

docs/ (none — documentation is in the root)

ARCHITECTURE.md                    # this file
CLAUDE.md                          # project rules + progress log
.env.example                       # template of all env variables
package.json
tsconfig.json
```

---

## 4. Daemon lifecycle

### 4.1 Startup (`src/index.ts → main()`)

1. **Config validation** — `import { config }` executes `config.ts`, which calls `requireEnv` for every required field. If anything is missing, the process fails with an error BEFORE anything starts.
2. **Service instantiation:**
   - `ArticleStore` — an empty Map
   - `ArticleAnalyzer` — Claude client for deep analysis
   - `PostGenerator` — Claude client for posts in the user's style
   - `CallbackHandler` — holds references to store, analyzer, postGenerator
   - `TelegramDelivery` — Telegraf bot, registers `CallbackHandler.register(bot)` on `callback_query`
   - `runner = createPipelineRunner({ store, telegram })` — a closure that runs `runPipeline(deps)` when called
   - `Scheduler` — receives the runner in its constructor
   - `HttpServer` — receives the runner and scheduler in options
3. **Subsystem start (sequential):**
   - `await telegram.launch()` — starts long polling, checks via `getMe()` that the bot is valid
   - `scheduler.start()` — registers the cron task (node-cron keeps the timer itself)
   - `await server.start()` — listens on the port
4. **Signal handler registration** — `SIGTERM` and `SIGINT` via `process.once` (once through `shutdown()`; repeated ^C via `process.on` does a force-exit).
5. **Daemon ready** — the process waits for events: cron ticks, HTTP requests, callback_query.

### 4.2 Operation (event-driven)

Between startup and shutdown the daemon does nothing "by itself". Everything is a reaction to:

- **Cron tick** → `Scheduler` calls `runOnce(runner)`
- **HTTP `POST /digest/run`** → `HttpServer` calls `runOnce(this.options.runner)`
- **Telegram callback_query** → `CallbackHandler.handle(ctx)` branches on `data`

### 4.3 Shutdown

Principle: lose nothing, leave nothing hanging.

```
SIGTERM/SIGINT (first time)
    ↓
telegram.stop(signal)          ← stops the bot's long polling
    ↓
scheduler.stop()               ← task.stop() + task.destroy()
    ↓
while (runState.isRunning)     ← waits for the current pipeline to finish
    ↓  (up to 30 seconds)
server.stop()                  ← close() + closeAllConnections() to
    ↓                            forcibly break keep-alive sockets
process.exit(0)

SIGINT second time → process.exit(130)  ← force-exit if stuck
```

`closeAllConnections()` is critical: without it `server.close()` hangs if someone holds a keep-alive connection (e.g. `/docs` open in a browser).

---

## 5. Pipeline (step by step)

`src/pipeline.ts → runPipeline(deps: { store, telegram })`

```
Step 1: fetch           InoreaderFetcher.fetch()
                        └→ GET /stream/contents/... with a Bearer token
                        └→ 401? → POST /oauth2/token → retry
                        └→ map JSON → NewsItem[] (strip HTML)

Step 2: embed (news)    Embedder.embedItems(items)
                        └→ POST voyage-3-lite embeddings, input_type=document
                        └→ NewsItem[] → NewsItemWithVector[]

Step 3: embed (profile) getUserProfileEmbedding(embedder)
                        └→ embedder.embedQuery(USER_PROFILE_TEXT)
                        └→ input_type=query (asymmetric Voyage embeddings)
                        └→ number[]

Step 4: search          Searcher.search(vectorized, profileVec)
                        └→ computes cosine similarity for each item
                        └→ sorts descending, returns top-K (default K=5)
                        └→ ScoredNewsItem[]

Step 5: translate       ArticleTranslator.translateBatch(topItems)
                        └→ Promise.allSettled — 5 parallel Claude calls
                        └→ each: Claude returns JSON {title, description}
                        └→ if an item failed → fallback to the original
                        └→ ScoredNewsItem[] (score preserved thanks to the generic)

Step 6: summarize       Summarizer.summarize(translated)
                        └→ Claude with system prompt "ведучий дайджесту українською" ("host of a digest in Ukrainian")
                        └→ returns a ready bulleted list of 8-10 bullets

Step 7: deliver         store.save(translated)
                        └→ Map<alias, NewsItem>, alias = SHA-256(id).slice(0,12)

                        telegram.sendDigest(translated)
                        └→ for each item: bot.telegram.sendMessage with a keyboard
                        └→ 2 rows: [Детальніше][Читати] / [Створити пост][Видалити] (Details, Read / Create post, Delete)

return digest           ← pipeline returns the summary string
```

**Why translation comes after the searcher, not before:**
Embedding quality in the original language (mostly English) is better than on a translation. The user profile is also hardcoded in English. If we translated before the embedder:
- semantics would be lost (calques, translation inaccuracies)
- asymmetry with the user profile would degrade retrieval
- we would translate N items for nothing while using only top-K

Translation after the searcher → we translate only top-K (5), which is cheaper and more accurate.

**Why the generic `translate<T extends NewsItem>`:**
`ScoredNewsItem` extends `NewsItem` with an additional `score` field. Without the generic, TS loses the type after translate and the summarizer cannot accept the result. The generic guarantees: if `ScoredNewsItem[]` went in, `ScoredNewsItem[]` comes out with all fields.

---

## 6. Telegram interactivity

### 6.1 Message format (each news item)

```
🗞 *Title*

Article description, 1-2 sentences.

📌 Source · 2 год тому

[🔍 Детальніше]    [🌐 Читати]
[✍️ Створити пост] [🗑 Видалити]
```

Parsing: `parse_mode: 'Markdown'`. Special characters (`_*\`[`) are escaped via `escapeMd()`.
Time ago: simplified UA abbreviations (`хв` (min) / `год` (h) / `дн` (d)), without full declension.
Link preview: disabled (`link_preview_options.is_disabled: true`) so as not to duplicate the URL from the button.

### 6.2 Callback routing

Telegraf sends `bot.on('callback_query', ...)` → `CallbackHandler.handle(ctx)`:

```
callback.data
    │
    ├── "del"              → handleDelete()
    │                         └→ ctx.deleteMessage() + answerCbQuery()
    │
    ├── "deep:a1b2c3d4..."  → handleDeep(alias)
    │                         └→ store.getByAlias(alias) → article
    │                         └→ answerCbQuery("⏳ Готую аналіз...")  (Preparing analysis...)
    │                         └→ analyzer.analyze(article) → Claude 4-section analysis
    │                         └→ ctx.reply(analysis, {
    │                               parse_mode: 'Markdown',
    │                               reply_markup: [[Створити пост][Видалити]]
    │                            })
    │
    └── "post:a1b2c3d4..."  → handlePost(alias)
                              └→ store.getByAlias(alias) → article
                              └→ answerCbQuery("✍️ Пишу пост у твоєму стилі...")  (Writing a post in your style...)
                              └→ postGenerator.generate(article)
                                 ├→ loadStyle() — reads data/writingStyle.md on every request
                                 └→ Claude with a system prompt containing the style
                              └→ ctx.reply(post, {
                                    reply_markup: [[Видалити]]
                                 })
```

### 6.3 Article alias

**Problem:** An Inoreader ID has the format `tag:google.com,2005:reader/item/00000005add63c0c` — that is 50+ chars. Together with the `deep:` prefix it exceeds Telegram's 64-byte callback_data limit.

**Solution:** `articleAlias(id)` in `articleStore.ts` — SHA-256 of the full ID, truncated to 12 hex characters. `deep:a1b2c3d4e5f6` = 17 bytes. Deterministic, so the same item.id gives the same alias even after a restart (as long as the store is alive).

**What happens to old buttons after a process restart:**
- `del` works (does not need the store)
- `deep:...` and `post:...` → `getByAlias` returns `null` → the callback replies "⚠️ Стаття більше недоступна" (Article is no longer available)

---

## 7. HTTP API

Native `node:http` server, some if/else routing without frameworks.

| Method | Path             | Description                              |
|-------|------------------|------------------------------------------|
| GET   | `/health`        | Daemon status, lastRun, nextRun          |
| POST  | `/digest/run`    | Manually trigger the pipeline            |
| GET   | `/digest/latest` | Last generated digest (string)           |
| GET   | `/openapi.json`  | OpenAPI 3.0.3 spec                       |
| GET   | `/docs`          | Scalar API Reference UI (HTML from CDN)  |

### 7.1 `POST /digest/run` — in detail

```
HTTP request
    ↓
checkAuth(req)           ← if TRIGGER_TOKEN is set, requires Authorization: Bearer
    ↓
runOnce(this.options.runner)   ← mutex from runState.ts
    ↓
    ├── isRunning? → 409 { error: "already_running" }
    └── not running → starts runner(), waits
            ↓
            └── ok → 202 { status: "ok", digest: "..." }
            └── error → 500 { error: "pipeline_failed", message: "..." }
```

### 7.2 Auth

Optional bearer token. If `TRIGGER_TOKEN=` is empty in `.env` → auth is disabled (for localhost/dev). If set → `Authorization: Bearer <token>` is required on `POST /digest/run`. The other endpoints (`/health`, `/docs`) are always open.

### 7.3 Documentation

- **`GET /openapi.json`** — serves the `openApiSpec` object from `src/docs.ts` as JSON
- **`GET /docs`** — serves an HTML page with `<script src="https://cdn.jsdelivr.net/npm/@scalar/api-reference">`, which pulls in `/openapi.json` and renders the UI

Zero npm dependencies for the UI. Works only if the client has internet access (CDN).

---

## 8. Configuration

Everything goes through `src/config.ts` → typed `AppConfig` object. Validation at startup, fail-fast.

### 8.1 Required variables

| Variable                  | Purpose                                    |
|---------------------------|--------------------------------------------|
| `ANTHROPIC_API_KEY`       | Claude API (summarize, translate, analyze, post) |
| `VOYAGE_API_KEY`          | Voyage AI embeddings                       |
| `INOREADER_APP_ID`        | OAuth client id                            |
| `INOREADER_APP_SECRET`    | OAuth client secret                        |
| `INOREADER_ACCESS_TOKEN`  | Initial token (auto-refresh in memory)     |
| `INOREADER_REFRESH_TOKEN` | Refresh token                              |
| `TELEGRAM_BOT_TOKEN`      | Bot token from @BotFather                  |
| `TELEGRAM_CHAT_ID`        | Where to send the digest (number or @channel) |
| `TOP_K`                   | How many top news items to take (default 5) |

### 8.2 Optional with fallback

| Variable         | Default           | Description                   |
|------------------|-------------------|-------------------------------|
| `PORT`           | `3000`            | HTTP server                   |
| `CRON_SCHEDULE`  | `0 8 * * *`       | Daily at 08:00                |
| `TZ`             | `Europe/Kyiv`     | Cron time zone                |
| `TRIGGER_TOKEN`  | — (null)          | If set, enables auth          |

### 8.3 Hardcoded

| Field             | Value                   |
|-------------------|-------------------------|
| `embeddingModel`  | `voyage-3-lite`         |
| `summaryModel`    | `claude-sonnet-4-5`     |

---

## 9. State and persistence

**Short version: everything is in memory. We persist nothing to disk.**

| What                | Where                       | What happens on restart         |
|---------------------|-----------------------------|---------------------------------|
| `ArticleStore`      | `Map<alias, NewsItem>`      | Lost → old deep/post buttons do not work |
| `runState`          | module-level variables      | Lost → lastRun = null            |
| `latestDigest`      | module-level variable       | Lost → 404 on /digest/latest     |
| Inoreader tokens    | `InoreaderFetcher.accessToken` | Lost → the next request fails with 401, refreshes using the env tokens |
| `writingStyle.md`   | File                        | Preserved, read on every `post:` callback |
| `mockNews.json`     | File                        | Preserved (not used in the pipeline) |

**Consequences:**
- Process restart = "everything from scratch". Buttons on old Telegram messages become partially non-functional (except `del`).
- If Inoreader returns a new refresh_token after the old one is used (OAuth specs allow it), after a restart the daemon will use the old env tokens and refresh again on the next 401.
- If persistence is needed, add SQLite or a JSON-file store in `articleStore.ts` (~30 lines) and separately for runState. YAGNI for now.

---

## 10. Mutex (`runState.ts`)

Critical part: cron and the HTTP manual trigger both want to run the pipeline. A parallel run = duplicate API calls, duplicate Telegram messages, a race condition on the store.

```typescript
// runState.ts (спрощено)
let isRunning = false;

export async function runOnce(runner: () => Promise<string>): Promise<RunResult> {
  if (isRunning) return { status: 'already_running' };
  isRunning = true;
  try {
    const digest = await runner();
    latestDigest = digest;
    return { status: 'ok', digest };
  } catch (error) {
    return { status: 'error', error: String(error) };
  } finally {
    isRunning = false;
  }
}
```

Both cron and HTTP call `runOnce(runner)`. If it is started again, they get `already_running` and start nothing.

`node-cron` v4 itself supports `noOverlap: true`, but that only protects against itself (if the previous cron tick is still running). `runOnce` is a broader guarantee across both entry points.

---

## 11. Graceful shutdown (in detail)

Goal: on SIGTERM/SIGINT, do not break the current pipeline, do not lose connections, do not leave dangling handles.

```typescript
const shutdown = async (signal: string) => {
  if (shuttingDown) process.exit(130);   // другий ^C — force
  shuttingDown = true;

  telegram.stop(signal);                  // 1. зупинити бота (long polling)
  await scheduler.stop();                 // 2. зупинити крон

  const waitStart = Date.now();
  while (getState().isRunning) {          // 3. чекати поточний pipeline
    if (Date.now() - waitStart > 30_000) {
      console.warn('[Index] Timeout — forcing exit');
      break;
    }
    await sleep(1000);
  }

  await server.stop();                    // 4. закрити HTTP (з closeAllConnections)
  process.exit(0);
};

process.once('SIGINT', () => shutdown('SIGINT'));
process.once('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shuttingDown && process.exit(130));   // повторні → force
process.on('SIGTERM', () => shuttingDown && process.exit(143));
```

**Why `process.once` + `process.on` together:** `once` guarantees that shutdown runs only once. The additional `on` catches repeated signals and does a force-exit if the daemon is stuck on the pipeline for > 30 sec.

**Why `server.closeAllConnections()`:** `close()` by itself waits until all keep-alive connections end naturally. If `/docs` was open in a browser, this can last forever. `closeAllConnections()` forcibly breaks them, and `close()` resolves immediately.

---

## 12. Error handling

**Principle:** no error should crash the daemon. Everything is caught, logged with context, and either turned into a user-friendly message or returns a fallback.

### 12.1 Typed custom errors

Each service defines its own error type:
- `InoreaderFetcherError`
- `EmbedderError`
- `SummarizerError`
- `ArticleTranslatorError`
- `ArticleAnalyzerError`
- `PostGeneratorError`
- `TelegramDeliveryError`
- `MockFetcherError`

All extend `Error` with `name` and an optional `cause`. They make it possible to distinguish "my error vs unknown" in catch blocks.

### 12.2 Graceful degradation in the pipeline

- `translator.translateBatch` — `Promise.allSettled`, item-level fallback to the original on fail
- `telegram.sendDigest` — catch inside the loop; if one item was not sent, the rest still go out
- `pipeline.ts` outer try/catch — logs `[Pipeline] Failed after Xs` and rethrows to runOnce
- `runOnce` catches everything, writes to `lastRun.error`, returns `{ status: 'error' }`

### 12.3 Callback handler

- `handle()` is wrapped in try/catch → `safeAnswer(ctx, '⚠️ Помилка обробки')` (Processing error)
- `handleDeep` and `handlePost` catch Claude errors separately → reply "⚠️ Не вдалося згенерувати..." (Failed to generate...)
- `safeAnswer` catches `answerCbQuery` errors (Telegram may reject an old callback) so they do not cascade

### 12.4 Startup

- `config.ts` validation → fail fast, `process.exit(1)` before subsystems start
- `telegram.launch()` failure → `main().catch` → `process.exit(1)`
- `server.start()` failure → same

Principle: if something required broke at startup, fail loudly; no need to keep running as a zombie.

---

## 13. Key decisions and trade-offs

| Decision                                | Alternative                    | Why                                                    |
|-----------------------------------------|--------------------------------|--------------------------------------------------------|
| DI via closure (`createPipelineRunner`) | Class `Pipeline` with a constructor | Simpler, less boilerplate, TS infers types well   |
| Native `node:http`                      | Express / Fastify              | 5 endpoints do not justify a framework                 |
| Scalar via CDN                          | Swagger UI self-hosted         | Zero npm dependencies, more modern UI                  |
| SHA-256 alias                           | Indexed aliases                | Deterministic, survives store restart                  |
| Translate after searcher                | Translate before embedder      | Token savings + better retrieval quality               |
| In-memory store                         | SQLite/JSON file               | YAGNI for the current use case                         |
| `noOverlap` + `runOnce` together        | Only one of them               | Belt-and-suspenders: noOverlap for cron, runOnce for both entry points |
| Markdown parse_mode                     | HTML / MarkdownV2              | Simpler escaping, specifically want to see `*bold*` visually |
| `writingStyle.md` read on every request | Load once at startup           | User can iterate on style without restarting the daemon |

---

## 14. How to add new functionality

### 14.1 New callback type (e.g. "bookmark")

1. In `telegram.ts` — add a button to the keyboard with `callback_data: 'bookmark:${alias}'`
2. In `callbackHandler.ts` — add a branch in `handle()` for `BOOKMARK_PREFIX`, write `handleBookmark()`
3. If the bookmark is persistent — add a new store (e.g. `BookmarkStore`) or extend `ArticleStore`
4. If a new dependency is needed — inject it through the `CallbackHandler` constructor → update `index.ts`

### 14.2 New HTTP endpoint

1. In `server.ts` → `handle()` — add `if (method === 'GET' && path === '/something')`
2. Write the `handleSomething()` method
3. Add a description in `docs.ts` → `openApiSpec.paths`
4. If a new response type is needed — add a schema in `openApiSpec.components.schemas`

### 14.3 New pipeline step

1. Write a service (`src/generation/newService.ts` or wherever fits)
2. In `pipeline.ts` — instantiate inside `runPipeline()`, add `stepNStart` + log
3. Pass the result to the next step in a type-safe way
4. If the service keeps state between runs (rarely needed) — lift it to `index.ts` and pass through `PipelineDeps`

### 14.4 New env variable

1. In `config.ts` — add a field to `AppConfig` and to the `config` object via `requireEnv` or `optionalEnv`
2. In `.env.example` — add it with a comment
3. Use `config.newField` where needed

---

## 15. Useful commands

```bash
# Dev (tsx, no build step)
npm run dev

# Production build + run
npm run build && npm start

# Type check
npm run build   # tsc strict

# Manually trigger the pipeline (no auth)
curl -X POST http://localhost:3000/digest/run

# Manually with auth
curl -X POST http://localhost:3000/digest/run \
  -H "Authorization: Bearer <TRIGGER_TOKEN>"

# View state
curl http://localhost:3000/health | jq

# Open the Swagger-like UI
open http://localhost:3000/docs
```

---

## 16. TL;DR

- The daemon starts 3 subsystems: cron scheduler, HTTP server, Telegram bot
- Pipeline: Inoreader → Voyage embeddings → cosine search → Claude translate → Claude summarize → save + Telegram send
- Each news item in Telegram = a separate message with 4 buttons in 2 rows
- CallbackHandler handles `deep`, `post`, `del` — each either calls Claude or manipulates the message
- Everything is in-memory, no DB
- The mutex via `runState.runOnce` guarantees that cron and the HTTP trigger do not collide
- Graceful shutdown waits for the current pipeline up to 30 sec, a repeated ^C does a force-exit
- Configuration via `.env`, fail-fast validation at startup
- 0 npm dependencies for the HTTP server and API docs, telegraf for the bot, node-cron for scheduling
