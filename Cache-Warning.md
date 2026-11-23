# Cache Warning (Claude Code)

Claude Code keeps your conversation in Anthropic's prompt cache for 5 minutes (or 1 hour with the 1-hour cache).
Come back to a large session after that, and the next call writes the whole context to the cache again, at 1.25×
(or 2×) the input price. On a 400k-token session that one call can cost more than the rest of the hour.

```bash
gtt hook --install          # gtt hook --remove
```

Adds a `UserPromptSubmit` hook to `~/.claude/settings.json` (a backup is kept next to it). When you send a prompt
to a session whose cache has expired, the hook holds it **once** and tells you how many context tokens the next call
would re-write and what that costs at API prices. Then you can:

- `/compact` first, so far less is re-written;
- start a new session;
- send the same prompt again to go ahead (it isn't held twice).

The first prompt after a `/compact` is never held. Sessions below 100k tokens are ignored; `--min-tokens` changes
that (`gtt hook --install --min-tokens 50000`).

The Cache page of the dashboard shows what the cache saved you and what rebuilds cost, by day and cause: a pause
longer than the cache lifetime, a changed prefix (tools, system prompt or history changed mid-session), or a model
switch.

![Cache](https://raw.githubusercontent.com/eduardoabreu81/gtt/main/docs/img/cache.png)
