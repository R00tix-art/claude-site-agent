---
name: site-builder
description: Builds and iterates on responsive websites from a natural-language brief, including running the app and checking it in a browser.
---

# Site Builder

Turn the user's brief into a working website, not just a plan.

1. Inspect the working directory, package manifest, framework, and existing conventions.
2. If the project already exists, extend it without replacing its stack unnecessarily. If empty, choose a suitable lightweight stack and explain before adding dependencies.
3. Implement all requested sections, responsive states, and functional interactions. Use semantic markup, accessible labels and visible focus states.
4. Keep visual design cohesive and specific to the brief; avoid generic repeated cards, decorative gradients without purpose, emoji in place of icons, and placeholder content when real copy is available.
5. Run the existing development server and provide its local URL. Do not claim a server is running unless it is.
6. If Playwright tools are available, inspect desktop and mobile layouts, key navigation and interactions, and browser console errors. Fix issues discovered.
7. Run the project's existing lint, tests, or production build where available; fix failures caused by the change.
8. Summarize changed files, checks run, and the local preview URL.

Ask before publishing, deploying, using paid services, making external changes, or deleting/replacing user data. Never invent credentials or commit secrets. If an integration requires an API key, explain exactly which local setting needs it.
