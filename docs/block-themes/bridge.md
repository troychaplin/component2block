# The Bridge

The bridge is the code that connects a component library, c2b's output and Block Runner. Today it
lives inside Parlour, mostly in one script, `scripts/build-block-theme.ts`, plus a few helpers in
`wordpress/theme/`. This page describes what it does, which parts any project could reuse, and
why the reusable part should become its own package rather than move into c2b.

## What it does

`pnpm build:block-theme` in parlour-ui runs `npm run c2b && node scripts/build-block-theme.ts`.
It needs `pnpm build` to have run first. The script:

1. **Checks its inputs:** `theme-{prefix}.json`, the WP entry stylesheet
   (`dist/wordpress/block-theme.css`), the per-component styles (`dist/components/`) and the fonts
   (`dist/fonts/`).
2. **Checks the template parts:** every file in `parts/` needs an entry in the theme config's
   `templateParts`, or WordPress files it under no area.
3. **Writes `theme.json` first.** It takes `theme-{prefix}.json` and merges the theme config's
   `themeJson` overrides and `templateParts` on top. Objects merge key by key, and anything else
   is replaced, preset arrays included. Writing it first lets Block Runner match presets against
   the real file.
4. **Renders each part and template to HTML.** A Vite dev server in middleware mode loads each
   `.tsx` module through `ssrLoadModule`, so the components' SCSS imports resolve as they do in
   Storybook. `react-dom/server`'s `renderToStaticMarkup` then produces the HTML.
5. **Converts the HTML** with Block Runner's `convert` and the project rules, then writes
   `parts/*.html` and `templates/*.html`. See [Block Runner's Part](./block-runner.md).
6. **Writes `style.css` and `functions.php`.** `functions.php` adds editor-styles support, loads
   `assets/theme.css` in the editor with `add_editor_style`, and enqueues it on the front end.
7. **Assembles `assets/theme.css`** from three pieces, in order:
   1. `modern-normalize`;
   2. the WP entry stylesheet, which `@use`s `{prefix}-tokens.wp.css` and the library's globals;
   3. the styles of **only the components the theme renders**. Every `parlour-*` class in the
      converted markup maps to a component directory (`parlour-site-header__inner` →
      `SiteHeader`), and the directories that exist in `dist/components/` are included. Utility
      classes such as `parlour-layout` match no directory and are skipped.
8. **Copies the fonts** to `assets/fonts/`, where `theme.json`'s `fontFace` URLs point.
9. **Validates the folder** with `block-runner validate`.

## Generic versus project-specific

| Piece | Lives in (parlour-ui) | Reusable by any project? |
|---|---|---|
| `Slot` component: a placeholder for a block with no HTML source | `wordpress/theme/Slot.tsx` | Yes |
| `parlour-slot` rule: turns a `Slot` into its block | `wordpress/theme/rules.ts` | Yes |
| `parlour-container` rule: classed containers to `core/group` | `wordpress/theme/rules.ts` | Yes, given a class prefix |
| `collectClasses()`: classes to preserve, minus WordPress layout classes | `wordpress/theme/rules.ts` | Yes |
| Render harness (Vite SSR + `renderToStaticMarkup`) | `scripts/build-block-theme.ts` | Yes, for React libraries |
| theme.json merge, template part check | `scripts/build-block-theme.ts` | Yes |
| `theme.css` assembly from the used components | `scripts/build-block-theme.ts` | Yes, given the class-to-directory convention |
| Theme files, fonts, validation | `scripts/build-block-theme.ts` | Yes |
| `parlour-navigation` and `parlour-menu-button` rules | `wordpress/theme/rules.ts` | No: they know Parlour's components |
| Parts, templates, `theme.config.ts` | `wordpress/theme/` | No: this is the theme's content |

The project-specific half is the theme itself: which components make up the header, what the
templates contain, the theme's identity and overrides, and how particular components map to
blocks. Every project writes its own. The generic half is the machinery, and none of it imports a
component.

## A future package

The generic half is a good candidate for a standalone package, working name
`@troychaplin/c2b-block-theme`, that any component library could add. It would export:

- `Slot`, `slotRule`, `createContainerRule({ prefix })` and `collectClasses()`;
- a `buildBlockTheme(options)` function, taking the paths, the class prefix, the documents and
  the project's rules.

The project would keep its `wordpress/theme/` folder and a thin script that calls
`buildBlockTheme`.

**Status: not extracted.** With only Parlour using it, the code stays in parlour-ui. Extract it
when a second project needs it. Until then, [Setting Up a Project](./setup.md) describes how to
reproduce it.

### Why not inside c2b

- **Dependencies:** the bridge needs React, a renderer (Vite) and Block Runner. c2b has no runtime
  dependencies and is framework-agnostic.
- **Licence:** Block Runner is GPL-2.0-or-later. Keeping it out of c2b's dependency tree leaves
  c2b's own licence choice open.
- **Node floor and release pace:** Block Runner requires a narrow, recent Node range and moves
  quickly. c2b shouldn't inherit either.
- **Framework choice:** a library built with something other than React can use c2b without the
  bridge, or with a different renderer.

c2b's side of the contract is to emit what the bridge reads: `theme-{prefix}.json`,
`{prefix}-tokens.wp.css`, the fonts and, later, style variations.
