# component2block's Part

c2b owns the design language. For a block theme it produces three things from `c2b.config.json`,
and nothing else.

> `{prefix}-tokens.wp.css` in `srcDir` and the `--wp--custom--*` mappings are in the
> **Unreleased** section of the [changelog](../../CHANGELOG.md). A project needs a c2b build that
> includes them.

## What c2b produces

### `theme-{prefix}.json` (in `output.wpTheme`)

The WordPress settings and styles for the design system:

- **Presets:** the palette, gradients, font families, font sizes (including fluid `clamp()`
  values), spacing sizes and shadows.
- **`settings.custom`:** tokens with no WordPress preset, such as font weights, line heights,
  radii and transitions.
- **`fontFace`:** the font files for each family, as `file:./assets/fonts/…` URLs.
- **`styles`:** body typography and colours, elements (headings, links, buttons, captions), and
  root spacing, all from `baseStyles`.

In a block theme this file is the **base of the theme's own `theme.json`**. The bridge merges the
theme's overrides and template parts on top. It isn't loaded through `integrate.php`; see
[the two routes](#two-wordpress-routes) below.

### `{prefix}-tokens.wp.css` (in `output.srcDir`, in every mode)

The same `--{prefix}--*` custom properties as `{prefix}-tokens.css`, but each one reads the
WordPress variable that theme.json produces, with the token's own value as a fallback:

```css
--parlour--color-black: var(--wp--preset--color--black, #191919);
--parlour--font-weight-bold: var(--wp--custom--font-weight--bold, 700);
--parlour--radius-md: var(--wp--custom--radius--md, 4px);
```

- **Preset tokens** map to `--wp--preset--{category}--{slug}`.
- **`settings.custom` tokens** map to `--wp--custom--{category}--{key}`, kebab-cased the way
  WordPress does it (`wpKebabCase()` in `src/types.ts`), so `fontWeight` becomes `font-weight`
  and `2xl` becomes `2-xl`.
- **`cssOnly` and `zIndex` tokens** keep their hard-coded value, because WordPress never sees
  them.

This file is what makes the components follow theme.json. A block theme's stylesheet uses it
instead of `{prefix}-tokens.css`. When a site owner edits the palette in Global Styles, or picks a
style variation, `--wp--preset--color--*` changes, and every component reading `--{prefix}--*`
changes with it.

### Fonts

With `output.fontsDir` set, c2b copies the font files, and `theme-{prefix}.json` declares them in
`fontFace`. WordPress loads them. The theme's stylesheet should contain no `@font-face` rules of
its own, or the fonts load twice.

## What c2b doesn't do

- **Blocks, templates and parts:** Block Runner converts the markup, and the bridge writes the
  files.
- **Rendering components:** c2b has no knowledge of React or any framework.
- **The theme folder:** `style.css`, `functions.php`, the assets and the final `theme.json` are
  the bridge's job.
- **`default*` flags:** c2b leaves `defaultPalette` and `defaultFontSizes` (among others) to the
  theme. The exception is `defaultSpacingSizes`, which it sets to `false` when spacing tokens
  exist. See the comment at the top of `generateThemeJson()` in `src/generators/theme-json.ts`,
  and the open question in [Decisions](./decisions.md#default-preset-flags).

These limits are deliberate: c2b has no runtime dependencies (Node built-ins only), so anything
that needs React, a bundler or Block Runner lives in [the bridge](./bridge.md).

## Two WordPress routes

WordPress builds a site's theme.json by stacking layers, each overriding the one below it:

1. Core defaults
2. Theme (parent, then child)
3. User Global Styles

The routes differ in which layer the design system occupies.

| | Hybrid / plugin route | Block theme route |
|---|---|---|
| How it loads | `integrate.php` merges `theme-{prefix}.json` through `wp_theme_json_data_default` | The bridge writes it into the theme's own `theme.json` |
| Layer | **Default** (replaces core's defaults) | **Theme** |
| Presets in the editor | Labelled "Default" | Labelled with the theme's name |
| Global Styles can change a preset's value | No: default presets are read-only | Yes |
| A theme can redefine a preset by slug | Only after setting `defaultPalette: false` (and the like), which hides the library's presets | Yes |
| Style variations (`styles/*.json`) can recolour the components | Not without the same flags (untested) | Yes (tested with a colour variation) |
| Locking | `themeable: false` locks the editor through `wp_theme_json_data_theme` | None by default; the theme decides |
| Pick it when | The design system is a brand to protect | The theme should be customisable, or offer palettes and font schemes |

The block theme route needs the theme to turn off core's own palette and font sizes, otherwise
core's presets win wherever the slugs match. See [Setting Up a Project](./setup.md#3-the-theme-folder).

The hybrid route is documented in [WordPress](../wordpress/README.md) and
[Theming](../wordpress/theming.md).
