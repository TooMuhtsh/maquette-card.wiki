🇫🇷 [Version française](Themes-and-languages-FR)

# Themes and languages

## Themes

*New in 0.4.0.* Maquette comes with seven themes. Pick one in ⚙ *Settings › Appearance* or with `theme:`, touch up a
few colors on top of it, or go further with the `--maquette-*` CSS variables and your own CSS. Without `theme:`, the card uses
`ha` since 0.4.0: it looks like the other cards of your dashboard. `theme: material` keeps the look it had before 0.4.0.

![The seven themes on the demo apartment, each tile split between light (top left) and dark (bottom right)](images/themes-pc.png)

### Built-in themes

| Theme | Look | Light / dark |
|---|---|---|
| `material` | Material Design 3 tinted with your Home Assistant primary color: the look before themes, unchanged | Follows Home Assistant |
| `ha` (default) | Classic Lovelace card: background, border, shadow and corner radius of `ha-card` from your Home Assistant theme, no accent tint. Blends in with the other cards of the dashboard, whatever your HA theme | Follows Home Assistant |
| `ocean` | Teal | Follows Home Assistant |
| `slate` | Blue-grey | Follows Home Assistant |
| `sand` | Warm beige and amber | Follows Home Assistant |
| `forest` | Green | Follows Home Assistant |
| `night` | Night blue | Always dark |

`ocean`, `slate`, `sand`, `forest` and `night` are complete palettes, each with a light and a dark version (texts keep a
contrast of at least 4.5:1 on their backgrounds). "Follows Home Assistant" means the light or dark version is chosen from
the dark mode of your Home Assistant theme, and switches live.

| `ocean`, dark | `sand`, light |
|---|---|
| ![Ocean theme, dark](images/theme-ocean-dark.png) | ![Sand theme, light](images/theme-sand-light.png) |

### `theme:` in YAML

A theme name:

```yaml
type: custom:maquette-card
theme: ocean
```

