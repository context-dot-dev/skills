# [![Context.dev Skills](docs/assets/context-dev-skills-banner.jpg)](https://www.context.dev/)

<p align="center">Turn a real website into a design reference your coding agent can build from.</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> ·
  <a href="#what-taste-can-do">Examples</a> ·
  <a href="skills/context-dev-taste/SKILL.md">Skill</a> ·
  <a href="https://docs.context.dev/">Docs</a>
</p>

## Quickstart

Run this from your project root with [Node.js 22.20+](https://nodejs.org/en/download).

```sh
npx skills add \
  context-dot-dev/skills \
  --skill context-dev-taste
```

Choose Claude Code, Codex, Cursor, or another [supported agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) if prompted. Open a new agent session in the project and try this HTML-only example. It works [without an API key](https://docs.context.dev/keyless).

> Use Context.dev Taste to read the rendered HTML at https://www.context.dev and write a `DESIGN.md` for the hero typography. Record the heading sizes at each breakpoint, line height, and letter spacing. Cite the source page.

![The Context.dev homepage heading becomes a DESIGN.md excerpt with responsive font sizes and letter spacing.](docs/assets/taste-in-action.gif)

<details>
<summary>Read the DESIGN.md excerpt</summary>

**Source** [Context.dev homepage](https://www.context.dev/)

```md
## Hero heading

- Font size: 2.5rem at base, 48px at `sm`, 56px at `lg`
- Line height: 1.1 at base, 1.08 at `lg`
- Letter spacing: -0.035em
```

</details>

## What Taste can do

For screenshots, brand data, and expanded extraction, [get a Context.dev API key](https://www.context.dev/dashboard/api-keys) and make `CONTEXT_DEV_API_KEY` available to your agent.

| I want to… | Ask your agent to… |
| --- | --- |
| Document a site’s design | Capture the homepage on desktop and mobile, then write `DESIGN.md` with the observed type scale, colors, spacing, and component styles. |
| Study a single component | Capture the primary button on `context.dev/pricing` on mobile and extract its CSS. Include the source URL and screenshot. |
| Find a design reference | Find sites similar to `linear.app`, then compare three homepage references for typography and visual density. |

## Available skills

- [`context-dev-taste`](skills/context-dev-taste/SKILL.md) gives agents a workflow for finding references, reading rendered pages and brand data, and documenting the design choices they can verify.

For terminal workflows, see the [Context.dev CLI](https://github.com/context-dot-dev/context-dev-cli).
