# Block Runner's Part

[Block Runner](https://github.com/humanmade/block-runner), from Human Made, converts HTML into
native WordPress blocks and validates block markup with the same Gutenberg packages the editor
uses. In this workflow it does two jobs: it converts each rendered part and template, and it
validates the finished theme folder.

Parlour uses `block-runner` 1.0.1.

## Constraints

- **Node:** `^22.23.4 || ^24.22.1 || >=26.12.1`. Older 22.x and 24.x releases fail the engine
  check.
- **Licence:** GPL-2.0-or-later. That's one reason it stays out of c2b's dependencies; see
  [The Bridge](./bridge.md#why-not-inside-c2b).
- **ESM only.**
- **pnpm:** its postinstall script only prunes an unused package, so a pnpm project can decline
  it with `allowBuilds: { block-runner: false }` in `pnpm-workspace.yaml`.

## `convert`: one call per part or template

```ts
import { convert } from 'block-runner';

const report = await convert(html, {
    config: { rules: { custom: projectRules } },
    preserveSourceClasses: collectClasses(html),
    styling: 'strict',
    strict: true,
    themeJson: themeJsonPath,
});
```

| Option | Why |
|---|---|
| `config.rules.custom` | The project's rules. Custom rules are tried **before** the built-in rules |
| `preserveSourceClasses` | The class names to keep on the emitted blocks. The bridge passes every class the components rendered, minus WordPress's own layout classes, so the component stylesheet still applies |
| `styling: 'strict'` | Map styles to theme presets and report off-theme styles that were dropped. Never emit sidecar CSS. The default is `relaxed` |
| `strict: true` | Treat strict warnings as failures |
| `themeJson` | A **path** to the theme's `theme.json`, used to match values to presets. The bridge writes the theme's `theme.json` before converting, so this is the real file |

### Reading the report

- `report.ok` is false when conversion failed.
- `report.output` is the block markup to write.
- `report.items` lists findings, each with a `status` (`valid`, `invalid` or `warning`) and a
  `severity`. Informational findings keep a `warning` status with `severity: 'info'`, so Parlour
  counts a problem only when `status !== 'valid' && severity !== 'info'`.

## Custom rules

A rule is `{ id, match, emit }`:

- `match(node)` receives each HTML element and returns whether the rule owns it.
- `emit(node, context)` returns a block, several blocks or `null`. `null` drops the element, and
  no later rule runs for it.
  - `context.wp.createBlock(name, attrs, innerBlocks)` builds a block.
  - `context.recurse(node)` converts the element's children with all the rules, built-in ones
    included.
- If `match` or `emit` throws, Block Runner records a warning and falls back to a Custom HTML
  block.
- After `emit`, Block Runner's shared style mapping, media resolution, token repair and
  validation still run.

See Block Runner's [custom rules guide](https://github.com/humanmade/block-runner/blob/main/docs/extending.md)
for the full contract.

### Parlour's four rules

From parlour-ui `wordpress/theme/rules.ts`:

| Rule | Matches | Emits |
|---|---|---|
| `parlour-slot` | Any element with `data-wp-block` (from the `Slot` component) | The named block with the JSON attributes from `data-wp-attrs`, such as `core/post-content` or `core/template-part` |
| `parlour-menu-button` | `button.parlour-site-header__menu-button` | `null`: the mobile menu button is dropped, because `core/navigation` brings its own |
| `parlour-navigation` | A Parlour `nav` containing `ul a` | `core/navigation` (`overlayMenu: 'mobile'`, `ariaLabel`) with a `core/navigation-link` per link |
| `parlour-container` | A classed `div`, `header`, `footer`, `main`, `section`, `aside` or `article` | `core/group` with `tagName`, `anchor`, `align` (from `alignfull`/`alignwide`) and a constrained layout (from `is-layout-constrained`), children through `context.recurse` |

`parlour-slot` and `parlour-container` know nothing about Parlour's components, only its class
prefix. They're the generic half of the bridge. The other two encode knowledge of specific
components.

### Why a container rule is needed

Block Runner's built-in heuristics are made for arbitrary HTML, and BEM markup sets them off:

- An **unwrap** rule removes wrapper elements whose class tokens include `inner`, `content`,
  `container`, `wrap`, `wrapper` or `in`, so `parlour-site-header__inner` would disappear.
- A **columns** rule turns a container with a `row`, `grid`, `columns`, `cols` or `cards` token,
  whose children carry `col`, `column`, `cell`, `card` or `panel` tokens, into `core/columns`.

The token lists are in Block Runner's `src/convert/defaults.ts`.

Because custom rules run first, a rule that claims every classed container as a `core/group`
keeps the structure and the classes intact.

## `validate`: checking the finished theme

```sh
node node_modules/block-runner/dist/cli.js validate <theme-dir>
```

Given a theme folder, it checks:

- every template, part and pattern;
- `theme.json` against the pinned WordPress 7.1 schema;
- references to parts, patterns and presets that can't be resolved from the folder.

Preset kinds whose core defaults are enabled are reported as skipped.

## Not used yet

Block Runner does more than this workflow uses so far. Each of these has a likely place later:

| Feature | What it does | Possible use |
|---|---|---|
| `assemble` | Builds page content from an agent's block tree | Patterns or page content designed by an agent |
| `author` | Generates a registered block's source (a named block such as `acme/notice`) | The "custom blocks" goal: Parlour components as registered blocks |
| `site compile` / `plan` / `apply` / `drift` / `pull` | Compiles and manages a whole site, with a reviewed apply step | Shipping a theme and its pages together |
| `fix` | Canonicalises eligible block markup | Repairing hand-edited theme files |
