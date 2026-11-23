# Commands

`gtt` with no command runs `gtt serve`: a sync, then the live dashboard. `gtt <command> --help` shows the options of
each command.

## Dashboard

| Command | What it does |
|---|---|
| `gtt` / `gtt serve [--port 8777] [--no-open]` | Sync, then serve the dashboard on `127.0.0.1`. The page has buttons to sync, record a Claude %, set quotas and import chat exports. It is rebuilt only when the data changes. |
| `gtt dashboard [--out FILE] [--no-open] [--no-sync]` | Write a static HTML dashboard (default: `dashboard.html` in the data folder) and open it. |
| `gtt demo [--out FILE] [--no-open]` | Dashboard with made-up data, in a temporary database. Your data is not touched. |
| `gtt top [--days N] [-n 15] [--no-sync]` | The most expensive prompts in the terminal (default: since this week's reset). |

## Importing

| Command | What it does |
|---|---|
| `gtt sync [--quiet]` | Import new usage from every detected tool. Only files that changed are read. |
| `gtt import FILE...` | Import a claude.ai or ChatGPT data export (`.zip` or `conversations.json`); tokens are estimated from text. |
| `gtt sources` | Which supported tools were found on this machine, and where. |
| `gtt discover [--budget 240]` | Scan the home and app-data folders for files with token fields from tools GTT doesn't know yet. |

## Plan limits

| Command | What it does |
|---|---|
| `gtt limit PCT [--platform claude-code] [--window week\|5h]` | Record the % your app shows (for Claude, the mod does it automatically). |
| `gtt quota [PLATFORM] [--unit prompts\|calls\|tokens\|usd] [--5h N] [--week N] [--reset-weekday D] [--reset-hour H] [--clear]` | Set the plan quota of a tool that doesn't report its own %; without arguments, list the quotas. |
| `gtt config [--reset-weekday D] [--reset-hour H] [--wsl on\|off]` | Your weekly reset (0 = Sunday) and, on Windows, whether to read tools installed inside WSL. |

## Claude Code

| Command | What it does |
|---|---|
| `gtt hook --install\|--remove [--min-tokens 100000]` | Add or remove the [Cache Warning](https://github.com/eduardoabreu81/gtt/wiki/Cache-Warning) hook. |
| `gtt advise [--min-tokens 100000]` | What the hook runs; not meant to be called by hand. |
| `gtt mod [install\|remove\|status]` | The optional mod that records Claude's 5-hour and weekly % ([Plan Limits](https://github.com/eduardoabreu81/gtt/wiki/Plan-Limits)). |

## Maintenance

| Command | What it does |
|---|---|
| `gtt prices` | Models seen in your data that have no price yet ([Cost and Prices](https://github.com/eduardoabreu81/gtt/wiki/Cost-and-Prices)). |
| `gtt schedule --install\|--remove [--time 12:00]` | Daily sync: a Windows Task Scheduler task, or the launchd/cron entry to add on macOS and Linux. |
| `gtt --version` | The installed version. |

## Environment variables

| Variable | Effect |
|---|---|
| `GTT_HOME` | Data folder (default: see [Getting Started](https://github.com/eduardoabreu81/gtt/wiki/Getting-Started#where-data-lives)). |
| `CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `GROK_HOME`, `HERMES_HOME`, `GEMINI_CLI_HOME`, `CONTINUE_GLOBAL_DIR` | Where those tools keep their data, when not in the default place. |
