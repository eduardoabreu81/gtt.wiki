# Development

```bash
git clone https://github.com/eduardoabreu81/gtt && cd gtt
pip install -e .
python -m unittest discover -s tests -v
```

Python 3.9+, no dependencies. [AGENTS.md](https://github.com/eduardoabreu81/gtt/blob/main/AGENTS.md) describes the
layout and conventions; [SOURCES.md](https://github.com/eduardoabreu81/gtt/blob/main/SOURCES.md) is the reference
of every tool's data and must be updated with each importer.

## Tests

- **Importer fixtures** (`tests/fixtures/<case>/`): small real sessions of each tool, anonymized. Each importer runs
  in a fresh process whose home, AppData and XDG folders point to a temporary folder, twice; the result is compared
  with `expected.json`, and the second run must import nothing. After an intended change in an importer's output,
  raise its `VERSION`, rewrite the snapshots with `GTT_UPDATE_FIXTURES=1` and review the diff.
- **Dashboard smoke test:** every fixture imported together, the dashboard rendered in Node on a stub DOM, every page,
  period, metric and language; fails on exceptions, `NaN`, `undefined` or `Infinity`, and checks that the page decodes
  the packed calls back to the exact rows.
- Pricing, importer upgrades (`VERSION`), zstd, Grok's incremental read, Pi's extra usage entries, Qwen transcripts
  and `gtt demo` have their own tests.

CI runs on Ubuntu and Windows with Python 3.9 (with `zstandard`), 3.13 (without a zstd decoder) and 3.14 (standard
library zstd).

## Adding an importer

1. Find the data: `gtt discover`, then read real files. Never guess a format when real data can be produced; local
   models (Ollama) or a cheap API key work for CLIs that accept them.
2. Write `gtt/importers/<tool>.py` (`NAME`, `LABEL`, `detect()`, `sync(con)`): incremental by file signature,
   read-only SQLite, a docstring saying where the data lives and whether it was **validated** or is
   **Experimental**.
3. Register it in `all_importers()`, add a color and label in the dashboard, update `SOURCES.md`, the README list and
   the [Supported Tools](https://github.com/eduardoabreu81/gtt/wiki/Supported-Tools) page. Run `gtt sync` twice: the
   second run must import nothing.
4. Add a fixture from a small real session, anonymized with `tests/tools/anonymize.py` (SQLite with protobuf blobs:
   `tests/tools/antigravity_fixture.py`). Read what the anonymizer kept before committing: no names, paths, prompts
   or keys.

To test a CLI without touching your real data, run it with `HOME` and `USERPROFILE` pointing at a scratch folder,
and import with `GTT_HOME`, `APPDATA` and `LOCALAPPDATA` pointing there too (unset `HERMES_HOME`; set `CODEX_HOME`
for Codex). Details in [tests/README.md](https://github.com/eduardoabreu81/gtt/blob/main/tests/README.md).

## Screenshots

```bash
gtt demo --no-open --out build/demo/dashboard-demo.html
node tests/tools/screenshots.mjs build/demo/dashboard-demo.html docs/img
```

Uses Playwright with the installed Edge or Chrome.

## Releasing

1. Bump `version` in `pyproject.toml` and `__version__` in `gtt/__init__.py`.
2. Push to `main` and wait for CI.
3. Create a GitHub release `vX.Y.Z`: `.github/workflows/publish.yml` runs the tests, builds and publishes to PyPI
   with Trusted Publishing.
