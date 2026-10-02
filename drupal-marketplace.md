# drupal-marketplace

Installs skills (and MCP servers) from a marketplace catalog URL. This is the command line counterpart of the **Marketplace** tab, see [Marketplace](Marketplace) for the visual flow and the catalog format.

## Usage

```
drupal-marketplace list <url>
drupal-marketplace add <url>
drupal-marketplace remove <slug>
drupal-marketplace installed
```

| Command | What it does |
|---|---|
| `list <url>` | Shows the skills and MCP servers a catalog offers |
| `add <url>` | Fetches the catalog and installs from it (interactive) |
| `remove <slug>` | Removes every skill installed from that marketplace |
| `installed` | Lists the marketplaces and skills you have installed |

## What it does

- Detects the catalog format automatically: `drupalclaw-marketplace.json`, sdlc-plugins, Copilot instructions and OpenAI assistant formats are supported
- Installs each skill under `/workspace/.pi/skills/<slug>-<name>/`, so skills from different catalogs never collide
- Records the marketplaces you added in `/workspace/.pi/marketplace-registry.json`
- Registers MCP servers in `/workspace/.pi/mcp.json` when a catalog provides them

## After installing

Send `/restart` in the chat so the agent loads the new skills. They then appear in the Skills panel, in the chat autocomplete and as steps in [Flows and Plans](Flows-and-Plans).

## Related

- [Marketplace](Marketplace)
- [Creating a Custom Skill](Creating-a-Custom-Skill)
