🇫🇷 [Version française](Summary-chips-and-alerts-FR)

# Summary chips and alerts

- [Summary chips](#summary-chips): the row of values above the plan
- [Full-plan alerts](#full-plan-alerts): the plan lights up when something is wrong

## Summary chips

![Summary chips above the plan](images/plan-pc-light.png)

Without `summary`, four chips are shown: open openings, lights on, shutters down, indoor temperature. A list chooses,
orders and extends them; `summary: false` (or `[]`) removes them.

| `type` | Shows | Counts |
|---|---|---|
| `openings` | "1 open: Living room bay window" (red), or "All closed" | Openings whose `contact` (else `entity`) is `on` / `open`; a bay counts once |
| `lights` | "2 lights" | Light **badges** that are active (hidden ones included) |
| `shutters` | "1 shutter down" | Opening shutters below 50 % |
| `temperature` | "22.2 °C inside" | Mean of the rooms' temperatures, outdoor rooms and sub-areas excluded |
| `entity` | `<value> <name>` of any entity | |

```yaml
summary:
  - type: openings
  - type: lights
    show: home                  # only when somebody is home
  - type: temperature
    icon: mdi:thermometer
  - type: entity
    entity: sensor.ev_battery
    name: battery               # text after the value; "" = value only
    unit: "%"
    decimals: 0
    alert_above: 90             # red above this value…
    alert_state: "unavailable"  # …or when the state equals this
    hide_if: "unknown"          # hidden for this state (and while the entity is missing)
    new_line: true              # starts a new line
  - type: entity
    entity: binary_sensor.washer_running
    name: washer running
    hide_if: "off"
    below: true                 # stacked under the previous chip
```

- `show: away` shows the chip only when nobody is home, `show: home` only when somebody is. Presence comes from the
  chip's `presence`, else the card's `presence` (⚙ *Settings › Features › Default presence*), else `zone.home`: a
  number > 0, or `home` / `on`, means somebody is home.
- A tap on an `entity` chip opens its more-info. A tap on an `openings`, `lights`, `shutters` or `temperature` chip lists the items behind it (open openings, lights on, shutters down, room temperatures); tap one to zoom on it, then it behaves as a normal tap.
- With several [floors](Floors), these chips and the `type: openings` alerts count the whole house (an entity placed on two floors counts once). The list is grouped by floor, and a tap on an item of another floor switches to that floor. A dot on a floor button shows an alert (red) or an open window or door (amber) there; the alert banner names the floor of an item that is not on screen.
- In the editor, click a chip, then *Edit* in its floating toolbar (preview: the chip itself); **+ Chip** adds one (each built-in type once, entity chips as many as you
  like), and drag a chip next to another, under it (stack) or below all of them (new line).
- Tablet mode hides the chips unless `tablet.summary: true`.

![A chip selected in the editor](images/editor-chip-pc-dark.png)

## Full-plan alerts

Rules that light up the whole plan while they hold: a pulsing veil around the plan, a banner, and the elements concerned
circled by a wave. Never while editing.

![Smoke alert: veil, banner and the detector circled](images/alert-pc-dark.png)

```yaml
alerts:
  - name: Smoke detected
    entities: [binary_sensor.smoke_kitchen, binary_sensor.smoke_hall]   # any one active fires it
    level: critical             # critical (red, default) | warning (amber) | info (accent, no pulse)
    icon: mdi:smoke-detector
  - name: Opening while nobody is home
    type: openings              # every opening of the plan (contact, else entity)
    when_away: true             # only when nobody is home
  - {name: Freezer too warm, entity: sensor.freezer_temperature, above: -12, level: warning}
  - {name: Cellar too cold, entity: sensor.cellar_temperature, below: 5, level: info, enabled: false}
  - {name: Alarm, entity: alarm_control_panel.home, state: triggered}
```

- **Active when**: `above` (strictly greater), else `below`, else `state` (equal), else the state is `on`, `open`,
  `triggered` or `detected`.
- **Level**: the highest active level sets the veil; with several alerts the banner adds "· 2 other alerts".
- **Banner**: icon, name, the elements involved, **Details** (more-info of the first entity) and **Hide until the next
  change**.
- **`when_away`** uses `presence` (rule, then card, then `zone.home`); if the presence entity is missing, the rule stays
  off.
- `enabled: false` keeps a rule without using it.
- A badge hidden by `badge_style` still shows while it is part of an alert.

Editor: *Ambience and animations › Full-plan alerts*, with the presets **Alert on entities** and **Opening, empty home**;
also ⚙ *Settings › Features › Set elsewhere › Full-plan alerts*.

![Full-plan alerts in the editor](images/editor-alerts-pc-light.png)

See also [Recipes › Water leak detector](Recipes#water-leak-detector).
