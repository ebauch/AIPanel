# AI Panel

A local Next.js app where you put a question to a panel of AI models and watch them
debate it, then walk away with what they agree on. Fully vibe-coded but human crafted. 

<img width="1260" height="827" alt="ai_panel_screenshot" src="https://github.com/user-attachments/assets/c0f0b77b-c705-43b4-883f-c739d08cd645" />

Paste a context brief, attach
source documents (PDF, URL, or pasted text), pick the debaters from any model
available on [OpenRouter](https://openrouter.ai), and watch the panel argue it out
over multiple rounds — live, streamed straight to the browser. When they finish,
the page turns into a results view: a verdict, the to-dos every model backed, and
the points they still fight over.

## Features

- **Three debate modes**
  - `conversation` — honest analysis, no assigned stance
  - `assigned_stances` — fixed positions split across models
  - `randomized_stances` — multiple iterations with shuffled stance assignments
- **Source documents** — paste text, upload a PDF, or fetch a URL (with a
  Wikipedia-aware extractor); documents are inlined into every prompt since the
  model has no memory between turns
- **Examples** — three ready-made debates you can load with one click
- **Transcript sharing** — the orchestrator holds the canonical transcript; each
  turn includes only messages from other debaters since that speaker's last turn
- **Streaming UI** — live SSE transcript grouped by iteration → round → speaker,
  with collapsible "Thinking" blocks for models that stream reasoning
- **Takeaways, not a wall of text** — once the debate ends, a takeaways model
  distills a verdict, the concrete takeaways the whole panel agreed on (with a
  per-model vote strip), the ones that stayed contested, and any genuine splits.
  The full transcript is still there behind a "Show debate" toggle
- **Cost indicator** — a live estimate before you start, and running totals (in
  tokens and USD) as the debate streams
- **Export to Markdown** — download the transcript, the takeaways (as a task list
  for agreed actions), or both

## Setup

1. Install dependencies:

```bash
npm install
```

2. Copy the example env file and add your API key:

```bash
cp .env.local.example .env.local
```

Set `OPENROUTER_API_KEY` from [openrouter.ai/keys](https://openrouter.ai/keys).
Alternatively, skip the env file and paste a key on the **Settings** page — it
stays in your browser and is sent only to this app's own server, which forwards
it to OpenRouter.

3. Start the dev server. The app requires a login (see
   [Subscription providers](#subscription-providers-claude-max-chatgpt-pro)); for local development
   without one:

```bash
AIPANEL_AUTH_DISABLED=1 npm run dev
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000).

## Usage

1. Enter a context brief describing the question or situation under debate.
2. Add one or more labeled documents — paste text, upload a PDF, or fetch a URL.
3. Select at least two debater models (a recommended set is preselected).
4. Choose a debate mode, reasoning effort, and number of rounds.
5. For stance modes, edit the default stance labels if needed.
6. Click **Run debate** and watch the live transcript stream in.
7. Once it's done, the page becomes the result: a **verdict**, the takeaways
   **agreed by the whole panel**, and the ones that stayed **contested** — each
   with a vote strip showing who backed it. Click **Show debate** to see the
   full transcript, or **Export** to download it as Markdown (agreed actions
   come out as a task list).

Or just click one of the **Examples** to see it in action.

## Project structure

```
app/
  api/debate/route.ts     # SSE streaming POST endpoint for a full debate
  api/summarize/route.ts  # SSE streaming POST endpoint for the takeaways
  api/models/route.ts     # GET picker models (enabled subscription models + OpenRouter catalog)
  api/providers/          # GET provider status; POST test/ = one tiny call
  api/settings/models/    # GET/PUT enabled models (server-side JSON file)
  api/fetch-url/route.ts  # POST a URL, get back extracted text
  api/extract-pdf/route.ts# POST a PDF, get back extracted text
  api/debates/            # GET list; GET/PATCH/DELETE [id]; POST [id]/continue (SSE)
  page.tsx                # Debate form + live transcript + results UI
  debates/                # Recent debates list + one debate (read, continue, rename, delete)
  components/Markdown.tsx # Shared markdown renderer (react-markdown + remark-gfm)
  settings/page.tsx       # API key + prompt template editor
lib/
  debate.ts               # Orchestrator (stances, turns, rounds, iterations)
  summarize.ts            # Takeaways generation (JSON parsing, validation)
  openrouter.ts           # OpenRouter HTTP client (streaming chat completions)
  providers/              # Provider interface + registry: openrouter, claude-cli, codex-cli
  debate-store.ts         # Saved debates: one JSON (+ .md transcript) per debate in data/debates
  debate-runner.ts        # Records runs into the store; continue = follow-up + more rounds
  debate-settings.ts      # Form defaults + the MCP tool schema, from the same declarations
  extract.ts              # PDF / URL / local file text extraction
  model-settings.ts       # Enabled-models store (validation, JSON file)
  models.ts               # Model catalog: filtering, recommended flagships
  presets.ts               # Flagship/Balanced/Budget panel presets
  prompts.ts               # Prompt/message builders (seed, rebuttal, takeaways)
  prompt-templates.ts     # Default editable prompt templates
  cost.ts                  # Token/cost estimation
  examples.ts              # Example debate type
  types.ts                 # Shared config, takeaways, and stream event types
mcp/
  server.ts               # stdio MCP server (run with tsx)
  tools.ts                # debate, continue_debate, list_debates, list_models
skills/debate/SKILL.md    # /debate skill for Claude Code
```

## Defaults

- 3 rounds
- Reasoning effort: `high`
- Randomized mode: 3 iterations
- Default stances: Pro / Against / Balanced
- Default selected models: the **Balanced** preset (falls back to Flagship,
  then the first three available models, if the catalog can't fill it)

## Presets and cost

Above the model list, three preset buttons — **Flagship**, **Balanced**, and
**Budget** — each pick one model per provider (Anthropic, OpenAI, Google,
xAI) from the live OpenRouter catalog, by release date and price relative to
that provider's flagship: Flagship is each provider's newest top model,
Balanced costs roughly a quarter as much, and Budget roughly a tenth. Each
button shows its own estimated cost for the current settings so you can
compare panels before running anything; the active preset is highlighted, and
picking any other combination of models shows as "Custom." The cost estimate
also assumes repeat turns from the same model reuse the cached documents (see
below) where the provider supports it.

## Subscription providers (Claude Max, ChatGPT Pro)

Besides OpenRouter, models can run through the logged-in `claude` (Claude
Code) and `codex` CLIs on the machine that hosts the app, so turns are paid
by a Claude Max / ChatGPT Pro subscription instead of per token. Model ids are
`provider:model`, e.g. `claude-cli:claude-opus-5-5` or `codex-cli:gpt-6-astra`
(OpenRouter ids stay bare, so old selections keep working).

- **Settings → Providers** shows whether each CLI is found and logged in, with
  a **Test** button that sends one tiny prompt.
- **Settings → Models** lists the enabled models (stored server-side in
  `data/model-settings.json`, gitignored; override the dir with
  `AIPANEL_DATA_DIR`). They appear in the debate picker under
  "Subscription models", next to the **Opus 5.5 vs Astra** preset.
- Binary paths default to `/usr/local/bin/claude` and `/usr/local/bin/codex`;
  override with `AIPANEL_CLAUDE_BIN` / `AIPANEL_CODEX_BIN`.
- The CLIs run with no tools, in an empty temp directory, one call at a time
  per CLI, with a 10-minute timeout. `claude` runs with `--safe-mode` (no
  CLAUDE.md, hooks, plugins or skills from `~/.claude`); `codex` ignores
  `~/.codex/config.toml` and execpolicy rules. API keys and per-token reroutes
  (`ANTHROPIC_API_KEY`, `ANTHROPIC_BASE_URL`, `CLAUDE_CODE_USE_BEDROCK`/`VERTEX`,
  `OPENAI_API_KEY`, `OPENAI_BASE_URL`, …) are removed from their environment,
  and Settings flags a CLI logged in with an API key. Cost shows as
  "subscription" rather than a dollar amount.
- Login: every route (pages, `/api/*`, `public/` files; not the hashed
  `_next/static` bundles) asks for HTTP Basic Auth, realm "home studio". Point
  `AIPANEL_AUTH_FILE` at a JSON file holding `{ "auth": { "user", "salt",
  "hash" } }` (the home-studio dashboard's `config/local.json`), so the same
  password unlocks both; changes to the file are picked up without a restart.
  With `AIPANEL_AUTH_FILE` unset, every request is refused (401), localhost
  included. For local development only, `AIPANEL_AUTH_DISABLED=1` turns the
  login off while the file is unset (it is ignored once the file is set), and
  the server logs a warning. `npm run dev` binds to 127.0.0.1.

## Saved debates

Every debate is saved on the server as it runs, whether it was started from
the web form or from Claude Code: one JSON file per debate in
`data/debates/` (gitignored, under `AIPANEL_DATA_DIR`), rewritten atomically
after every turn, plus a markdown transcript next to it. Document text is
stored once per content hash in `data/debates/docs/`; the debate keeps the
reference (path, URL or PDF name, hash, length). A debate whose server died
mid-run shows as **stopped** and can still be continued.

**Recent** (top nav, `/debates`) lists the latest 50, newest first, with
**Load more**. Open one to read the transcript and takeaways, rename or
delete it, or **Continue**: add a follow-up question and/or run more rounds
with the same panel and settings. Every model gets the whole debate so far
as context, the new turns are appended to the same debate, and the takeaways
are re-summarized at the end. Nothing is deleted automatically.

## Use from Claude Code (MCP server + `/debate` skill)

`mcp/server.ts` is a stdio MCP server that imports the app's `lib/` directly,
so it works whether or not the web app is running. It reads the repo's
`.env.local` and `data/` dir regardless of the directory it is started from.

Tools:

- `debate` — `{ question, context?, documents?, preset?, models?, ...every
  web-form setting }`, all optional except the question. Explicit arguments
  win over the preset (which picks the panel), which wins over the app's
  defaults; the default preset is "Opus 5.5 vs Astra (subscriptions)".
  `documents` are local file paths (PDF or text, under your home dir, no
  dotfiles or dot-folders such as `.env*` or `.ssh`) or http(s) URLs. An
  all-subscription panel is also summarized by a subscription model (Opus
  when it is on the panel), so it never costs per-token money. Returns the
  verdict, the to-dos every model backed, open disagreements, each model's
  stance, the cost, the transcript path and the debate id. Sends a progress
  notification per round; stops after 30 minutes (what ran is kept). One
  debate runs at a time; a second call waits.
- `continue_debate` — `{ id, followup?, rounds? }` on a saved debate.
- `list_debates` — `{ limit? }`, newest first.
- `list_models` — enabled models, presets, and the defaults a debate uses.

Register it once (user scope), with absolute paths:

```bash
claude mcp add --scope user aipanel -- "$(which node)" \
  /path/to/AIPanel/node_modules/.bin/tsx /path/to/AIPanel/mcp/server.ts
```

Install the skill by linking (or copying) it into your Claude skills:

```bash
ln -s /path/to/AIPanel/skills/debate ~/.claude/skills/debate
```

Then `/debate <topic>` in Claude Code. A debate takes minutes, longer than
Claude Code's default MCP tool timeout, so raise it above the longest debate
you expect (the tool stops itself at 30 minutes), e.g.
`export MCP_TOOL_TIMEOUT=2000000` (milliseconds) in the shell that starts
`claude`.

## Memory, rate limits, and failed turns

By default each debater is reminded of its own earlier responses in the
current iteration, so it holds its position across rounds instead of
drifting. The checkbox under the preset buttons turns this off; the extra
tokens are small and sit outside the cached prefix.

When a provider rate-limits a model mid-debate, the turn waits and retries
up to five times over about two minutes, showing the countdown on the card.
If a turn still fails on a transient error, it is marked **Skipped** and the
debate continues with the other models, so the rounds already run and the
takeaways are kept. Errors that retrying cannot fix (a bad key, no credits,
a rejected request) stop the run and show the provider's message.

## Build

```bash
npm run lint
npm test        # node --test via tsx; CLI providers are tested against fake binaries
npm run build
npm start
```

The app builds without `OPENROUTER_API_KEY`; runtime routes return a clear
error if no key is configured (env var or saved in the browser).

## Notes on OpenRouter

- Model calls go straight to `https://openrouter.ai/api/v1/chat/completions`
  over SSE — no SDK, no local agent workspace.
- Documents are inlined into every prompt (not memorized across turns), so
  each turn resends the context brief and source documents alongside the
  running transcript since that speaker's last turn. To keep that affordable,
  each model's system message is split into a stable "role + brief" part and
  a "documents" part carrying an Anthropic-style `cache_control` marker, and
  that exact prefix is repeated byte-for-byte on every turn that model takes.
  Providers with explicit prompt caching (Anthropic, Google) and OpenAI's
  automatic caching then bill the repeated documents as cached reads instead
  of full-price input on rebuttal turns. Per-turn and running cached-token
  counts show up in the UI and the exported Markdown.
- Reasoning effort maps to OpenRouter's `reasoning.effort` parameter
  (`normal` → `medium`, `high` → `high`) and is only sent for models that
  support it.

## Possible enhancements

- **Cursor SDK backend.** An earlier version of this app ran on
  `@cursor/sdk`, where each debater was a local agent with file tools that
  read the documents itself. For anyone with a Cursor subscription that is
  more cost-effective than paying per token through OpenRouter, and it
  removes the document size ceiling. Reintroducing it as an optional backend
  alongside OpenRouter would suit teams that already have Cursor.
- **Parallel rounds.** Run all debaters in a round at once so a round takes
  as long as the slowest model rather than the sum, cutting a 3x3 debate
  from several minutes to about one.
- **Response length setting.** Short, medium, and long targets so turns are
  faster to produce and easier to read.
