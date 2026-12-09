# Ruler and Workplane

The ruler and workplane helpers give you measurement references and a
modeling plane to build on.

## Ruler Tool

Click the **Ruler Tool** button, or press `R`, to place a ruler on the
workspace. The ruler appears at the click point and can be dragged and rotated
to measure distances and angles in the scene.

- Placing a ruler clears the current selection, so click empty space to put
  it down.
- The ruler's colors follow your theme. See [Theme Customization](ThemeCustomization.md)
  for how to change them.

## Workplane Tool

Click the **Workplane Tool** button, or press `W`, to place a workplane
anywhere in the scene. Click a location to set the plane; new shapes and
operations use it as their reference surface.

## Object Workplane

**Object Workplane** (`E`) moves the workplane onto the surface of the
selected shape. Use it when you want to build directly on an existing face.

## Drop To Workplane

**Drop To Workplane** (`D`) drops the selected shapes straight down onto the
workplane, seating them on the plane without changing their orientation.

## Notes

- Placing a new workplane saves the project automatically.
- The ruler and workplane are view helpers, not timeline operations, so they
  are not undone with **Undo**.
- See [Getting Started](getting-started.md) for why the grid and rulers stay
  visible through transparent objects.