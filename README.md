# Cruisebound plugin for Claude

This repository holds the Cruisebound plugin for Claude. The plugin connects Claude to Cruisebound's hosted MCP server and adds a skill that tells Claude how to use it. See [plugins/cruisebound/README.md](plugins/cruisebound/README.md) for what the plugin does and what data it sends.

## Install

In Claude, find **Cruisebound** in the plugin directory and select **Install**.

In Claude Code:

```
/plugin marketplace add cruisebound/cruisebound-claude-plugin
/plugin install cruisebound@cruisebound
```

To add only the MCP server:

```
claude mcp add --transport http cruisebound https://mcp.cruisebound.com/claude/mcp
```

## Layout

| Path | Contents |
| - | - |
| `.claude-plugin/marketplace.json` | Marketplace that lists the plugin, with its category and search tags |
| `plugins/cruisebound/.claude-plugin/plugin.json` | Plugin manifest: name, description, keywords and listing links |
| `plugins/cruisebound/.claude-plugin/icon.png` | Listing icon |
| `plugins/cruisebound/.mcp.json` | The remote MCP server |
| `plugins/cruisebound/skills/` | The skill that tells Claude how to use the tools |
| `plugins/cruisebound/README.md` | What users read: what it does, its data, example prompts |
| `SUBMITTING.md` | How to submit to the Claude plugin directory, and the pre-submission checklist |

## Release a new version

1. Raise `version` in `plugins/cruisebound/.claude-plugin/plugin.json`.
2. Run `claude plugin validate --profile directory --strict plugins/cruisebound`.
3. Merge to `main`. The directory finds the new commit and checks it.

## Links

[Cruisebound](https://www.cruisebound.com) · [Docs](https://www.cruisebound.com/ai-assistants) · [Support](https://www.cruisebound.com/contact-us) · [Privacy](https://www.cruisebound.com/privacy) · [Terms](https://www.cruisebound.com/terms-of-service)

## License

MIT (set in `plugins/cruisebound/.claude-plugin/plugin.json`)
