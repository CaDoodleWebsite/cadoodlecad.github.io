# Mirror

**Mirror** flips the selected shapes across an axis so you can build
symmetrical parts without modeling both halves.

## How to use it

1. Select the shapes you want to mirror.
2. Click the **Mirror** button, or press `M`.
3. Mirroring handles appear around the selection. Drag a handle to choose
   the mirror axis and preview the flipped result.
4. Confirm the placement and the mirrored copies appear in the scene.

## Notes

- Mirror works against the bounding box of the selection, so the axis passes
  through the center of the whole selection.
- The mirrored result is a timeline step. **Undo** removes it and restores
  the original shapes.
- Mirror cancels an active Align session, and Align cancels an active Mirror
  session, so only one transformation mode runs at a time.