# power-skills

Power-user skills and slash commands for [Claude Code](https://docs.claude.com/en/docs/claude-code/overview), distributed as a Claude Code [plugin marketplace](https://docs.claude.com/en/docs/claude-code/plugins).

## Plugins

| Name                                           | What it does                                                                                                                                                                                                  |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`critical-review`](./plugins/critical-review) | Adversarial-collaboration code review of current changes. Catches AI mistakes, gaps, and improvements; compares the diff against a plan-mode plan when one exists. Adds the `/critical-review` slash command. |

## Install

In Claude Code, add this repository as a plugin marketplace, then install the plugins you want:

```text
/plugin marketplace add LevanArabuli/power-skills
/plugin install critical-review@power-skills
```

After installing, the slash command(s) become available in your sessions — e.g. type `/critical-review` to invoke the critical-review plugin.

### Updating

```text
/plugin marketplace update power-skills
/plugin update critical-review@power-skills
```

### Uninstalling

```text
/plugin uninstall critical-review@power-skills
/plugin marketplace remove power-skills
```

## Manual install (no plugin system)

If you prefer not to use the plugin system, you can copy the command file directly into your user-level commands directory:

```bash
curl -fsSL https://raw.githubusercontent.com/LevanArabuli/power-skills/main/plugins/critical-review/commands/critical-review.md \
  -o ~/.claude/commands/critical-review.md
```

The command will then be available as `/critical-review` in any Claude Code session.

## Layout

```
power-skills/
├── .claude-plugin/
│   └── marketplace.json          # marketplace manifest (lists plugins)
├── plugins/
│   └── critical-review/
│       ├── .claude-plugin/
│       │   └── plugin.json       # plugin manifest
│       └── commands/
│           └── critical-review.md # the /critical-review slash command
└── README.md
```

## Contributing

New plugins are welcome. Each plugin lives in `plugins/<name>/` with its own `.claude-plugin/plugin.json` and a `commands/` and/or `skills/` directory; add a corresponding entry to `.claude-plugin/marketplace.json` so the marketplace exposes it.

## License

MIT — see [LICENSE](./LICENSE).
