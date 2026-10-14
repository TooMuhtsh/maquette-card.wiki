🇫🇷 [Version française](Security-FR)

# Security

Maquette runs in your Home Assistant frontend with the rights of the logged-in user. Import plans and templates only
from people you trust; the card still protects you as follows.

- [Sensitive actions are always confirmed](#sensitive-actions-are-always-confirmed)
- [Force the confirmation: `confirm: true`](#force-the-confirmation-confirm-true)
- [Import check](#import-check)
- [What a plan can never do](#what-a-plan-can-never-do)
- [Report a vulnerability](#report-a-vulnerability)

## Sensitive actions are always confirmed

Every service called from the plan (room buttons, widgets in side panels and cards, on / off switches, *Activate*
buttons) is checked against a list of safe services. Any other service opens a dialog that names:

- the **real action** and the service (`lock.unlock`), whatever the button's label says;
- the **target entities** (name and id);
- the **keys** of the data sent, never their values (a code stays hidden).

The title is the action: *Unlock?*, *Open the door?*, *Turn on?*, *Turn off?*, *Toggle?*, *Change the set point?*,
*Run the script?*… *Cancel* has the focus; Escape cancels.

![A room button labelled "Lights" that really unlocks the front door: the dialog says so](images/confirm-dialog-pc-dark.png)

| Safe (no dialog) | Sensitive (always confirmed) |
|---|---|
| `turn_on`, `turn_off`, `toggle` of lights, switches, fans, input booleans, humidifiers, media players, climates, remotes, automations; settings of fans, humidifiers, climates, water heaters and media players | `lock.unlock`, `lock.open` |
| `scene.turn_on`; values of `input_number`, `number`, `input_select`, `select` | `alarm_control_panel.alarm_disarm`, `alarm_trigger` |
| `cover.close_cover`, `stop_cover`; `valve.close_valve`, `stop_valve` | Opening a cover, unless every target is a shutter, blind, curtain, awning or window (`device_class`): garage doors, gates, doors and covers without a class are confirmed |
| `lock.lock`; `alarm_control_panel.alarm_arm_*` | `valve.open_valve`, `set_valve_position`, `toggle` |
| `homeassistant.turn_on` / `turn_off` / `toggle` when every target is in a safe domain | `script.*`, `button.press`, `input_button.press`, `automation.trigger`, `homeassistant.restart` / `stop`, `shell_command`, `rest_command`, `notify`… and **any service not listed as safe** |

The exact list is in [Reference › Security](Reference#security).

## Force the confirmation: `confirm: true`

`confirm: true` asks for confirmation even for a safe service, on anything that calls one:

| Where | What is confirmed |
|---|---|
| Room buttons (`rooms[].actions[].confirm`) | The button's service |
| Badges, openings, connected furniture (`confirm` on the element) | Their on / off switch, in their card and in the room view |
| Widgets (`confirm` on the widget) | Switches and *Activate* buttons of its rows, thermostat −/+, cover and lock buttons |

Typical case: a garage door, a gate or a heater driven by a `switch`.

| The option on a badge | The dialog for a safe service |
|---|---|
| ![Always ask for confirmation, in the card section of a badge](images/editor-confirm-pc-light.png) | ![Turn off? for a switch with confirm: true](images/confirm-turn-off-pc-light.png) |

```yaml
badges:
  - entity: switch.garage_door
    pos: [120, 40]
    confirm: true          # on and off are confirmed, from the card and from the room view
rooms:
  - name: Living room
    poly: [[0, 0], [450, 0], [450, 380], [0, 380]]
    actions:
      - {name: All off, icon: mdi:power, action: homeassistant.turn_off, target: room, confirm: true}
```

- `confirm: false` never removes the confirmation of a sensitive service.
- `cover` widgets confirm by default for garage doors, gates, doors and valves; `lock` widgets always confirm *Unlock*
  and *Open*.
- `protected: true` (badges, openings, furniture) keeps the device from being turned off from the plan: no "off"
  switch in its card, switch greyed out while on in the room view.

*New in 0.3.0.* In the editor, giving a badge, piece of furniture, opening, room button or widget a `switch.*` entity asks
*Confirm every tap?* (Yes / No in a notification, nothing blocking) and writes `confirm`. *Yes* is preselected when the
switch looks like an access (door, gate, garage, lock… in its id, name, icon or device, or a lock / garage door on the
same device), since a switch can drive a gate. Switches already in a plan are unchanged.

In the editor: **Always ask for confirmation** on a room button, in the card section of a badge, opening or piece of
furniture, and on list and thermostat widgets; **Confirm before acting** on cover and lock widgets.

## Import check

*Export / import › Import* (a file, a paste or a template) first shows a summary and applies nothing until you click
**Import**:

- the services of the room buttons, sensitive ones marked *Confirmed on every tap*;
- the entities controlled by widgets (cover, lock, thermostat, *Activate* rows);
- the *More info* links;
- the values **removed as invalid**, with their path (`rooms[0].poly`, `badges[8].color`…);
- the **dashboard keys** of the file that are ignored (`view_layout`, `grid_options`, `visibility`, `card_mod`…): the
  card keeps its own.

![Check before importing: services called, values removed, keys ignored](images/import-check-pc-light.png)

*New in 0.3.0.* A **share** (templates, widgets and objects from another plan, see
[Editor guide › Share](Editor-guide#share-and-import-a-share)) goes through the same checks, then shows what is
imported, the commands it holds (sensitive ones marked), what was ignored (unknown kind or widget type, unknown or
invalid settings) and one row per placeholder to match with your entities. Every imported command gets `confirm: true`;
template ids are regenerated and links to templates removed. Limits: 1 MB, 200 elements, and a cap on the decompressed
size of a compact code (`MAQ1:`). A share never replaces the plan.

Re-importing the plan unchanged applies it directly. Limits: 2 MB of text, 40 levels of nesting, 5,000 items per list;
YAML is read without its extended types. Drafts and copies kept in the browser are read back the same way.

## What a plan can never do

- **Run code.** Every value is checked before it is drawn: coordinates and numbers must be finite numbers, enumerated
  values must be known, texts are always shown as text. An invalid value is removed, with one warning in the browser
  console (`maquette-card : invalid value(s) removed: …`).
- **Place things out of reach.** *New in 0.3.0.* Coordinates are bounded to ± 100,000 cm (1 km): an element placed
  further away (e.g. `1e12`) is ignored, with a console warning, instead of breaking the framing and the editor.
- **Use a strange colour.** Colours accept `#rgb` to `#rrggbbaa`, `rgb()` / `hsl()` with numbers, a CSS colour name
  (`red`, `teal`…) or a theme variable (`var(--primary-color)`). Anything else is removed, so a colour can never load an
  image or restyle the page.
- **Load something from another site.** The card makes no request outside Home Assistant. People's avatars are shown
  only when their picture is served by Home Assistant itself (a path starting with `/`); otherwise their initials.
- **Act on its own.** Nothing is called without a tap; history, statistics and related items are only read.

Before saving, the editor lists what the card ignores (no valid coordinates, invalid or unknown values or keys) and lets
you remove it or keep it as is (*new in 0.3.0*). Where the plan and its copies are stored: [Privacy, security and performance](Privacy-security-and-performance).

## Report a vulnerability

Please do not open a public issue: use **Security › Report a vulnerability** on the
[repository](https://github.com/TooMuhtsh/maquette-card/security). See `SECURITY.md` in the repository.
