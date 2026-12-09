# Getting Started

## Overview

CaDoodle works with .doodle files. These files are stored on your local machine. They are created and accessed from the CaDoodle Dashboard.

![CaDoodle Dashboard - Create File](../img/cadoodle_dashboard.gif)

For a description of every button in the interface, see the [Interface Guide](InterfaceGuide.md).

## Creating your first shape

Each new .doodle file launches as a clear workspace with a shape panel on the right side. To add a shape to your workspace, click on the shape in the panel. 

Clicking on the shape will place it on the workspace and select it.

![Basic Shapes Panel](../img/shape_panel_1.png)

## Customizing shapes

When a shape is selected, a customization menu appears. The options available depend on the type of shape:

- **Chamfer / Fillet** — round off or bevel the edges of a shape
- **Number of sides** — change how many sides a cylinder or polygon has (e.g., turn a cylinder into a hexagon)
- **Dimensions** — set exact width, height, and depth values

Experiment with these options to see how they change your shape. You can always undo a change if the result isn't what you expected.

## Simplifying meshes

In Advanced mode, select objects and click **Simplify mesh** to reduce mesh detail.
The default applies simplification only; optional smoothing and refinement
controls let you adjust the surface afterward. See [Simplify Mesh](SimplifyMesh.md)
for the toolbar location, settings, and refinement examples.

## Separating disconnected parts

In Advanced mode, select an object and click **Break into parts**, immediately left
of Simplify mesh, to replace it with its disconnected components. The parts stay
in place and become individually selectable. See [Break Into Parts](BreakUp.md)
for examples and how it differs from Ungroup.

## Connecting shapes with a curved loft

In Advanced mode, click **Bezier Loft** and pick two shape surfaces to create a
curved transition between their cross-sections. You can start without selecting
any shapes. See [Bezier Loft](BezierLoft.md) for the toolbar location, contact
surface tips, and how the operation handles holes.

## Grouping and ungrouping

Grouping combines multiple shapes into a single object. This is how you build complex models from simple parts.

1. Select the shapes you want to combine
2. Click the **Group** button

![Multiple shapes selected with the Group button highlighted](../img/group-button.png)

Once grouped, the shapes move and resize together as one object.

![Shapes after grouping, shown as a single selection](../img/grouped-object.png)

To edit individual shapes again, select the group and click **Ungroup**.

## Solid vs Hole

Every shape in CaDoodle has a status: **Solid** or **Hole**. Solids are the material your model is made of. Holes subtract from solids when grouped together — they're how you carve out features like screw holes, slots, or hollow interiors.

To change a shape's status, select it and use the **Solid / Hole** toggle in the customization menu.

![A shape selected with the Solid / Hole toggle visible](../img/solid-hole-toggle.png)

When a shape is set to Hole, it appears striped or transparent — that's the visual cue that it won't appear in the final model on its own.

![A shape set to hole status, shown with a striped, transparent appearance](../img/hole-shape.png)

Holes only do something when grouped with a solid. Place a hole shape where you want material removed, position it, then group it with the solid. The result is the solid minus the hole.

![Result after grouping a solid with a hole — material has been subtracted](../img/hole-grouped.gif)

## Moving, rotating, and resizing

When a shape (or group) is selected, handles appear around it for transforming it on the workplane. Drag the dedicated handles to rotate or resize, or move the shape directly as described below.

To **move** a shape, double-click it and drag — release the mouse button to drop it in place. You can also nudge a selected shape with the arrow keys.

![Double-clicking a shape and dragging to move it](../img/move-handles.gif)

The **rotate** handles wrap around the shape on each axis. Drag a rotation handle to spin the shape around that axis.

![Dragging a rotation handle to spin a shape](../img/rotate-handles.gif)

The **resize** handles sit on the corners and edges of the shape's bounding box. Drag a corner to resize freely on multiple axes at once, or drag an edge handle to stretch along a single axis. To resize proportionally (keep the shape's aspect ratio while scaling it up or down), hold `Shift` before dragging a corner — see [Uniform Scale](TipsAndShortcuts.md#uniform-scale).

<!-- ![Shape with stretch/resize handles visible](../img/stretch-handles.png) -->

## Why the grid and rulers stay visible through transparent objects

Toggle a shape transparent (`T`) and you'll notice the grid and rulers keep
showing through it, even where a solid object would hide them. That's
deliberate, not a rendering glitch: transparent objects are drawn with a
render order set further back specifically so the grid/ruler are forced to
draw on top of them — otherwise you'd lose the alignment reference the
transparency was probably meant to help with in the first place.

The tradeoff, in the maintainer's own words: this works well for a
transparent object on its own, but "when a transparent object shares a layer
with solid objects," the same trick "confuses the transparency" and can make
it hard to tell which solid is in front of which. Transparency in JavaFX (the
UI toolkit CaDoodle is built on) is delicate in general — if depth ordering
looks wrong with multiple transparent/solid objects overlapping, this
render-order tradeoff is the likely cause, not a bug specific to your model.
