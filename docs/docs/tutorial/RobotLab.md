# Robot Lab

Robot Lab turns the shapes in your project into a robot. Open the panel with
**Robot Lab** in the side drawer. Use **Make Robot** on its main page to create a
robot from a selected object and place its reference marker, called a fiducial.

<img src="../img/buttons/newRobot.png" alt="Make Robot icon" class="ui-button-icon">

## Create a robot and place its fiducial

1. Place and position the object that will become the robot body.
2. Select the object and click **Make Robot**. The object becomes a robot and
   fiducial placement starts.
3. Move the pointer over a surface of the selected robot body. The three-pin
   preview follows that surface and its orientation.
4. Click the surface to set the robot's kinematics center and coordinate frame
   (zframe) at that location.

Only surfaces of the objects selected when placement started are valid
placement targets. Moving over other geometry or the ground leaves the preview
where it was; clicking there does not confirm placement.

The body stays in the same position and orientation in the workspace. Placing
its fiducial changes the reference frame used for robot motion instead of moving
the body.

## Reposition an existing fiducial

Select an existing robot and click **Make Robot** again. The same button stays
available and starts fiducial placement instead of creating a duplicate robot.
Hover over a surface of the selected object, then click to confirm the new location
and surface orientation.

Repositioning keeps both the body and its limbs in place in the workspace. Each
limb's base reference is adjusted to compensate for the new robot frame.
The existing fiducial hole moves to the new location instead of leaving another
fiducial behind.

The new location is saved in the original **Make Robot** operation. The project
regenerates from that operation, including later groups, so an existing cutout
updates to the new location. A save is requested after regeneration.

## Cut the fiducial into the base

The fiducial is a selectable hole object created by **Make Robot**. Its object
name comes from that operation and stays the same when the project regenerates.
It is movement- and resize-locked, so use **Make Robot** to reposition it.

Select the fiducial and the base, then use **Group** to subtract the three-pin
cutout. The hole becomes a hidden group member. The grouped base remains
movable, while its fixed-size features prevent resizing the cutout.

## Preview dimensions

The preview contains three **ElecFreakPin RoundRound** vitamin parts. Their
centers form an L at these coordinates in the placement frame:

| Pin | X (mm) | Y (mm) |
| --- | ---: | ---: |
| Origin | 0 | 0 |
| X reference | 8 | 0 |
| Y reference | 0 | 8 |

Each pin's Z midpoint lies on the placement surface. The preview follows the
surface orientation, including when the surface is tilted.

The three pins form one named **hole object** in the project. **Make Robot**
recreates it during regeneration using the location stored in that operation.
It stays attached when the robot moves.

## Cancel, undo, and save

Press **Esc** or cancel placement to keep the previous fiducial. If you just
created the robot, canceling placement leaves it as a robot.

Confirming placement updates **Make Robot** in the [timeline](Timeline.md)
instead of adding another placement operation. Saving and reopening the project
retains the fiducial location and its stable object name.

## Robot Lab tabs

- **Main page**: **Make Robot** and, when a robot is selected,
  [**Calibration Stand**](CalibrationStand.md), controller and capability information,
  and buttons for selecting installed devices.
- **Parts options**: add controllers, wheels, legs, and arms after choosing a robot.
- **Robot Scripts**: work with the robot's scripts and their diagnostics.
- **Advanced**: physics and game-controller controls.

Limb option buttons show the wheels, legs, or arms they attach. Hover over an
option to see its name and type.
