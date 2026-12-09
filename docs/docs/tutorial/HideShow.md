# Hide and Show

The hide and show controls take shapes out of view without deleting them,
which is useful for focusing on part of a model or revealing what you hid
earlier.

## Hide

Select shapes and press `Ctrl` + `H`, or click the hide button, to hide them.
Hidden shapes stay in the project and the timeline; they are simply not drawn.

## Show

Clicking the hide button again when the selection is already hidden shows the
shapes back. The button's icon toggles between a dark and a lit bulb to show
which state the selection is in.

## Show All

**Show All** (`Ctrl` + `Shift` + `H`) reveals every hidden shape in the
project at once. Use it when you have lost track of what is hidden.

## Notes

- Hide and Show are timeline operations, so **Undo** reverses them.
- Hidden shapes still count in groups and CSG operations; hiding only changes
  what is displayed.
- The component tree also has a visibility toggle per entry. See the
  [Interface Guide](InterfaceGuide.md) for the Component Tree drawer.