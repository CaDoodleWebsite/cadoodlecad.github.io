# Cruise

**Cruise** seats the selected shapes onto the workplane so you can start
modeling directly on top of them. The button's icon is a magnet, because it
pulls the selection down to the plane.

## How to use it

1. Select the shapes you want to seat. Cruise needs at least one shape
   selected.
2. Click the **Cruise** button, or press `C`.
3. CaDoodle rotates the selection upright, centers it, and drops its lowest
   point onto the workplane.
4. A workplane indicator appears on the seated surface. Click it to confirm
   and the shapes stay in place.

## What it does internally

Cruise computes the bounding box of the selection, rotates it 90 degrees so
its footprint faces the workplane, and translates it so the bottom of the box
sits exactly on the plane. The shapes overlap the plane slightly to guarantee
a solid connection when you group them with new geometry.

## Notes

- Cruise does nothing when the selection is locked.
- The result is a timeline step, so **Undo** restores the original position.
- Use Cruise before grouping a shape with geometry built on the workplane,
  so the two share a flat contact surface.