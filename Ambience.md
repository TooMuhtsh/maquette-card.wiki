🇫🇷 [Version française](Ambience-FR)

# Ambience

Optional layers that make the plan feel alive: day and night, the real weather, traces of what just changed, energy
flows, people and, *new in 0.2.0*, [light](Light) (sun, sky, moon and lamps). Discreet by default, drawn under the
badges, never in the editor (except as a live preview while the *Ambience and animations* dialog is open). Everything comes from Home Assistant: no external service.

- [Turning it on](#turning-it-on) · [Intensity and north](#intensity-and-north)
- [Day and night](#day-and-night) · [Light](Light) · [Weather](#weather) · [Traces](#traces) · [Energy flows](#energy-flows) · [People](#people)
- [Animations](#animations) · [Animation level](#animation-level) · [Effects](#effects)

![Day to night, lights turning on](images/day-night.gif)

## Turning it on

```yaml
ambience:
  intensity: subtle         # subtle (default) | normal | strong | a number 0–1
  north: 45                 # where north points, degrees clockwise from the top of the plan
  day_night: true           # on by default
  weather: weather.home     # off unless set
  traces: 10                # on by default (minutes)
  energy: true              # off unless set
  people: true              # off unless set
  light: true               # on by default, see Light
```

As soon as `ambience` exists (even `ambience: {}`), **day and night** and **traces** are on; set them to `false` to turn
them off. **Light** is on too (`light: false` to turn it off). Weather, energy flows and people are off until you set them.

Editor: *Ambience and animations*. *New in 0.2.0*: a dialog with 6 tabs, like ⚙ Settings: **General** (plan ambience,
intensity, **Plan north (°)**, day and night, weather, traces), **Light** (see [Light](Light)), **People**, **Energy**,
**Animations** and **Alerts**. The plan behind it shows the ambience live; the Light tab adds a sample room with a
preview time and weather. Nothing is saved until **Apply** or **Save**.

| Desktop | Phone |
|---|---|
| ![The Ambience dialog, Light tab, with the sample room](images/ambience-light-tab-pc-light.png) | <img src="images/ambience-light-tab-phone-light.png" width="260" alt="The Ambience dialog, Light tab, on a phone"> |

## Intensity and north

- `intensity`: `subtle` = 0.45, `normal` = 0.7, `strong` = 1, or any number from 0 to 1. On a dark theme, a subtle night
  tint is boosted so that it stays visible.
- `north`: the direction of true north on your drawing, in degrees clockwise from the top (0 = up, 90 = right, 45 = top
  right). It turns the sun, the wind and the direction of people away.

## Day and night

```yaml
ambience:
  day_night: {sun: sun.sun, intensity: 1.2, marker: false}
```

| Key | Default | Meaning |
|---|---|---|
| `sun` | `sun.sun` | Sun entity (`elevation`, `azimuth`, `next_setting`) |
| `intensity` | `1` | Factor on `ambience.intensity` (0–2) |
| `marker` | `true` | Sun icon on the edge of the plan, on the sun's side, with elevation, azimuth and sunset time in its tooltip |

- **Night**: a blue tint starts when the sun is 2° above the horizon and is full at −12°; it is stronger on
  [outdoor rooms](Drawing-the-plan#outdoor-areas).
- **Sunlight**: while the sun is up, outdoor rooms get a light gradient coming from the sun's side (azimuth + `north`),
  warm orange when the sun is low, pale yellow higher up.
- Refreshed every 30 seconds. Dawn and dusk fades take 40 seconds, in small regular steps (at most two per second). *New in 0.3.0*: before, a continuous transition was repainted on every frame.
- Indoors, the sun, the sky and the moon are drawn by the [light](Light).

![Night on the demo apartment: the moon, at its computed position, shines through the bathroom window](images/night-pc-dark.png)

## Weather

The Home Assistant weather painted **on outdoor rooms** (`outside: true`). The editor warns when the plan has none.

```yaml
ambience:
  weather: weather.home
  # or
  weather: {entity: weather.home, intensity: 0.8, direction: wind}
```

| Condition | Drawing |
|---|---|
| `sunny`, `clear-night`, `partlycloudy`, `cloudy`, `exceptional` | Cloud shadows only, more or fewer |
| `rainy` · `pouring` | Rain streaks · longer, faster and denser |
| `lightning-rainy` · `lightning` | Rain and flashes · flashes |
| `snowy` · `snowy-rainy` | Snowflakes · rain and snow |
| `hail` | Fast hailstones |
| `fog` | A grey veil that breathes |
| `windy`, `windy-variant` | Long wind streaks |

- **Clouds**: their number follows `cloud_coverage` when the entity has it, else the condition; they drift faster with
  the wind and fade at night.
- *New in 0.2.0*: `cloud_coverage` also grades the direct sun of the [light](Light); clouds, fog and rain are painted on
  outdoor rooms only, never over indoor rooms.
- *New in 0.3.0*: rain, downpour, snow, hail and wind slide with a CSS animation instead of SMIL (same direction, distance and speed). It runs without repainting the plan, so rain or snow costs about as much as no weather.
- **Direction**: `direction` in degrees (default 135: from top left to bottom right), or `wind` to follow the real wind
  (`wind_bearing` + `north`, above 3 km/h; `wind_speed` in km/h, m/s, mph or kn).
- `intensity`: factor 0–2 on `ambience.intensity`.

| Rain | Snow | Storm | Fog |
|---|---|---|---|
| ![Rain](images/weather-rainy-pc-dark.png) | ![Snow](images/weather-snowy-pc-light.png) | ![Storm](images/weather-lightning-rainy-pc-dark.png) | ![Fog](images/weather-fog-pc-dark.png) |

![Weather on the balcony](images/weather.gif)

## Traces

What just changed keeps a fading outline: an opening that was opened, a light switched off, a device that started.

```yaml
ambience:
  traces: 15                     # minutes; false or 0 = off
  # traces: {duration: 15, color: "#1a73e8"}
```

- Openings, badges and connected furniture leave traces; `sensor`, `weather`, `sun` and `zone` entities do not, nor
  changes to `unavailable` / `unknown`.
- A Home Assistant restart (many entities changing at once) leaves no traces.
- `duration`: up to 240 minutes (the editor slider goes to 60); `color`: default the theme accent.

## Energy flows

Beads travelling from the electrical panel to every device drawing power, faster and more numerous as the power grows.

```yaml
ambience:
  energy: {}                     # defaults
  # energy: {source: electrical_panel, threshold: 20, color: "#fbc02d", badges: false}
```

| Key | Default | Meaning |
|---|---|---|
| `source` | `electrical_panel` | The furniture the flows start from: a furniture type (`ev_charger`…) or its index in `furniture` |
| `threshold` | `5` | Minimum power (W) to draw a flow |
| `color` | the target's colour, else its type colour, else yellow | Flow colour |
| `badges` | `true` | `false`: flows to connected furniture only, not to badges |

Targets are the furniture and badges whose `value`, `active` or `entity` is in **W, kW or MW**. One to four beads, from
about nine seconds per lap at 5 W to under three seconds at 1 kW. The beads move at 10 steps per second (*New in 0.3.0*: before, they were redrawn on every frame, same path and speed). With reduced animations only the path is drawn.

![Energy flows from the electrical panel](images/energy.gif)

## People

```yaml
ambience:
  people:
    home: Living room           # where people at home gather: a room name or [x, y]
    entities: [person.sam, person.camille]   # default: every person.*
    away: direction             # direction (default) | zone | hidden
    at_home: grouped            # grouped (default) | hidden
    avatar: picture             # picture (default) | initials
    persons:                    # per person, the same three keys
      person.camille: {away: hidden}
```

- **At home** (state `home`): avatars side by side at `home` (default: the centre of the indoor rooms). In the editor,
  *Ambience and animations* › *People* › **Place on the plan**, drag the avatars to set `home` as `[x, y]`, then Esc.
- **Away, `direction`**: on the edge of the plan, in the person's real direction from the Home Assistant home location
  (`latitude` / `longitude` + `north`), with the distance ("8.1 km") or the zone name.
- **Away, `zone`**: a row of chips along the bottom, with the zone name ("Away" outside any zone).
- **Avatar**: the person's Home Assistant picture, else initials.
- `people: true` = every person with the defaults; `people: [person.x, …]` = these people.
- A tap on a person opens the more-info. ⚙ *Settings › People on the plan* sets the shared keys.

![People away on the edge of the plan, in their direction](images/people-away-pc-dark.png)

## Animations

One animation per event for the whole plan; any opening, badge or connected furniture can override it with its own
`animation` (`shutter_animation` for a shutter).

```yaml
animations:
  opening: {type: pulse, duration: 1.6}        # door / window open (default)
  shutter: {type: scroll, duration: 0.8}       # shutter moving (default)
  alert: {type: pulse, duration: 1.2}          # badge with alert: true, while active (default)
  light: {type: halo, color: "#ffd54f"}        # light on (default: none)
  badge: wave                                  # other active badge (default: none)
  furniture: {type: breathe, duration: 3}      # active connected furniture (default: none)
badges:
  - {entity: binary_sensor.entrance_motion, pos: [100, 100], animation: {type: wave, color: "#e91e63"}}
```

| Type | Look |
|---|---|
| `none` | Colour only |
| `pulse` | Fades in and out |
| `breathe` | A gentle, slower fade |
| `blink` | On / off |
| `halo` | A glow around the element |
| `wave` | An expanding ring (`shape: outline` on furniture: along its outline) |
| `scroll` | Moving dashes (openings and shutters; a pulse elsewhere) |

Settings: `color`, `duration` (seconds per cycle, 0.2–20), `intensity` (0.2–2). Animations pause while the card is off
screen or the page is hidden (other tab, screen off), *new in 0.3.0*. [Replay and showcase](Replay-and-showcase#showcase) shows every type side by side.

## Animation level

```yaml
animation_level: reduced   # full (default) | reduced | none
```

- `full`: everything, but the system "reduce motion" setting is always respected.
- `reduced`: nothing loops (pulses, waves, weather, flows, alert pulse); state changes stay visible with short
  transitions.
- `none`: no animation and no transition at all.

⚙ *Settings › Interaction › Animations*. Replay and showcase follow it.

## Effects

*New in 0.3.0.* How much the moving and blurred parts cost, with `effects`:

```yaml
effects: auto   # auto (default) | full | light
```

- `full`: everything.
- `light`: window light without blur (sun patches with sharp edges, a soft sky glow drawn with gradients only); clouds and fog stay still. Rain and snow keep their animation.
- `auto`: `light` when the main pointer is a touch screen (phone, tablet), `full` otherwise. A wall tablet that should keep the full look: `effects: full`.

Independent of `animation_level`: `reduced` / `none` and the system "reduce motion" setting still freeze every loop, whatever the effects. ⚙ *Settings › Interaction › Animations › Effects*.
