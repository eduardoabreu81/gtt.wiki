# Roadmap

Ideas and known gaps, roughly in order. Suggestions are welcome in the
[issues](https://github.com/eduardoabreu81/gtt/issues).

## Desktop app (in progress)

GTT as an app, so following where the tokens go no longer needs a terminal or `gtt serve`. The `pip` version stays
as it is: same engine, same dashboard, same `~/.gtt` database, so both can be installed side by side.

- **Status engine** (`gtt status`, `GET /api/status`): heat, 0–5 stars of spend against your own normal (burn rate,
  a prompt in your top 5%/1%, a large cached context paid again; each fades one star every 15 min), the most
  expensive prompts of the last 5 h with the reason, split by project and model, and plan % with a forecast as a
  bonus, a 20-minute timeline, links that open the dashboard on one prompt (`#turn=`), and `gtt serve --port 0
  --sidecar` with a token for the app. *Done in the `status-heat` branch.*
- **App** (Tauri; Windows first, then macOS and Linux), three views:
  - *HUD*: a small always-on-top corner window (on by default, can be turned off): stars, the tools in use (the one
    driving the stars in red), the current prompt's cost and the 5 h total, the model and context, the latest
    offense. The tray icon shows the stars; from three stars it flashes and sends a system notification.
  - *Panel* (~420×640, opens from the HUD or the tray): active offenses, the 5 h timeline, where it went (prompts
    with tags; a click opens the dashboard on that prompt), project and model split, plan % in the footer.
  - *Main window*: the current dashboard, inside the app.
  - The engine is the Python code frozen with PyInstaller and started by the app as a sidecar on a local port;
    background sync replaces `gtt schedule`. First run shows the tools found and offers the Claude Code mod and hook.
- **Claude's plan %:** the Claude Code mod now installs as a real plugin (`gtt@gtt`, `claude plugin install` from a
  marketplace folder in `~/.gtt/claude-mod`) instead of `CLAUDE_CODE_PLUGIN_DIRS`, which other tools can rewrite and
  which once silenced it for days. `gtt sync`, `gtt mod status`, the panel and `gtt status` all say when readings
  stop while Claude Code is in use; the panel offers Connect / Reconnect, so nobody has to edit settings.
  *Done in the `status-heat` branch.*

### Where it stands (end of 2026-12-01)

Branch `status-heat`, 5 commits ahead of `main`, not pushed. Working: `gtt status`, `/api/status`, the app in debug
(tray star, HUD that fades while idle, panel, dashboard window, the engine exits with the app), cache rebuilds shown
with the wasted US$ and their likely cause, the mod as a plugin with Connect / Reconnect. 33 tests pass.

Next, in order:

1. Try the panel's Connect / Reconnect buttons in the running app (only the engine side and the CLI were exercised).
2. Small HUD adjustments still to be listed; the debug-only `GTT_APP_OPEN=panel` opens the panel over the HUD.
3. Engine frozen with PyInstaller as `gtt-engine`, bundled as the app's sidecar, so the app runs without Python.
4. NSIS installer (artwork, PT/EN, per-user, start with Windows, uninstaller asks about `~/.gtt`), single
   instance, autostart, a system notification from three stars; the installer offers the Claude Code plugin.
5. Updater (signing key, `latest.json` on releases, beta channel), then the CI matrix for the three systems.
6. Calibrate the heat thresholds after a few days of real use; document `gtt status` and the app in Commands.
7. Merge `status-heat` into `main` when the app is ready for a first release.
- **Updates:** a tag `vX.Y.Z` builds the app on the three systems in GitHub Actions and attaches the installers and
  a signed `latest.json` to the release. The app checks it at start and every 6 h, shows the release notes, and
  installs on request or silently (setting); beta channel for pre-releases. One version for the Python package, the
  app and the engine. AppImage updates itself; `.deb` only notifies. The `pip` version prints a notice when PyPI has
  a newer one.
- **Installers:** Windows NSIS with GTT artwork, English and Portuguese, per-user without admin, options to start
  with Windows and add a desktop shortcut, an uninstaller that asks whether to keep `~/.gtt`; `.msi` for companies.
  macOS universal `.dmg` with a drag-to-Applications background. Linux `.AppImage`, `.deb`, `.rpm`. SHA256 sums and
  release notes on every release.
- **Later:** code signing (SignPath Foundation for Windows if the project qualifies, Apple notarization for macOS),
  winget and Homebrew cask.

## Next

- **Prices for newer models** without a built-in price yet (newer GPT, Grok and Gemini Flash versions), and keeping
  the table current as promotions end.
- **DeepSeek off-peak rates**, priced by the time of each call.
- **Copilot premium requests** as the quota unit (each request's multiplier is in its log).
- **Cline / Roo Code / Kilo Code editor extensions:** validate against real tasks and mark them ready.

## Later

- Fixtures for Zed, Amp and chat exports.
- Validate Pi's cache-warming entries and Kimi Code 2.7 with real sessions.
- OpenCode 2: check whether it stores data differently before supporting it.
- Optionally aggregate old calls in the dashboard export (a smaller page, without call drill-down for old prompts).
- A full-name logo.

## Done

- 0.2.0 — first public release: 21 tools, the dashboard, plan limits, cache analysis, `gtt demo`.
