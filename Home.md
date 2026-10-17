🇫🇷 [Version française](Home-FR)

# Maquette

**A living floor plan for Home Assistant.**

Maquette is a Lovelace custom card (`custom:maquette-card`) that shows your home from above, live: lights glowing in
their rooms, open windows in red, shutters at their real position, every room tinted by its temperature, power flowing
to the devices that use it. You draw the plan right inside your dashboard with a built-in editor: no floor-plan image to
prepare, no external tool, no YAML to write (but everything is plain YAML if you want it).

![The demo apartment in the dark theme: tinted rooms, lights, open bay window, energy flows, side panels](images/plan-pc-dark.png)

- [Changelog](Changelog): what changed in each version.
- [Online demo](https://toomuhtsh.github.io/maquette-card/): the demo apartment in your browser, nothing to install.

## What it does

| | |
|---|---|
| **Live plan** | Rooms tinted by temperature, openings red when open, shutters drawn by position, light halos clipped to their room, power badges, connected furniture (charger, fridge, TV…). |
| **Room view** | Tap a room: it zooms in with its devices, openings, automatic buttons, your own buttons, scenes and linked automations. |
| **Cards** | Any opening, badge or piece of furniture can open its own card made of widgets (shutter or gate control, charts, counters, EV…). |
| **Side panels** | 11 widget types and 65 ready-made widgets: live tariff, EV, gauge, chart tile, thermostat, lock, room climate, day / week / month / year tables from HA statistics… |
| **Ambience** | Optional: day and night from `sun.sun`, real weather on outdoor areas, fading traces of what just changed, energy flows, people at home or away in their real direction, and [light](Light): sun and sky through the windows, moon, colored lamp halos. |
| **Alerts and replay** | Full-plan alerts (smoke, leak, opening while nobody is home…) and a replay of the last hours of the whole plan. |
| **Editor** | Walls, rooms, openings, 48 furniture symbols and your own, floating toolbar and edit dialogs with a live preview, layers, groups, snapping, undo, templates, Home Assistant area import, *Clean up the plan*, YAML / JSON export and import. Admins only. |
| **Security** | Sensitive actions (unlock, open a garage, disarm, run a script…) always confirmed in a dialog naming the real service; imports checked before they apply. See [Security](Security). |
| **Everywhere** | Material Design 3 on top of your HA theme or one of seven [themes](Themes-and-languages#themes), light and dark, desktop and phone, English and French. |

| Room view | Card on tap | Editor | Phone |
|---|---|---|---|
| ![Room view](images/room-view-pc-dark.png) | ![EV charger card](images/card-ev-pc-light.png) | ![Editor](images/editor-pc-dark.png) | ![Phone, light theme](images/plan-phone-light.png) |

## What's new in 0.4.0

| | |
|---|---|
| **[Themes and CSS](Themes-and-languages#themes)** | Seven themes (`theme:`): `ha` (the **new default**, blends in like a classic Lovelace card), `material` (the look so far), and `ocean`, `slate`, `sand`, `forest`, `night`. Touch-ups on top of a theme, public `--maquette-*` CSS variables (from a Home Assistant theme, card-mod or the card), and a custom CSS checked before it applies. Editor: ⚙ Settings › Appearance. |
| **Icons from the unit** | In the editor, a sensor without a device class (template, MQTT…) gets an icon from its unit (W, kWh, °C, lx, ppm, V, A) instead of a thermometer. |
| **[Lighter at rest](Privacy-security-and-performance#performance)** | Mostly on phones: on a Home Assistant update only the widgets whose content changed are rebuilt, and statistics and history replies redraw them once. Nothing changes on screen. |
| **[Plan buttons](Using-the-card#zoom-and-pan)** | With a mouse, the plan buttons fade out 5 s after the pointer leaves the plan and come back when it returns. + and − keep fixed places. |
| **[Cards](Using-the-card#cards)** | Widgets side by side in a card have the same height, title at the top left, content centered. |
| **[New version notice](Reference#new-version-notice)** | With HACS, administrators get a small window when a newer Maquette is out: the start of the release notes, **Update** (through HACS) or **See on GitHub**. ⚙ *Settings › About* gathers the version and the project links. |
| **Fixes** | Thermostat presets and actions translated, badges near the edge of the plan no longer clipped, badges on small furniture compacted instead of hidden, alert banner without the repeated name, editor margin sized to the plan. |

![The seven themes, light and dark](images/themes-pc.png)

Try it in your browser, nothing to install: **[online demo](https://toomuhtsh.github.io/maquette-card/)**.

## What's new in 0.3.0

| | |
|---|---|
| **[Speed](Privacy-security-and-performance#performance)** | The editor is a separate file, loaded only when you open it: the card is about a third of its former size. An idle plan barely uses the CPU any more (flow dots at 10 steps per second, rain and snow on the compositor, page hidden = paused). New `effects` setting: `light` on phones and tablets by default. |
| **[Widget library](Editor-guide#widget-library)** | Every widget template in one window, with a real preview; linked copies (`template`) updated in one click. |
| **[Sharing](Editor-guide#share-and-import-a-share)** | Share templates, widgets and objects as YAML or a compact code (`MAQ1:`), your entities replaced by placeholders; the import shows everything and asks before applying. |
| **[Clean up the plan](Clean-up-the-plan#missing-entities)** | *Missing entities*: where each one is used, replaced everywhere in one step. |
| **[Versions](Editor-guide#undo-drafts-saving-and-versions)** | Saved versions follow your Home Assistant account, on every device. |
| **[Security](Security)** | A `switch.*` given to an element asks whether every tap must be confirmed; ignored items are listed before saving; coordinates bounded to ± 1 km. |
| **[Background image](Floors#background-image)** | Room floors are see-through over the image (`background.room_opacity`, 60 % by default); the temperature colours stay. |
| **[Editor](Editor-guide#on-a-phone-or-tablet)** | On a phone the zoom buttons sit in the card header, not on the plan. |

## What's new in 0.2.1 and 0.2.2

| | |
|---|---|
| **[Light](Light)** | Lamp halos and window light spread over rooms that are open onto each other (shared edge with no wall or opening), and still stop at walls. `room: false` gives a free halo. |
| **[Zoom buttons](Using-the-card#zoom-and-pan)** | `interaction.zoom_buttons`: on the map, in the header or hidden; in the header by default on a phone. |
| **[Editor](Editor-guide)** | Copy / Paste buttons on phones and tablets; Select and Hand share one button (V / H); Space + drag works after a click on a zoom button. |
| **[Furniture](Furniture) and [Floors](Floors)** | Pergola with louvres driven by a cover, garden shed, and an *Outdoor* floor in one click. |

## What's new in 0.2.0

| | |
|---|---|
| **[Light](Light)** | Sun through the windows, sky light in a soft beam (`sky_diffusion`), bounced light, light between rooms through open doors and glass walls, moon from its real position and phase, colored lamp halos that blend; strengths and color temperatures; clouds grade the sun, weather no longer painted indoors. |
| **Floors** | One plan per floor with an elevator-style selector, stairs that lead to another floor, chips and alerts for the whole house, roof windows (`skylight`), a background image to trace over with 2-point calibration. See [Floors](Floors). |
| **[Openings](Drawing-the-plan#openings)** | Several sensors on one opening (`contact` as a list), `bay`; for the light: `sill` / `height`, glazed doors (`glazed`), roof overhangs, shutter slats. |
| **[Editor](Editor-guide#floating-toolbar-and-edit-dialogs)** | No more side panel: floating toolbar, then a tabbed edit dialog with a live preview for every element; multiple selection; *Layers* and *Ambience* as dialogs (6 tabs, sample room); lock, **Apply** (Ctrl+S), named colors, badges only in their room view. |
| **[Clean up the plan](Clean-up-the-plan)** | Optional checks: outside side of windows, shutters linked to nothing. |

| Day light | Edit dialog |
|---|---|
| ![Daylight in the demo apartment](images/light-day-pc-dark.png) | ![Edit dialog of a room](images/editor-room-dialog-pc-dark.png) |

New pages and sections are marked *New in 0.2.0*; what came after 0.2.2 is marked *New in 0.3.0*, and what came after 0.3.1 *New in 0.4.0*.

## Start here

1. [Installation](Installation): HACS or manual, requirements.
2. [Getting started](Getting-started): your first plan, step by step.
3. [Editor guide](Editor-guide): every tool, shortcut and dialog.

## Find your way

- **Drawing**: [Drawing the plan](Drawing-the-plan) (rooms, walls, openings, texts, layers) · [Furniture](Furniture)
- **Connecting Home Assistant**: [Entities](Entities) (what each domain does on the plan) · [Widgets](Widgets) (panels and cards)
- **Using the card**: [Using the card](Using-the-card) (room view, cards, panels, wall tablet) ·
  [Summary chips and alerts](Summary-chips-and-alerts) · [Ambience](Ambience) · [Light](Light) · [Replay and showcase](Replay-and-showcase) ·
  [Themes and languages](Themes-and-languages)
- **Practical**: [Recipes](Recipes) · [Troubleshooting and FAQ](Troubleshooting-and-FAQ) · [Security](Security) ·
  [Privacy, security and performance](Privacy-security-and-performance)
- **Reference**: [Configuration reference](Reference) (every key, value and default) · 🇫🇷 [Référence](Reference-FR)

## Try it without touching your home

Add the **Maquette — demo** card (or the **Maquette — demo** dashboard): a simulated apartment where everything works
and nothing is ever sent to your devices. See [Getting started › The demo](Getting-started#the-demo).

Or open the **[online demo](https://toomuhtsh.github.io/maquette-card/)**: the same apartment in your browser, without Home Assistant.

## About this wiki

This wiki documents version 0.4.0. Screenshots come from the demo apartment, in English. Configuration keys are
English; the card interface follows your Home Assistant profile language (English or French). Changes between versions
are listed in [CHANGELOG.md](https://github.com/TooMuhtsh/maquette-card/blob/main/CHANGELOG.md). The installed version
is shown at the top of ⚙ Settings in the editor.

Maquette is developed with [Claude Code](https://claude.com/claude-code) under the author's direction (see the README).
License: MIT.
