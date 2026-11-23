# Technical Details

## Data model

GTT keeps everything in one SQLite file, `gtt.db`, in the data folder.

| Table | One row per |
|---|---|
| `sessions` | session of a tool: project, working directory, title, parent session (subagents) |
| `turns` | **prompt**: the user's message and everything the agent did until the next one, subagents included |
| `calls` | model call: time, provider, model, tokens, tools used, reported cost |
| `limits` | plan % reading (5-hour or weekly) with its reset time and source (tool, mod, manual) |
| `sources` | a file GTT has read, with its size:mtime signature, so the next sync skips it |

Tokens are normalized to one shape for every tool:

- `input` is **new input only**: cache reads and writes are excluded (many tools report input *including* cache);
- `cache_read`, `cache_write_5m` and `cache_write_1h` are separate;
- `output` includes reasoning tokens; `reasoning` is the part of it that was thinking;
- `reported_cost` is real spend when the tool records it; otherwise cost comes from the price table when the
  dashboard is built ([Cost and Prices](https://github.com/eduardoabreu81/gtt/wiki/Cost-and-Prices)).

Tools that only keep per-session totals have them split evenly across the session's prompts (Copilot CLI, Hermes).

## Importers

One module per tool in `gtt/importers/`, each with `NAME`, `LABEL`, `detect()` and `sync(con)`. Every sync reads
only files whose size or modification time changed, and SQLite files in read-only mode. Some keep more state:

- **Grok** reads its single log incrementally from a saved offset, with the per-process state it needs.
- **Codex** keeps the plain file's key when a session gets compressed (`.jsonl` → `.jsonl.zst`), so it is read once
  more and rewrites the same calls.
- **Compressed data** (Codex, Zed) needs a zstd decoder: Python 3.14's standard library or the `zstandard`
  package. Without one the file is skipped and its signature isn't stored, so it is read once a decoder exists.

**Importer versions.** When an importer changes what it writes for the same files (a fix, a new field, different
ids), its `VERSION` goes up. The next sync reads every file of that importer again and, for each session written
again, deletes the calls and turns the new version no longer produces. Sessions whose files are gone keep their
history.

**Estimated platforms.** claude.ai and ChatGPT exports, and old Antigravity conversations, keep only text. GTT
counts about 4 characters per token and treats the previous context as a cache read if the previous message was less
than 5 minutes earlier, otherwise as a cache write. They are marked with `~` in the dashboard.

## Cache rebuilds

A call is a **rebuild** when the previous call in the same session had more than 20k context tokens, less than half
of it now came from cache reads, and the context did not shrink (that would be a compaction). The cause is a **model
switch** if the model changed, a **pause** if the gap was longer than the cache lifetime (5 minutes or 1 hour on
Claude, about 10 minutes elsewhere), otherwise a **changed prefix** (tools, system prompt or history changed
mid-session). The waste is the context that had to be paid again at the write price instead of the read price.

## Dashboard

`gtt/web/dashboard.html` is the whole dashboard: one file, plain JavaScript, with the data embedded as JSON. To keep
it small, calls are sent as columns, each stored as plain values, deltas (timestamps) or index/value pairs for
mostly-zero columns, whichever is smallest; cost travels as integer micro-dollars. `gtt serve` gzips the page and
rebuilds it only when the data changed: it watches SQLite's `PRAGMA data_version` on a connection it keeps open
(file modification times of the WAL are not reliable on Windows) and the stat of `config.json` and `prices.json`.

## What each tool's data looks like

Details that are not obvious from each tool's files, with the versions checked.

- **Claude Code:** one JSONL per session under `~/.claude/projects`, with per-call usage including 5-minute and
  1-hour cache writes. Subagent transcripts are attached to the prompt that started them.
- **Codex (0.171):** rollouts older than about a week become `rollout-*.jsonl.zst`. Rate-limit snapshots (5-hour
  and weekly %) arrive with token counts. Codex ignores `HOME` on Windows (`CODEX_HOME` moves it).
- **Antigravity IDE and agy CLI:** `conversations/<id>.db` is SQLite whose values are protobuf; GTT reads them
  without a schema. The usage fields match Windsurf/Codeium's ModelUsageStats: input excludes cache, output includes
  thinking. The model name comes from the generation metadata, joined by response id. Versions without these
  databases only have `brain/.../transcript_full.jsonl`, which is estimated from text.
- **Pi (1.6):** usage also lives outside assistant messages: `usage` entries (`kind: cache_warm`; idle cache warming
  is on by default from 1.5.1), `compaction` and `branch_summary` entries, and `toolResult` messages (nested model
  work, counted as subagent calls). `reasoning` is part of `output`; `cacheWrite1h` is part of `cacheWrite`.
- **Hermes (0.23):** `session_model_usage` has one row per model *and* task (main loop, `title_generation`,
  `background_review`, `cache_warm`) and billing route. A failed request is stored as an assistant message with
  `display_kind = 'failed_turn'` and gets no share of the usage. Hermes's installer sets `HERMES_HOME`.
- **Grok (1.0.92):** prompts aren't logged. The model comes from `current_model_id` in the model-catalog lines, the
  project from `cwd` in "session created"; one process can serve several sessions.
- **Kimi Code (2.7):** one `usage.record` per model call; `usageScope` (`turn`, `prediction`, `session`) says
  where the call came from and is not a total.
- **Qwen Code (0.28):** daemon and Web Shell sessions never reach the usage log; their transcripts carry the same
  numbers in `usageMetadata`. The transcript keeps the requested model id (`…-preview`), the log the served one.
- **Crush:** its token counters are overwritten with the last call's values (only `cost` accumulates), so each
  reply's context is estimated from the conversation text and anchored to the last real value.
- **Aider:** over OpenAI-compatible APIs it shows no cache split; `Tokens:` lines use decimals ("4.9k sent").
- **Goose:** tool responses and the injected `<turn-context>` message are not prompts.
- **Cline CLI (3.x):** per-call `metrics`; failed requests have all-zero metrics.
- **Kimi CLI 1.52** retires itself: running `kimi` without arguments installs Kimi Code.