or an object: `base` (a theme name, `material` if omitted) plus touch-ups, one per `theme:` key of the
[variables table](#css-variables) (`accent`, `wall`, `room_fill`, `radius`, `font`…):

```yaml
theme:
  base: ocean
  accent: "#e8710a"
  room_fill: "#f4f1ea"
  radius: 8
```

Touch-ups apply to the light and the dark version alike. Values: a color (`#hex`, `rgb()`, `hsl()`, CSS name or
`var(--…)`, like every color of the card), a length (`12`, `12px`, `0.5rem`, `50%`) or a font (`Inter, sans-serif`). An
invalid value or an unknown key is removed with a warning in the browser console. Keys are in the
[Reference](Reference#themes-and-custom-css).

`theme:` is the card's own setting: it does not change the theme of your dashboard, and the dashboard theme does not
replace it (with `material` and `ha`, the card still takes its base colors from it).

### Material Design 3 on your Home Assistant theme

With `material` (and partly `ha`), the colors come from your Home Assistant theme:

| From your theme | Used for |
|---|---|
| `--primary-color` | Accent: closed openings, selection, buttons, traces, people at home |
| `--card-background-color` (or `--ha-card-background`) | Card surface; MD3 surface containers are mixed from it and the accent |
| `--primary-text-color`, `--secondary-text-color` | Texts |
| `--error-color`, `--warning-color` | Open openings, critical and warning alerts |
| `--state-active-color` | Default colour of an active badge |
| `--ha-card-border-radius`, `--ha-font-family-body` | Corners and font |

In a dark theme the night tint is boosted a little so that it stays visible. No web font is downloaded.

### CSS variables

Every part of the look has a public CSS variable `--maquette-*`. Its `theme:` key is the touch-up of the same name.
The editor lists them all with their current value (see [below](#in-the-editor--settings--appearance)).

| Variable | `theme:` key | Role | Type | Default |
|---|---|---|---|---|
| `--maquette-accent` | `accent` | Accent color (closed doors, icons, buttons, selection) | color | `var(--primary-color,#03a9f4)` |
| `--maquette-on-accent` | `on_accent` | Text and icons on the accent color | color | `var(--text-primary-color,#fff)` |
| `--maquette-surface` | `surface` | Plan and surface background (base of the tints) | color | `var(--ha-card-background,var(--card-background-color,#fff))` |
| `--maquette-card-background` | `card_background` | Card background (around the plan) | color | `color-mix(in srgb,var(--md-primary) 4%,var(--md-surface))` |
| `--maquette-surface-variant` | `surface_variant` | Secondary surfaces (menus, panels, fields) | color | `color-mix(in srgb,var(--md-primary) 8%,var(--md-surface))` |
| `--maquette-text` | `text` | Primary text | color | `var(--primary-text-color,#1c1b1f)` |
| `--maquette-text-secondary` | `text_secondary` | Secondary text (values, details) | color | `var(--secondary-text-color,#49454f)` |
| `--maquette-outline` | `outline` | Strong outlines (fences, buttons) | color | `color-mix(in srgb,var(--md-on-surface) 45%,transparent)` |
| `--maquette-outline-variant` | `outline_variant` | Subtle outlines (chips, dividers) | color | `color-mix(in srgb,var(--md-on-surface) 14%,transparent)` |
| `--maquette-error` | `error` | Errors and alerts | color | `var(--error-color,#b3261e)` |
| `--maquette-wall` | `wall` | Walls | color | `var(--md-on-surface)` |
| `--maquette-room-fill` | `room_fill` | Room floor (without temperature tint) | color | `var(--secondary-background-color)` |
| `--maquette-room-text` | `room_text` | Room label text | color | `var(--md-on-surface)` |
| `--maquette-door-closed` | `door_closed` | Closed door or window | color | `var(--md-primary)` |
| `--maquette-door-open` | `door_open` | Open door or window | color | `var(--md-error)` |
| `--maquette-shutter` | `shutter` | Shutters | color | `color-mix(in srgb,#8d6e4a 85%,var(--md-on-surface))` |
| `--maquette-furniture` | `furniture` | Furniture fill | color | `color-mix(in srgb,var(--md-surface) 40%,transparent)` |
| `--maquette-furniture-stroke` | `furniture_stroke` | Furniture stroke | color | `color-mix(in srgb,var(--md-on-surface) 70%,transparent)` |
| `--maquette-chip-background` | `chip_background` | Summary chip background | color | `var(--md-surface)` |
| `--maquette-chip-text` | `chip_text` | Summary chip text | color | `var(--md-on-surface-variant)` |
| `--maquette-badge-background` | `badge_background` | Device badge background (inactive) | color | `color-mix(in srgb,var(--md-primary) 18%,var(--md-surface))` |
| `--maquette-badge-text` | `badge_text` | Badge text and icon (inactive) | color | `var(--md-on-surface)` |
| `--maquette-radius` | `radius` | Card corner radius | length | `var(--ha-card-border-radius,16px)` |
| `--maquette-font` | `font` | Text font | font | `var(--ha-font-family-body,Roboto,system-ui,sans-serif)` |

This table is the one of the [Reference](Reference#css-variables), generated from the card's code.

### Order of priority

From strongest to weakest:

1. a `--maquette-*` variable, set from a Home Assistant theme, card-mod or the card's `css:`;
2. the chosen theme and its touch-ups (`theme:`);
3. the default value (the `material` look).

So a variable set in a Home Assistant theme wins over `theme:` on every Maquette card that uses that HA theme.

### Where to set the variables

**A Home Assistant theme** (`themes.yaml`, names without `--`), for every Maquette card shown with that theme:

```yaml
my_theme:
  maquette-accent: "#e8710a"
  maquette-wall: "#37474f"
  maquette-room-fill: "#fafafa"
```

**card-mod**, for one card (its style lands on the inner `ha-card`, where the card reads the variables too):

```yaml
card_mod:
  style: "ha-card { --maquette-accent: #e91e63; --maquette-card-background: rgb(255,235,59); }"
```

**`css:`**, for one card, without card-mod (same variables, on `:host`):

```yaml
css: |
  :host { --maquette-door-open: #d32f2f; --maquette-font: "Inter", sans-serif; }
```

### Custom CSS (`css:`)

`css:` is added last inside the card (its shadow DOM), after the theme, and in the editor preview too. It can set
variables or style the card's own elements. To keep a shared or imported configuration safe, it is checked first and
refused **as a whole** (nothing applied, one console warning `maquette-card : custom css refused (…)`) if:

- it is larger than 20 KiB;
- it contains `@import`, `url()` other than a `data:image` (png, jpeg, gif, webp, avif, svg+xml), `image-set()` or
  `src()`, `expression()`, `javascript:` or `vbscript:`, `-moz-binding` or `behavior`, `</style`, or a backslash (CSS
  escapes could hide any of the above).

Comments are ignored. The card's inner class names are not a public interface and may change between versions; the
`--maquette-*` variables will not. Details: [Reference › Custom CSS rules](Reference#custom-css-rules).

### In the editor: ⚙ Settings › Appearance

- **Theme**: one tile per theme, each showing its light and dark halves (one half for `night`, always dark).
- **Adjustments**: Accent, Background, Walls, Room floors and Corner radius (0–32 px), on top of the chosen theme, in
  light and dark. The plan previews while you drag, and the value is written when you let go. × returns one value to
  the theme, **Reset** returns them all.
- **Custom CSS**: the `css:` field. A refused CSS shows why (*CSS refused (…): nothing is applied.*) and is never
  previewed.
- **`--maquette-*` variables**: every variable with its current value; a click inserts `variable: value;` at the
  cursor in the custom CSS.

Other colors (doors, shutters, furniture, chips, badges…) are set in YAML touch-ups or with the variables.

## Languages

The interface (card, editor, demo) is in **English** and **French**.

```yaml
language: auto   # auto (default) | en | fr
```

- `auto` follows the language of your Home Assistant profile: French for `fr*`, English for every other language.
- Numbers and times use the Home Assistant language (`1,840 W`, `1 840 W`). Entity states are formatted by Home
  Assistant, in your language.
- Changing the language redraws the card live.
- ⚙ *Settings › General › Card language*.

Configuration keys are always English, whatever the language. Names, entity ids and texts you type are kept as they
are.
