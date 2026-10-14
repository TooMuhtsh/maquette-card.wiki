🇫🇷 [Version française](Furniture-FR)

# Furniture

Top-view symbols drawn under the walls, openings and badges: 48 in the catalogue, plus your own shapes. A piece of
furniture can stay a drawing, or become **connected** to a device: it lights up when the device is active, shows its
power and opens its own card.

- [Placing furniture](#placing-furniture)
- [The catalogue](#the-catalogue)
- [Connected furniture](#connected-furniture)
- [Custom furniture](#custom-furniture)

## Placing furniture

*Add › Furniture*, then click (or drag) on the plan. A piece snaps to the grid and sticks to the inside of horizontal and
vertical walls (Alt: free). In its edit dialog: **Type**, **Width / Depth** (or diameter for round pieces), **Chairs** for
tables, rotation (−15°, −90°, +90°, +15°, or an angle) and **Mirror**. Furniture inside a room follows the room when it
is moved or resized.

```yaml
furniture:
  - type: double_bed
    pos: [420, 160]          # centre (cm)
    size: [160, 200]         # width × depth before rotation; default = catalogue size; a single number = a square
    rotation: 90             # degrees, clockwise
  - type: corner_sofa
    pos: [150, 300]
    mirror: true
  - type: round_table
    pos: [380, 330]
    chairs: 5                # tables only, 0–12
  - type: area               # a dashed named area
    pos: [120, 80]
    size: [220, 140]
    name: Reading corner
```

Plain furniture never catches clicks in the view: a tap goes to the room underneath. Rugs and named areas are drawn
below the other furniture (`level: -1`). `show_furniture: false` hides all furniture, `desktop` shows it only on wide
screens (⚙ *Settings › Display*).

![The furniture catalogue](images/add-furniture-pc-dark.png)

## The catalogue

Default size in cm (width × depth). The colour is the default accent of a connected piece of that type.

| Category | `type` | Name | Size | Notes |
|---|---|---|---|---|
| Living room | `sofa` | Sofa | 200 × 90 | |
| | `corner_sofa` | Corner sofa | 250 × 200 | |
| | `armchair` | Armchair | 80 × 80 | |
| | `coffee_table` | Coffee table | 100 × 60 | |
| | `tv_unit` | TV unit | 160 × 45 | violet `#7e57c2` |
| | `shelf` | Shelf | 100 × 35 | |
| | `rug` | Rug | 200 × 140 | level −1 |
| | `plant` | Plant | 45 × 45 | |
| | `fireplace` | Fireplace / stove | 100 × 50 | |
| Dining | `square_table` | Square table | 90 × 90 | 4 chairs |
| | `rect_table` | Rectangular table | 160 × 90 | 6 chairs |
| | `round_table` | Round table | 110 × 110 | 4 chairs, round |
| | `chair` | Chair | 45 × 45 | |
| Kitchen | `counter` | Worktop | 240 × 60 | |
| | `sink` | Sink | 100 × 60 | |
| | `hob` | Hob | 60 × 60 | orange `#ff7043` |
| | `fridge` | Fridge | 60 × 65 | cyan `#29b6f6` |
| | `washing_machine` | Washing machine | 60 × 60 | blue `#42a5f5` |
| | `dishwasher` | Dishwasher | 60 × 60 | blue `#42a5f5` |
| Bedroom and office | `single_bed` | Single bed | 90 × 190 | |
| | `double_bed` | Double bed | 160 × 200 | |
| | `crib` | Cot | 60 × 120 | |
| | `wardrobe` | Wardrobe | 120 × 60 | |
| | `dresser` | Chest of drawers | 100 × 50 | |
| | `desk` | Desk | 140 × 70 | orange `#fb8c00` |
| | `nightstand` | Bedside table | 45 × 40 | |
| Bathroom | `shower` | Shower | 90 × 90 | |
| | `bathtub` | Bathtub | 170 × 75 | |
| | `washbasin` | Washbasin | 60 × 45 | |
| | `toilet` | Toilet | 40 × 65 | |
| Utilities | `boiler` | Boiler | 45 × 35 | red `#ef5350` |
| | `water_heater` | Water heater | 55 × 55 | round, red |
| | `radiator` | Radiator | 80 × 12 | red |
| | `electrical_panel` | Electrical panel | 50 × 15 | yellow `#fbc02d`; source of the [energy flows](Ambience#energy-flows) |
| | `router` | Router / NAS | 35 × 25 | teal `#26a69a` |
| | `ev_charger` | EV charger | 30 × 20 | green `#43a047` |
| | `heat_pump` | Heat pump / AC (outdoor unit) | 90 × 35 | cyan `#26c6da` |
| Shapes and areas | `area` | Named area | 300 × 200 | dashed, its `name` drawn on the plan; level −1 |
| | `rect` | Rectangle | 100 × 60 | |
| | `circle` | Circle | 60 × 60 | round |
| | `stairs` | Stairs | 90 × 280 | `floor` makes it lead to another floor, see [Floors](Floors) |
| | `skylight` | Roof window | 78 × 118 | sun patch on the floor, see [Floors › Roof windows](Floors#roof-windows) |
| Outdoor | `car` | Car | 178 × 406 | green `#43a047` |
| | `bike` | Bike | 60 × 180 | |
| | `tree` | Tree / shrub | 200 × 200 | round |
| | `pool` | Pool | 800 × 400 | |
| | `pergola` | Pergola | 400 × 300 | louvres follow a linked `cover` |
| | `shed` | Garden shed | 250 × 200 | two-sided roof, seen from above |

*New in 0.2.1.* The **pergola** (posts and louvres) is bioclimatic when linked to a `cover`: the louvres narrow as it opens (`current_tilt_position`, otherwise `current_position`). The **garden shed** is drawn with its roof seen from above. Both are in the *Outdoor* category.

Round pieces have no mirror. An unknown `type` is drawn as a rectangle.

## Connected furniture

Give a piece an `entity`, a `value` or a `card` and it becomes connected. Same keys and meaning as
[device badges](Entities#badges):

```yaml
furniture:
  - type: ev_charger
    pos: [470, -150]
    name: Charger
    entity: switch.charger                 # state → active look; on / off switch in its card
    value: sensor.charger_power            # value badge on the furniture
    active: sensor.charger_power           # what "active" is based on (default: entity)…
    threshold: 50                          # …above this value
    protected: false                       # true: never an "off" switch in its card
    card:
      title: EV charging
      widgets:
        - {type: ev, title: Car, battery: sensor.ev_battery, power: sensor.charger_power, plugged: binary_sensor.ev_plugged}
        - {type: entities, title: Charger, entities: [sensor.charger_energy_today, sensor.charger_voltage]}
```

| What | How it shows |
|---|---|
| At rest | Tinted with its colour (`color`, else the type colour, else the theme accent); `tint: false` = coloured only when active |
| Active | Brighter tint and an accent outline; optional animation (`animation`, e.g. `{type: wave, shape: outline}`) |
| Unavailable | Dashed outline |
| `value` | A badge with the value (unit from HA, or `unit`, `decimals`); hidden only when the piece is smaller than 24 px both ways on screen (a thin piece such as a radiator or an electrical panel keeps it while it is longer than 24 px). On a thermostat (`climate`) without `attribute` or `value`, it shows the target temperature (*new in 0.3.0*) |
| Tap | `tap: card` (default with a `card`), `more_info` (default with an entity or value), `none` |

Only connected furniture is clickable in the view, through a centred target of at least 44 × 44 px; keyboard and screen
readers get its name, state and value.

**In the editor**, the *Connected* section of the furniture's edit dialog sets the entity, the value, the colour, *Always
tinted*, the tap behaviour, *Protected* and the advanced keys (`active`, `active_attribute`, `threshold`, unit,
decimals). Then:

- **Fill from device**: proposes a card built from the other entities of the same Home Assistant device, by furniture
  type (EV charger: power chart, energy and cost, voltage, temperature, alerts; electrical panel: power gauge up to the
  subscribed power, voltage, current, energy, tariff and Tempo colours; boiler: heating; TV: media; anything else:
  consumption). It may also propose the badge value and "active above 5 W" (50 W for a charger). Nothing is written before
  you confirm the preview.
- **Merge with "…"**: when a badge of the same entity is less than 1.5 m away, its value, active and colour settings
  move to the furniture and the badge is removed (undo available).

![A connected EV charger selected in the editor](images/editor-furniture-pc-dark.png)

## Custom furniture

`type: custom` draws its own `shape`: a list of primitives drawn in order (the last on top), in **% of `size`** from the
top-left corner, so the piece can be resized.

```yaml
furniture:
  - type: custom
    pos: [250, 200]
    size: [180, 120]
    name: Corner bench
    color: "#188038"
    shape:
      - {kind: polygon, points: [[0, 0], [100, 0], [100, 40], [40, 40], [40, 100], [0, 100]]}
      - {kind: rounded_rect, x: 60, y: 60, w: 30, h: 30, radius: 8, style: dashed}
      - {kind: line, points: [[0, 50], [100, 50]]}
```

| Key | Values |
|---|---|
| `kind` | `rect`, `rounded_rect`, `ellipse`, `line`, `polygon`; at most 40 shapes, unknown kinds dropped |
| `x`, `y` | top-left corner in %, −50 to 150 (rectangles and ellipses) |
| `w`, `h` | width and depth in %, 0 to 200 |
| `radius` | corner radius in cm (`rounded_rect`), 0–500, at most half the smaller side, default 8 |
| `points` | `[[x, y], …]` in %, 2–24 points for a line, 3–24 for a polygon |
| `style` | `filled` (default), `outline`, `dashed` |

`color` must be `#rgb`…`#rrggbbaa`, a colour name or `var(--…)`. A connected custom piece keeps the accent and active
look. Draw it with [Create furniture](Editor-guide#create-furniture): the workshop writes these values for you (rounded to
two decimals so that 1 cm stays 1 cm on large pieces). Saved to *My templates*, a custom piece appears in its catalogue
category (`category`, `keywords`).

![Create furniture: selecting, dragging and resizing shapes in the preview](images/furniture-shapes.gif)
