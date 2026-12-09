# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Prefix the change with one of these keywords:

- _Added_: for new features.
- _Changed_: for changes in existing functionality.
- _Deprecated_: for soon-to-be removed features.
- _Improved_: for enhancements to code or architecture.
- _Removed_: for now removed features.
- _Fixed_: for any bug fixes.
- _Security_: in case of vulnerabilities.

## [Unreleased]

### Added

- `{prefix}-tokens.wp.css` in `srcDir` (and copied to `outputDir`) in every mode: the tokens mapped onto the theme.json presets and custom values, for stylesheets that load inside WordPress, such as a block theme's own CSS. It sits beside `{prefix}-tokens.css`, which keeps the hardcoded values. The `wpTheme` copy, `tokens.wp.css`, is still written only when `themeable: true`, so `integrate.php`'s locked/themeable detection is unchanged.

### Changed

- The WP-mapped tokens now map tokens in `settings.custom` too. `fontWeight`, `lineHeight`, `radius`, `transition` and unnamed `shadow` tokens emit `var(--wp--custom--{category}--{key}, fallback)` instead of a hardcoded value, so a theme that overrides `settings.custom` reaches the components. Names follow WordPress's own kebab-casing (`2xl` becomes `2-xl`). `cssOnly` tokens stay hardcoded.

## [0.9.0] - 2026-10-12

