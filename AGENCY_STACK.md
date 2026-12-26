# Claude Agency Stack

This is a practical stack for creating, testing, managing, and deploying client websites.

It intentionally separates **safe core tools** from **account integrations**. The repository contains no API keys or account tokens.

## Core site workflow

- Site Builder skill: build and iterate the website.
- Frontend Design skill: visual direction and interface quality.
- Conversion Copy skill: clear landing-page copy.
- Responsive Layout skill: phone, tablet, and desktop checks.
- Accessibility skill: semantic structure and keyboard/form checks.
- SEO Basics skill: titles, metadata, sitemap, and honest on-page SEO.
- Web Performance skill: images, fonts, bundles, and loading behavior.
- Browser QA skill: Playwright-based browser checks.
- Context7 MCP: current library documentation.
- Playwright MCP: open and test the running site in a browser.

## Account integrations

Add integrations only for client work that needs them.

### GitHub

Use for repositories, issues, pull requests, and source-control workflows.

- Keep credentials local.
- Use a fine-grained token if a local GitHub MCP server is used.
- Do not give production-write access to a token used for one website if review access is enough.

### Netlify

Use for previews, deploy history, domains, environment variables, and publishing.

- Complete OAuth/API setup inside Claude or the MCP connector.
- Production deployment should remain an explicit approval step.
- Never place a Netlify token in this public repository.

### Figma

Use for design imports and implementation reference.

- The Figma MCP connector normally uses OAuth.
- Share only the exact Figma file needed for the project.

### Supabase

Use for database, authentication, storage, and server data.

- Use an isolated project per client when possible.
- Restrict database/service keys and never expose a service-role key in browser code.
- Backups and migration changes need explicit approval.

### Stripe

Use for product setup and payment integration when a client owns the Stripe account.

- Never create live products or real payment flows without explicit approval.
- Test mode is the default for development.
- Do not collect or store card data unless the implementation follows Stripe Checkout or Elements.

### Vercel

Use for preview deployments and production publishing when Vercel is the hosting choice.

- OAuth/connector access should be limited to the required team or project.
- Environment variables and production domains need explicit approval.

### WordPress

Use when a client needs WordPress or WooCommerce instead of a custom stack.

- Prefer a read-only or least-privilege account for discovery.
- Plugin/theme updates and database changes need approval.
- Test backups and plugin compatibility before changes to a live site.

### Analytics and search

Add only as needed:

- Google Analytics / Tag Manager for consent-aware measurement.
- Google Search Console for indexing and search performance.
- Sentry for runtime errors and monitoring.
- PostHog or Plausible for privacy-oriented analytics.

## Deployment policy

The agent must not silently:

- publish to production;
- attach a custom domain;
- change DNS;
- add or rotate environment variables;
- delete a database or deployment;
- run a paid or production Stripe action;
- update production WordPress plugins/themes;
- create GitHub releases or merge pull requests.

Any of these operations should require the user's explicit confirmation and use of the least-privilege account.

## Recommended paid-work phases

1. Discovery and assets.
2. Wireframe and copy.
3. Visual design.
4. Responsive implementation.
5. Browser QA and accessibility review.
6. SEO and performance pass.
7. Staging preview.
8. Client approval.
9. Production deployment and handoff.

Never invent testimonials, ratings, partners, prices, certifications, or legal claims. Confirm all client copy and business facts before publishing.
