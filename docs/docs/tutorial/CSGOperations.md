# Hull, Intersect, and XOR

These three buttons combine selected shapes with different CSG operations.
They live in the advanced toolbar and work like Group, but decide what to keep
differently.

## How to use them

1. Select two or more shapes.
2. Click the operation button. CaDoodle adds the operation to the timeline and
   replaces the selection with the combined result.

Each operation is a timeline step, so **Undo** removes it and restores the
original shapes in place.

## Hull

**Hull** builds the convex hull of the selection: the smallest convex shape
that contains every selected shape. Use it to bridge or fill the gap between
shapes, or to create a smooth outer shell. Hull works even on a single
selected shape.

## Intersect

**Intersect** groups the selection with an AND operation: the result keeps
only the volume the shapes share. Use it to carve a common region out of
overlapping solids, for example to find where two parts collide or to trim
one shape to fit inside another.

## Symmetric Difference (XOR)

**XOR** keeps the volume that belongs to exactly one of the selected shapes
and removes everything they share. Use it to punch one shape through another
without leaving the intersection behind, or to combine shapes so their
overlap cancels out.

## Comparing the three

| Operation | Keeps | Removes |
|---|---|---|
| Hull | The convex outer boundary of all selected shapes | Everything outside the hull |
| Intersect | Volume shared by all selected shapes | Everything not shared |
| XOR | Volume belonging to exactly one shape | Shared volume |

Like Group, these operations produce one combined object. Select it and use
**Ungroup** to get the parts back, or **Undo** to step back before the
operation ran.