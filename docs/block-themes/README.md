# Block Themes

How to build a WordPress block theme from a component library, with component2block providing
the design language and [Block Runner](https://github.com/humanmade/block-runner) turning the
components' HTML into native blocks.

> **Status: early and experimental.** This guide documents a workflow that is still being built.
> The worked example is [Parlour UI](https://github.com/troychaplin/parlour-ui), whose theme today
> has only a header, a footer and an index template. Each page separates what exists today from
> what's planned, and [Decisions](./decisions.md) records why things are the way they are. Expect
> these pages to change as the work grows.

## The mental model

Three roles, each with one job:

| Role | Owns | Produces |
|---|---|---|
| **component2block** | The design language | `theme-{prefix}.json` (presets, custom values, fonts, element styles) and `{prefix}-tokens.wp.css` (tokens wired to those presets) |
| **Block Runner** | Block correctness | Valid core block markup from HTML, and validation of the finished theme folder |
| **The bridge** | Assembly | Renders the components to HTML, tells Block Runner what they mean, and writes the theme folder |

c2b knows nothing about React or Block Runner, and Block Runner knows nothing about your tokens.
The bridge is the project code that connects them. Today it's a build script and a few helpers
in the component library. See [The Bridge](./bridge.md).

## The pipeline

```
c2b.config.json
   │  c2b generate
   ▼
theme-{prefix}.json ─────────────────────────────┐
{prefix}-tokens.wp.css                           │
   │  library build (Vite + Sass)                │
   ▼                                             │
WP entry stylesheet (block-theme.css)            │
per-component styles (components/*/styles.css)   │
   │                                             │
   │     wordpress/theme/*.tsx (parts, templates)│
   │        │  bridge: render to HTML            │
   │        ▼                                    │
   │     Block Runner convert (+ project rules)  │
   │        │                                    │
   ▼        ▼                                    ▼
bridge: assemble the theme folder
   theme.json      = theme-{prefix}.json + theme overrides + templateParts
   parts/, templates/
   assets/theme.css = normalize + WP entry stylesheet + used components only
   assets/fonts/, style.css, functions.php
   │
   ▼
Block Runner validate <theme-dir>  →  WordPress (Playground for development)
```

The result is a theme where every component reads its values through theme.json, so Global
Styles changes and style variations reach the components as well as WordPress's own blocks.

## Reading order

1. [component2block's part](./c2b.md): what c2b produces for a block theme, and the two
   WordPress routes (default layer versus theme layer).
2. [Block Runner's part](./block-runner.md): how `convert` and `validate` are used, and how custom
   rules work.
3. [The Bridge](./bridge.md): the glue code, what's generic and what's project-specific, and why
   it should become its own package rather than part of c2b.
4. [Setting Up a Project](./setup.md): the steps for a new component library.
5. [Decisions](./decisions.md): the reasoning, the gotchas and the open questions.

## Related

- [WordPress](../wordpress/README.md): the hybrid and plugin route through `integrate.php`
- [Theming](../wordpress/theming.md): locked versus themeable mode, and style variations
