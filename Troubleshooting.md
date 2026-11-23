# Troubleshooting

### A tool I use doesn't show up

`gtt sources` lists what was found and where GTT looked. If the tool keeps its data somewhere else, check the
environment variables in [Commands](https://github.com/eduardoabreu81/gtt/wiki/Commands#environment-variables). If
it isn't supported, `gtt discover` looks for files with token fields; open an
[issue](https://github.com/eduardoabreu81/gtt/issues) with what it found. Cursor, Windsurf and some others keep no
token counts on disk at all ([Supported Tools](https://github.com/eduardoabreu81/gtt/wiki/Supported-Tools)).

### `skipped_zstd` in the sync output / old Codex sessions missing

Codex compresses sessions older than about a week. Install the `zstd` extra (`pipx install "gtt[zstd]"`, or
`pip install zstandard` in GTT's environment) or use Python 3.14+. The next sync reads the skipped files.

### A model shows "unpriced" / cost looks too low

`gtt prices` lists models without a price. Add them to `prices.json`
([Cost and Prices](https://github.com/eduardoabreu81/gtt/wiki/Cost-and-Prices)).

### The weekly % doesn't match my plan

Set your reset day and hour: `gtt config --reset-weekday 3 --reset-hour 18` (0 = Sunday). For Claude, install the
mod (`gtt mod install`) or record the % the app shows (`gtt limit 94`).

### Windows: GTT run from the Claude desktop app sees different data

Apps installed as MSIX packages get new files under AppData redirected to a private folder. GTT keeps its data in
`~/.gtt` for that reason, so terminals and apps share one database. Tools that write under AppData from inside such
an app may have their files in `AppData\Local\Packages\<app>\LocalCache` instead of the usual place.

### Windows: Hermes in WSL isn't read

WSL scanning is off by default: `gtt config --wsl on`. The first sync after boot can take ~30 s while WSL starts,
and may miss the WSL database that time; the next sync picks it up.

### The dashboard is slow to open

`gtt serve` builds the page once and keeps it until the data changes; the first load after a sync takes a couple of
seconds on large histories (100k+ calls), later loads are instant.
