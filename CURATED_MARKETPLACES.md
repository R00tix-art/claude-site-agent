# Curated Claude marketplaces for website work

These are popular public third-party marketplaces. They are useful additions, but they are separate from this repository. Review source and permissions before installing anything.

## Superdesign

Very strong for UI direction, design systems, responsive implementation, presentation assets, and reducing generic AI-slop layouts.

Claude Code/plugin installation:

```text
/plugin marketplace add superdesigndev/superdesign-skill
/plugin install superdesign@superdesign
```

Source: https://github.com/superdesigndev/superdesign-skill

## LibreUIUX Claude Code

Large UI/UX collection with design mastery, premium landing-page work, accessibility, style guides, and audits.

Claude Code/plugin installation:

```text
/plugin marketplace add Ormus-Solutions/LibreUIUX-Claude-Code
/plugin install design-mastery@libreuiux
/plugin install accessibility-compliance@libreuiux
```

Browse more plugins with `/plugin` in Claude Code.

Source: https://github.com/Ormus-Solutions/LibreUIUX-Claude-Code

## wshobson/agents

Large general plugin marketplace with frontend, testing, code review, security, infrastructure, and development workflows.

Claude Code/plugin installation:

```text
/plugin marketplace add wshobson/agents
```

Browse available plugins with `/plugin`, then install only the plugins relevant to the client project.

Source: https://github.com/wshobson/agents

## Recommended starting set

For a commercial website workflow, start with:

1. `site-builder` from this repository.
2. `superdesign` for visual direction and design iterations.
3. `design-mastery` from LibreUIUX for landing-page and UI review.
4. `accessibility-compliance` from LibreUIUX for accessibility checks.
5. One relevant testing/security/plugin collection only when needed.

Do not install every marketplace at once. More tools increase permission prompts and can create overlapping instructions.

## Permission and safety rules

- A skill is instructions, not an application account or API key.
- Read the plugin/marketplace permissions before installing.
- Do not run setup scripts blindly.
- Never put API keys, Netlify tokens, GitHub tokens, or passwords into a Claude chat or repository.
- Keep deployments, domain changes, and external purchases as explicit approval steps.
