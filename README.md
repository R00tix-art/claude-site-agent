# Claude Site Agent

A practical Claude plugin pack for producing client-ready websites. There is no universal list of skills used by everyone; this pack covers common work for landing pages and small business sites.

## Install in Claude Desktop or Claude Code

In the Claude plugin/marketplace screen, add this marketplace:

```text
R00tix-art/claude-site-agent
```

Then install the `site-builder` plugin. If the marketplace is already added, use its **Check for updates** action to get the latest skill pack.

The pack includes focused skills for visual design, conversion copy, responsive layouts, accessibility, SEO, performance, browser QA, and the overall site-building workflow. It also includes Playwright browser tools and Context7 documentation lookup. Netlify deployment remains your separate Netlify connection.

## Example prompt

```text
Build a polished, mobile-friendly website for my local [business type].
Include a clear offer, services, trust-building content, and a contact CTA.
Use the site-builder workflow. Do not invent testimonials or business claims.
Check the page for mobile layout, accessibility, basic SEO, and browser errors.
Do not publish until I approve the preview.
```

## What the plugin does

- Inspects the current project and follows its existing framework and conventions.
- Implements a complete responsive website from your brief.
- Applies practical design, conversion, SEO, accessibility, and performance checks.
- Uses Playwright to inspect the running site when available.
- Does not deploy, publish, or perform external actions without your explicit request.

## Requirements and limits

- A Claude app/account that supports installing plugins and MCP tools.
- Node.js/npm for the Playwright MCP server launched via `npx`.
- A project folder or code-editing capability in Claude for editing local source files.
- Netlify is not included as an automatic credential: keep using your existing Netlify connection and review deployments before publishing.

The plugin does not contain API keys and does not add blanket shell permissions. Only add credentials locally when an integration requires them; never commit secrets.
