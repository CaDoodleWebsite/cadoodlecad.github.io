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

The three pins form one **hole visualizer** in the robot's body parts. It is
generated whenever the robot is loaded or its body CAD is rebuilt, including
robots loaded from XML that have never had a placement operation.

The visualizer follows the robot's stored transform. Use **Make Robot** to
change its location instead of moving or resizing it as an independent shape.
It stays attached when the robot moves and is regenerated from that transform
when the robot is reopened.

## Cancel, undo, and save

Press **Esc** or cancel placement to keep the previous fiducial. If you just
created the robot, canceling placement leaves it as a robot.

Confirming placement adds **Set Robot Fiducial** to the [timeline](Timeline.md).
This operation saves the frame change, rather than a separate marker mesh, and
can be undone to restore the previous fiducial location.

## Robot Lab tabs

- **Main page**: the **Make Robot** button, controller and capability information,
  and buttons for selecting installed devices.
- **Parts options**: add controllers, wheels, legs, and arms after choosing a robot.
- **Robot Scripts**: work with the robot's scripts and their diagnostics.
- **Advanced**: physics and game-controller controls.

Limb option buttons show the wheels, legs, or arms they attach. Hover over an
option to see its name and type.
