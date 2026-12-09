# Setting Up a Project

How to add block theme generation to a component library, following Parlour's setup. Until
[the bridge](./bridge.md) is a package, a new project copies Parlour's files and adapts them.
Each step names the parlour-ui file to start from.

> **Status:** this reproduces Parlour's current minimum: a header and footer part, an index
> template and one stylesheet. Steps will be added as the workflow grows (more templates,
> patterns, style variations).

## Prerequisites

- **Node** `^22.23.4`, `^24.22.1` or `>=26.12.1`, for Block Runner.
- **A React component library** whose components render BEM classes under one prefix, such as
  `parlour-`, with one stylesheet per component.
- **Dev dependencies:** `@troychaplin/component2block`, `block-runner`, `vite`, `react-dom` and
  `modern-normalize`.

## 1. component2block config

Start from: `c2b.config.json`

- Set `prefix`, `tokens` and `baseStyles` as for any c2b project. See
  [Configuration](../config/README.md).
- Set `output.wpTheme` (Parlour uses `dist/wordpress`). `theme-{prefix}.json` is written there.
- Set `output.fontsDir` so the font files are copied and declared in `fontFace`.
- Give tokens **semantic slugs** (`accent-primary`, `neutral-50`) rather than descriptive ones
  (`rust`). Style variations redefine presets by slug, so every palette must share the same slugs.

Run `c2b generate`. Besides the usual files, `srcDir` now holds `{prefix}-tokens.wp.css`.

## 2. The library build

Start from: `src/styles/wordpress/block-theme.scss` and `scripts/build-wordpress-scss.mjs`

The library build needs two outputs the theme reads:

- **A WordPress entry stylesheet**, compiled to `dist/wordpress/block-theme.css`. It must
  `@use` `{prefix}-tokens.wp.css`, **not** `{prefix}-tokens.css`, so every token reads its
  theme.json value. Add the library's global rules (font smoothing, focus, selection) and any
  layout helpers WordPress doesn't provide. Leave out element and layout styles, because
  theme.json and core provide them.
- **Per-component stylesheets** at `dist/components/{Name}/styles.css`, with no `:root` tokens and
  no `@font-face` rules. The bridge picks the ones the theme uses.

Leave normalize out of the entry stylesheet. The bridge prepends it, so the same entry stays usable
in a hybrid theme that brings its own reset.

## 3. The theme folder

Start from: parlour-ui `wordpress/theme/`

```
wordpress/
  theme/
    theme.config.ts     slug, name, version, description, requiresAtLeast,
                        templateParts, themeJson overrides
    Slot.tsx            placeholder for blocks with no HTML source
    rules.ts            Block Runner rules (generic + project-specific)
    parts/header.tsx    one default-exported component per part
    parts/footer.tsx
    templates/index.tsx one default-exported component per template
  playground.blueprint.json
```

- **Parts** render the library's components directly, such as `<SiteHeader … />`.
- **Templates** render `Slot`s for the parts and for dynamic content:
  - `<Slot block="core/template-part" attrs={{ slug: 'header' }} />`
  - `<Slot block="core/post-content" attrs={{ layout: { type: 'constrained' } }} />`

  Don't set `tagName` on template-part slots. The part's component already renders its own
  `<header>` or `<footer>`, and a `tagName` would nest a second one.
- **`templateParts`** needs one entry per file in `parts/`, with an `area` of `header`, `footer`
  or `uncategorized`.
- **`themeJson`** must turn off WordPress's own palette and font sizes. Otherwise core's presets
  win wherever a slug matches yours (`black`, `white`, `small` to `x-large`):

  ```ts
  themeJson: {
      settings: {
          color: { defaultPalette: false },
          typography: { defaultFontSizes: false },
      },
  },
  ```

  c2b already sets `defaultSpacingSizes: false` when spacing tokens exist.
- **`rules.ts`:**
  - Copy the generic rules (`parlour-slot`, `parlour-container`) and `collectClasses()`, and
    change the prefix.
  - Write project rules for components that should become specific blocks, such as navigation.
    See [Block Runner's Part](./block-runner.md#custom-rules).

## 4. The build script

Start from: `scripts/build-block-theme.ts`

- Adjust the constants at the top: the path to `theme-{prefix}.json`, the `documents` list (theme
  file → source module), the required inputs, and the `parlour-` class prefix in `componentName()` and
  `usedComponentsCss()`.
- Add the npm script:

  ```json
  "build:block-theme": "npm run c2b && node scripts/build-block-theme.ts"
  ```

  Run the library build first. Node runs the `.ts` script directly with its built-in type
  stripping.
- With pnpm, add `block-runner: false` to `allowBuilds` in `pnpm-workspace.yaml`.

## 5. Preview in WordPress Playground

Start from: `wordpress/playground.blueprint.json` and `.claude/launch.json`

```sh
npx @wp-playground/cli@3.1.68 server --port=9400 --site-url=http://localhost:9400 \
  --mount=./dist/block-theme/{slug}:/wordpress/wp-content/themes/{slug} \
  --blueprint=./wordpress/playground.blueprint.json
```

- `--site-url` must match the address you open. Without it the Site Editor fails with CORS errors
  when the browser and server disagree on `localhost` versus `127.0.0.1`.
- The blueprint activates the theme and sets the front page.
- The build deletes and recreates the theme folder. Restart the server after a rebuild if the
  mount stops picking up changes.

## 6. Checklist after each build

- [ ] Block Runner reports every block valid, and `validate` passes.
- [ ] The front end renders with the right fonts. They load from `fontFace`, and the stylesheet has
      no `@font-face`.
- [ ] `--{prefix}--color-*` values match the palette. Check one in the browser's computed styles.
- [ ] Core's presets don't override yours. `--wp--preset--color--black` and
      `--wp--preset--font-size--medium` hold your values.
- [ ] The Site Editor lists the parts under the right areas.
- [ ] Changing a palette colour in Global Styles changes the components.
