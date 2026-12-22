# CamouBrowser skills

**We're building the most powerful open-source Firefox and Chromium browsers for AI agents.** Formerly Camoufox, with 15k+ stars on [GitHub](https://github.com/daijro/camoucat).

This plugin lets your agent use a real browser: open and read pages, click, type, fill in forms, upload files, take screenshots and hand the window back to you.

| Browser | Built on | In this plugin |
| --- | --- | --- |
| [Camoucat](https://github.com/daijro/camoucat) (formerly Camoufox) | Firefox | Yes |
| [Camouwolf](https://github.com/CamouBrowser/camouwolf) | Chromium | Coming in a later version |

## Install

You need Node.js 22.15 or newer.

**Claude Code**

```
/plugin install camoubrowser --marketplace CamouBrowser/skills
```

The same plugin also installs under the browser's own names. You only need one of the three:

```
/plugin install camoucat --marketplace CamouBrowser/skills
/plugin install camoufox --marketplace CamouBrowser/skills
```

**Codex**

```bash
codex plugin marketplace add CamouBrowser/skills
```

Then install CamouBrowser from `/plugins`.

**Gemini CLI**

```bash
gemini extensions install https://github.com/CamouBrowser/skills
```

**OpenClaw**

```bash
clawhub install camoubrowser
```

`camoucat` and `camoufox` install the same skill.

**Hermes, Cursor, OpenCode, Copilot and other agents**

```bash
npx skills add CamouBrowser/skills
```

This last command and the OpenClaw one install the instructions only. Also add an MCP server to your agent with the command `npx -y camoucat@0.5.12 mcp`.

## What it does on your computer

- Runs the `camoucat` npm package, pinned to an exact version, as a local MCP server.
- Downloads the browser from its GitHub releases the first time it starts. It is a large download.
- Opens the websites your agent visits. Limit them by adding `--allowed-domains "example.com,*.example.com"` to the server's command.
- Lets the agent type a saved password by name without seeing it, if you set that up.

Camoucat is an anti-detect browser: it sets its device details inside the browser engine. Use it only where you're allowed to, and follow each site's rules. The skill tells the agent to stop and ask you when it meets a CAPTCHA, a payment or a site that refuses it.

## Links

- Website: https://camoubrowser.com
- Tool reference: https://github.com/CamouBrowser/camoucore/blob/main/typescript/core/docs/mcp.md
- Help: support@camoubrowser.com

MIT licensed. Camoufox, Camoucat and CamouBrowser are not officially associated with Mozilla or its products.
