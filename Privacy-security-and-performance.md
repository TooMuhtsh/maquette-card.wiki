🇫🇷 [Version française](Privacy-security-and-performance-FR)

# Privacy, security and performance

What Maquette stores, what it sends, what it can do in your home, and what it costs.

## Where your plan lives

- The plan (rooms, walls, devices, widgets, settings) is stored **in the dashboard configuration** of Home Assistant,
  like any card, and saved with the frontend's `lovelace/config/save` call. Home Assistant requires an administrator
  for that.
- The JavaScript file contains no data about your home.
- The browser keeps a few things locally (`localStorage`, per plan `id`):

| Key | Content | When |
|---|---|---|
| `maquette-brouillon:<id>` | The unsaved editor draft (the whole plan) | While editing, removed when it equals the saved plan |
| `maquette-versions:<id>` | The last 5 saved versions, and the last 3 plans before clean-up | After a save or a clean-up |
| `maquette-calques:<id>` | Layers a viewer hid with the Layers button | When used |
| `maquette-rouvrir:<id>` (sessionStorage) | Selection and grid, to reopen the editor after a save | 30 seconds |

These copies stay in the browser in clear text, without expiry. Clear the site data of the browser to remove them (for
example on a shared or wall-mounted device). Do not put secrets such as codes in the `data` of room `actions`.

## Network

- The card makes **no request outside Home Assistant**: no CDN, no font, no analytics, no external API.
- It talks to Home Assistant through the frontend connection only:

| Call | Used for |
|---|---|
| `history/history_during_period` | Tile charts, room climate trends, replay |
| `recorder/statistic_during_period` | Periods tables |
| `search/related` | Automations, scenes and scripts of a room |
| `lovelace/config`, `lovelace/config/save` | Editor save |
| `/static/mdi/iconList.json` (from Home Assistant) | Icon search in the editor |

- A person's avatar is loaded from its `entity_picture` only when Home Assistant serves it (a path starting with `/`);
  otherwise the initials are shown. A card's *More info*
  button set to a URL opens it in a new tab.

## What the card can do in your home

Nothing happens without a tap. The services it can call are listed in
[Entities › Services Maquette can call](Entities#services-maquette-can-call): toggles, the buttons of `cover`, `lock`
and `thermostat` widgets, *Activate* buttons for scenes, scripts and buttons, and room `actions` (any `domain.service`
written by an administrator).

Sensitive services (unlock, open a garage door, disarm, run a script, any service not known as safe) always open a
confirmation dialog naming the real service and entities; `confirm: true` confirms the others too. See
[Security](Security).

## Who can do what

- Every user of the dashboard sees the plan and can use its buttons, toggles and widgets, as with any card.
- Only **administrators** see the editor; `editor: false` hides it for everybody.
- The demo (`demo: true`) never reaches your devices: services and history only touch the simulation, and more-info
  windows are disabled.

## Imported plans and templates

An imported plan or template is configuration: it can contain room buttons, widgets and links. **Only import plans from
people you trust.** Before anything is applied, the import shows what the plan can control, its links and the values
removed as invalid; a plan can never run code nor load anything from another site. See [Security › Import check](Security#import-check).

## Performance

- One file of about 745 KiB (about 230 KiB compressed; the minified file of the release), loaded once with the
  dashboard; it contains the card, the editor, both languages and the demo.
- The plan is drawn once, then each Home Assistant update only changes what depends on the entities of the plan.
- Animations are CSS and SVG, and pause while the card is off screen; weather and energy flows are redrawn only when
  their entity changes.
- History is read on demand: charts and trends per entity (cached 5 minutes), statistics (cached 5 minutes), and the
  replay (every entity of the plan over 1–72 hours, loaded when you open it). On a slow server, keep `replay.hours` low.
- On a low-power wall tablet: `animation_level: reduced`, and `show_furniture: false` if you do not need the furniture.
