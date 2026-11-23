# Supported Tools

Where each AI tool keeps its usage data, and what GTT does with it. `~` is your home folder on every OS;
`<app data>` is `%APPDATA%` (Windows), `~/Library/Application Support` (macOS) or `~/.config` (Linux).
`gtt sources` shows what exists on your machine; `gtt discover` looks for tools GTT doesn't know yet.

**Status:** *ready* = checked against real data of that tool; *experimental* = format known, not yet checked
against real data; *estimated* = the tool keeps only text, so tokens are estimated.

| Tool | Status | Where | Tokens | Cost | Plan limit % |
|---|---|---|---|---|---|
| Claude Code (CLI, desktop, IDE) | ready | `~/.claude/projects/**/*.jsonl` (`CLAUDE_CONFIG_DIR`) | per call, cache 5 min / 1 h | API price table | manual (`gtt limit`, dashboard) |
| Codex (CLI, IDE, app) | ready | `~/.codex/sessions/**/rollout-*.jsonl` (`CODEX_HOME`); after ~7 days Codex compresses them to `rollout-*.jsonl.zst` (needs `zstandard` or Python 3.14) | per response | `prices.json` | **automatic** (5 h and weekly) |
| OpenCode | ready | `~/.local/share/opencode/opencode.db` (all OSes) | per message | reported by OpenCode | — |
| ZCode (Z.ai) | ready | `~/.zcode/cli/db/db.sqlite` (OpenCode-compatible schema) | per message | `prices.json` | — |
| Qwen Code | ready | `~/.qwen/usage/token-usage-YYYY-MM.jsonl` + `~/.qwen/projects/*/chats/` | per call; sessions missing from the usage log (daemon, Web Shell) from the transcripts' `usageMetadata` | `prices.json` | — |
| Pi agent | ready | `~/.pi/agent/sessions/*/*.jsonl` | per message, plus `usage` entries (cache warming), compaction / branch summaries and nested tool work | reported by Pi (catalog estimates, `totalFromProvider: false`, use the price table) | — |
| MiniMax Agent (Mavis, runs on Pi) | ready | `~/.minimax/v2/sessions/YYYY/MM/DD/*/ledger.jsonl` | per message | reported (often 0 on plans) | — |
| Kimi Code | ready | `~/.kimi-code/sessions/wd_<project>_<hash>/session_<id>/agents/<agent>/wire.jsonl` (`usage.record`) | per call | `prices.json` | — |
| Kimi CLI | ready | `~/.kimi/sessions/<md5 of work dir>/<session>/wire.jsonl` (`StatusUpdate.token_usage`) | per call, subagents included | `prices.json` | — |
| GitHub Copilot Chat (VS Code family) | ready | `<app data>/<editor>/User/{globalStorage/emptyWindowChatSessions, workspaceStorage/*/chatSessions}/*.json(l)` | per request (no cache split) | billed in premium requests, not tokens | — |
| GitHub Copilot CLI | ready | `~/.copilot/session-state/<id>/events.jsonl` | per model per session, split across prompts | billed in premium requests | — |
| Hermes Agent (Nous Research) | ready | `%LOCALAPPDATA%\hermes\state.db` (Windows), `$HERMES_HOME` or `~/.hermes/state.db`; WSL distributions with `gtt config --wsl on` | per session and model, split across prompts | reported by Hermes when known | — |
| Grok CLI (xAI) | ready | `~/.grok/logs/unified.jsonl` (`shell.turn.inference_done`; model from `current_model_id`, project from `cwd`) | per call; prompts are not logged | API price table | — |
| OpenClaw | ready | `~/.openclaw/agents/*/sessions/*.jsonl` (Pi format) | per message | reported | — |
| Gemini CLI | experimental | `~/.gemini/tmp/<project>/chats/session-*.json(l)` | per reply | API price table (to add) | — |
| Aider | ready | `.aider.chat.history.md` in the home folder and in every project folder GTT knows | per reply (`> Tokens: … Cost: $…`); with OpenAI-compatible APIs Aider shows no cache split | reported by Aider | — |
| Goose (Block) | ready | `sessions.db` in `%APPDATA%\Block\goose\data\sessions` (Windows) or `~/.local/share/goose/sessions`; older `<id>.jsonl` | per call (`usage_ledger`, with cache reads); session totals on older versions | reported by Goose | — |
| Continue | ready | `~/.continue/sessions/*.json` (`message.usage`, OpenAI-style with cached and reasoning tokens), `~/.continue/dev_data/*/tokensGenerated.jsonl` | per reply | `prices.json` | — |
| Crush (Charm) | ready | `.crush/crush.db` in each project (listed in `projects.json` under `%LOCALAPPDATA%\crush` or `~/.local/share/crush`) | per call, **estimated**: Crush keeps only the last call's context and output, so each reply's context is estimated from the conversation text and anchored to that last real value; no cache split | reported by Crush (session total, split by context) | — |
| Cline CLI | ready | `~/.cline/data/sessions/<id>/<id>.messages.json` (+ `<id>.json`: cwd, provider) | per call (`metrics`, with cache reads/writes) | reported | — |
| Amp (Sourcegraph) | experimental | `~/.local/share/amp/threads/*.json` | per assistant message | `prices.json` | — |
| Zed agent | experimental | `threads/threads.db` in Zed's data folder (zstd needs `zstandard` or Python 3.14) | per assistant message | `prices.json` | — |
| Cline · Roo Code · Kilo Code (editor extensions) | experimental | `<app data>/<editor>/User/globalStorage/<extension>/tasks/<id>/ui_messages.json` | per request | reported | — |
| Google Antigravity (IDE) and Antigravity CLI (`agy`) | ready | `conversations/<id>.db` in `~/.gemini/antigravity` (IDE) and `~/.gemini/antigravity-cli` (agy): SQLite with protobuf values, read without a schema; older conversations without a `.db`: `brain/<id>/.system_generated/logs/transcript_full.jsonl`, **estimated** from text | per model call (input, output with thinking, cache reads) | API price table | — |
| claude.ai / Claude desktop chat | estimated | data export `.zip` → `gtt import` or the dashboard button | **estimated** from text | Opus-tier price | counts toward the same plan limit |
| ChatGPT | estimated | data export `.zip` → `gtt import` or the dashboard button | **estimated** from text | `prices.json` | — |

Estimated = the tool keeps only the conversation text. GTT counts ~4 characters per token and treats the previous context as a cache read if the previous message was under 5 minutes earlier, otherwise as a cache write.

## No token data on disk

Cursor, Windsurf, Trae, Qoder, Kiro, Lingma, CodeBuddy, Factory Droid, Augment, iFlow, Rovo Dev, Junie: usage lives only in each vendor's dashboard. Open Design runs other agents (Claude Code, OpenCode) and is counted through them.

## A tool is missing?

Run `gtt discover` and open an [issue](https://github.com/eduardoabreu81/gtt/issues) with what it found (file
names and fields, no contents). Adding an importer is described in
[Development](https://github.com/eduardoabreu81/gtt/wiki/Development).
