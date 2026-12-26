# Claude Site Agent

A Claude Code plugin for building, running, and checking websites from a natural-language brief.

## Install in Claude Code

This plugin works with **Claude Code**. It does not bypass Claude account access requirements: Claude Code needs an eligible Claude subscription or an Anthropic Console account with API billing. A free Claude chat plan alone is not enough to sign in to Claude Code.

In Claude Code, enter these commands:

```text
/plugin marketplace add R00tix-art/claude-site-agent
/plugin install site-builder@claude-site-agent
```

Restart Claude Code if it asks, then use:

```text
/site-builder:build Create a responsive landing page for a local coffee shop...
```

The plugin includes a site-building skill, a `/site-builder:build` command, Playwright browser tools, and Context7 documentation lookup. Claude Code will ask for approval for actions according to your permissions. Review actions before approving them.

## What it does

- Inspects the current project and follows its existing framework and conventions.
- Implements a complete responsive website from your brief.
- Uses Playwright to inspect the running site when available.
- Runs the project's existing checks/build when appropriate and fixes issues.
- Does not deploy, publish, or perform external actions without your explicit request.

## Requirements

- Claude Code with access to plugins and MCP servers.
- Node.js/npm for the Playwright MCP server launched via `npx`.
- A project folder opened as Claude Code's working directory.

## Claude Desktop

This GitHub repository is an installable **Claude Code plugin**, not a one-click Claude Desktop extension. Claude Desktop MCP setup is separate: configure MCP servers in Desktop's developer settings. The plugin cannot grant a free plan access to Claude Code or execute code through Claude Desktop by itself.

## Safety

The plugin does not add blanket shell permissions and does not contain API keys. Only add credentials locally when a specific integration requires them; never commit secrets.
