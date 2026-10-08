🇫🇷 [Version française](Themes-and-languages-FR)

# Themes and languages

## Material Design 3 on your Home Assistant theme

Maquette follows Material Design 3 and builds its colours from your Home Assistant theme: no theme of its own to install
or maintain.

| From your theme | Used for |
|---|---|
| `--primary-color` | Accent: closed openings, selection, buttons, traces, people at home |
| `--card-background-color` (or `--ha-card-background`) | Card surface; MD3 surface containers are mixed from it and the accent |
| `--primary-text-color`, `--secondary-text-color` | Texts |
| `--error-color`, `--warning-color` | Open openings, critical and warning alerts |
| `--state-active-color` | Default colour of an active badge |
| `--ha-card-border-radius`, `--ha-font-family-body` | Corners and font |

Light and dark themes work alike; in a dark theme the night tint is boosted a little so that it stays visible. No web
font is downloaded.

| Light | Dark |
|---|---|
| ![Light theme](images/plan-pc-light.png) | ![Dark theme](images/plan-pc-dark.png) |

**card-mod**: the `card_mod` key is kept as is (see [Reference › Preserved Home Assistant keys](Reference#preserved-home-assistant-keys)).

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
