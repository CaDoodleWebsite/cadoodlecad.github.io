# Bezier Loft

Bezier Loft adds a curved transition between two shape cross-sections. Use it to
connect profiles of different sizes or to bridge shapes that face different
directions. The original shapes stay in the project.

## Create a loft

1. Open your project in **Advanced mode**. You can leave all shapes unselected.
2. Click **Bezier Loft** in the toolbar, after **Circular Pattern** and just before
   the separator to the left of **Hull**.
3. Move the teal indicator onto a shape surface and click. This captures the first
   cross-section plane from the surface position and direction.
4. The indicator changes to orange. Move it onto the second shape surface and
   click to capture the second plane and add the loft operation to the active
   project.
5. Inspect the connection from several angles, especially around holes and tight
   bends.

![Bezier Loft toolbar icon](../img/bezier-loft.png)

Click a shape surface for each contact. Empty space and the workplane grid do not
count as shapes. Press **Escape** before completing the second pick to cancel.

## Choose contact surfaces

Each pick defines a plane through the shape, rather than a single attachment
point. CaDoodle takes the shape's cross-section at that plane. The curve connects
the centers of the bounding boxes around the complete sets of cross-section
outlines, including disconnected parts. Clicking near the edge of a face therefore
does not place the curve endpoint at that edge.

The curve starts and ends at those centers. Its initial direction at each end
follows the contact surface's perpendicular direction, also called its normal.
The surface directions constrain how the connection leaves the first profile and
approaches the second.

For a first try, use two spaced-apart shapes with flat faces aimed toward one
another. For a bend, rotate one shape before picking its contact surface. Leave
enough space for the transition: sharply angled faces close together can produce
a tight bend or overlapping geometry. The two cross-section centers must be in
different positions.

## Multiple outlines and holes

A cross-section can contain several solid outlines and holes. CaDoodle matches
solid outlines to solids and holes to holes using their nearest positions in the
workspace. Several outlines can connect to the same outline at the other end;
matching is not limited to one-to-one pairs.

If a hole has no counterpart on the opposite cross-section, its outline keeps
its size and shape. Its position on the opposite profile is placed proportionally
relative to that profile's center and extent, instead of collapsing to a point.
Check the result when joining profiles with different hole layouts, especially
near outer walls.

## Detail and adjustments

A new loft requests **12 sections** along its curve, including both endpoint
profiles. These sections approximate the curved transition with a mesh, so tight
bends may show facets.

To change the resolution, select **any one generated loft part**, either a solid
or a hole, then edit **Slices** in the shape configuration. All parts of that
loft share this value. Changing it regenerates the entire loft, including its
solids and holes.

Choose a preset from **2 through 64**, **96**, **128**, or **256**, or type any
whole number of **2 or greater**. The largest preset is not a limit. The value
includes both endpoint profiles. Requesting more slices adds more sections to
compute and can make the transition smoother. Intersection checks can remove
incompatible sections, so the requested count does not guarantee that every
section will be retained.

Draggable curve handles are not available in the interface. To try a different
connection, undo the loft, reposition or rotate the source shapes as needed,
then pick the contact surfaces again.

Inspect small holes and thin walls before exporting. A connection that looks
smooth from one angle can still overlap itself or narrow around a sharp bend.

## Keep curve data with the project

The Slices setting is saved with the project and its **`.bez` companion file**.
The companion file also stores the loft's curve data beside the project.
Keep that file with the `.doodle` project when moving or backing up your work so
the saved curve remains available when the project is reopened.
