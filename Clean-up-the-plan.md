🇫🇷 [Version française](Clean-up-the-plan-FR)

# Clean up the plan

A plan drawn by hand, imported or traced from a picture often has small defects: walls that stop 5 cm short of a
corner, a wall drawn twice, a stub sticking out, walls left under a door. **Clean up the plan** finds them, shows them,
and fixes what you tick, in one undoable step.

The room outlines are the reference: walls and openings are checked against them. No configuration key is added: the
result is plain `rooms`, `walls` and `openings`. *New in 0.2.0*: it also flags windows without an outside side and
shutters linked to nothing.

![Clean up the plan: defects circled on the left, fixes to tick on the right](images/cleanup-pc-dark.png)

## Open it

In the editor, the **Clean up the plan** button (magic wand) of the toolbar; on a phone, ⋮ **More tools › Clean up the
plan**. If there is nothing to fix and nothing optional to offer, the dialog just says **Clean plan**.

## Read the preview

- On the left, the plan with each problem circled: red circles are **defects**, grey circles are **drawing touch-ups**
  (a style choice rather than a mistake), red dashes are room edges with **no wall**.
- **Before / After** switches between the current plan and the result of the ticked fixes ("16 fixes").
- A click on a circle, or on a line of **Show where**, zooms on that place; **Show all** (or a click on the preview)
  zooms back out.
- Nothing changes before **Apply**.

| Zoom on a defect | After |
|---|---|
| ![Zoom on a defect](images/cleanup-zoom-pc-light.png) | ![After](images/cleanup-after-pc-dark.png) |

## Choose the fixes

Each fix shows how many places it touches. The first four are ticked by default (on a plan with floors, so is the stairs fix below):

| Fix | What it does |
|---|---|
| **Snap walls and openings to rooms** | Gaps and offsets up to 12 cm, wall ends overshooting a corner |
| **Cut walls under openings** | A common drawing style, not counted as a defect: the wall is split where the opening is |
| **Remove wall stubs sticking out** | Wall pieces under 35 cm inside a room |
| **Merge aligned and duplicate walls** | Walls split at every corner, drawn twice, or drawn thick as two parallel lines (25 cm apart at most, with no room edge between them) |

Under **Optional**, unticked by default:

| Fix | What it does |
|---|---|
| **Add missing walls** | On the outer side, from the room outlines; also creates the walls of an indoor room that has none. **Room by room**: a chip per room ("Bedroom · 1") lets you pick only some |
| **Close passages between rooms** | Shared edges without a wall, also **room by room** (leave open plan spaces open) |
| **Snap nearly matching corners** | Room corners less than 6 cm apart. With rounding, the only fix that changes room shapes |
| **Round to 5 cm** | Corners, walls and openings. Offered only when at least 30 % of the coordinates are off the 5 cm grid, which is typical of a plan traced from an image |
| **Set the outside side of windows** *(new in 0.2.0)* | A window or glazed door without `outside` (an indoor room on one side only) gets no [daylight](Light): sets `outside` towards the exterior. An interior glass wall between two rooms is left alone |
| **Remove shutters linked to nothing** *(new in 0.2.0)* | A `shutter` pointing to an entity that does not exist, or `shutter_only` without a `shutter`: the link is removed |
| **Remove the outside side of inside windows** | A window between two rooms that has an `outside` side: without it, light goes through like an interior glass wall. For a terrace, mark the room as outdoor instead |
| **Remove stair links to a missing floor** *(ticked by default, only with floors)* | Stairs whose `floor` points to a floor that no longer exists: the link is removed. Stairs with no stairs back on the target floor are only listed, for information |

![Optional fixes, room by room](images/cleanup-options-pc-dark.png)

**Apply · n** runs the ticked fixes. The result is the same whatever the way the walls were drawn and whatever the
orientation of the plan; running it again right away finds nothing more.

> **Tip: mark outdoor spaces.** Set `outside: true` on carports, terraces, balconies and gardens (**Outdoor** in the room's
> edit dialog): *Add missing walls* never adds a wall around them.

## Undo, three ways

1. **Undo**: *Apply* is a single action. Ctrl+Z, or **Undo** in the message "16 fixes", brings everything back.
2. **Plans before clean-up**: before applying, a copy of `rooms`, `walls` and `openings` is kept (the last three, next to
   the saved versions; *since 0.3.0* in your Home Assistant account, in this browser only if the account is not
   available). Open them with the **Plans before clean-up (n)** link of the dialog, or ⋮
   **More tools › Restore a plan from before clean-up** on a phone: preview each one and **Restore** it (also
   undoable). The copies follow the card if it receives an `id` when it is first saved.
3. **Copy the plan from before (YAML)**: copies the `rooms`, `walls` and `openings` of the selected copy, to paste on
   another device or keep aside (for example in the [Export / import](Editor-guide#export-and-import) dialog after
   adding the rest of the plan).

![Plans before clean-up](images/cleanup-copies-pc-dark.png)

On a plan with floors, the dialog is titled with the floor being cleaned (*Clean up the plan — First floor*), only touches
that floor, and a copy is restored on its own floor only.

Clean-up never saves by itself: after applying, check the plan and **Save** as usual.

## Missing entities

*New in 0.3.0.* When entities of the plan no longer exist in Home Assistant (renamed, removed), the dialog shows
**Missing entities (N)**: where each one is used (rooms, buttons, badges, openings, furniture, cards, widgets, chips,
ambience, templates) and **Choose…** to replace it everywhere, in one undo step.

## On a phone

The dialog is full screen; the preview is on top and the fixes below.

| Before | Fixes |
|---|---|
| ![Clean up on a phone](images/cleanup-phone-light.png) | ![Options on a phone](images/cleanup-options-phone-dark.png) |
