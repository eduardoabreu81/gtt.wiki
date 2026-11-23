# GTT · Grand Theft Token

**Who stole your AI quota?** GTT reads the logs your AI coding tools keep on disk and shows which *prompt*, not just
which day or model, ate your plan limit. Everything stays on your machine: no proxy, no API keys, no upload.

![Overview](https://raw.githubusercontent.com/eduardoabreu81/gtt/main/docs/img/overview.png)

```bash
pipx install gtt
gtt demo      # made-up data, to look around first
gtt           # import your tools' logs and open the dashboard
```

## Using it

- [Getting Started](https://github.com/eduardoabreu81/gtt/wiki/Getting-Started): install, first sync, where data lives.
- [Commands](https://github.com/eduardoabreu81/gtt/wiki/Commands): every `gtt` command and option.
- [Supported Tools](https://github.com/eduardoabreu81/gtt/wiki/Supported-Tools): the 21 tools, where each keeps its
  data, and what GTT reads.
- [Plan Limits](https://github.com/eduardoabreu81/gtt/wiki/Plan-Limits): the 5-hour and weekly %, per tool.
- [Cost and Prices](https://github.com/eduardoabreu81/gtt/wiki/Cost-and-Prices): what "cost" means and how to add
  prices.
- [Cache Warning](https://github.com/eduardoabreu81/gtt/wiki/Cache-Warning): the Claude Code hook that holds an
  expensive prompt.

## Reference

- [Technical Details](https://github.com/eduardoabreu81/gtt/wiki/Technical-Details): data model, importers, the
  dashboard, and what each tool's data looks like.
- [Privacy and Data](https://github.com/eduardoabreu81/gtt/wiki/Privacy-and-Data)
- [Troubleshooting](https://github.com/eduardoabreu81/gtt/wiki/Troubleshooting)
- [Development](https://github.com/eduardoabreu81/gtt/wiki/Development): tests, fixtures, screenshots, releases.
- [Roadmap](https://github.com/eduardoabreu81/gtt/wiki/Roadmap)
