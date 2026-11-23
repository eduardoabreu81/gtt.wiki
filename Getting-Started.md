# Getting Started

## Install

```bash
pipx install gtt          # or: pip install gtt
```

GTT needs Python 3.9 or newer and nothing else. On Python older than 3.14, install the `zstd` extra to also read
compressed data: Codex compresses sessions older than about a week, and Zed compresses its threads.

```bash
pipx install "gtt[zstd]"
```

Without it, `gtt sync` says how many compressed files it skipped, and reads them on the first sync after you add a
decoder.

## Try it without your data

```bash
gtt demo
```

Opens a dashboard built from made-up data (fictional projects and prompts, eight tools, ten weeks) in a temporary
database. Your own data is not touched.

## First run

```bash
gtt
```

Imports what every detected tool keeps on disk, then serves the dashboard at http://127.0.0.1:8777. The first sync
reads everything; later syncs read only what changed. `gtt sources` lists the tools found on this machine.

Next steps:

- **Plan limits:** set up the % for your plans ([Plan Limits](https://github.com/eduardoabreu81/gtt/wiki/Plan-Limits)).
- **Weekly reset:** `gtt config --reset-weekday 3 --reset-hour 18` (0 = Sunday) so "this week" matches your plan.
- **Daily sync:** `gtt schedule --install` imports once a day, so history survives the tools' own cleanup (Claude
  Code deletes transcripts after 30 days by default). On Windows it creates "GTT sync" in Task Scheduler at 12:00
  (`--time 08:30` to change), set to run later if the PC was off and to run on battery; on macOS and Linux it prints
  the launchd or cron entry to add. `gtt schedule --remove` deletes the Windows task.
- **Claude Code users:** the [Cache Warning](https://github.com/eduardoabreu81/gtt/wiki/Cache-Warning) hook.

## Where data lives

| OS | Folder |
|---|---|
| Windows | `~/.gtt` |
| macOS | `~/Library/Application Support/gtt` |
| Linux | `$XDG_DATA_HOME/gtt` (usually `~/.local/share/gtt`) |

`GTT_HOME` overrides it. The folder holds `gtt.db` (SQLite), `config.json`, an optional `prices.json` and imported
chat exports. See [Privacy and Data](https://github.com/eduardoabreu81/gtt/wiki/Privacy-and-Data).
