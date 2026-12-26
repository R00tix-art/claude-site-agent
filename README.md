# Claude Site Agent

A practical Claude plugin for building, checking, and packaging small business websites.

## Install this repository

In Claude Code:

```text
/plugin marketplace add R00tix-art/claude-site-agent
/plugin install site-builder@claude-site-agent
/plugin update site-builder@claude-site-agent
```

Then use:

```text
/site-builder:build Create a responsive landing page for a local coffee shop. Include menu, location, opening hours, reviews supplied by the customer, and a contact call to action. Do not publish it.
```

## Included skills

- Site Builder
- Frontend Design
- Conversion Copy
- Responsive Layout
- Accessibility
- SEO Basics
- Web Performance
- Browser QA

## Popular third-party design and development marketplaces

For a stronger professional website workflow, also consider these maintained public projects:

- Superdesign: UI direction and design systems — https://github.com/superdesigndev/superdesign-skill
- LibreUIUX: design mastery and accessibility — https://github.com/Ormus-Solutions/LibreUIUX-Claude-Code
- wshobson/agents: frontend, testing, security, infrastructure, code review — https://github.com/wshobson/agents

See [`CURATED_MARKETPLACES.md`](CURATED_MARKETPLACES.md) for installation commands and a safe starting set.

## What it does

- Inspects the current project and follows existing framework conventions.
- Implements a complete responsive website from a natural-language brief.
- Applies practical design, conversion, accessibility, SEO, and performance checks.
- Uses Playwright MCP when available to inspect desktop and mobile layouts.
- Runs available lint/test/build commands and reports failures honestly.

## What it does not do

- It does not provide Claude account access or bypass plan/API limits.
- It does not deploy or publish without explicit approval.
- It does not contain API keys or create credentials for Netlify, GitHub, Figma, Supabase, or Stripe.
- It does not guarantee search rankings or formal accessibility compliance.

## Plugin requirements

- Claude Code or a Claude app that supports plugins and MCP tools.
- Node.js/npm for Playwright MCP launched by `npx`.
- A project folder or local code-editing capability.
- Claude Code is needed for the full local build/test workflow described by this repository.

## Safety

Only install third-party marketplaces you trust. Review plugin permissions, never commit secrets, and approve external actions such as deploys, purchases, or production changes explicitly.
