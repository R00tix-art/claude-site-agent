# Claude Site Agent

A practical Claude plugin for building, testing, and handing off small business websites.

## Install

In Claude Code:

```text
/plugin marketplace add R00tix-art/claude-site-agent
/plugin install site-builder@claude-site-agent
/plugin update site-builder@claude-site-agent
```

Then use:

```text
/site-builder:build Create a responsive landing page for a local coffee shop. Include menu, location, opening hours, customer-supplied reviews, and a contact call to action. Do not publish it.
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
- Website Discovery
- Form Integration
- Marketing Analytics
- Client Handoff

## Core MCP tools

- Playwright for browser testing
- Context7 for current library documentation

Optional account integrations are catalogued in [`agency.optional.mcp.json`](agency.optional.mcp.json): GitHub, Supabase, Stripe, Figma, and Vercel. The agency policy and deployment approval rules are documented in [`AGENCY_STACK.md`](AGENCY_STACK.md).

## Third-party marketplaces

A curated set of popular public communities and marketplace projects is documented in [`CURATED_MARKETPLACES.md`](CURATED_MARKETPLACES.md), including Superdesign, LibreUIUX, and wshobson/agents.

## Account connections

This repository does not contain credentials. GitHub, Netlify, Figma, Supabase, Stripe, Vercel, WordPress, analytics, and search tools remain separate account connections. OAuth or API setup must be completed locally by the user and reviewed before granting access.

## Safety

- No API keys or account tokens are stored in this repository.
- The plugin does not deploy or publish without explicit approval.
- Production domains, DNS, databases, payments, WordPress updates, and deployments require confirmation.
- It does not invent testimonials, ratings, prices, certifications, rankings, or business facts.
- Claude account access and paid integrations remain separate requirements.
