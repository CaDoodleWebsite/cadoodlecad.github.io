# Calibration Stand

Create a stand for a selected robot with supports at its base fiducial and limb
endpoints. The stand uses separate parts, including curved connections that you
can adjust individually.

![Calibration Stand button](../img/buttons/calibrationStand.png)

## Create a stand

1. Open **Robot Lab** from the side drawer and select a robot.
2. Open the first Robot Lab tab, the main page.
3. Click **Calibration Stand**, next to **Make Robot**.
4. Inspect the stand from the side and above before making adjustments or exporting.

The button is hidden when no robot is selected. Selecting an ordinary shape is
not enough: use [Make Robot](RobotLab.md) to create a robot first.

If the selected robot already has a stand, the button regenerates the model from
that stand operation instead of creating another one. Existing curve edits are
retained. Stand parts are excluded from physics simulations and hidden while simulation
is running. Their previous visibility is restored when simulation stops.

Each stand has its own numbered parts so you can distinguish it from other stands
in the same project.

## Parts and dimensions

All dimensions below are in millimeters.

| Part | Initial geometry and placement |
| --- | --- |
| Base cube | 20 × 20 × 20; centered in X and Y on the robot's overall bounds, with its bottom on the ground at Z = 0 |
| Base fiducial block | 16 × 16 × 8; placed at the robot's base fiducial, with the displayed fiducial holes cut into it |
| Limb supports | Paraboloid supports, 11 in base diameter and 8 tall, at the limb fiducials; each has an ElecFreakPin cutout |
| Curved connections | Individual Bezier lofts joining the supports to their nearest base-cube faces |

The base's X/Y position accounts for the complete robot, not just the selected body
part. Its bottom stays on the ground when the robot moves. Check the clearance around low limbs and between neighboring supports.
Each limb cone starts on the ground. After its tip is removed, the truncated cone
is stretched only in Z back to its original 8 mm height, keeping its 11 mm base
diameter. For placement, its truncated top is moved to local Z = 0 and aligned
with the fiducial's center plane, halfway along the pin. The cone surrounds the
pin's outer half instead of touching only its end. The wide base sits 8 mm behind
the center plane and is the attachment face for the connection to the cube.
The pin cutout stays at its registered hardware pose and original dimensions.

## Adjust a connection

Select a generated **loft**, rather than the cube or a support, to edit that
connection's curve controls. Each loft has its own controls; adjusting one
connection does not adjust the others. The controls are saved with the project.

When robot edits regenerate the stand, each limb keeps its adjusted connection.
Each handle moves with its attachment point while keeping its edited offset, so
the preferred path stays relatively stable as the robot changes. Check clearances
again after large pose or geometry changes.

Initially, the curve handles follow the attachment surfaces' normals, meaning
the directions perpendicular to those surfaces. Their initial lengths use the
distance between the connection endpoints. Inspect these initial curves before
printing, especially where the nearest cube face produces a tight turn.

Adjust one connection at a time and check it from several angles. Leave clearance
around pin holes and robot parts, and avoid bends that fold back through the
stand. Smooth-looking curves do not by themselves guarantee enough material
around a hole or a printable connection.

The stand joins overlapping sections of a curved connection into one solid while
keeping the saved handle positions. Increasing that connection's slice count
gives a finer approximation of the curve and creates more geometry.

If a connection cannot be generated, the cube, fiducial block, and limb supports
remain visible. Other connections are still generated, and the failed connection
is identified in the application log.

For general background on curved connections, see [Bezier Loft](BezierLoft.md).
