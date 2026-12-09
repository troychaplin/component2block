# Decisions

An append-only log of why the block theme workflow works the way it does. Add new entries at the
end, with a date. Don't edit old ones: when a decision changes, add an entry that supersedes it
and link back.

---

## 2026-12-08: HTML + per-component rules, not block trees

Components render to plain HTML, and Block Runner `convert` turns it into blocks, guided by
project rules. The alternative was having each component describe its own block tree, which needs
a second representation of every component to keep in sync. HTML plus rules keeps the components
as the single source, and only the components that need special handling get a rule.

## 2026-12-08: the theme layer, not the default layer

The block theme puts `theme-{prefix}.json` into the theme's own `theme.json`, rather than merging
it at WordPress's default layer the way `integrate.php` does for hybrid themes.

- **Why:**
  - Style variations, the planned way to offer palette and font schemes, redefine presets by
    slug, and WordPress protects default-layer presets from that.
  - Default-layer presets are also read-only in Global Styles.
  - The theme layer makes both work. A colour variation (`styles/forest.json`) recoloured the
    components in the Site Editor and on the front end.
- **Cost:** no separate "library underneath, theme on top" layering. Theme overrides are merged
  in at build time instead (`themeJson` in the theme config).
- The trade-off table is in [component2block's Part](./c2b.md#two-wordpress-routes).

## 2026-12-08: core presets collide with the theme's

While `defaultPalette` and `defaultFontSizes` are on, which is WordPress's default, core's
presets win over theme presets with the same slug.

- **Verified in Playground:**
  - `--wp--preset--color--black` was core's `#000000` instead of Parlour's `#191919`;
  - `small`, `medium`, `large` and `x-large` were core's font sizes.
- **Fix:** the theme config sets `color.defaultPalette: false` and
  `typography.defaultFontSizes: false`. Spacing was unaffected, because c2b sets
  `defaultSpacingSizes: false` itself.

<a id="default-preset-flags"></a>
**Open question:** should c2b set these flags itself?

- **For:** every block theme built from c2b output needs them.
- **Against:** it reverses c2b's "No default preset flags" design decision. That decision exists
  because, on the `integrate.php` route, the flags would hide the library's own presets.
- A per-route option is one way out.

## 2026-12-08: one stylesheet, with only the components used

The theme loads a single `assets/theme.css`: normalize, then the WP entry stylesheet, then the
styles of the components found in the converted markup. Tokens are declared once, through
`{prefix}-tokens.wp.css`, and fonts come only from `fontFace`.

**Regression it fixed.** An earlier version loaded the entry stylesheet plus a components-only
build of the whole library. That build dropped normalize and the library's globals along with the
tokens. The theme lost `box-sizing: border-box` and font smoothing, and looked noticeably worse.
When narrowing what a stylesheet includes, compare its selectors against the full library
stylesheet's.

## 2026-12-08: gotchas

- **Nested `<header>`:** a `core/template-part` slot with `tagName: 'header'` wraps a part whose
  component already renders `<header>`. Leave `tagName` off.
- **Overrides replace arrays:** the build's merge of `themeJson` replaces preset arrays outright.
  Overriding one palette colour means listing the whole palette.
- **`templateParts` belongs to the theme:** WordPress reads it only from the theme's own
  theme.json. That's why it lives in the theme config, not `c2b.config.json`.
- **Playground and CORS:** start the server with `--site-url` matching the address in the
  browser.
- **Node version:** Block Runner rejects Node 24 before 24.22.1.

## Roadmap

These aren't decisions yet; they show where the workflow is heading.

- **Palette, font and spacing schemes** (a `themeSwitcher`-style config option): c2b would
  generate `styles/*.json` variations for WordPress, colour-only or typography-only so they appear
  as Site Editor choices. For React and Storybook it would generate `[data-theme="…"]` token
  blocks. Requires semantic slugs shared across schemes.
- **More templates:** single, page, archive, plus Query loops and other dynamic primitives.
- **Patterns** from components.
- **Registered blocks** from components, through Block Runner's `author`.
- **Extracting the bridge** into a package once a second project uses it. See
  [The Bridge](./bridge.md#a-future-package).