Viewport handling now matches WordPress core exactly (checked against Gutenberg trunk: `WP_Theme_JSON::get_viewport_media_queries()` and the editor's `global-styles-engine` viewport utils), so component media queries and WordPress's `@mobile` / `@tablet` block styles, block visibility, and editor device previews always switch at the same widths.

### Added

- `only-tablet` viewport mixin, emitted when both breakpoints are set: `(mobile < width <= tablet)`, the same band WordPress uses for `@tablet` and for "tablet" block visibility. With `below-mobile` (`@mobile`) and `above-tablet` (desktop), the mixins now cover every query WordPress builds from `settings.viewport`.

### Changed

- **Breaking:** viewport values WordPress can't parse now throw at config load. Core only accepts a non-negative number with a `px`, `em`, or `rem` unit and silently replaces anything else with its default (mobile `480px`, tablet `782px`), which left the SCSS mixins using a different value than WordPress.
- **Breaking:** `cssOnly: true` on a viewport token now throws. It withheld the breakpoint from theme.json, so WordPress used its default while the mixins used the config value.
- The `tablet > mobile` check now compares mixed units, converting `em`/`rem` at the same 16px base core uses. Previously mixed units were skipped, so a config like `mobile: "50rem"`, `tablet: "800px"` passed even though WordPress drops that tablet breakpoint.
- `integrate.php` locks `settings.viewport` in themeable mode as well as locked mode. Compiled media queries can't follow CSS variables, so a theme overriding the breakpoints would have split WordPress and the components apart. Colour, gradient, and layout behaviour per mode is unchanged.

### Fixed

- Docs listed WordPress's default mobile breakpoint as `576px`; core's default is `480px`.

## [0.8.0] - 2026-09-12

### Added

- Root spacing tokens. `baseStyles.spacing` now produces a `Root Spacing` group on `:root` in `<prefix>-tokens.css` (and `tokens.wp.css` when themeable), mirrored in `<prefix>-tokens.js` as `root`, so components can use the page gutter anywhere — including WordPress block themes, which don't load `layout.css`:

  ```css
  --mylib--root-padding-x: var(--mylib--spacing-large);
  --mylib--root-padding-y: 0;
  --mylib--root-padding-top: var(--mylib--root-padding-y);
  --mylib--root-padding-right: var(--mylib--root-padding-x);
  --mylib--root-padding-bottom: var(--mylib--root-padding-y);
  --mylib--root-padding-left: var(--mylib--root-padding-x);
  --mylib--root-block-gap: var(--mylib--spacing-medium);
  ```

- `baseStyles.spacing.padding` accepts `x` (right and left) and `y` (top and bottom) alongside the four sides, and a side set on its own wins over its axis. Without an explicit `x`/`y`, an axis takes the value both of its sides share, so existing four-side configs get the axis tokens with no change. theme.json still receives the four sides.

- Generated token keys, so component libraries can pull token groups into their props, story options and utility classes instead of keeping the lists by hand. No config needed:
  - `<prefix>-tokens.js` exports `<prefix>TokenKeys`: every category's keys exactly as they appear in the CSS variable names (kebab-case for `layout` and `viewport`), as identity maps that spread straight into a prop-class map. `<prefix>-tokens.d.ts` types each map key by key, so a removed token fails type-checking wherever its key is still used.

    ```ts
    import { mylibTokenKeys } from './mylib-tokens';

    export const radiusClasses = {
        none: 'none',
        ...mylibTokenKeys.radius,
    };
    export type RadiusKey = keyof typeof radiusClasses;
    ```

  - `_<prefix>-variables.scss` follows each `scssVars` category with a map of the same tokens, e.g. `$mylib-spacing: ('x-small': $mylib-spacing-x-small, …)`, for `@each $step in map.keys(…)` loops.

### Changed

- `layout.css` no longer declares the root padding and block-gap custom properties in a `body { }` block. They keep their names and now live on `:root` in `tokens.css`, which `layout.css` already depended on for spacing values. The `.has-global-padding` rules are emitted only when horizontal root padding is configured.
- Unknown keys under `baseStyles.spacing.padding` now throw at config load instead of passing through into theme.json.

## [0.7.2] - 2026-09-07

### Fixed

- The generated tokens JS module (`<prefix>-tokens.js`) could be emitted as syntactically invalid JavaScript, breaking the consuming project's bundler at parse time. Two causes, both in `generateTokensJs`:
  - Token values were interpolated into single-quoted string literals without escaping, so any value containing a quote closed the literal early. This hit every quoted font stack — `'Inter Tight', system-ui` was emitted as `interTight: ''Inter Tight', system-ui'`.
  - `toJsIdentifier` only camelCased a hyphen followed by a letter, so a hyphen sitting before a digit survived into the output as a bare object key — `source-serif-4` became `sourceSerif-4`. It now yields `sourceSerif4`.
- Token keys that cannot be valid identifiers (a purely numeric `zIndex` key such as `100`) are now quoted rather than emitted bare.

## [0.7.1] - 2026-09-07

### Changed

- **Breaking:** the viewport SCSS mixins are renamed and reshaped. `mobile`, `tablet` and `tablet-down` are replaced by four mixins forming two complementary pairs:

  | mixin | query |
  |---|---|
  | `below-mobile` | `(width <= mobile)` |
  | `above-mobile` | `(width > mobile)` |
  | `below-tablet` | `(width <= tablet)` |
  | `above-tablet` | `(width > tablet)` |

  ```scss
  @use '../styles/design-system-variables' as ds;

  .card {
    padding: 2rem;
    @include ds.above-tablet { padding: 3rem; }
    @include ds.below-mobile { padding: 1rem; }
  }
  ```

  `above-*` uses a strict `>` so each pair is an exact complement — no viewport width matches both members, which removes the need for the `- 0.02px` offset normally written between a hand-rolled max/min pair.

  The `tablet` band mixin (`mobile < width <= tablet`) is **removed**. It mirrored the media query WordPress generates for `@tablet` block styles, but c2b emits no viewport-scoped styles into `theme.json` — `styles` contains only `typography`, `color`, `spacing` and `elements` — so nothing c2b produces needed to agree with that shape. The band is still expressible by nesting: `@include above-mobile { @include below-tablet { … } }`.

  This changes only SCSS output. The `settings.viewport` values written to `theme.json`, which are what WordPress actually consumes, are unaffected.

## [0.7.0] - 2026-09-07

### Added

- New `viewport` token category, mapping directly to `settings.viewport` in theme.json (WordPress 7.1+), which sets the breakpoint widths that `@mobile` / `@tablet` responsive block styles resolve against. It behaves exactly like `layout`: same config shape, same `directMap` generation path, CSS variables in `tokens.css` / `tokens.wp.css`, entries in `tokens.js`/`.d.ts`, `_variables.scss` via `output.scssVars`, and `cssOnly` support.

  ```json
  { "tokens": { "viewport": { "mobile": "500px", "tablet": "800px" } } }
  ```

  Only `mobile` and `tablet` are accepted — any other key throws at config load, since WordPress recognizes no others and silently discards them. In locked mode (`themeable: false`), `integrate.php` now re-applies `settings.viewport` alongside `settings.layout` so a consuming theme cannot override the breakpoints.

- `output.scssVars: ["viewport"]` now also emits `mobile`, `tablet` and `tablet-down` SCSS mixins into `_{prefix}-variables.scss`, wrapping the breakpoints in the same media queries WordPress generates for `@mobile` / `@tablet` block styles. `@tablet` is a band (`mobile < width <= tablet`), not a max-width, so a hand-written `max-width: tablet` query would also match every mobile viewport and disagree with the block styles WordPress applies from the same values. The mixins encode that once, including core's single-breakpoint fallback (one breakpoint configured becomes a plain max-width query under its own name).

  ```scss
  @use '../styles/design-system-variables' as ds;

  .card {
    @include ds.tablet { padding: 1.5rem; }
    @include ds.mobile { padding: 1rem; }
  }
  ```

  Mixin names are unprefixed because the file is a Sass partial meant to be `@use`d, which namespaces them. `tablet-down` has no WordPress counterpart and is a convenience for "tablet and below".

- `viewport.tablet` must now be larger than `viewport.mobile`, throwing at config load when it isn't. WordPress silently discards the tablet band in that case; c2b reports it instead. Values in different units are not compared, since that would need a root font size — core leaves mixed units to the theme author too.

### Fixed

- `tokens.js` and `tokens.d.ts` produced a syntax error for any `prefix` containing a hyphen — `export const design-systemTokens = { … }` is not a valid declaration, so the module could not be imported at all. This affected the `design-system` prefix shipped by `c2b init`. The prefix is now run through the same identifier conversion already applied to token keys, giving `designSystemTokens`. Prefixes without hyphens are unchanged.

### Removed

- **Breaking:** the `mediaQuery` token category. `viewport` supersedes it for the `mobile` and `tablet` breakpoints — and unlike `mediaQuery`, those values also reach WordPress through `settings.viewport` rather than being SCSS-only. Configs that still declare a `mediaQuery` token group, or list it in `output.scssVars`, now throw at config load with a message pointing at the replacement.

  To migrate: move `mobile`/`tablet`-equivalent breakpoints into `tokens.viewport` and add `"scssVars": ["viewport"]` to keep the `$prefix-viewport-*` variables available in `@media` queries. Declare any additional breakpoints directly in your own SCSS — c2b no longer has a category for values it never emits anywhere but `_variables.scss`.

- The `CategoryDef.scssOnly` registry flag, along with its guards in the CSS, WP CSS, JS, and theme.json generators. `mediaQuery` was its only user. Removing it changes output for no remaining category.

- The scaffolded `c2b.config.example.json` no longer includes a `mediaQuery` block, and its `output.scssVars` now reads `["viewport", "spacing"]`.

## [0.6.0] - 2026-08-02

### Changed

- Every file `generate()` writes into `srcDir` is now prefixed with the config's `prefix` (e.g. `tokens.css` → `{prefix}-tokens.css`, `_variables.scss` → `_{prefix}-variables.scss`), so generated files are visually distinguishable from any hand-maintained files placed in the same directory. This is a breaking rename of all `srcDir`/`outputDir` output filenames — update any `@use`/import paths that reference the old unprefixed names.
- `outputDir` is no longer populated by individual flat writes. Instead, a new `exportSourceDir()` step recursively mirrors the entire contents of `srcDir` — generated files and hand-maintained files alike — into `outputDir` after generation completes, preserving relative paths.

### Fixed

- `integrate.php`'s token-enqueue logic now references the prefixed `{prefix}-tokens.css` filename instead of the old hardcoded `tokens.css`, so it correctly finds the generated file now that filenames carry the config prefix.

## [0.5.11] - 2026-05-27

### Added

- New `output.wpTheme` option. When set, WordPress-specific outputs (`theme-{prefix}.json`, `integrate.php`, `tokens.wp.css`) are written to this directory instead of `outputDir`. CSS/SCSS/JS files continue to go to `outputDir`. This lets projects separate general design-system assets (e.g. `dist/styles/`) from WordPress integration artifacts (e.g. `dist/wordpress/`), so non-WordPress consumers never need to look past the styles directory.

## [0.5.10] - 2026-05-27

### Added

- New `output.emitAggregate` boolean option (default `false`). When `true`, a `styles.css` file — and a matching `styles.scss` when `emitScssAlongside` is also enabled — is written after all individual CSS outputs. It contains `tokens.css`, `base-styles.css`, `layout.css`, and `typography.css` concatenated in source order, which is the correct specificity order for these files. When `wpTheme` is set the aggregate is written there (alongside `theme-rds.json` and `integrate.php`) rather than `outputDir`, keeping all WordPress-specific files in one place. Falls back to `outputDir` when `wpTheme` is not set. Also written to `srcDir` in both cases for local dev use.

## [0.5.9] - 2026-05-27

### Added

- `generateTokensDts()` now emits a `tokens.d.ts` declaration file alongside `tokens.js` in both `srcDir` and `outputDir`. This resolves a TypeScript TS7016 error when a consuming project imports the auto-generated `tokens.js` via a `.ts` file — without the declaration, `tsc` treats the module as implicitly `any` and fails strict type checking.

## [0.5.8] - 2026-05-27

### Added

- New `output.emitScssAlongside` boolean option (default `false`). When `true`, a `.scss` copy of each dual-output CSS file (`tokens.css`, `base-styles.css`, `layout.css`, `typography.css`) is written alongside the `.css` file in both `srcDir` and `outputDir`. The `.scss` files have identical content — CSS custom properties are valid SCSS — and exist solely to satisfy Dart Sass `@use` resolution. Without them, Dart Sass treats any `@use` pointing at a `.css` file as a plain CSS passthrough rather than inlining the file, causing the import to fail at runtime. Enable this when the generated output will be consumed via Dart Sass `@use` from an npm package (e.g. `@use "@scope/pkg/dist/cutheme/tokens"`).

## [0.5.7] - 2026-05-25

### Added

- `letterSpacing` property support for all `baseStyles` elements. Accepted on `body`, `heading`, `h1`–`h6`, `caption`, `button`, and `link`. Accepts any raw CSS value (e.g. `"-0.02em"`, `"12px"`) or the keyword `normal`. Emits `letter-spacing` in `base-styles.css` and `typography.letterSpacing` in `theme.json` element styles.
- `cssOnly: true` support for `layout` tokens. Layout entries marked `cssOnly` emit a CSS variable in `tokens.css` but are excluded from `settings.layout` in `theme.json`, allowing extra layout sizes (e.g. `narrowSize`) to be used in component CSS without exposing them as WordPress layout settings.

## [0.5.6] - 2026-05-20

### Changed

- `tokens.js` now emits hardcoded values instead of `var()` references. Fluid tokens emit their full `clamp()` expression; all other tokens emit the raw value string. The `v()` helper is no longer included in the output.

## [0.5.5] - 2026-05-20

### Fixed

- `tokens.js` no longer emits invalid JS identifiers for token keys that start with a digit (e.g. `2-x-small`). Leading digits are moved after the first letter — `2XSmall` → `x2Small`, `3XLarge` → `x3Large` — producing valid camelCase identifiers that can be used with dot notation.

## [0.5.4] - 2026-05-20

### Changed

- **Breaking:** `themeDir` config key and `C2bConfig.themeDir` property renamed to `outputDir` to better reflect its role as the general output directory (not WordPress-specific). Update `c2b.config.json` output blocks: `"themeDir"` → `"outputDir"`. Default value is unchanged (`dist/wp`).

## [0.5.3] - 2026-05-20

### Added

- `tokens.js` is now written to `outputDir/tokens.js` alongside all other generated files, making it importable by npm package consumers without path workarounds.

## [0.5.2] - 2026-05-20

### Added

- New `tokens.js` generator (`generateTokensJs`) that produces a JavaScript module exporting all design tokens as `var()` references. Each token key is camelCased (e.g. `primary-dark` → `primaryDark`), category keys map to the CSS segment in camelCase (e.g. `colorPalette` → `color`, `colorGradient` → `gradient`, `font-family` → `fontFamily`). Written to both `srcDir/tokens.js` (for local dev/Storybook) and `dist/tokens.js` (for npm package consumers) for use in React and Next.js apps via inline style objects or CSS-in-JS. Exports both a named const (e.g. `export const rdsTokens = { ... }`) and a default export. The `mediaQuery` category is excluded (SCSS-only).

## [0.5.1] - 2026-05-08

### Added

- New `baseStyles.spacing.entryContent` property setting vertical rhythm between siblings inside `.entry-content` (the WordPress post-content wrapper), emitted as `:where(.entry-content) > * + * { margin-block-start: ... }` in `layout.css`. Resolves against `tokens.spacing` (or accepts a raw CSS value). The rule resolves directly to the underlying spacing token — no body-level indirection variable, since `.entry-content` sits outside the constrained/flex/grid layout system. Sibling-selector — not expressible in `theme.json`, so lives in CSS only. Source-order-emitted after the block-gap rules and before the layout-constraint rules.

## [0.5.0] - 2026-04-28

### Changed

- **Breaking:** Flow-spacing selectors in `typography.css` no longer wrap the parent class in `:where(...)`. Per-heading top-margin rules emit as `.is-layout-constrained > * + hN { ... }` (specificity `0,1,1`) and the after-heading rule emits as `.is-layout-constrained > :is(h1, h2, h3, h4, h5, h6) + * { ... }` (also `0,1,1` — `:is(...)` contributes the heading-element specificity). This lets the generated rules win against WordPress's auto-generated per-block layout rules (e.g. `.wp-container-...-is-layout-XXX > * + *`, specificity `0,1,0`) without `!important`. Consumer overrides previously matching the `0,0,1` / `0,0,0` selectors must now reach `0,1,1` to win — a normal class-scoped rule is enough.

### Removed

- **Breaking:** `baseStyles.spacing.listItem` and the corresponding `li + li { margin-block-start: ... }` rule in `typography.css`. The global `li + li` rule conflicted with consumer-side list styling. Configs setting `spacing.listItem` will throw at validation; remove the key. Consumers needing list-item rhythm can write `li + li` (or a more scoped variant) in their own stylesheet.

## [0.4.1] - 2026-04-27

### Added

- New `layout.css` output containing the `body { ... }` block with root-padding/block-gap CSS variables, the constrained/flex/grid block-gap rules, the layout-constraint rules (`contentSize` / `wideSize`), and the `.has-global-padding` / `.alignfull` helpers. Returns null when no relevant config is present (`spacing.padding`, `spacing.blockGap`, or `tokens.layout`).
- The block-gap rules in `layout.css` now also emit `:where(.is-layout-constrained) > * { margin-block-start: 0; margin-block-end: 0 }`, matching WordPress's own block-gap reset. This kills browser default vertical margins on flow children and gives first-child elements `margin-block-start: 0` without a separate `:first-child` rule. Consumers can drop their hand-written equivalent.
- `ELEMENT_REGISTRY` and `TYPOGRAPHY_PROPERTIES` exported from the public API as the single source of truth for the element list (`heading`, `h1`–`h6`, `caption`, `button`, `link`) and typography property order (`fontFamily`, `fontSize`, `fontStyle`, `fontWeight`, `lineHeight`). `validateBaseStyles`, the CSS generator, and the theme.json generator all loop over these registries — adding a new element or typography property is a one-entry change.

### Changed

- **Breaking:** `base-styles.scss` is now `base-styles.css` and contains **only** per-element typography and color rules. Layout utilities (block-gap rules, layout-constraint rules, `.has-global-padding`, `.alignfull` helpers) moved to a new `layout.css`; flow-spacing rules (`> * + hN`, after-heading, `li + li`) moved to `typography.css`. Each output now has a single, focused purpose.
- **Breaking:** `base-styles.css`, `layout.css`, and `typography.css` are now dual-output — written to both `srcDir` and `themeDir` (matching the existing `tokens.css` pattern) so each file is available in both the React/local-build context and the WordPress context. Consumers choose what to import; nothing is auto-enqueued.
- **Breaking:** `generateContentScss` is removed and replaced by `generateBaseStylesCss` and `generateLayoutCss`. The CLI (`c2b generate`) is unaffected; only direct programmatic API users need to update imports.

## [0.4.0] - 2026-04-27

### Added

- New `baseStyles.h1`–`h6` `marginBlockStart` property defining each heading's top margin within constrained-layout flow. Resolves against `tokens.spacing` (or accepts a raw CSS value). Emitted as `:where(.is-layout-constrained) > * + hN { margin-block-start: ... }` in `base-styles.scss` (specificity beats the block-gap rule; first-child headings fall through to the `:first-child` reset) and as `styles.elements.{hN}.spacing.margin.top` preset reference in `theme.json` so block-editor spacing controls pick up the defaults.
- New `baseStyles.spacing.afterHeading` property tightening the gap between a heading and the next sibling, emitted as `:where(.is-layout-constrained) > :where(h1, h2, h3, h4, h5, h6) + * { margin-block-start: ... }`. Source-order-emitted after the block-gap rule (specificity ties on `(0,0,0)`). Sibling-selector — not expressible in `theme.json`, so lives in CSS only.
- New `baseStyles.spacing.listItem` property setting `<li>` rhythm via `li + li { margin-block-start: ... }`. List items aren't direct children of `.is-layout-constrained`, so the block-gap rule doesn't apply to them — this is the path to a tighter list-internal cadence than top-level block flow.
- New `typography.css` output written alongside `tokens.css` in `themeDir`. Carries the same flow-spacing rules as `base-styles.scss` (per-heading top margin, after-heading tightening, `li + li` rhythm) as plain CSS for WordPress contexts. **Not** auto-enqueued by `integrate.php` — consumers import it manually so they retain control over which CSS chunks land in the document. Skipped entirely when no flow-spacing properties are configured.

## [0.3.1] - 2026-04-22

### Added

- Opt-in `_variables.scss` output for compile-time SCSS contexts (e.g. `@media` queries, SCSS math) where CSS custom properties don't work. Controlled by a new `output.scssVars` array listing which token categories to emit — e.g. `"scssVars": ["mediaQuery", "spacing"]`. Emits `$prefix-segment-key: value;` per entry, grouped by category in registry order, with the same fluid `clamp()` handling and `camelToKebab` conversion (layout) as the CSS generator. Omit or set to `[]` to skip the file entirely. Unknown category names throw at config load time.
- New `mediaQuery` token category for breakpoint values. SCSS-only by design — excluded from `tokens.css`, `tokens.wp.css`, and `theme.json` so breakpoints never leak into outputs where they'd have no meaning. Only reachable via `output.scssVars: ["mediaQuery"]`.
- `CategoryDef.scssOnly` flag in the category registry, honored by every non-SCSS generator. Adding future SCSS-only categories is a one-line change.

## [0.3.0] - 2026-04-22

### Added

- New `_tokens.scss` output written alongside `tokens.css` in `srcDir`. Emits the same tokens as SCSS variables (`$prefix-segment-key: value;`) so consumers can reference tokens inside `@media` queries and other compile-time SCSS contexts where CSS custom properties can't be used. Always on — no opt-out needed. Mirrors the CSS output: same category grouping, same fluid `clamp()` handling, same `camelToKebab` conversion for layout keys, includes `cssOnly` entries (SCSS is another compile-time output).


## [0.2.7] - 2026-04-14

### Changed

- Generated theme.json is now named `theme-{prefix}.json` (e.g. `theme-rds.json`), using the `prefix` value from the config. The `integrate.php` template references are updated dynamically to match.

## [0.2.6] - 2026-04-13

### Added

- Token output reference table in `docs/guides/tokens.md` showing which CSS variable namespaces (`--your-prefix--*`, `--wp--preset--*`, `--wp--custom--*`) each category generates.

### Fixed

- Generated `theme.json` now includes `customSpacingSize: false` and `defaultSpacingSizes: false` when spacing tokens are defined. Without these flags, WordPress auto-generates a spacing scale using its own multiplier algorithm, overriding explicit `spacingSizes` values — including responsive `min()` expressions — with static computed values.

## [0.2.5] - 2026-04-12

### Added

- `output.fontsDir` option to specify where font source files live (e.g. `public/fonts`). When set, c2b copies `.woff2` files to dist and generates two `fonts.css` outputs with different URL paths.
- `output.bundleFonts` option (defaults to `true` when `fontsDir` is set) to control whether font files are bundled in dist.

### Changed

- Renamed `output.tokensPath` to `output.srcDir` — now accepts a directory path (default: `src/styles`) instead of a file path. The `tokens.css` filename is hardcoded internally, consistent with how `fonts.css` and `base-styles.scss` are handled.
- Renamed `output.wpTheme` to `output.themeDir`.
- Renamed `output.wpThemeable` to `output.themeable`.
- `generateFontsCss()` now accepts an optional `basePath` parameter to control the URL prefix in `@font-face` declarations.
- When `fontsDir` is set, the dev-facing `fonts.css` is written to the parent of `fontsDir` (e.g. `public/fonts.css`) for static serving, instead of `srcDir`. This avoids Vite mangling font URLs during CSS processing. Without `fontsDir`, `fonts.css` is still written to `srcDir` as before.

### Removed

- Deprecated root-level config keys (`tokensPath`, `outDir`, `wpThemeable`). All output settings must now use the `output` wrapper.

## [0.2.4] - 2026-04-12

### Fixed

- Added `README.md` to the `files` array in `package.json` so it is included in the published npm package and displayed on the npm registry page.

## [0.2.3] - 2026-04-12

### Changed

- Fluid typography rounding precision changed from 4 decimal places to 3, matching Gutenberg's `roundToPrecision(value, 3)`. Rates like `0.2083` now emit as `0.208`, producing byte-for-byte identical `clamp()` values to WordPress.
- `fluid.maxViewport` now automatically falls back to `layout.wideSize` when not explicitly set, mirroring how WordPress/Gutenberg uses `settings.layout.wideSize` as the max viewport for fluid typography calculations. Resolution order: explicit `fluid.maxViewport` > `layout.wideSize` from tokens > `1600px` default.

## [0.2.2] - 2026-04-11

### Added

- `pnpm run release <version>` command (`scripts/release.mjs`) that moves `CHANGELOG.md` `[Unreleased]` entries into a dated section, bumps `package.json`, refreshes `pnpm-lock.yaml`, runs tests and build, and creates a `release: <version>` commit and tag. Verifies the active Node version matches `.nvmrc` up front so a stale Node version can't produce a half-finished release.
- Optional top-level `fluid` config section for fluid typography viewport anchors: `{ "fluid": { "minViewport": "320px", "maxViewport": "1600px" } }`. Both fields default to WordPress's conventional values and must be CSS lengths with a `px` unit. When a non-default range is set, it also propagates to `settings.typography.fluid` in the generated `theme.json` so WordPress's own fluid calculations stay in sync.

### Changed

- `settings.typography.fluid` in generated `theme.json` is now always an explicit `{ minViewportWidth, maxViewportWidth }` object rather than `true`. This forces WordPress to use the exact same viewport anchors as `buildFluidClamp()`, so the `clamp()` WordPress writes into `:root` from theme.json matches the one in our `tokens.css` / `tokens.wp.css` byte-for-byte. Previously a `true` value let WP pick its own defaults, which have drifted between versions and produced visibly different `clamp()` values in the same `:root`.

### Fixed

- Fluid font-size `clamp()` output was mathematically broken: the denominator had no unit, so `(100vw - 320px) / 1280` resolved to a length instead of a unit-free ratio, and the scaling constant was a bare number instead of a rem delta. The result: fluid tokens stayed pinned near their minimum value and never actually scaled with the viewport. The generator now emits `clamp(<min>, <min> + ((1vw - <minVwRem>rem) * <rate>), <max>)` — the same shape WordPress emits from `settings.typography.fluid` — so c2b tokens and WP-generated tokens in the same `:root` match byte-for-byte when the viewport anchors agree. Fluid output is restricted to `rem` and `em` tokens (matching WordPress); `px` fluid ranges now fall back to the static value. Regression coverage includes a test that evaluates the emitted formula across several viewport widths and asserts it actually interpolates between min and max, plus a byte-for-byte parity test against a known WordPress reference output.

## [0.2.1] - 2026-04-11

### Changed

- Renamed the generated base typography file from `_content-generated.scss` to `base-styles.scss`. Authored `content.scss` files should update their import to `@use 'base-styles'`.

### Fixed

- `baseStyles` values like `6x-large` that reference an undefined font-size token no longer slip through validation and emit bare identifiers in the generated SCSS. `looksLikeRawValue` now only classifies real CSS numeric/length values as raw, so undefined token references are caught by `validateBaseStyles()` and fail the build with a clear error.

## [0.2.0] - 2026-04-10

### Added

- Strict `baseStyles` validation. Every string in `baseStyles` is classified at config load time against its expected token category, so typos and stale token references throw with the context path (`baseStyles.body.color`), the property, the expected category, the available keys, and any allowed CSS keywords — before any files are written.
- Per-property classifier (`classifyBaseStyleValue`) with `PROPERTY_CATEGORY` and `CSS_KEYWORDS` tables, plus dedicated `resolveBaseStyleValueForScss` / `resolveBaseStyleValueForThemeJson` resolvers that route every `baseStyles` value through the same strict path.
- `tokens` and `output` wrapper format for `c2b.config.json`. Token categories now live under a `tokens` key and output paths/flags under an `output` key. Legacy flat format still loads for backwards compatibility.
- `INPUT_CATEGORY_MAP` so user-facing category names (`color`, `gradient`) map to internal category names (`colorPalette`, `colorGradient`).
- String shorthand for token entries in preset-capable categories (auto-derives `slug`/`name`) and custom-only categories (CSS-only).
- Fluid shorthand `{ "min": "...", "max": "..." }` for `fontSize` entries, expanding to `clamp()` values.

### Changed

- Unified `cssOnly` semantics across every generator: `cssOnly: true` now means "CSS variable only, never in WordPress" consistently — including exclusion from `settings.custom.*` in theme.json and fallback to the underlying raw value when referenced from `baseStyles`.
- Individual headings (`h1`–`h6`) get `fontStyle: 'normal'` as a default via `ensureFontStyle()`. Strict per-property resolution ensures this cannot cross-resolve to a `fontWeight.normal` token.
- Replaced `package-lock.json` with `pnpm-lock.yaml`.

### Fixed

- GitHub Actions workflows.

## [0.1.3] - 2026-04-09

### Added

- `docs/guides/cli-and-build.md` commands and options tables covering `init`, `generate`, and `help`.

### Changed

- Rewrote the README Getting Started section to cover install → `init` → `generate` → build pipeline integration.
- Updated `docs/README.md` and `docs/advanced/ARCHITECTURE.md` to document the `init` command and current project structure.

## [0.1.2] - 2026-04-08

### Added

- Post-install instructions in the `c2b init` output: next steps, a `package.json` script snippet (`"c2b": "c2b generate"`), and how to run it.

## [0.1.1] - 2026-04-08

### Added

- `c2b init` command that scaffolds a `c2b.config.json` from the bundled `c2b.config.example.json` template, with an existing-file guard and tests.
- `c2b.config.example.json` shipped in the published package (added to the `files` array).
- `.nvmrc` pinning Node 22.

### Fixed

- npm publish workflow and package name.

## [0.1.0] - 2026-04-08

### Added

- Initial release of `@troychaplin/component2block`.
- CLI (`c2b generate`) and programmatic `generate()` API.
- Generators for `tokens.css`, `fonts.css`, `_content-generated.scss`, `tokens.wp.css`, `theme.json`, and `integrate.php`.
- Central `CATEGORY_REGISTRY` covering 12 token categories: color, gradient, spacing, fontFamily, fontSize, shadow, fontWeight, lineHeight, radius, transition, zIndex, and layout.
- `baseStyles` config section generating both zero-specificity SCSS (`:where()` selectors) and WordPress `theme.json` styles from the same data.
- Locked vs themeable mode (`wpThemeable` flag) controlling whether `tokens.wp.css` is generated and whether editor restrictions are applied.
- Storybook preset that auto-injects `tokens.css`, `fonts.css`, `reset.scss`, and `content.scss` into the preview iframe.
- Full documentation set under `docs/` (getting started, configuration reference, guides, WordPress integration, and architecture).