# Privacy and Data

- **Read-only, local:** GTT reads files the AI tools already keep on your disk. SQLite databases are opened
  read-only. Nothing is written to the tools' folders, except by two opt-in Claude Code features: the
  [Cache Warning](https://github.com/eduardoabreu81/gtt/wiki/Cache-Warning) hook (in `settings.json`, with a
  backup) and the mod (in `~/.claude/mods/gtt`).
- **No network:** GTT sends nothing anywhere and calls no usage API. The dashboard is served on `127.0.0.1` only.
- **No credentials:** no API keys, tokens, cookies or logins are read or used. Claude's plan % comes from an
  optional mod that records what Claude Code already receives.
- **What is stored:** for each prompt, its first 300 characters, the project folder name, times, models, token
  counts and tool names. Model replies and file contents are not stored.

## Data folder

| OS | Folder |
|---|---|
| Windows | `~/.gtt` |
| macOS | `~/Library/Application Support/gtt` |
| Linux | `$XDG_DATA_HOME/gtt` (usually `~/.local/share/gtt`) |

`GTT_HOME` overrides it. Inside: `gtt.db`, `config.json` (weekly reset, quotas, WSL scanning), the optional
`prices.json`, `imports/` (chat exports you imported) and `dashboard.html` (from `gtt dashboard`).

On Windows the home folder is used instead of `%LOCALAPPDATA%`: apps installed as MSIX packages (such as the
Claude desktop app) get new AppData files redirected to a private folder, which would split the database between a
terminal and such an app.

To remove everything GTT created: delete the data folder, `gtt hook --remove`, `gtt mod remove` and
`gtt schedule --remove`.
