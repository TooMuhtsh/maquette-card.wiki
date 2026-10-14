# Floors

Give each level of the house its own drawing. Summary, alerts, ambience and every other setting stay common to the house.
A plan without `floors` is unchanged.

![Two floors with the elevator](images/etages-ascenseur.png)

## Two floors in YAML

```yaml
type: custom:maquette-card
default_floor: ground
floors:
  - id: ground
    name: Ground floor
    short: "0"
    rooms: [{name: Living room, poly: [[0, 0], [500, 0], [500, 420], [0, 420]]}]
    furniture:
      - {type: stairs, pos: [450, 200], floor: upstairs}
  - id: upstairs
    name: Upstairs
    short: "1"
    rooms: [{name: Bedroom, poly: [[0, 0], [500, 0], [500, 420], [0, 420]]}]
    furniture:
      - {type: stairs, pos: [450, 200], floor: ground}
```

With two floors or more, an "elevator" sits at the top right of the plan (`floor_selector: tabs` for tabs instead). A tap on stairs
that have `floor` goes to the other floor, zoomed on the stairs that lead back.

## In the editor

The *Manage floors* button of the toolbar (*More* menu on phones) opens the Floors window: add a floor (empty, with the outer walls, or a copy), rename,
reorder, delete, choose the floor shown on load. *New in 0.2.1*: **Outdoor** adds in one click a floor named *Outdoor* (garden, patio, outbuildings) with the outer walls of the displayed floor, to show where the house stands; it is where the pergola and the garden shed go. Switching floors never changes the plan by itself.

![The Floors window](images/etages-editeur.png)

Good to know:

- A stairs window has a **Leads to** list (other floors, or none); it only appears when the plan has several floors.
- Copy / paste (Ctrl+C / Ctrl+V) keeps the position, also from one floor to another.
- Side widgets are shared by the whole house; a floor can have its own in ⚙ *Settings › Display › Side widgets*.
- *Clean up the plan* works floor by floor and also flags stairs that lead to a missing floor ([Clean up the plan](Clean-up-the-plan)).
- *Replay the day* loads the whole house once: you can switch floors while it plays or is paused.

## Background image

A scanned plan or a photo under the drawing, per floor: *Layers › Background image*. Upload it from the editor, then
*Calibrate* with two points and their real distance, or *Align with a wall*.

![A scanned plan under the drawing](images/etages-fond.png)

*New in 0.3.0:* while the image is drawn (in the editor, or in the view with *Also show in view mode*), room floors are
see-through: **Room floors** (`room_opacity`, 60 % by default) lets the image show through the rooms while they keep
their temperature colours. 100 % gives opaque floors. Do not hide the *Rooms* layer to see the image: that also removes
the floors and their temperature colours.

> **Privacy.** Everything in `/local` and `/api/image/serve` is readable without signing in by anyone who can reach your
> Home Assistant, if it is exposed on the Internet. Do not put there a plan you do not want to make public.

## Roof windows

Furniture `skylight` on the floor it lights, with `roof_tilt` (default 40°) and `sill_height` (default 200 cm). With
`ambience.light` it casts a sun patch that follows the sun; a blind linked with `entity` shortens it.

Every key: [Reference](Reference#floors-and-background-image).
