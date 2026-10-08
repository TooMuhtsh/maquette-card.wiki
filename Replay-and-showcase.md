🇫🇷 [Version française](Replay-and-showcase-FR)

# Replay and showcase

- [Replay the day](#replay-the-day): the whole plan redrawn at any moment of the last hours
- [Showcase](#showcase): examples of every animation, weather and ambience effect under the plan

## Replay the day

```yaml
replay: true            # or:
# replay:
#   hours: 48           # period replayed, 1–72 (default 24)
#   speed: 3600         # starting speed: 60, 300, 900 (default) or 3600 seconds of the day per second
```

A **Replay the day** button (clock icon) appears next to the zoom buttons. It loads the history of every entity of the
plan once, then draws the **whole plan at the chosen moment**: room colours, openings, shutters, lights, ambience,
people, full-plan alerts and side panels.

![Replay of the afternoon](images/replay.gif)

- **Timeline**: play / pause, a slider by the minute, the time (with "yesterday" or the date when needed) and the speed (×60,
  ×300, ×900, ×3600). Playback starts two hours before now.
- **Marks** on the slider: an opening opens (red), a light badge turns on (yellow), a person comes home (accent).
- Live updates are ignored until you close the replay with ×. Opening the editor, changing the language, or
  `interaction.reset_after` also closes it.
- The plan gets an accent frame while replaying. On a phone the bar sits at the bottom of the plan, the slider on its
  own row.

**What is loaded**: `history/history_during_period` for every entity of the plan (two requests), with attributes for
`cover`, `sun`, `weather`, `person`, `climate` and `media_player`. A longer period means more data to load.

> **Known limitation (0.1.0)**: on a real Home Assistant, attribute values that change without a state change (sun
> elevation and azimuth, shutter position while the shutter stays `open`, a person's coordinates, wind) can stay at
> their value of the start of the period during the replay. State changes (open / closed, on / off, home / away, the
> weather condition…) are replayed.

⚙ *Settings › Features › Replay the day*, *Replayed period*, *Starting speed*.

## Showcase

```yaml
showcase: true          # or {pos: [x, y], width: 1200}
```

Draws under the plan three rows of examples: the 7 animation types (on an open window and an active badge), the 8 weather
types (clouds, rain, downpour, snow, hail, fog, storm, wind), and the ambience effects (night, low sun, trace, energy
flow, alert, person away). Handy to choose your animations, or to show the card to someone.

![Showcase under the plan](images/showcase-pc-dark.png)

- `pos`: top-left corner in cm (default: under the plan, at `margin`); `width`: at least 700 (default: the plan width).
- The examples follow the [animation level](Ambience#animation-level) and the people settings.
- ⚙ *Settings › Features › Examples below the plan*.
