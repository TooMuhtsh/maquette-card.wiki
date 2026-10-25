🇫🇷 [Version française](Changelog-FR)

# Changelog

What changed in each version of Maquette. The full technical list is in [CHANGELOG.md](https://github.com/TooMuhtsh/maquette-card/blob/main/CHANGELOG.md); installation is in [Installation](Installation).

| Version | Date | Channel |
|---|---|---|
| [0.4.1](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.4.1) | 2026-10-25 | stable |
| [0.4.0](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.4.0) | 2026-10-17 | stable |
| [0.3.1](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.3.1) | 2026-10-14 | stable |
| [0.3.0](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.3.0) | 2026-10-14 | stable |
| [0.2.2](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.2.2) | 2026-10-13 | stable |
| [0.2.1](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.2.1) | 2026-10-13 | stable |
| [0.2.0](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.2.0) | 2026-10-09 | stable |
| [0.2.0-beta.1](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.2.0-beta.1) | 2026-10-09 | beta, included in 0.2.0 |
| [0.1.0](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.1.0) | 2026-10-08 | stable |

## 0.4.1 - 2026-10-25

Plans made with 0.4.0 work as they are.

- Fixed: on a tablet, the end of ⚙ Settings could not be reached. When an element above the card has a `transform`, `filter`, `backdrop-filter` or `contain` (a frosted glass Home Assistant theme on cards, for example), the editor windows (Settings, Ambience, element editing, Layers, dialogs) followed the card instead of the screen and went past its bottom edge. They now stay on the screen, also after a resize or a scroll ([#2](https://github.com/TooMuhtsh/maquette-card/issues/2)).
- Fixed: in [Ambience](Ambience), daylight going through an open door no longer lights up only the small room drawn right behind it (a bright triangle under the door). It spreads over the whole open space of the next room, with an intensity based on the area of that space, like the light from a window ([#2](https://github.com/TooMuhtsh/maquette-card/issues/2)).

## 0.4.0 — 2026-10-17

Plans made with 0.3.x work as they are. **New default theme: `ha`** (the card looks like a classic Lovelace card); `theme: material` keeps the previous look. Try it online: [demo](https://toomuhtsh.github.io/maquette-card/).

- **What's new** window: the first time a new version is shown, administrators see its highlights once (with *Pick a theme* and *All the changes*); a new install with an empty plan skips it.
- **New version notice** (administrators, HACS installs): the first lines of the release notes, *Update* through HACS then *Reload*, *See on GitHub*, a star invitation, *Later* until the next version. Read from Home Assistant, no online request; `update_notice: false` turns it off.
- **Editor: ⚙ Settings › About**: version, update status and button, project links (repository, wiki, online demo, release notes, issues, discussions), star invitation, new version notice switch.
- **Themes**: `theme: material | ha | ocean | slate | sand | forest | night`. `ha` (the new default) blends in like a classic Lovelace card; `material` keeps the previous look (background, border, shadow and radius of your HA theme); Ocean, Slate, Sand and Forest follow HA light and dark mode, Night is always dark. An object `{base: ocean, accent: "#e8710a", radius: 8, …}` touches up any theme ([Themes and languages](Themes-and-languages#themes)).
- **CSS variables** `--maquette-*` (accent, surface, text, wall, room fill, doors, shutters, furniture, chips, radius, font…), stronger than the theme: set them from a Home Assistant theme (`themes.yaml`), card-mod or the card's `css:`. The full list is in the [Reference](Reference#css-variables), generated from the code.
- **Custom CSS**: `css:` is added last inside the card and in the editor preview. Refused as a whole, with a console warning, above 20 KiB or with `@import`, `url()` other than a `data:image`, `expression()`, `javascript:`, `</style` or backslash escapes.
- **Editor: ⚙ Settings › Appearance**: theme picker with light and dark previews, adjustments with *Reset*, custom CSS field and a clickable list of every `--maquette-*` variable with its current value.
- **Lighter card at rest**, mostly on phones: only the widgets whose content changed are rebuilt on a Home Assistant update, grouped statistics and history replies redraw the widgets once, number formatters are cached. Nothing changes on screen.
- **Plan buttons** (layers, +, −, Whole home) with a mouse: they fade out 5 s after the cursor leaves the plan and come back when it returns, with the keyboard or on a tap (a tap on a faded button only brings it back). + and − keep fixed places; *Whole home* appears above them, in view and in the editor ([Using the card](Using-the-card#zoom-and-pan)).
- **Card dialog**: widgets shown side by side have the same height, with the title at the top left and the content centered in the remaining space.
- Badge on small furniture (under 24 px on screen): compacted instead of hidden.
- Editor: the drawing area margin is 8 % of the plan (between 80 cm and 5 m) instead of 5 m, so the plan keeps almost its view size.
- Fixed: a sensor without a device class (template, MQTT…) showed a thermometer next to its name in the editor, even for a power in W; its icon now follows its unit (W → lightning, kWh, °C, lx, ppm, V, A), and an unknown sensor gets Home Assistant's default icon.
- Fixed: thermostat widget and text attributes in badges show the preset and action translated by Home Assistant, with a built-in translation of common presets (`manual`, `eco`, `comfort`, `away`…) when the integration provides none.
- Fixed: badges near the plan edge are no longer clipped (halo included); the alert banner no longer repeats the element name under the alert title; in the editor, the *Add widget* button under the last widget no longer overlaps that widget's selection outline.

## 0.3.1 — 2026-10-14

- Fixed: saving failed (“Assignment to constant variable”) in a dashboard created from *Add dashboard › Maquette*.

## 0.3.0 — 2026-10-14

- **Faster**: the editor is a separate file (`maquette-editeur.js`) loaded only when you open it; the card is about a third of its former size. A manual install needs both files ([Installation](Installation)).
- **Lighter at rest**: flow dots at 10 steps per second, dawn and dusk in small steps, rain and snow without SMIL, everything paused while the page is hidden, about twenty times fewer DOM writes per update at rest. New `effects` setting (`auto`, `full`, `light`; `light` on touch screens by default).
- **Widget library** with linked copies, and **sharing** of templates, widgets and objects as YAML or a compact code, with placeholders for your entities ([Editor guide](Editor-guide#widget-library)).
- **Background image**: room floors are see-through over it (`room_opacity`, 0.6 by default), the temperature tint stays ([Floors](Floors#background-image)).
- **Editor toolbar on two rows** on desktop, the panel commands with their names (the keyboard shortcuts button was cut off at 1440 px).
- **Missing entities** in *Clean up the plan*, replaced everywhere in one step.
- **Versions** follow your Home Assistant account.
- **Security**: `switch.*` entities ask whether every tap must be confirmed, ignored items are listed before saving, coordinates are bounded to ± 1 km, every command imported from a share is confirmed.
- Fixed: thermostat furniture shows its target temperature, thin furniture keeps its value badge, zoom buttons in the header in the editor on a phone, showcase flow dots move again, an invalid `level` is reported like the other removed values, no zoom buttons on hover over an empty plan.

## 0.2.2 — 2026-10-13

- **Select** and **Hand** share one button in the editor, on every screen: tap the active button again to switch between selecting and moving the view (V / H).
- Fixed: Space + drag did not move the view after a click on a zoom button (Space pressed the button again). A button reached with Tab still activates with Space.

## 0.2.1 — 2026-10-13

**Light** ([Light](Light))
- Lamp halos and the light through windows now spread over rooms that are open onto each other (a shared edge with no wall or opening, like a living room and an open kitchen drawn as two rooms), and still stop at walls.
- *Halo limited to a room* offers *Automatic (room it sits in)* and *None: free halo* (`room: false`).

**Interaction**
- `interaction.zoom_buttons` (`auto`, `map`, `header`, `hidden`), separate from *Locked view*. By default the buttons sit in the header on a phone so they no longer cover the plan ([Using the card](Using-the-card#zoom-and-pan)).

**Editor**
- **Copy** and **Paste** buttons on phones and tablets ([Editor guide](Editor-guide)).
- Hand tool on touch screens (H) to move the view without selecting anything.

**Furniture and floors**
- Pergola (louvres narrow as a linked cover opens) and garden shed in the *Outdoor* category ([Furniture](Furniture)).
- *Outdoor* floor in one click in the floor manager ([Floors](Floors)).

## 0.2.0 — 2026-10-09

Plans made with 0.1.0 work as they are. One change to know: **Save** now also leaves the editor (use **Apply** or Ctrl+S to keep editing).

**Light** ([Light](Light))
- Sun patches on the floor behind the windows that face the sun, cut by the shutters; soft sky light through every window, even in the shade; the moon from its real direction at night; lamp halos in the light's color that blend together.
- Clouds soften the direct sun, roof overhangs cut the high summer sun, weather effects stay outdoors, daylight goes into the next room through an open door or a glass wall.
- Sliders for the sky, bounced and direct light, their color temperature and how soft the sky light is, with a live preview.

**Floors**
- One plan per floor (`floors`), same scale on every floor. A small "elevator" at the top right of the plan switches floors (or tabs at the top, `floor_selector: tabs`). The card remembers the last floor viewed; `default_floor` wins when set. Plans without `floors` don't change.
- Summary chips and alerts count every floor; a dot on a floor button shows something open or in alert there; touching an item from another floor jumps to it.
- Stairs (`floor:` on a staircase): touch them to go to that floor.
- Roof windows (`skylight`): roof pitch and height, a sun patch that follows the sun, the moon at night, a linked blind.
- Side panels shared by the whole home or specific to a floor; *Replay the day* across floors; a demo with two levels.

**Openings**
- Several sensors on one opening (`contact` as a list): open as soon as one is.
- Glazed doors (full height or small top window), sill and height per window, roof overhang, shutter slats.

**Editor**
- No more side panel: a small toolbar next to the selection, then a tabbed edit dialog with a live preview, for every element.
- Ambience dialog with 6 tabs and a sample room (time of day, weather).
- Manage floors (add an empty floor, one with the outer walls, or a copy; rename, reorder, delete), undo across floors, copy and paste between floors (Ctrl+C / Ctrl+V).
- Background image to trace over, per floor (`background`): upload it from the editor, adjust opacity, position, rotation; **2-point calibration** to get the real scale, or align it with a wall. Images come from your Home Assistant only.
- Lock an element, **Apply** (Ctrl+S), named colors, badges shown only in their room view.

**Clean up the plan**
- Floor by floor. Optional checks: windows without an outside side, shutters linked to nothing, stairs leading to a missing floor, indoor windows that also have an outside side.

**Fixes**
- A window between two indoor rooms that also has an outside side is no longer lit twice; the editor's floating toolbar no longer covers the selection.

**Updating**: HACS shows 0.2.0 as a normal update (see [Installation](Installation)). If you tried the beta, you can turn the *Pre-release* switch off again.

## 0.1.0 — 2026-10-08

First public version.

- **Live floor plan**: rooms tinted by temperature, openings in red when open, shutters, lights, device badges, connected furniture, summary chips.
- **Room view**, **side panels and widgets** (about 65 ready-made), **cards** on every element.
- **Built-in editor** (admins): drawing tools, catalogue, workshops, groups and layers, *Clean up the plan*, YAML / JSON import and export, versions and drafts.
- **Ambience**: day and night, weather outdoors, traces, energy flows, people.
- **Replay the day**, alerts, animations, wall tablet mode, showcase and built-in demo.
- English and French, light and dark themes, phones and tablets. Everything stays in Home Assistant.
- **Security**: every plan is checked before being drawn, sensitive services are always confirmed, `confirm: true` and `protected: true` (see [Security](Security)).
