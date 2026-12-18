![Three cobalt glass panels show a web layout, color swatches, and a type specimen.](docs/assets/context-dev-skills.jpg)

# Context.dev Skills

Give your coding agent a real website to design from. Context.dev Taste helps it capture a page’s typography, colors, and component styles in a `DESIGN.md`.

## Install

```sh
npx skills add \
  context-dot-dev/skills \
  --skill context-dev-taste
```

If prompted, choose Claude Code, Codex, Cursor, or another [supported agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

![Terminal demo showing the skill installed for Codex.](docs/assets/taste-install.gif)

For brand and styleguide extraction, [get a Context.dev API key](https://www.context.dev/dashboard/api-keys) and set `CONTEXT_DEV_API_KEY` in the environment where your agent runs.

## Try it

> Use the Context.dev Taste skill to study https://www.context.dev. Save the page’s typography, colors, spacing, and button styles in `DESIGN.md`. Cite the reference page and flag anything you couldn’t verify.

## Available skills

- [Context.dev Taste](skills/context-dev-taste/SKILL.md) captures page and element screenshots, inspects CSS and brand assets, and helps your agent find design references.

Explore the [Context.dev CLI](https://github.com/context-dot-dev/context-dev-cli) for terminal workflows or the [API docs](https://docs.context.dev/) for direct integration.
