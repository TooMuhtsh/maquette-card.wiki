🇫🇷 [Version française](Home-FR)

# Maquette

**A living floor plan for Home Assistant.**
Your home seen from above, live, drawn right in your dashboard: no floor-plan image, no external tool, no YAML (but
everything stays plain YAML if you want it).

![The demo apartment in the dark theme: tinted rooms, lights, open bay window, energy flows, side panels](images/plan-pc-dark.png)

**[Try it online](https://toomuhtsh.github.io/maquette-card/)** (nothing to install) · [Installation](Installation) ·
[Getting started](Getting-started) · [Changelog](Changelog)

## What it does

| | |
|---|---|
| **Live plan** | Rooms tinted by temperature, openings red when open, shutters at their real position, light halos in their room, power badges, connected furniture (charger, fridge, TV…). |
| **Room view** | Tap a room: it zooms in with its devices, openings, automatic and custom buttons, scenes and linked automations. |
| **Cards** | Openings, badges and furniture open their own card of widgets (shutter or gate control, charts, counters, EV…). |
| **Widgets** | 11 types and 65 ready-made widgets for the side panels and cards: live tariff, EV, gauge, thermostat, lock, day / week / month / year tables from HA statistics… |
| **Floors** | One plan per floor, stairs to the next one, alerts for the whole house. |
| **Ambience** | Optional: day and night, real weather outdoors, energy flows, people away in their real direction, and [light](Light): sun, sky and moon through the windows, colored lamp halos. |
| **Alerts and replay** | Full-plan alerts (smoke, leak, opening while nobody is home…) and a replay of the last 1–72 hours. |
| **Editor** | Admins only. Walls, rooms, openings, 48 furniture symbols and your own shapes, your Home Assistant areas in one click, layers, undo, widget library and sharing, *Clean up the plan*, YAML / JSON export. |
| **Security** | Sensitive actions (unlock, open a garage, disarm, run a script…) always confirmed in a dialog naming the real service; imports checked first. See [Security](Security). |
| **Everywhere** | Seven [themes](Themes-and-languages#themes), light and dark, desktop and phone, English and French. |

| Room view | Card on tap | Editor | Phone |
|---|---|---|---|
| ![Room view](images/room-view-pc-dark.png) | ![EV charger card](images/card-ev-pc-light.png) | ![Editor](images/editor-pc-dark.png) | ![Phone, light theme](images/plan-phone-light.png) |

## What's new in 0.4.0

- **[Themes](Themes-and-languages#themes)**: seven themes (`theme:`). `ha`, the **new default**, blends in like a
  classic Lovelace card; `material` keeps the previous look; plus `ocean`, `slate`, `sand`, `forest`, `night`.
  Touch-ups, public `--maquette-*` CSS variables and checked custom CSS, under ⚙ Settings › Appearance.
- **Icons from the unit**: in the editor, a sensor without a device class (template, MQTT…) gets an icon from its unit
  (W, kWh, °C, lx, ppm, V, A) instead of a thermometer.
- **[Lighter at rest](Privacy-security-and-performance#performance)**, mostly on phones: only the widgets whose content
  changed are rebuilt. Nothing changes on screen.
- **[Plan buttons](Using-the-card#zoom-and-pan)**: with a mouse, they fade out 5 s after the pointer leaves the plan;
  + and − keep fixed places.
- **[Cards](Using-the-card#cards)**: widgets side by side have the same height.
- **[New version notice](Reference#new-version-notice)**: with HACS, administrators are told when a newer Maquette is
  out (**Update** through HACS, or **See on GitHub**). ⚙ *Settings › About* gathers the version and project links.
- **Fixes**: thermostat presets translated, badges near the edge or on small furniture no longer clipped or hidden,
  and more (see the [Changelog](Changelog)).

![The seven themes on the demo widgets, light (left) and dark (right); night is always dark](images/themes-pc.png)

Earlier versions: 0.3.0 (separate editor file, widget library, sharing, versions in your HA account), 0.2.x (light,
floors, floating toolbar). Details in the [Changelog](Changelog). In the pages, features are marked *New in 0.2.0*,
*New in 0.3.0* or *New in 0.4.0*.

## Start here

1. [Installation](Installation): HACS or manual, requirements.
2. [Getting started](Getting-started): your first plan, step by step.
3. [Editor guide](Editor-guide): every tool, shortcut and dialog.

## Find your way

- **Drawing**: [Drawing the plan](Drawing-the-plan) · [Furniture](Furniture) · [Clean up the plan](Clean-up-the-plan)
- **Home Assistant**: [Entities](Entities) (what each domain does on the plan) · [Widgets](Widgets) (panels and cards)
- **Using the card**: [Using the card](Using-the-card) (room view, cards, panels, wall tablet) ·
  [Summary chips and alerts](Summary-chips-and-alerts) · [Ambience](Ambience) · [Light](Light) ·
  [Replay and showcase](Replay-and-showcase) · [Themes and languages](Themes-and-languages)
- **Practical**: [Recipes](Recipes) · [Troubleshooting and FAQ](Troubleshooting-and-FAQ) · [Security](Security) ·
  [Privacy, security and performance](Privacy-security-and-performance)
- **Reference**: [Configuration reference](Reference) (every key, value and default) · 🇫🇷 [Référence](Reference-FR)

## Try it without touching your home

Add the **Maquette — demo** card (or dashboard): a simulated apartment where everything works and nothing is ever sent
to your devices ([Getting started › The demo](Getting-started#the-demo)). Or open the
**[online demo](https://toomuhtsh.github.io/maquette-card/)**, without Home Assistant.

## About this wiki

This wiki documents version 0.4.0 (the installed version is shown at the top of ⚙ Settings). Screenshots come from the
demo apartment, in English. Configuration keys are English; the interface follows your Home Assistant profile
language (English or French).

Maquette is developed with [Claude Code](https://claude.com/claude-code) under the author's direction (see the README).
License: MIT.
