# Building the RAI endpoint in a new Node / Express app

This guide shows how to build **RAI** from scratch as a standalone Node.js + Express
service. RAI is a streaming chat endpoint backed by Claude. It speaks two wire
protocols a front end may already use:

- **LangGraph Platform** — the HTTP API that `@langchain/langgraph-sdk`'s `Client`
  calls (`/threads`, `/threads/{id}/runs/stream`).
- **LangServe `RemoteRunnable`** — `POST /stream_events`, which streams LangChain
  `streamEvents` v2 frames.

It also accepts **client tools**, such as tools a page publishes through WebMCP.
It passes them to Claude and returns Claude's tool calls for the client to run.

Following this guide gives you a working service in four files. Every code block below
was run as written against an offline stub of the Anthropic API (§9), so you can
copy it as is.

> **Secrets are placeholders.** Wherever this guide shows `<ANTHROPIC_API_KEY>` or
> `<RAI_ACCESS_KEY>`, put in your own values. Keep both in environment variables and
> never commit them.

---

## Contents

1. [How it works](#1-how-it-works)
2. [Prerequisites](#2-prerequisites)
3. [Create the project](#3-create-the-project)
4. [Configuration](#4-configuration)
5. [The server — `src/server.js`](#5-the-server--srcserverjs)
6. [The route — `src/routes/rai.js`](#6-the-route--srcroutesraijs)
7. [The HTTP contract](#7-the-http-contract)
8. [Client tools (WebMCP)](#8-client-tools-webmcp)
9. [Run and test locally](#9-run-and-test-locally)
10. [Calling it from a client](#10-calling-it-from-a-client)
11. [Choosing a model](#11-choosing-a-model)
12. [Deploying](#12-deploying)
13. [Before real users touch it](#13-before-real-users-touch-it)
14. [Troubleshooting](#14-troubleshooting)
15. [Differences from the original StreamSyncEngage endpoint](#15-differences-from-the-original-streamsyncengage-endpoint)

---

## 1. How it works

```
Browser / client                     RAI service (Express)                 Anthropic API
────────────────                     ─────────────────────                 ─────────────
POST /threads              ───────▶  echo a thread id (no storage)
POST /threads/{id}/runs/stream
  { input.messages, tools } ───────▶  check access key
                                      convert messages + tools
                                      ChatAnthropic.bindTools(tools)
                                      .stream(messages)          ───────▶  Messages API (streaming)
              ◀─────── SSE frames ◀── re-frame tokens as         ◀───────  text + tool_use deltas
  metadata, messages/partial…,        LangGraph events
  messages/complete | values
  (tool_calls on the AI message)

client runs each tool call (e.g. document.modelContext.executeTool)
POST …/runs/stream again with the full history + `tool` result messages  ──▶ …
```

Key points:

- **The server holds no state.** Each run sends the entire conversation in
  `input.messages`. `POST /threads` exists only because the LangGraph SDK calls it
  before its first run.
- **The server never runs tools.** It tells Claude which tools exist and returns
  whatever calls Claude decides to make. The client runs them, because WebMCP tools
  only exist in the page that registered them.
- **LangChain does the Anthropic work** (`@langchain/anthropic`'s `ChatAnthropic`):
  converting messages, binding tools, and parsing the stream. The route code only
  translates between the client protocol and LangChain.

---

## 2. Prerequisites

| Requirement | Notes |
|---|---|
| Node.js **20.6 or newer** | Needed for `node --env-file`. Tested on Node 24. |
| An Anthropic API key | Create one in the Claude Console. It goes in `ANTHROPIC_API_KEY`. |
| A shared access key you choose | Any long random string. Clients send it in `x-api-key`. |

To generate an access key:

```bash
node -e "console.log(require('node:crypto').randomBytes(24).toString('base64url'))"
```

---

## 3. Create the project

```bash
mkdir rai-service && cd rai-service
npm init -y
npm install express cors @langchain/anthropic @langchain/core
mkdir -p src/routes test
```

`@langchain/core` is a **peer dependency** of `@langchain/anthropic`. Install it
explicitly so its version is pinned in your lockfile and not picked by chance.

Versions this guide was tested with: `express@5.3.0`, `cors@2.8.6`,
`@langchain/anthropic@1.6.3`, `@langchain/core@1.3.7`. The code also runs on Express 4
and `@langchain/anthropic` 1.5.x.

Replace the generated `package.json` with:

```json
{
  "name": "rai-service",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "engines": { "node": ">=20.6" },
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --env-file=.env --watch src/server.js"
  }
}
```

then run `npm install` again so the `dependencies` block is re-added. `"type": "module"`
is required: the code uses ES module `import`.

Final layout:

```
rai-service/
├── .env                  # local secrets — never committed
├── .gitignore
├── package.json
├── src/
│   ├── server.js         # Express app, CORS, mounts the route
│   └── routes/
│       └── rai.js        # everything RAI does
└── test/
    ├── stub-anthropic.mjs  # fake Anthropic API for offline tests
    └── tool-loop.mjs       # drives one full tool round trip
```

---

## 4. Configuration

All configuration comes from environment variables.

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | **yes** | — | Anthropic credential. Without it every run returns 500. |
| `RAI_ACCESS_KEY` | **yes** | — | Shared key clients must send. Without it every request returns 401: the gate fails closed. |
| `RAI_MODEL` | no | `claude-opus-5-5` | Claude model ID. See §11. |
| `RAI_MAX_TOKENS` | no | `16000` | Maximum output tokens per run. |
| `RAI_BASE_PATH` | no | `/m5t/v5/rai` | Where the routes are mounted. |
| `PORT` | no | `3333` | Listen port. Most hosts set this for you. |
| `CORS_ORIGINS` | no | *(any origin)* | Comma-separated list of allowed browser origins. Set it in production. |
| `ANTHROPIC_BASE_URL` | no | Anthropic's API | Points the Anthropic SDK at another host. Used only for the offline stub (§9). |

Create `.env` for local development:

```bash
ANTHROPIC_API_KEY=<ANTHROPIC_API_KEY>
RAI_ACCESS_KEY=<RAI_ACCESS_KEY>
# RAI_MODEL=claude-opus-5-5
# RAI_MAX_TOKENS=16000
# CORS_ORIGINS=http://localhost:5173
```

and keep it out of git:

```bash
printf 'node_modules/\n.env\n' > .gitignore
```

The route reads `RAI_MODEL`, `RAI_MAX_TOKENS` and `RAI_ACCESS_KEY` **once, when it is
first imported**. Restart the process after changing them.

---

## 5. The server — `src/server.js`

```js
import express from 'express';
import cors from 'cors';
import raiRoutes from './routes/rai.js';

const app = express();
const PORT = Number(process.env.PORT) || 3333;
const BASE_PATH = (process.env.RAI_BASE_PATH || '/m5t/v5/rai').replace(/\/$/, '');

// Browser clients call cross-origin and send x-api-key, which triggers a CORS preflight.
const origins = (process.env.CORS_ORIGINS || '').split(',').map((s) => s.trim()).filter(Boolean);
app.use(cors({
  origin: origins.length ? origins : true,
  allowedHeaders: ['Content-Type', 'x-api-key', 'x-rai-key']
}));
app.use(express.json({ limit: '5mb' }));

app.get('/health', (req, res) => res.json({ ok: true }));
app.use(BASE_PATH, raiRoutes);

app.listen(PORT, () => {
  console.log(`[rai] listening on :${PORT}${BASE_PATH}`);
  if (!process.env.RAI_ACCESS_KEY) console.warn('[rai] RAI_ACCESS_KEY is not set — every request will get 401');
  if (!process.env.ANTHROPIC_API_KEY) console.warn('[rai] ANTHROPIC_API_KEY is not set — runs will return 500');
});
```

What it does:

- **CORS.** Browser clients run on another origin and send an `x-api-key` header, so
  every call starts with a CORS preflight (`OPTIONS`). `cors()` answers it.
  `allowedHeaders` must list the custom headers, or the browser blocks the real request.
  If `CORS_ORIGINS` is unset, any origin is allowed. That is fine locally; set the
  variable in production.
- **`express.json({ limit: '5mb' })`.** The client re-sends the whole conversation,
  including tool results, on every run, so request bodies grow. Raise the limit if
  tool results are large.
- **`/health`** returns `{"ok":true}` without touching Anthropic, so a host can probe
  it for free.
- The **startup warnings** make a missing secret obvious in the log. Otherwise it only
  shows up as 401s or 500s.

---

## 6. The route — `src/routes/rai.js`

This file holds the whole feature. Paste it in full, then read the walkthrough below.

```js
/**
 * rai — LangGraph / LangServe-compatible streaming endpoint backed by Claude.
 *
 *   POST {base}/threads                        create a thread (ephemeral)
 *   POST {base}/threads/:threadId/runs/stream  run + SSE (LangGraph Platform wire format)
 *   POST {base}/stream_events                  LangServe RemoteRunnable streamEvents v2
 *
 * Client tools (e.g. WebMCP) sent in the request are bound to the model. The
 * server never runs a tool: calls come back on the AI message's `tool_calls`,
 * the client runs them and sends the results as `tool` messages next run.
 */

import express from 'express';
import { randomUUID, timingSafeEqual } from 'node:crypto';
import { ChatAnthropic } from '@langchain/anthropic';

const router = express.Router();

const RAI_MODEL = process.env.RAI_MODEL || 'claude-opus-5-5';
const RAI_MAX_TOKENS = Number(process.env.RAI_MAX_TOKENS) || 16000;
const RAI_ACCESS_KEY = process.env.RAI_ACCESS_KEY;

// --- Helpers ----------------------------------------------------------------

/** Shared-key gate: x-api-key | x-rai-key header, or ?key= query param. Fails closed if unset. */
function keyOk(req) {
  if (!RAI_ACCESS_KEY) return false;
  const given = req.get('x-api-key') || req.get('x-rai-key') || req.query.key;
  if (typeof given !== 'string') return false;
  const a = Buffer.from(given);
  const b = Buffer.from(RAI_ACCESS_KEY);
  return a.length === b.length && timingSafeEqual(a, b);
}

/** Reject the request unless the key matches and the Anthropic key is configured. */
function guard(req, res, { needsModel = true } = {}) {
  if (!keyOk(req)) {
    res.status(401).json({ ok: false, error: 'Invalid or missing key' });
    return false;
  }
  if (needsModel && !process.env.ANTHROPIC_API_KEY) {
    res.status(500).json({ ok: false, error: 'ANTHROPIC_API_KEY not configured on the server' });
    return false;
  }
  return true;
}

/** Coerce a message `content` (string OR content-block array) to text. */
function contentToText(content) {
  if (typeof content === 'string') return content;
  if (Array.isArray(content)) {
    return content.map((b) => (typeof b === 'string' ? b : b?.text ?? '')).join('');
  }
  return '';
}

/** Latest human message text in a LangGraph run `input` (for logging). */
function extractPrompt(input) {
  const messages = Array.isArray(input?.messages) ? input.messages : [];
  const humans = messages.filter((m) => ['human', 'user'].includes(m?.type ?? m?.role));
  const last = humans[humans.length - 1] ?? messages[messages.length - 1];
  return contentToText(last?.content) || 'Hello!';
}

/**
 * Find client tools in the request. Neither LangGraph nor LangServe has a
 * standard field for client-side tools, so accept the likely places and
 * report which one was used.
 */
function extractTools(body) {
  const candidates = [
    ['tools', body?.tools],
    ['input.tools', body?.input?.tools],
    ['config.configurable.tools', body?.config?.configurable?.tools],
    ['context.tools', body?.context?.tools],
    ['kwargs.tools', body?.kwargs?.tools]
  ];
  for (const [source, list] of candidates) {
    if (Array.isArray(list) && list.length) {
      return { source, tools: list.map(toAnthropicTool).filter(Boolean) };
    }
  }
  return { source: null, tools: [] };
}

/** Normalize WebMCP (`inputSchema`), Anthropic (`input_schema`) or OpenAI (`function.parameters`) tools. */
function toAnthropicTool(t) {
  const fn = t?.type === 'function' && t.function ? t.function : t;
  if (!fn?.name) return null;
  return {
    name: fn.name,
    description: fn.description ?? '',
    input_schema: fn.inputSchema ?? fn.input_schema ?? fn.parameters ?? { type: 'object', properties: {} }
  };
}

/** LangGraph `input.messages` → message-likes LangChain coerces. Keeps tool calls and tool results. */
function toModelMessages(input) {
  const messages = Array.isArray(input?.messages) ? input.messages : [];
  if (!messages.length) return [{ role: 'user', content: extractPrompt(input) }];
  return messages.map((m) => {
    if (typeof m === 'string') return { role: 'user', content: m };
    const out = { role: m.type ?? m.role ?? 'user', content: m.content ?? '' };
    if (m.tool_calls?.length) out.tool_calls = m.tool_calls;
    if (m.tool_call_id) out.tool_call_id = m.tool_call_id;
    if (m.name) out.name = m.name;
    return out;
  });
}

/** Model for this request, with the client's tools bound when there are any. No temperature: current models reject it. */
function buildModel(tools) {
  const model = new ChatAnthropic({ model: RAI_MODEL, maxTokens: RAI_MAX_TOKENS, streaming: true });
  return tools.length ? model.bindTools(tools) : model;
}

function logRequest(route, body, prompt, found) {
  console.log(`[rai] ${route} prompt:`, prompt);
  if (found.tools.length) {
    console.log(`[rai] ${route} tools (${found.tools.length}, from ${found.source}):`,
      found.tools.map((t) => t.name).join(', '));
  } else {
    console.log(`[rai] ${route} tools: none — request keys:`, Object.keys(body ?? {}).join(', '),
      '| input keys:', Object.keys(body?.input ?? {}).join(', '));
  }
}

/** AI message in the flattened `serialiseAsDict` shape the LangGraph server emits. */
function aiMessageDict(id, content, toolCalls = []) {
  return {
    type: 'ai',
    id,
    content,
    additional_kwargs: {},
    response_metadata: {},
    tool_calls: toolCalls,
    invalid_tool_calls: []
  };
}

function openSse(res) {
  res.status(200);
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');
  res.setHeader('X-Accel-Buffering', 'no'); // stop proxies (nginx, Render) buffering the stream
  res.flushHeaders();
}

/** One SSE frame in LangGraph's `event:`/`data:` format. */
function sse(res, event, data) {
  res.write(`event: ${event}\ndata: ${JSON.stringify(data)}\n\n`);
}

// --- A) LangServe RemoteRunnable: POST /stream_events -----------------------

router.post('/stream_events', async (req, res) => {
  if (!guard(req, res)) return;
  try {
    const { input } = req.body ?? {};
    const found = extractTools(req.body);
    logRequest('stream_events', req.body, typeof input === 'string' ? input : extractPrompt(input), found);

    const model = buildModel(found.tools);
    const modelInput = Array.isArray(input?.messages) ? toModelMessages(input) : (input ?? 'Hello');

    openSse(res);
    for await (const event of model.streamEvents(modelInput, { version: 'v2' })) {
      res.write(`data: ${JSON.stringify(event)}\n\n`);
    }
    res.end();
  } catch (err) {
    console.error('[rai] stream_events error:', err);
    if (!res.headersSent) res.status(500).json({ ok: false, error: 'Failed to fetch stream' });
    else res.end();
  }
});

// --- B) LangGraph Platform: threads + runs/stream ---------------------------

/** POST /threads — no persistence; echoes an ephemeral thread so `client.threads.create()` succeeds. */
function handleCreateThread(req, res) {
  if (!guard(req, res, { needsModel: false })) return;
  const now = new Date().toISOString();
  res.status(200).json({
    thread_id: req.body?.thread_id || randomUUID(),
    created_at: now,
    updated_at: now,
    metadata: req.body?.metadata ?? {},
    status: 'idle',
    values: null,
    interrupts: {}
  });
}

/** POST /threads/:threadId/runs/stream — metadata, then messages/* and/or values/updates per stream_mode. */
async function handleRunStream(req, res) {
  if (!guard(req, res)) return;
  try {
    const { threadId } = req.params;
    const { input, stream_mode } = req.body ?? {};

    const modes = Array.isArray(stream_mode) ? stream_mode : stream_mode ? [stream_mode] : ['values'];
    const wantsMessages = modes.some((m) => m === 'messages' || m === 'messages-tuple');
    const wantsUpdates = modes.includes('updates');
    const wantsValues = modes.includes('values') || (!wantsMessages && !wantsUpdates);

    const found = extractTools(req.body);
    const runId = randomUUID();
    const msgId = randomUUID();

    console.log(`[rai] run stream — thread=${threadId} run=${runId} modes=${modes.join(',')}`);
    logRequest('runs/stream', req.body, extractPrompt(input), found);

    openSse(res);
    sse(res, 'metadata', { run_id: runId, thread_id: threadId, attempt: 1 });

    const stream = await buildModel(found.tools).stream(toModelMessages(input));

    if (wantsMessages) {
      sse(res, 'messages/metadata', { [msgId]: { metadata: { thread_id: threadId, run_id: runId } } });
    }

    // Partials carry the ACCUMULATED text. Chunks are also concatenated so
    // tool-call fragments assemble into whole calls.
    let acc = '';
    let full = null;
    for await (const chunk of stream) {
      full = full ? full.concat(chunk) : chunk;
      const text = contentToText(chunk.content);
      if (!text) continue;
      acc += text;
      if (wantsMessages) sse(res, 'messages/partial', [aiMessageDict(msgId, acc)]);
    }

    const toolCalls = full?.tool_calls ?? [];
    if (toolCalls.length) console.log('[rai] runs/stream tool calls:', toolCalls.map((c) => c.name).join(', '));

    const finalMsg = aiMessageDict(msgId, acc, toolCalls);
    if (wantsMessages) sse(res, 'messages/complete', [finalMsg]);
    if (wantsValues) sse(res, 'values', { messages: [finalMsg] });
    if (wantsUpdates) sse(res, 'updates', { agent: { messages: [finalMsg] } });

    res.end(); // LangGraph closes the stream; there is no [DONE] sentinel
  } catch (err) {
    console.error('[rai] runs/stream error:', err);
    if (!res.headersSent) {
      res.status(500).json({ ok: false, error: 'Failed to fetch stream' });
    } else {
      sse(res, 'error', { error: 'StreamError', message: String(err?.message ?? err) });
      res.end();
    }
  }
}

router.post('/threads', handleCreateThread);
router.post('/threads/:threadId/runs/stream', handleRunStream);

// Aliases for a client whose apiUrl was set to `{base}/stream_events`.
router.post('/stream_events/threads', handleCreateThread);
router.post('/stream_events/threads/:threadId/runs/stream', handleRunStream);

export default router;
```

### 6.1 Access gate — `keyOk` and `guard`

- The key may arrive in `x-api-key` (what the LangGraph SDK sends when you pass
  `apiKey`), in `x-rai-key`, or as `?key=` (handy for curl and `EventSource`).
- It is compared with `timingSafeEqual`, so response timing does not reveal how much
  of a guessed key was right.
- If `RAI_ACCESS_KEY` is unset the gate **fails closed**: every request gets a 401.
  A deployment that forgot the variable is locked rather than open.
- `guard` also returns 500 when `ANTHROPIC_API_KEY` is missing, but not for
  `POST /threads`, which never calls the model.

This is a **shared secret, not user authentication**. Read §13 before exposing it to
real users.

### 6.2 Finding tools — `extractTools` and `toAnthropicTool`

Neither LangGraph nor LangServe defines a field for tools that run in the client, so
the route checks, in order: `tools`, `input.tools`, `config.configurable.tools`,
`context.tools`, `kwargs.tools`. The first non-empty array wins, and the log names
the field it came from.

Each tool is converted to Anthropic's shape `{ name, description, input_schema }`.
Three input shapes are accepted:

| Source | Shape |
|---|---|
| WebMCP | `{ name, description, inputSchema }` |
| Anthropic | `{ name, description, input_schema }` |
| OpenAI-style | `{ type: "function", function: { name, description, parameters } }` |

An entry without a `name` is dropped. A tool without a schema gets an empty object
schema.

### 6.3 Messages — `toModelMessages`

LangGraph clients send messages as `{ type: "human" | "ai" | "tool", content, … }` or
as `{ role: "user" | "assistant", content }`. The route maps each to
`{ role, content, tool_calls?, tool_call_id?, name? }`, a plain object LangChain
coerces into its own message classes. That is why no import from `@langchain/core` is
needed.

**The whole history is passed on, not just the last message.** This matters for tools:
Claude must see its earlier `tool_calls` and the matching `tool` results to continue.
LangChain turns them into Anthropic `tool_use` and `tool_result` blocks.

### 6.4 The model — `buildModel`

```js
new ChatAnthropic({ model: RAI_MODEL, maxTokens: RAI_MAX_TOKENS, streaming: true })
```

- A new instance per request is cheap. It is only configuration; the HTTP client
  underneath is created lazily.
- `bindTools(tools)` returns a runnable that sends `tools` with every call. When there
  are no tools, the plain model is used, so a tool-less request is byte-for-byte a
  normal chat call.
- **No `temperature`.** Current Claude models reject sampling parameters (§11).
  `ChatAnthropic` leaves `temperature` out of the request unless you set it.

### 6.5 Streaming — `handleRunStream`

1. Work out `stream_mode`. It can be a string, an array, or missing; when missing it
   defaults to `values`, as on the real LangGraph server.
2. Open the SSE response. `X-Accel-Buffering: no` stops nginx-style proxies, which many
   hosts run in front of Node, from buffering the stream until it ends.
3. Send `metadata` first, always.
4. Stream from the model. For each chunk:
   - `full = full.concat(chunk)` builds up the complete message. **This is how tool calls
     are reassembled**: Anthropic streams a tool's arguments as JSON fragments, and
     `concat` joins them into a whole `tool_calls` entry.
   - Text is extracted and appended to `acc`. In `messages` mode, a `messages/partial`
     frame is sent with the **accumulated** text so far, not the new piece.
5. Send the closing frames for each requested mode, with the final `tool_calls`
   attached.
6. End the response. LangGraph streams just close; there is no `[DONE]` marker.

If the model fails before anything has been sent, the client gets an HTTP 500. If it
fails mid-stream, the client gets an `event: error` frame and then the stream closes.

### 6.6 `stream_events`

This is the LangServe `RemoteRunnable` endpoint. `input` may be a plain string or
`{ messages: [...] }`, and tools may also arrive in `kwargs.tools`. It passes through
LangChain's own `streamEvents` v2 output (`on_chat_model_start`,
`on_chat_model_stream`, `on_chat_model_end`) as `data:` frames.

### 6.7 Logging — `logRequest`

Every run logs one line with the prompt and one line with the tools received (or, when
there are none, the request's top-level field names), plus the tool calls Claude made:

```
[rai] run stream — thread=test-thread run=9a49… modes=values
[rai] runs/stream prompt: Add 2 of SKU A1 to my cart
[rai] runs/stream tools (1, from tools): add_to_cart
[rai] runs/stream tool calls: add_to_cart
```

When someone reports "the model doesn't see my tools", the second line answers it. It
shows either the tools and their source field, or `tools: none` and the fields that
were actually sent. **The prompt line logs user input in full**; see §13.

---

## 7. The HTTP contract

All paths are relative to the base: `http://localhost:3333/m5t/v5/rai` locally.

| Method & path | Purpose |
|---|---|
| `POST /threads` | Create a thread. Returns a thread object; nothing is stored. |
| `POST /threads/{threadId}/runs/stream` | Run the model on a conversation and stream the reply as SSE. |
| `POST /stream_events` | LangServe-style `streamEvents` v2 stream. |
| `POST /stream_events/threads…` | Aliases of the two thread routes, for a client whose `apiUrl` was set to `…/stream_events`. Prefer the canonical paths. |
| `GET /health` (at the server root) | Liveness check; never calls Anthropic. |

Every route except `/health` requires the access key.

### 7.1 `POST /threads`

Request body, all fields optional: `{ "thread_id": "…", "metadata": { … } }`.

```json
{
  "thread_id": "demo-thread",
  "created_at": "2026-11-10T19:18:26.380Z",
  "updated_at": "2026-11-10T19:18:26.380Z",
  "metadata": {},
  "status": "idle",
  "values": null,
  "interrupts": {}
}
```

If you omit `thread_id`, a UUID is generated.

### 7.2 `POST /threads/{threadId}/runs/stream`

```json
{
  "assistant_id": "agent",
  "input": {
    "messages": [
      { "type": "human", "content": "Add 2 of SKU A1 to my cart" }
    ]
  },
  "tools": [ { "name": "add_to_cart", "description": "…", "inputSchema": { "type": "object" } } ],
  "stream_mode": "messages"
}
```

| Field | Meaning |
|---|---|
| `assistant_id` | Accepted and ignored. There is only one "assistant". |
| `input.messages` | The **full** conversation: `human`/`user`, `ai`/`assistant` (with `tool_calls`), and `tool` (with `tool_call_id`). |
| `tools` | Optional client tools (§8). Other locations are also accepted (§6.2). |
| `stream_mode` | `"messages"`, `"messages-tuple"`, `"values"` or `"updates"`, as a string or array. Default `"values"`. |

Response: `200 text/event-stream`. Each frame is:

```
event: <name>
data: <json>

```

Frame order by mode:

| Mode | Frames, in order |
|---|---|
| any | `metadata` → `{ "run_id", "thread_id", "attempt": 1 }` |
| `messages` | `messages/metadata` once, then `messages/partial` per text chunk (each carrying the **accumulated** message), then `messages/complete` |
| `values` | `values` → `{ "messages": [ <ai message> ] }` |
| `updates` | `updates` → `{ "agent": { "messages": [ <ai message> ] } }` |
| on error | `error` → `{ "error": "StreamError", "message": "…" }` |

The AI message uses LangGraph's flattened shape:

```json
{
  "type": "ai",
  "id": "d4192efa-…",
  "content": "Calling the tool.",
  "additional_kwargs": {},
  "response_metadata": {},
  "tool_calls": [
    { "name": "add_to_cart", "args": { "sku": "A1", "qty": 2 }, "id": "toolu_…", "type": "tool_call" }
  ],
  "invalid_tool_calls": []
}
```

Clients should **replace** their copy of the message on each `messages/partial`
(same `id`), not append to it. `tool_calls` is filled in only on the closing frames.

### 7.3 `POST /stream_events`

```json
{ "input": "Say hi in 5 words", "kwargs": { "tools": [ … ] } }
```

`input` may also be `{ "messages": [ … ] }`. The response is `data: <StreamEvent>`
frames with no `event:` line, ending when the stream closes.

### 7.4 Errors before the stream starts

| Status | Body | Cause |
|---|---|---|
| 401 | `{ "ok": false, "error": "Invalid or missing key" }` | Wrong or missing access key, or `RAI_ACCESS_KEY` unset on the server |
| 500 | `{ "ok": false, "error": "ANTHROPIC_API_KEY not configured on the server" }` | Missing Anthropic credential |
| 500 | `{ "ok": false, "error": "Failed to fetch stream" }` | The model call failed before any output; details are in the server log |
| 404 | Express default | Unsupported LangGraph route (§15) |

---

## 8. Client tools (WebMCP)

The tool loop has four steps:

1. **Client** collects its tools and sends them with the run.
2. **Claude** answers. If it wants a tool, the final AI message carries `tool_calls`.
3. **Client** runs each call and appends two things to its history: the AI message,
   then one `tool` message per call, with `tool_call_id` set to the call's `id`.
4. **Client** starts another run with the full history and the same tools. Repeat
   until a reply has no `tool_calls`.

With WebMCP (`document.modelContext`):

```js
// 1. Collect the page's tools. getTools() returns descriptors without handlers.
const tools = (await document.modelContext.getTools())
  .map(({ name, description, inputSchema }) => ({ name, description, inputSchema }));

// 3. Run each call the model asked for. executeTool rejects on failure, so report
//    the error back to the model instead of breaking the loop.
async function runToolCall(call) {
  let content;
  try {
    content = await document.modelContext.executeTool(call.name, call.args);
  } catch (err) {
    content = JSON.stringify({ error: String(err?.message ?? err) });
  }
  return { type: 'tool', tool_call_id: call.id, content };
}
```

Rules that keep the loop valid:

- **Every tool call needs exactly one `tool` message**, including failed ones. If any is
  missing, Anthropic rejects the next run.
- **Put all results from one turn right after that AI message**, before any new human
  message.
- **Send the tools again on every run.** The server keeps nothing between requests.
- **Use a stable tool list where you can.** Claude can only call tools in the current
  request, so a tool that disappears mid-conversation cannot be called again.
- **Treat tool output as untrusted input.** It goes straight into the model's context.

The server never sees or runs a tool's code, only its name, description and schema.
Write descriptions for a reader who cannot see the page; the description is all
Claude uses to choose a tool.

---

## 9. Run and test locally

### 9.1 Against the real API

```bash
npm run dev     # node --env-file=.env --watch src/server.js
```

Expected log:

```
[rai] listening on :3333/m5t/v5/rai
```

Smoke tests (these call Claude and cost a few tokens):

```bash
export RAI_URL="http://localhost:3333/m5t/v5/rai"
export RAI_ACCESS_KEY="<RAI_ACCESS_KEY>"

# Health — no key, no model call
curl -s http://localhost:3333/health

# Gate — expect 401
curl -s -o /dev/null -w "%{http_code}\n" -X POST "$RAI_URL/threads"

# Create a thread
curl -s -X POST "$RAI_URL/threads" \
  -H "Content-Type: application/json" -H "x-api-key: $RAI_ACCESS_KEY" \
  -d '{"thread_id":"demo-thread"}'

# Stream a reply token by token (-N disables curl's buffering)
curl -sN -X POST "$RAI_URL/threads/demo-thread/runs/stream" \
  -H "Content-Type: application/json" -H "x-api-key: $RAI_ACCESS_KEY" \
  -d '{"input":{"messages":[{"role":"user","content":"Say hi in 5 words"}]},"stream_mode":"messages"}'
```

### 9.2 Offline, against a stub (no API cost)

The Anthropic SDK honours `ANTHROPIC_BASE_URL`, so you can point the service at a fake
API that records what it receives. This is the quickest way to check the exact request
the service sends: model, `max_tokens`, tools and the converted messages.

`test/stub-anthropic.mjs`:

```js
// Fake Anthropic Messages API for offline testing. Prints each request it
// receives, then streams back a reply: a tool call when tools are offered and
// no tool result has come back yet, plain text otherwise.
import http from 'node:http';

http.createServer((req, res) => {
  let raw = '';
  req.on('data', (d) => (raw += d));
  req.on('end', () => {
    const body = JSON.parse(raw);
    console.log('[stub] model=%s max_tokens=%s temperature=%s tools=%s',
      body.model, body.max_tokens, body.temperature, (body.tools ?? []).map((t) => t.name).join(','));
    console.log('[stub] messages=%s', JSON.stringify(body.messages));

    const hasResult = body.messages.some((m) => Array.isArray(m.content) && m.content.some((c) => c.type === 'tool_result'));
    const callTool = body.tools?.length && !hasResult;

    res.writeHead(200, { 'content-type': 'text/event-stream' });
    const ev = (type, data) => res.write(`event: ${type}\ndata: ${JSON.stringify({ type, ...data })}\n\n`);
    ev('message_start', { message: { id: 'msg_stub', type: 'message', role: 'assistant', model: body.model, content: [], stop_reason: null, usage: { input_tokens: 1, output_tokens: 0 } } });
    ev('content_block_start', { index: 0, content_block: { type: 'text', text: '' } });
    ev('content_block_delta', { index: 0, delta: { type: 'text_delta', text: callTool ? 'Calling the tool.' : 'Done.' } });
    ev('content_block_stop', { index: 0 });
    if (callTool) {
      const tool = body.tools[0].name;
      ev('content_block_start', { index: 1, content_block: { type: 'tool_use', id: 'toolu_stub', name: tool, input: {} } });
      ev('content_block_delta', { index: 1, delta: { type: 'input_json_delta', partial_json: '{"sku":"A1",' } });
      ev('content_block_delta', { index: 1, delta: { type: 'input_json_delta', partial_json: '"qty":2}' } });
      ev('content_block_stop', { index: 1 });
    }
    ev('message_delta', { delta: { stop_reason: callTool ? 'tool_use' : 'end_turn' }, usage: { output_tokens: 5 } });
    ev('message_stop', {});
    res.end();
  });
}).listen(4999, () => console.log('[stub] fake Anthropic API on http://127.0.0.1:4999'));
```

`test/tool-loop.mjs`, which runs one full tool round trip the way a WebMCP client
would:

```js
// Drives one full tool round trip against a running rai server:
// turn 1 offers a tool and gets a tool call back, turn 2 returns the result.
// Usage: RAI_URL=http://localhost:3333/m5t/v5/rai RAI_ACCESS_KEY=... node test/tool-loop.mjs
const BASE = process.env.RAI_URL || 'http://localhost:3333/m5t/v5/rai';
const KEY = process.env.RAI_ACCESS_KEY;

const tools = [{
  name: 'add_to_cart',
  description: 'Add a product to the shopping cart',
  inputSchema: {
    type: 'object',
    properties: { sku: { type: 'string' }, qty: { type: 'integer' } },
    required: ['sku']
  }
}];

async function run(messages) {
  const res = await fetch(`${BASE}/threads/test-thread/runs/stream`, {
    method: 'POST',
    headers: { 'content-type': 'application/json', 'x-api-key': KEY },
    body: JSON.stringify({ input: { messages }, tools, stream_mode: 'values' })
  });
  if (!res.ok) throw new Error(`${res.status} ${await res.text()}`);
  const frames = (await res.text()).trim().split('\n\n');
  const values = frames.find((f) => f.startsWith('event: values'));
  return JSON.parse(values.split('\ndata: ')[1]).messages[0];
}

const history = [{ type: 'human', content: 'Add 2 of SKU A1 to my cart' }];

const first = await run(history);
console.log('turn 1:', first.content, JSON.stringify(first.tool_calls));
if (!first.tool_calls.length) process.exit(0);

history.push({ type: 'ai', content: first.content, tool_calls: first.tool_calls });
for (const call of first.tool_calls) {
  // A real client would run: await document.modelContext.executeTool(call.name, call.args)
  history.push({ type: 'tool', tool_call_id: call.id, content: JSON.stringify({ added: call.args.sku, qty: call.args.qty }) });
}

const second = await run(history);
console.log('turn 2:', second.content, JSON.stringify(second.tool_calls));
```

Run it in three terminals:

```bash
# 1 — the stub
node test/stub-anthropic.mjs

# 2 — the service, pointed at the stub (any non-empty Anthropic key works here)
ANTHROPIC_BASE_URL=http://127.0.0.1:4999 ANTHROPIC_API_KEY=stub RAI_ACCESS_KEY=test-key \
  node src/server.js

# 3 — the round trip
RAI_ACCESS_KEY=test-key node test/tool-loop.mjs
```

Expected output from terminal 3:

```
turn 1: Calling the tool. [{"name":"add_to_cart","args":{"sku":"A1","qty":2},"id":"toolu_stub","type":"tool_call"}]
turn 2: Done. []
```

Terminal 1 shows what reached "Anthropic". The second request must contain the
`tool_use` and the matching `tool_result`:

```
[stub] model=claude-opus-5-5 max_tokens=16000 temperature=undefined tools=add_to_cart
[stub] messages=[{"role":"user","content":"Add 2 of SKU A1 to my cart"},{"role":"assistant","content":[{"type":"text","text":"Calling the tool."},{"type":"tool_use","id":"toolu_stub","name":"add_to_cart","input":{"sku":"A1","qty":2}}]},{"role":"user","content":[{"type":"tool_result","content":"{\"added\":\"A1\",\"qty\":2}","tool_use_id":"toolu_stub"}]}]
```

`tool-loop.mjs` also works against the real API: run the service normally and leave out
`ANTHROPIC_BASE_URL`. Claude may then decide not to call the tool. That is a model
decision, not a bug.

---

## 10. Calling it from a client

### 10.1 LangGraph SDK

```bash
npm install @langchain/langgraph-sdk
```

```js
import { Client } from '@langchain/langgraph-sdk';

const client = new Client({
  apiUrl: 'https://<your-host>/m5t/v5/rai',   // the base, NOT …/stream_events
  apiKey: '<RAI_ACCESS_KEY>'                  // sent as x-api-key
});

const thread = await client.threads.create();

for await (const chunk of client.runs.stream(thread.thread_id, 'agent', {
  input: { messages: [{ role: 'user', content: 'Add 2 of SKU A1 to my cart' }] },
  streamMode: 'messages'
})) {
  if (chunk.event === 'messages/partial') render(chunk.data[0].content);
  if (chunk.event === 'messages/complete') handleToolCalls(chunk.data[0].tool_calls);
}
```

The SDK sends only fields it knows about. Check how your SDK version passes extra
fields such as `tools`. If it drops them, put the tools in
`config: { configurable: { tools } }`, which every SDK version forwards. The server log
line `tools (N, from …)` shows which field arrived.

### 10.2 Plain `fetch`

Use `fetch` with a streaming body reader, as `test/tool-loop.mjs` does, but read
`res.body` incrementally rather than calling `res.text()`. `EventSource` cannot be used:
it only sends GET requests and cannot set headers.

> **Never ship `<RAI_ACCESS_KEY>` in public browser code.** Anyone can read it from
> the page. For a public site, route browser calls through your own back end, or
> replace the shared key with real authentication (§13).

---

## 11. Choosing a model

Set `RAI_MODEL` to any current Claude model ID:

| Model | ID | Use when |
|---|---|---|
| Claude Opus 5.5 | `claude-opus-5-5` | Default. Most capable Opus; strongest tool use. |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | Lower cost and latency for everyday chat. |
| Claude Haiku 4.5 | `claude-haiku-4-5` | Cheapest and fastest; simple, high-volume traffic. |

Use the IDs exactly as written; they take no date suffix.

Things to know for these models:

- **No `temperature`, `top_p` or `top_k`.** Opus 5.5 rejects them, and Sonnet 5.5
  rejects non-default values; both return HTTP 400. Don't add `temperature` to
  `buildModel`. (Older models such as `claude-sonnet-4-6` still accept it, and the
  original endpoint used `temperature: 0.7` on that model.)
- **Opus 5.5 and Sonnet 5.5 always think.** Their responses include `thinking` blocks
  before the answer. By default these carry no visible text, but the thinking is billed
  as output tokens and adds delay before the first token appears. `contentToText` skips
  them, so clients see only the answer.
- **Thinking is not sent back between runs.** The AI message returned to the client
  holds only text and `tool_calls`, so the next run carries no earlier `thinking`
  blocks. The API allows this; the cost is that Claude does not see its earlier
  reasoning when it continues after a tool result. Resending the blocks would mean
  returning the full content-block array to the client and accepting it back unchanged;
  this endpoint doesn't do that.
- **`tool_choice` is left at the default (`auto`).** Don't set it to `any` or force a
  specific tool: both return HTTP 400 on Opus 5.5 and Sonnet 5.5. To push the model
  toward a tool, say so in the prompt or the tool's description.
- **Refusals.** A run can end with `stop_reason: "refusal"`. The client sees whatever
  text was streamed, possibly none. If that matters, read
  `full.response_metadata.stop_reason` in `handleRunStream` and send it to the client.
- **`RAI_MAX_TOKENS`** caps output per run, thinking included. 16000 suits chat. Raise
  it for long answers; streaming avoids HTTP timeouts.

---

## 12. Deploying

The service is a plain Node web process: install, then `npm start`, which runs
`node src/server.js`. With `npm start` the process reads variables from the host's
environment; `.env` is only for local runs.

On any host:

1. Set `ANTHROPIC_API_KEY` and `RAI_ACCESS_KEY` as **secret** environment variables in
   the host's dashboard. Never put them in the repo or a committed config file.
2. Set `CORS_ORIGINS` to the exact origins of your front ends.
3. Use `/health` as the health check path.
4. Use Node 20.6 or newer.

**Render.com** (what StreamSyncEngage uses), as a Web Service:

| Setting | Value |
|---|---|
| Build command | `npm ci` |
| Start command | `npm start` |
| Health check path | `/health` |
| Environment | `ANTHROPIC_API_KEY`, `RAI_ACCESS_KEY` (secret), `CORS_ORIGINS`, optionally `RAI_MODEL`, `NODE_VERSION` |

Or as a `render.yaml` blueprint:

```yaml
services:
  - type: web
    name: rai-service
    env: node
    buildCommand: npm ci
    startCommand: npm start
    healthCheckPath: /health
    envVars:
      - key: NODE_VERSION
        value: 24.3.0
      - key: ANTHROPIC_API_KEY
        sync: false        # set the value in the dashboard
      - key: RAI_ACCESS_KEY
        sync: false
      - key: CORS_ORIGINS
        sync: false
```

Render sets `PORT` itself; the server reads it.

Streaming notes for any host:

- Proxies must not buffer `text/event-stream`. The route sends `X-Accel-Buffering: no`.
  If tokens still arrive all at once, check your host's or CDN's buffering settings.
- Long tool loops make long-lived requests. Make sure the host's request timeout is
  longer than your slowest run.
- Free tiers that sleep when idle add a cold start of several seconds to the first
  request.

---

## 13. Before real users touch it

As built, this endpoint is a **test harness**. Before exposing it to real users:

- **Replace the shared key.** Anyone who has `<RAI_ACCESS_KEY>` can spend your
  Anthropic credit, and a key shipped in browser code is public. Put the route behind
  your app's real authentication (JWT, session), or call it only from your own back end.
- **Add rate limiting** per user or IP (for example `express-rate-limit`). Nothing caps
  how many runs a client can start.
- **Cap the conversation size.** Clients send the full history every run, so very long
  conversations get slow and costly. Limit message count or tokens.
- **Trim the logs.** `logRequest` prints prompts in full. Log a short prefix or a hash
  if prompts may contain personal data.
- **Lock CORS** with `CORS_ORIGINS`.
- **Validate tool schemas** if tools come from untrusted pages. A malformed
  `input_schema` returns a 400 from Anthropic, which surfaces as
  `Failed to fetch stream`.

---

## 14. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `401 Invalid or missing key` on every call | `RAI_ACCESS_KEY` unset on the server (look for the startup warning), or the client sends another header | Set the variable and restart. Send `x-api-key` or `?key=`. |
| Browser: `blocked by CORS policy` | Origin not in `CORS_ORIGINS`, or a custom header not in `allowedHeaders` | Add the origin. Keep `x-api-key` in `allowedHeaders`. |
| Log shows `tools: none — request keys: …` | The client sends tools in a field the route doesn't check | Move them to `tools`, or add that field to `extractTools`. |
| Tools received but never called | The tool description doesn't tell Claude when to use it | Rewrite the description for a reader who cannot see the page. |
| 400 from Anthropic naming `temperature` | A sampling parameter was added for a current model | Remove it (§11). |
| 400 mentioning `tool_use` / `tool_result` | A tool call has no matching `tool` message, or `tool_call_id` doesn't match the call `id` | One `tool` message per call, directly after the AI message (§8). |
| Tokens arrive all at once | A proxy is buffering the stream | Check host/CDN settings; `X-Accel-Buffering: no` is already sent. |
| `ERR_MODULE_NOT_FOUND` or `Cannot use import statement` | `"type": "module"` missing, or dependencies not installed | Check `package.json` (§3) and run `npm install`. |
| `node: bad option: --env-file` | Node older than 20.6 | Upgrade Node, or export the variables in your shell. |
| `404` for `/assistants`, `/threads/{id}/state`, etc. | Those LangGraph routes are not implemented | See §15. |

---

## 15. Differences from the original StreamSyncEngage endpoint

The original lives at `apps/service-api/src/routes/rai.js` in the StreamSyncEngage
monorepo, mounted at `/m5t/v5/rai`. This standalone build keeps its wire protocol and
changes the following:

| | Original | This guide |
|---|---|---|
| Access key | Hard-coded in source | `RAI_ACCESS_KEY` env var; fails closed when unset; constant-time compare |
| Model | `claude-sonnet-4-6`, `temperature: 0.7`, hard-coded | `RAI_MODEL` env var, default `claude-opus-5-5`, no temperature |
| Max tokens | LangChain's per-model default | `RAI_MAX_TOKENS`, default 16000 |
| IDs | `uuid` package | `node:crypto` `randomUUID` (one less dependency) |
| CORS | App-wide `cors()` in the monorepo server | Explicit in `server.js`, with an origin allow-list |
| Proxy buffering | Not handled | `X-Accel-Buffering: no` |
| Tools, history, logging | Same | Same |

To match the original exactly: set `RAI_MODEL=claude-sonnet-4-6` and add
`temperature: 0.7` to the `ChatAnthropic` options in `buildModel`. That works only on
models that still accept sampling parameters.

Not implemented in either version (each returns 404 or is ignored): thread storage and
`GET /threads/{id}/state`, the assistants API, run records, resumable or joined streams,
interrupts and human-in-the-loop, and running tools on the server. Each is a new route
in `rai.js` if a client needs it. The thread routes would also need a store such as
Postgres or Redis.
