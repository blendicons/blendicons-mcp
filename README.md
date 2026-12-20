<div align="center">

<img src="assets/hero.png" alt="BlendIcons: 350K+ static and animated icons in one prompt" width="860">

# BlendIcons MCP

**Give any AI assistant 350K+ free, logo-free static and animated icons in 8 styles. Search by keyword, get clean SVG, React, Vue or a data URI.**

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.blendicons.mcp%2Ficons-161616)](https://registry.modelcontextprotocol.io/v0/servers?search=com.blendicons.mcp)
[![License: MIT](https://img.shields.io/badge/code-MIT-161616.svg)](LICENSE)
[![Remote server](https://img.shields.io/badge/remote%20MCP-no%20install%2C%20no%20key-161616)](https://mcp.blendicons.com/mcp)

[Website](https://blendicons.com/mcp?utm_source=github&utm_medium=readme&utm_campaign=blendicons-mcp) · [Browse icons](https://blendicons.com/?utm_source=github&utm_medium=readme&utm_campaign=blendicons-mcp) · [Docs](https://blendicons.com/docs/mcp?utm_source=github&utm_medium=readme&utm_campaign=blendicons-mcp) · [Agent kit](#agent-kit-for-any-ai)

</div>

<p align="center"><img src="assets/demo.gif" alt="Asking an AI assistant for icons through BlendIcons MCP" width="720"></p>

## What it is

BlendIcons MCP is a **hosted, read-only, no-login** [Model Context Protocol](https://modelcontextprotocol.io) server. Add one URL to your AI tool and it can find the right icon in [BlendIcons](https://blendicons.com/?utm_source=github&utm_medium=readme&utm_campaign=blendicons-mcp) and put the code straight into your project:

> "Add a cart, heart and bell icon to the navbar, Bold style, as React components."

```
https://mcp.blendicons.com/mcp
```

- **350K+ static and animated icons, 8 matching styles:** Light, Regular, Bold, Color, Filled Line, Duotone, Fresh, Solid Line.
- **Same icon, any style:** ask for the Bold version of a Regular icon and keep a UI consistent.
- **Output you can paste:** SVG, JSX/TSX component, Vue SFC or data URI, with size and color.
- **Logo-free:** no brand logos mixed into the results.
- **Nothing to run:** Streamable HTTP remote server. No API key, no account, no local process.

## Install the skill in one command

```bash
npx skills add blendicons/blendicons-mcp -g
```

This installs the `blendicons` skill, which teaches Claude Code, Codex, Cursor, VS Code (GitHub Copilot), Windsurf, Gemini CLI and other agents supported by the [skills CLI](https://skills.sh) to fetch real BlendIcons instead of drawing icons or using emojis. Drop `-g` to install it only in the current project. Then connect the MCP server (below) so the agent can fetch icons directly.

<details>
<summary>Plugin install (Claude Code, Codex, Cursor)</summary>

**Claude Code**

```text
/plugin marketplace add blendicons/blendicons-mcp
/plugin install blendicons@blendicons
```

**Codex**

```bash
codex plugin marketplace add blendicons/blendicons-mcp
```

**Cursor**

Open **Settings, Plugins**, paste `https://github.com/blendicons/blendicons-mcp`, and click **Install**.

</details>

## Connect the MCP server

Pick your tool. Every option uses the same URL: `https://mcp.blendicons.com/mcp`

| Tool | Install |
|---|---|
| **Cursor** | [**Add to Cursor**](https://cursor.com/en/install-mcp?name=blendicons&config=eyJ1cmwiOiJodHRwczovL21jcC5ibGVuZGljb25zLmNvbS9tY3A%2Fc3JjPWN1cnNvciJ9) (opens Cursor and installs) |
| **VS Code** | [**Install in VS Code**](https://insiders.vscode.dev/redirect/mcp/install?name=blendicons&config=%7B%22name%22%3A%22blendicons%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.blendicons.com%2Fmcp%3Fsrc%3Dvscode%22%7D) · [Insiders](https://insiders.vscode.dev/redirect/mcp/install?name=blendicons&config=%7B%22name%22%3A%22blendicons%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.blendicons.com%2Fmcp%3Fsrc%3Dvscode%22%7D&quality=insiders) |
| **Claude Code** | `claude mcp add --transport http blendicons https://mcp.blendicons.com/mcp?src=claude-code` |
| **Claude Desktop / claude.ai** | Settings → Connectors → Add custom connector → paste the URL |
| **ChatGPT** | Settings → Connectors → Advanced → Developer mode → Create → paste the URL |
| **Windsurf** | add `serverUrl` to `~/.codeium/windsurf/mcp_config.json` (below) |
| **Gemini CLI** | `gemini mcp add --transport http blendicons https://mcp.blendicons.com/mcp?src=gemini-cli` |
| **Codex CLI** | add a `[mcp_servers.blendicons]` block to `~/.codex/config.toml` (below) |
| **Anything else** | use the remote URL with Streamable HTTP |

### Cursor

One click: [Add to Cursor](https://cursor.com/en/install-mcp?name=blendicons&config=eyJ1cmwiOiJodHRwczovL21jcC5ibGVuZGljb25zLmNvbS9tY3A%2Fc3JjPWN1cnNvciJ9). If your browser blocks the web link, open this deeplink instead:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=blendicons&config=eyJ1cmwiOiJodHRwczovL21jcC5ibGVuZGljb25zLmNvbS9tY3A%2Fc3JjPWN1cnNvciJ9
```

Or by hand, in `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "blendicons": { "url": "https://mcp.blendicons.com/mcp?src=cursor" }
  }
}
```

Optional: copy [`examples/cursor/.cursor/rules/blendicons.mdc`](examples/cursor/.cursor/rules/blendicons.mdc) into your project so Cursor reaches for BlendIcons whenever you ask for icons.

### VS Code (GitHub Copilot agent mode)

One click: [Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=blendicons&config=%7B%22name%22%3A%22blendicons%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.blendicons.com%2Fmcp%3Fsrc%3Dvscode%22%7D). Or run **MCP: Add Server → HTTP** and paste the URL, or put this in `.vscode/mcp.json`:

```json
{
  "servers": {
    "blendicons": { "type": "http", "url": "https://mcp.blendicons.com/mcp?src=vscode" }
  }
}
```

Deeplink form: `vscode:mcp/install?%7B%22name%22%3A%22blendicons%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.blendicons.com%2Fmcp%3Fsrc%3Dvscode%22%7D`

### Claude Code

```bash
claude mcp add --transport http blendicons https://mcp.blendicons.com/mcp?src=claude-code
```

Add `--scope user` to use it in every project, or `--scope project` to share it with your team through `.mcp.json`. Check with `claude mcp list`.

### Claude Desktop and claude.ai

1. Open **Settings → Connectors** (on Team and Enterprise plans an owner may need to add it first).
2. Choose **Add custom connector**.
3. Name: `BlendIcons`. URL: `https://mcp.blendicons.com/mcp?src=claude`. Leave authentication empty.
4. Enable the connector in a chat from the tools menu.

### ChatGPT

1. Open **Settings → Connectors → Advanced** and turn on **Developer mode** (availability depends on your plan and workspace settings).
2. Choose **Create**. Name: `BlendIcons`. MCP server URL: `https://mcp.blendicons.com/mcp?src=chatgpt`. Authentication: **No authentication**.
3. In a chat, add the connector from the tools menu and ask for icons.

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "blendicons": { "serverUrl": "https://mcp.blendicons.com/mcp?src=windsurf" }
  }
}
```

### Gemini CLI

```bash
gemini mcp add --transport http blendicons https://mcp.blendicons.com/mcp?src=gemini-cli
```

Or in `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "blendicons": { "httpUrl": "https://mcp.blendicons.com/mcp?src=gemini-cli" }
  }
}
```

### Codex CLI

`~/.codex/config.toml`:

```toml
[mcp_servers.blendicons]
url = "https://mcp.blendicons.com/mcp?src=codex"
```

### Any other MCP client

Streamable HTTP, no authentication:

```
https://mcp.blendicons.com/mcp
```

Quick check from a terminal:

```bash
curl -s https://mcp.blendicons.com/mcp \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Ready-made config files for each tool are in [`examples/configs`](examples/configs).

## Tools

| Tool | What it does | Key inputs |
|---|---|---|
| `search_icons` | Search by keyword. Returns icon ids, title, style, preview SVG URL and icon page link. | `query` (short English noun), `style` (one of 8, or `all`), `limit` (1-24, default 12), `page` (1-5) |
| `get_icon` | Get one icon as code, optionally in another style. | `id`, `format` (`svg`, `jsx`, `tsx`, `vue`, `data-uri`), `style`, `size` (12-512), `color` (Light, Regular, Bold only), `component_name` |
| `list_styles` | The 8 styles with slug, monochrome or multicolor, line or fill. | none |
| `list_categories` | Browseable categories and collections. | none |

Style slugs: `light`, `regular`, `bold`, `color`, `filled-line`, `duotone`, `fresh`, `solid-line`.
Light, Regular and Bold are monochrome and accept a `color`; the other five keep their own palette.

## Example prompts

- "Find a rocket icon in Regular style and give me a React TSX component, 32px."
- "I'm building a pricing page. Pick matching Bold icons for: speed, security, support, analytics. Return JSX components named after each icon."
- "Search BlendIcons for 'coffee' in the Color style and show me the 6 best options with their links."
- "Replace the emoji in this navbar with Light-style BlendIcons as inline SVG."
- "Same 'bell' icon in all 8 styles so I can compare."

## Agent kit for any AI

Not every AI tool speaks MCP, and every agent behaves better with instructions. This repo ships:

| File | For |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Codex, Cursor, Copilot, Jules, Aider and any tool that reads `AGENTS.md` |
| [`prompts/blendicons-agent-prompt.md`](prompts/blendicons-agent-prompt.md) | Paste into any system prompt, custom GPT or project instructions |
| [`SKILL.md`](SKILL.md) | The `blendicons` skill installed by `npx skills add blendicons/blendicons-mcp -g` |
| [`skills/blendicons/SKILL.md`](skills/blendicons/SKILL.md) | Same skill, plugin layout for Claude Code, Codex and Cursor (or copy the folder to `~/.claude/skills/`) |
| [`snippets/CLAUDE.md`](snippets/CLAUDE.md), [`snippets/DESIGN.md`](snippets/DESIGN.md) | Drop-in icon rules for `CLAUDE.md`, `AGENTS.md` or `DESIGN.md` |
| [`examples/cursor/.cursor/rules/blendicons.mdc`](examples/cursor/.cursor/rules/blendicons.mdc) | Cursor rule |
| [`docs/no-mcp-fallback.md`](docs/no-mcp-fallback.md) | Fetching icons with plain HTTP when MCP is unavailable |
| [`llms.txt`](llms.txt) | A compact map for AI crawlers |

## Limits and fair use

- Read-only, anonymous, rate limited per client. Up to 24 results per search, 5 pages deep. It is built for assistants helping a person pick icons, not for bulk download.
- Icons are free for personal and commercial use. Attribution is appreciated. You may not resell icons as they are or build a competing icon library from them. The [BlendIcons license](https://blendicons.com/page/licence) is the source of truth.
- The server is hosted by BlendIcons. See the [privacy policy](https://blendicons.com/page/privacy-policy).

## License

The code, configuration and documentation in this repository are released under the [MIT License](LICENSE).
The **icons** are not covered by the MIT License: they follow the [BlendIcons license](https://blendicons.com/page/licence).

## Links

- Browse 350K+ icons on [blendicons.com](https://blendicons.com/?utm_source=github&utm_medium=readme&utm_campaign=blendicons-mcp)
- [Figma plugin](https://www.figma.com/community/plugin/1695083364595026552), [all plugins and apps](https://blendicons.com/plugins?utm_source=github&utm_medium=readme&utm_campaign=blendicons-mcp)
- [MCP page](https://blendicons.com/mcp?utm_source=github&utm_medium=readme&utm_campaign=blendicons-mcp) · [MCP docs](https://blendicons.com/docs/mcp?utm_source=github&utm_medium=readme&utm_campaign=blendicons-mcp)
- Questions or ideas: open an issue, or write to tal@adoric.com
