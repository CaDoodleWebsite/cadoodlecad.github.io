# Extrude and Bend

Both buttons act on a selected face of a shape, pulling it into a new solid
or curving it along a path.

## Extrude Selected Surface

1. Select a shape and click one of its faces.
2. Click **Extrude Selected Surface**.
3. The face grows into a solid along its normal direction.

The extrusion depth is a setting on the operation. Select the result and
adjust its settings in the shape configuration to change how far the face
extends.

## Bend (Sweep) Selected Surface

**Bend** sweeps a selected surface along a curve instead of growing it in a
straight line. Use it when a flat face needs to wrap around a corner or follow
a curved path.

1. Select the shape and pick the face you want to bend.
2. Click **Bend (Sweep) Selected Surface**.
3. Adjust the sweep in the shape's settings.

## Notes

- Both operations appear as timeline steps. **Undo** restores the original
  shape.
- Bend works best on faces with enough segments to curve smoothly; a face on
  a low-poly shape may show facets after bending.