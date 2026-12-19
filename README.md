# [![Context.dev Skills](docs/assets/context-dev-skills.png)](https://www.context.dev/)

<p align="center">
  Give your coding agent taste from real websites.
</p>

<p align="center">
  <a href="https://link.context.dev/xgh"><picture>
    <source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Follow_us_on_X-000000.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=x">
    <img alt="Follow us on X" src="https://shieldcn.dev/badge/Follow_us_on_X-000000.svg?size=xs&amp;logoColor=fff&amp;logo=x">
  </picture></a>
  <a href="https://link.context.dev/linkedingh"><picture>
    <source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Follow_us_on_LinkedIn-0A66C2.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=ri:FaLinkedin">
    <img alt="Follow us on LinkedIn" src="https://shieldcn.dev/badge/Follow_us_on_LinkedIn-0A66C2.svg?size=xs&amp;logoColor=fff&amp;logo=ri:FaLinkedin">
  </picture></a>
  <a href="https://link.context.dev/contextgh"><picture>
    <source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Go_to_Context.dev-2563EB.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=data:image/svg%2Bxml;base64%2CPHN2ZyB2aWV3Qm94PSIwIDAgNzcyLjMyIDUzMS4yIj48cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yODcuNTYsMEg3NDUuMjZBMjcuMDYsMjcuMDYsMCwwLDEsNzcyLjMyLDI3LjA2VjQ4NC43N0EyNy4wNiwyNy4wNiwwLDAsMSw3NDUuMjYsNTExLjgzSDI4NC41MUEyNC4wMSwyNC4wMSwwLDAsMSwyNjAuNSw0ODcuODJWMjcuMDZBMjcuMDYsMjcuMDYsMCwwLDEsMjg3LjU2LDBaTTI2MC41LDM1OC4yOGExNTMuNTUsMTUzLjU1LDAsMSwwLDMwNy4xLDBhMTUzLjU1LDE1My41NSwwLDEsMCwtMzA3LjEsMFoiLz48Y2lyY2xlIGN4PSIxNTMuNTUiIGN5PSIzNzcuNjQiIHI9IjE1My41NSIvPjwvc3ZnPg%3D%3D">
    <img alt="Go to Context.dev" src="https://shieldcn.dev/badge/Go_to_Context.dev-2563EB.svg?size=xs&amp;logoColor=fff&amp;logo=data:image/svg%2Bxml;base64%2CPHN2ZyB2aWV3Qm94PSIwIDAgNzcyLjMyIDUzMS4yIj48cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yODcuNTYsMEg3NDUuMjZBMjcuMDYsMjcuMDYsMCwwLDEsNzcyLjMyLDI3LjA2VjQ4NC43N0EyNy4wNiwyNy4wNiwwLDAsMSw3NDUuMjYsNTExLjgzSDI4NC41MUEyNC4wMSwyNC4wMSwwLDAsMSwyNjAuNSw0ODcuODJWMjcuMDZBMjcuMDYsMjcuMDYsMCwwLDEsMjg3LjU2LDBaTTI2MC41LDM1OC4yOGExNTMuNTUsMTUzLjU1LDAsMSwwLDMwNy4xLDBhMTUzLjU1LDE1My41NSwwLDEsMCwtMzA3LjEsMFoiLz48Y2lyY2xlIGN4PSIxNTMuNTUiIGN5PSIzNzcuNjQiIHI9IjE1My41NSIvPjwvc3ZnPg%3D%3D">
  </picture></a>
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> ·
  <a href="#what-your-agent-gets">What it does</a> ·
  <a href="#more-prompts">Prompts</a> ·
  <a href="skills/context-dev-taste/SKILL.md">Skill source</a> ·
  <a href="https://docs.context.dev/">Docs</a>
</p>

## Quickstart

**No account or API key needed.** From your project root, with [Node.js 22.20+](https://nodejs.org/en/download), run:

```sh
npx skills add \
  context-dot-dev/skills \
  --skill context-dev-taste
```

Pick Claude Code, Codex, Cursor or any other [supported agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) when asked. Then open a new session and name a site you want your page to look like:

> Build a landing page for Fieldnotes, a fictional note-taking app for field researchers. Put everything in one file, index.html. Match the visual design of https://www.context.dev as closely as you can: typography, colors, spacing, buttons and overall feel.

![The context.dev homepage wipes over to the Fieldnotes page Claude Code built from it, with the same type, buttons, dotted grid and blue product frame.](docs/assets/taste-demo.gif)

<sub>Real output from Claude Code with Taste installed and no API key. Before writing any CSS, the agent read the homepage's rendered HTML and stylesheets to get the exact fonts, colors and spacing.</sub>

## What your agent gets

Taste teaches your agent to study a site the way a designer would, then write down what it found in a `DESIGN.md` it can build from and check its work against.

| Your agent can get | Through | Needs a key |
| --- | --- | :---: |
| Rendered HTML, class names and inline SVG icons | Scrape | No |
| Fonts, colors, spacing, shadows, logos and ready-to-paste button and card CSS | Brand | Yes |
| Full-page, mobile and single-element screenshots | Scrape | Yes |
| Raw stylesheets and every image on a page | Scrape | Yes |
| Reference sites when all you have is a vibe, like "companies similar to linear.app" | Company Search | Yes |

When it builds a page, the agent extracts the brand and a full-page screenshot together, records only the values it verified, and compares its own desktop and mobile screenshots against the reference before it hands off.

## More prompts

| I want to… | Ask your agent to… |
| --- | --- |
| Document a site's design | Capture the homepage of `stripe.com` on desktop and mobile, then write a `DESIGN.md` with its type scale, colors, spacing and component styles. |
| Copy one component | Grab the primary button on `linear.app/pricing` and give me its CSS, with the screenshot you took it from. |
| Find a direction | Find three sites similar to `vercel.com`, compare their homepages for typography and density, and recommend one for our docs. |
| Check your own work | Compare the page you just built with `context.dev` on desktop and mobile, and fix every spot where the spacing or type drifts. |

## Get an API key

Rendered HTML works without an account. For screenshots, brand styleguides and everything else, [get a free API key](https://www.context.dev/dashboard/api-keys) with 1,000 credits a month and make it available to your agent:

```sh
export CONTEXT_DEV_API_KEY=your_key
```

If you'd rather connect over MCP, add `https://mcp.context.dev/mcp` to your agent and sign in with OAuth.

## Available skills

| Skill | What it does |
| --- | --- |
| [`context-dev-taste`](skills/context-dev-taste/SKILL.md) | Extracts screenshots, CSS, fonts, colors and logos from any public site, finds similar reference brands, and writes a structured `DESIGN.md`. |

For the same data from your terminal or scripts, try the [Context.dev CLI](https://github.com/context-dot-dev/context-dev-cli).
