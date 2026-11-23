# Plan Limits

Subscription plans cap usage in a **5-hour window** and a **week**. GTT shows how much of each is used, per tool, on
the Limits page, and an estimate of each prompt's share of the week on the Prompts page.

![Limits](https://raw.githubusercontent.com/eduardoabreu81/gtt/main/docs/img/limits.png)

## Where the % comes from

| Tool | Source |
|---|---|
| **Codex** | Automatic: Codex writes its own 5-hour and weekly % into its logs with every token count. |
| **Claude Code** | Automatic with the optional mod; otherwise by hand. |
| **Everything else** | Computed from a quota you set (`gtt quota`). |

### Claude: the optional mod

```bash
gtt mod install      # gtt mod status / gtt mod remove
```

Installs a small Claude Code mod in `~/.claude/mods/gtt`. Every API response carries the plan's 5-hour and weekly
use (`session.measure`); the mod records each change, and `gtt sync` imports them. No login, token or network call
is involved.

Without the mod, record what the Claude app shows, by hand or on the Limits page:

```bash
gtt limit 94                     # weekly %
gtt limit 37 --window 5h         # 5-hour window
```

### Other tools: quotas

Tools that don't publish a % get one from a quota you set, in prompts, calls, tokens or US$:

```bash
gtt quota opencode --5h 600 --week 3000 --unit prompts
gtt quota kimi-code --week 2000 --unit calls --reset-weekday 1 --reset-hour 9
gtt quota                         # list
gtt quota opencode --clear
```

GTT splits usage into 5-hour windows the way the plans do (a window opens with the first call after the previous
one closed) and into weeks ending at the reset (`gtt config --reset-weekday 3 --reset-hour 18`, or per tool with
`gtt quota ... --reset-weekday`).

## Per-prompt %

The weekly % of each prompt is its share of the week's cost, scaled by the weekly % the tool reported (Codex, the
Claude mod or `gtt limit`) or by your quota. Plans don't publish how they weigh tokens, so this is an estimate; it
ranks the prompts that hurt your limit well.
