🇫🇷 [Version française](Troubleshooting-and-FAQ-FR)

# Troubleshooting and FAQ

- [Installation and loading](#installation-and-loading)
- [Editor](#editor)
- [Display](#display)
- [Entities and widgets](#entities-and-widgets)
- [Configuration](#configuration)
- [Questions](#questions)

## Installation and loading

### "Custom element doesn't exist: maquette-card"
The resource is not loaded. Check *Settings › Dashboards › ⋮ › Resources* (`/local/maquette-card.js`, type
**JavaScript module**), then reload the page with the cache cleared (Ctrl+F5, or close and reopen the companion app).

### The card looks old after an update
The browser still has the previous file. Reload without cache; for a manual install, change the resource URL
(`?v=2`). ⚙ Settings (top of the dialog) and the console banner show the version actually loaded.

### "Editor not found" or "maquette-editeur.js does not match the card" *(0.3.0)*
Since 0.3.0 the editor is a second file, `maquette-editeur.js`, loaded the first time you open it. HACS installs both. With a manual install, copy `maquette-editeur.js` into the same folder as `maquette-card.js` (only `maquette-card.js` is added as a resource), from the same release, then reload the page without cache. The card itself keeps working without it; only editing is unavailable.

### Which Home Assistant version?
2023.9 or later, as declared to HACS (the card uses Home Assistant's state formatting, `hass.formatEntityState`). Valves
(`valve.*` in a cover widget) need 2024.1, where the domain appeared. The card also relies
on the entity, device and area registries and on Home Assistant's state formatting. Browsers: Chrome / Edge 111+,
Safari 16.4+, Firefox 121+.

### The "Maquette" dashboards are not in *Add dashboard*
Older Home Assistant versions do not list custom dashboard strategies. Add the card to any dashboard instead (*Add
card › Maquette*), preferably in a view of type **Panel**.

## Editor

### I don't see the Edit plan button
It is shown only to **administrators**, not in the card picker preview, not while the dashboard itself is in edit mode
(click **Done**), and not when `editor: false` is set. To get it back, open the card in the code editor and remove
`editor: false`.

### "Plan changed elsewhere" when saving
The dashboard card changed since you opened the editor (another browser, another tab, the YAML editor). Choose **Export
my plan** to keep a copy, then **Overwrite with my plan** or **Cancel**.

### Saving fails on a YAML dashboard
Dashboards in YAML mode cannot be written by the frontend. Use *Export / import*, copy the YAML and paste it into your
dashboard file.

### I lost my changes
- Not saved: reopen the editor in the same browser, a draft is offered (**Resume**).
- Saved, then regretted: *Export / import › Versions of this account* (the last five). *New in 0.3.0*: they are kept in your Home Assistant account, so they follow you from one device to another; each user has their own.
- After a clean-up: [Plans before clean-up](Clean-up-the-plan#undo-three-ways).

### "n elements without valid coordinates are ignored"
Some rooms have fewer than three valid points, or some walls, openings, badges or texts have no valid coordinates (often after hand-editing the YAML), or lie more than 1 km (100,000 cm) from the origin. *New in 0.3.0*: when you save, the editor lists what the card ignores (items, invalid or unknown values, unknown keys: what, where, why) and you choose **Remove them** or **Keep them as they are** (copied unchanged, still ignored on display). Before, they were dropped silently.

### My import is refused
The text must be a Maquette plan (`type: custom:maquette-card`), with lists where lists are expected. Plans written with
the former French keys (`pieces`, `murs`…) from development versions are refused: convert them to the English keys
first ([CHANGELOG › Former French keys](https://github.com/TooMuhtsh/maquette-card/blob/main/CHANGELOG.md#former-french-keys)).

### Openings are not linked to my sensors when I draw them
They are looked up in the room the opening borders: give the room its Home Assistant `area` (or name it like the area).
Entities already on the plan are skipped. Use the suggestions of the opening's edit dialog (*Sensors* tab), or pick the entity by hand.

### Where is the side panel? *(0.2.0)*
It is gone. Click an element: a small floating toolbar appears next to it; *Edit*, a double-click or Enter opens its
edit dialog with a live preview. *Layers* and *Ambience and animations* are dialogs too. See
[Editor guide › Floating toolbar and edit dialogs](Editor-guide#floating-toolbar-and-edit-dialogs).

### Save closes the editor *(0.2.0)*
Yes: **Save** saves and leaves. To save and keep editing, use **Apply** (Ctrl+S).

### An element no longer moves with the mouse
It is locked (`locked: true`, padlock in its floating toolbar), or its layer is locked in *Layers*. A click on a locked
element goes to what lies underneath: select it from *Layers › Plan elements*.

## Display

### The plan is tiny, or there is a lot of empty space
Use a **Panel** view; check `margin`; very large `furniture` or `texts` far from the rooms extend the frame.

### The zoom buttons have disappeared
With a mouse, they appear when the pointer is over the plan. `interaction.lock_view: true` hides them, and so does `interaction.zoom_buttons: hidden`. On a phone they sit in the header by default (0.2.1), and in the editor too (*0.3.0*). On an empty plan they do not appear on hover.

### A room is not coloured
It has no `temperature`, it is `outside: true` or a sub-area, or `temperature_tint: false` is set. Check that the sensor
state is a number (or use `temperature_attribute`).

### An opening stays grey and dashed
Its contact is `unavailable` or `unknown`.

### A badge never lights up
Check the [active rule](Entities#the-active-rule): without `threshold`, only `on`, `open`, `playing`, `heating`… count.
For a thermostat use `active_attribute: hvac_action`, for a plug `active: <power sensor>` with `threshold`.

### The weather doesn't show
It is painted only on rooms with `outside: true`, never over indoor rooms. The editor's Ambience dialog warns when there
are none.

### The ambience doesn't show in the editor
It is drawn in the editor only while the *Ambience and animations* dialog is open.

### No sun or daylight in a room *(0.2.0)*
Daylight only comes through `window` openings and glazed doors (`glazed`) that have an `outside` side; check
`ambience.north`, then the shutter (closed = no sun) and the weather (`cloud_coverage` 90 % or more, rain, fog or snow =
no direct sun). *Clean up the plan* can set the missing `outside` sides. See [Light](Light#tips).

### The light is too strong, too pale or too sharp
Set `light.sky`, `light.bounce` and `light.sun` (0 to 2), and `light.sky_diffusion` (0.6 by default; higher = softer
beam), or use the sliders of *Ambience and animations › Light* with the sample room. `light: false` turns it off.

### People are not at the right place when away
Their direction comes from their `latitude` / `longitude` and the Home Assistant home location; check `ambience.north`
(the direction of north on your drawing).

### Animations are too much / do not play
`animation_level: reduced` or `none`; the system "reduce motion" setting also stops loops. Animations pause when the
card is off screen or the page is hidden.

### The window light has no blur, or the clouds do not move (wall tablet) *(0.3.0)*
`effects: auto` (the default) switches to `light` on a touch screen: sun patches with sharp edges, a sky glow made of gradients, still clouds and fog. For the full look, set `effects: full` (⚙ Settings › Interaction › Animations › Effects). See [Ambience › Effects](Ambience#effects).

### The background image hides the rooms *(0.3.0)*
Update to 0.3.0: room floors are see-through over the image (`background.room_opacity`, 0.6 by default; *Layers › Background image › Room floors*), and the temperature tint stays. Lower the value to see more of the image, `1` keeps opaque floors. Viewers only get the image with `show: always`.

## Entities and widgets

### A scene or script row in a card has no button
Inside a card, rows show values only (no toggles, no *Activate* button). Put scenes, scripts and buttons in a side panel
or a room's panel, or use room `actions`.

### A dialog asks me to confirm
The service is sensitive (unlock, open a garage door, disarm, run a script…) or the element has `confirm: true`. The
dialog names the real service and entities; see [Security](Security).

### The EV widget never says "Charging"
`power` is converted to watts from its unit (W, kW or MW; no unit = W) and compared with `threshold` (50 W by default).
Check that the sensor has a unit and that `threshold` is in watts.

### The periods table shows dashes
`stat` needs an entity with long-term statistics (a `state_class` of `total` or `total_increasing`). Otherwise use four
entities (`day`, `week`, `month`, `year`).

### My lock asks for a code
The `lock` widget never sends a code: operate it from its more-info.

### An entity is "not found" or never updates *(0.3.0)*
*Clean up the plan* shows **Missing entities (N)** for entities of the plan that no longer exist in Home Assistant, with where each one is used, and replaces one everywhere in a single undo step. See [Clean up the plan](Clean-up-the-plan#missing-entities).

### Unknown key warnings in the browser console
`maquette-card : unknown key « … » (ignored)`: a typo or a key that does not exist. The [Reference](Reference) lists
every key.

## Configuration

### Can I edit the YAML by hand?
Yes: open the card in the dashboard's code editor, or use *Export / import*. Coordinates are in cm, `y` downwards.

### Several floors?
Use `floors` (*0.2.0*): one plan per floor in a single card, with a floor selector. See [Floors](Floors).

### Does Maquette create entities, helpers or automations?
No. It only reads your entities and calls the services described in [Entities](Entities#services-maquette-can-call).

## Questions

### Does it work without internet?
Yes. The card makes no request outside your Home Assistant (see [Privacy](Privacy-security-and-performance)).

### Can I use a background image (a scanned plan)?
Yes, since 0.2.0: *Layers › Background image*, per floor, with 2-point calibration. See [Floors › Background image](Floors#background-image). Trace the rooms over it; [Clean up the plan](Clean-up-the-plan) helps when the drawing is a bit off ("Round to 5 cm" is offered for traced plans).

### Where are bugs and ideas reported?
In the [issues](https://github.com/TooMuhtsh/maquette-card/issues) of the repository.
