# Interface Guide

This page maps every button in the CaDoodle interface to what it does. It
covers the dashboard, the main workspace toolbar, the settings window, the
export window, and the pop-up dialogs.

## Dashboard

The dashboard is the first screen CaDoodle shows. It lists your existing
`.doodle` projects and offers two buttons:

|  |  |
|---|---|
| <img src="../img/buttons/newFile.png" alt="New Doodle icon" class="ui-button-icon"> **New Doodle** | Creates a new empty project and opens it in the workspace. |
| <img src="../img/buttons/copy.png" alt="Copy Doodle icon" class="ui-button-icon"> **Copy Doodle...** | Duplicates an existing project, including its history, so you can branch off a variation without touching the original. |

## Main workspace

### Top bar

|  |  |
|---|---|
| <img src="../img/buttons/CADoodleHome.png" alt="Home icon" class="ui-button-icon"> **Home** | Returns to the dashboard so you can open another project. |
| <img src="../img/buttons/newFile.png" alt="New Doodle icon" class="ui-button-icon"> **New Doodle** | Starts a new empty project without leaving the app. |
| **Import** | Opens a file chooser for models and scripts. CaDoodle accepts STL, SVG, GROOVY, OBJ, 3MF, STEP, BLEND, FCStd, SCAD, ZIP, and other `.doodle` files. Imported files become shapes on the workspace. See [Import and Export](ImportExport.md). |
| **Export...** | Opens the export window. See [Import and Export](ImportExport.md). |
| <img src="../img/buttons/newRobot.png" alt="Make Robot icon" class="ui-button-icon"> **Make Robot** | Creates a robot from the selected object and starts fiducial placement. For an existing robot, repositions its fiducial. See [Robot Lab](RobotLab.md). |
| **Settings** | Opens the settings window. See [Settings](SettingsPage.md). |

### View controls

|  |  |
|---|---|
| <img src="../img/buttons/home.png" alt="Home View icon" class="ui-button-icon"> **Home View** | Resets the camera to the default view of the workspace. Shortcut: `P`. |
| <img src="../img/buttons/fit.png" alt="Fit View icon" class="ui-button-icon"> **Fit View** | Reframes the camera on the current selection. Shortcut: `F`. |
| <img src="../img/buttons/zoomIn.png" alt="Zoom In icon" class="ui-button-icon"> **Zoom In** / <img src="../img/buttons/zoomOut.png" alt="Zoom Out icon" class="ui-button-icon"> **Zoom Out** | Move the camera closer or farther. Shortcut: `+` and `-`. |
| <img src="../img/buttons/perspective.png" alt="Camera toggle icon" class="ui-button-icon"> **Camera toggle** | Switches between perspective and orthographic projection. The icon shows the mode you would switch to. Use orthographic when you need to trust on-screen measurements. |

### Helpers

|  |  |
|---|---|
| <img src="../img/buttons/ruler.png" alt="Ruler icon" class="ui-button-icon"> **Ruler Tool** | Places a ruler on the workspace for measuring. Shortcut: `R`. See [Ruler and Workplane](RulerWorkplane.md). |
| <img src="../img/buttons/Sketcher.png" alt="Workplane icon" class="ui-button-icon"> **Workplane Tool** | Places a workplane anywhere in the scene. Shortcut: `W`. See [Ruler and Workplane](RulerWorkplane.md). |
| <img src="../img/buttons/workplaneToObject.png" alt="Object Workplane icon" class="ui-button-icon"> **Object Workplane** | Moves the workplane onto the selected shape's surface. Shortcut: `E`. See [Ruler and Workplane](RulerWorkplane.md). |
| <img src="../img/buttons/drop.png" alt="Drop To Workplane icon" class="ui-button-icon"> **Drop To Workplane** | Drops the selected shapes down onto the workplane. Shortcut: `D`. See [Ruler and Workplane](RulerWorkplane.md). |
| <img src="../img/buttons/search.png" alt="Search icon" class="ui-button-icon"> **Search** | Turns the shapes palette into a text field so you can filter shapes by name instead of browsing the grid. |

### Editing (Advanced mode)

These buttons appear in the toolbar when advanced features are enabled in
Settings. Several are only enabled when a shape (or several shapes) is
selected.

|  |  |
|---|---|
| <img src="../img/buttons/breakUp.png" alt="Break into parts icon" class="ui-button-icon"> **Break into parts** | Separates disconnected pieces of a mesh or group into individually selectable objects. See [Break Into Parts](BreakUp.md). |
| <img src="../img/buttons/simplify.png" alt="Simplify mesh icon" class="ui-button-icon"> **Simplify mesh** | Reduces mesh detail on selected objects. See [Simplify Mesh](SimplifyMesh.md). |
| <img src="../img/buttons/Script-Tab-Blender.png" alt="Blender icon" class="ui-button-icon"> **Convert Object to Blender** | Hands the selected object to Blender for further editing. Requires the Blender plugin. See [Convert to External Editors](ConvertToExternalEditors.md). |
| <img src="../img/buttons/Script-Tab-FreeCAD.png" alt="FreeCAD icon" class="ui-button-icon"> **Convert Object to FreeCAD** | Hands the selected object to FreeCAD for further editing. Requires the FreeCAD plugin. See [Convert to External Editors](ConvertToExternalEditors.md). |
| <img src="../img/buttons/Script-Tab-OpenSCAD.png" alt="OpenSCAD icon" class="ui-button-icon"> **Convert Object to OpenSCAD** | Hands the selected object to OpenSCAD for further editing. Requires the OpenSCAD plugin. See [Convert to External Editors](ConvertToExternalEditors.md). |
| <img src="../img/buttons/hull.png" alt="Hull icon" class="ui-button-icon"> **Hull** | Builds the convex hull of the selected shapes. See [CSG Operations](CSGOperations.md). |
| <img src="../img/buttons/intersect.png" alt="Intersect icon" class="ui-button-icon"> **Intersect** | Groups the selected shapes with an AND operation, keeping only shared volume. See [CSG Operations](CSGOperations.md). |
| <img src="../img/buttons/xor.png" alt="XOR icon" class="ui-button-icon"> **Symmetric Difference (XOR)** | Groups the selected shapes with an XOR operation. See [CSG Operations](CSGOperations.md). |
| <img src="../img/buttons/bend.png" alt="Bend icon" class="ui-button-icon"> **Bend (Sweep) Selected Surface** | Bends a selected face along a curve. See [Extrude and Bend](ExtrudeBend.md). |
| <img src="../img/buttons/extrude.png" alt="Extrude icon" class="ui-button-icon"> **Extrude Selected Surface** | Extrudes a selected face into a solid. See [Extrude and Bend](ExtrudeBend.md). |
| <img src="../img/buttons/fillet.png" alt="Fillet icon" class="ui-button-icon"> **Fillet or Chamfer** | Rounds or bevels the edges of a shape. See [Fillet and Chamfer](FilletChamfer.md). |
| <img src="../img/buttons/distribute.png" alt="Pattern Copy icon" class="ui-button-icon"> **Pattern Copy (Linear / Hexagonal)** | Copies the selected shapes in a line, or arranges them in a hexagonal layout. See [Pattern Copy](PatternCopy.md). |
| <img src="../img/buttons/boltHolePattern.png" alt="Circular Pattern icon" class="ui-button-icon"> **Circular Pattern** | Copies the selected shapes around a center point. Set the count in the shape's settings. See [Pattern Copy](PatternCopy.md). |
| <img src="../img/buttons/bezier-loft.png" alt="Bezier Loft icon" class="ui-button-icon"> **Bezier Loft** | Builds a curved transition between two shape surfaces. See [Bezier Loft](BezierLoft.md). |

### Object operations

|  |  |
|---|---|
| <img src="../img/buttons/group.png" alt="Group icon" class="ui-button-icon"> **Group** | Combines selected shapes into a single object (sum/OR). Shortcut: `Ctrl` + `G`. |
| <img src="../img/buttons/ungroup.png" alt="Ungroup icon" class="ui-button-icon"> **Ungroup** | Splits a group back into its constituent objects. Shortcut: `Ctrl` + `Shift` + `G`. |
| <img src="../img/buttons/holes.png" alt="Hole icon" class="ui-button-icon"> **Hole** | Marks the selected shape as a hole so it subtracts from solids it is grouped with. Shortcut: `H`. |
| <img src="../img/buttons/align.png" alt="Align icon" class="ui-button-icon"> **Align** | Snaps shapes into aligned positions along axes. Shortcut: `L`. See [Tips & Shortcuts](TipsAndShortcuts.md). |
| <img src="../img/buttons/mirror.png" alt="Mirror icon" class="ui-button-icon"> **Mirror** | Mirrors the selection. Shortcut: `M`. See [Mirror](Mirror.md). |
| <img src="../img/buttons/magnet.png" alt="Cruise icon" class="ui-button-icon"> **Cruise** | Seats the selection on the workplane so you can start modeling on top of it. Shortcut: `C`. See [Cruise](Cruise.md). |
| <img src="../img/buttons/lock.png" alt="Lock icon" class="ui-button-icon"> **Lock Changes** | Locks the selected shapes so they cannot be moved or edited. The icon toggles between locked and unlocked. Shortcut: `Ctrl` + `L`. |
| <img src="../img/buttons/darkBulb.png" alt="Hide icon" class="ui-button-icon"> **Hide** | Hides the selected shapes. Shortcut: `Ctrl` + `H`. See [Hide and Show](HideShow.md). |
| <img src="../img/buttons/darkBulb.png" alt="Show Hidden Shapes icon" class="ui-button-icon"> **Show Hidden Shapes** | Brings hidden shapes back, or reveals everything with **Show All**. Shortcut: `Ctrl` + `Shift` + `H`. See [Hide and Show](HideShow.md). |
| <img src="../img/buttons/copy.png" alt="Copy icon" class="ui-button-icon"> **Copy** / <img src="../img/buttons/paste.png" alt="Paste icon" class="ui-button-icon"> **Paste** | Duplicate the selection and paste a copy. Shortcuts: `Ctrl` + `C`, `Ctrl` + `V`. |
| <img src="../img/buttons/trash.png" alt="Delete icon" class="ui-button-icon"> **Delete** | Removes the selection. Shortcut: `Backspace` or `Delete`. |
| <img src="../img/buttons/back.png" alt="Undo icon" class="ui-button-icon"> **Undo** / <img src="../img/buttons/forward.png" alt="Redo icon" class="ui-button-icon"> **Redo** | Step backward and forward through the timeline. Shortcuts: `Ctrl` + `Z`, `Ctrl` + `Y`. |

### Drawers and side panels

|  |  |
|---|---|
| <img src="../img/buttons/drawerOpen.png" alt="Drawer icon" class="ui-button-icon"> **Shapes palette drawer** | Opens and closes the shapes palette drawer. The icon flips when the drawer opens or closes. |
| <img src="../img/buttons/drawerOpen.png" alt="Timeline icon" class="ui-button-icon"> **Timeline** | Opens the timeline panel listing every step of the project. Click a step to inspect the model at that point; move the cursor to branch from it. See [Timeline](Timeline.md). |
| <img src="../img/buttons/tree.png" alt="Component Tree icon" class="ui-button-icon"> **Component Tree** | Opens the component tree, a hierarchical list of the objects in the project. Each entry has its own visibility toggle. |
| <img src="../img/buttons/robot-3.png" alt="Robot Lab icon" class="ui-button-icon"> **Robot Lab** | Opens the Robot Lab panel, described below. |

## Robot Lab

Robot Lab assembles a wheeled robot from the shapes on your workspace. See [Robot Lab](RobotLab.md).

|  |  |
|---|---|
| <img src="../img/buttons/newRobot.png" alt="Make Robot icon" class="ui-button-icon"> **Make Robot** | Creates a robot from the selected object and starts fiducial placement, or repositions the fiducial of a selected robot. |

Select a body object and click **Make Robot**, then click a surface of that
body to place the fiducial. Select an existing robot and use the same button
to reposition its fiducial while keeping the body and limbs in place. See the
[placement and cancellation steps](RobotLab.md#create-a-robot-and-place-its-fiducial).
The limb options appear as buttons; each shows the wheels or legs it will attach.

## Settings

The settings window is organized into tabs:

### Basic tab

|  |  |
|---|---|
| **Reset UI Defaults** | Restores the default interface layout. |
| **Browse...** | Chooses where your project files live. |
| **Language** | Opens the language picker. CaDoodle ships with 61 languages. |
| Checkboxes and dropdowns | Toggles such as advanced features, advanced mode, updates on launch, style and colors, and default number of sides. |

### Server tab

|  |  |
|---|---|
| **Start Server** | Starts the MCP server so other tools can drive CaDoodle. |
| **Connect** | Connects CaDoodle to an existing server. |
| **Test** | Runs a connection test against the configured address and port. |

See [Using the MCP Server](UsingMCPServer.md) for setup details.

## Export window

|  |  |
|---|---|
| <img src="../img/buttons/export-button.png" alt="Export icon" class="ui-button-icon"> **Export...** | Writes the model to the formats you choose, including STL and project source. Blender and FreeCAD formats require their plugins. See [Import and Export](ImportExport.md). |

## Pop-up dialogs

### Change Options dialog

When an edit would conflict with later steps in the timeline, CaDoodle asks
how to proceed:

|  |  |
|---|---|
| **Continue** | Applies the change and erases the conflicting later work. Shortcut: `C`. |
| **Insert** | Inserts the change at the current timeline position and keeps the steps after it. Shortcut: `I`. |
| **Abort** | Cancels the edit and leaves the timeline untouched. Shortcut: `A`. |

### STL repair dialog

When an imported STL has mesh problems, CaDoodle offers to fix it:

|  |  |
|---|---|
| **Yes, Fix It** | Runs ADMesh to attempt an automatic repair. Requires the ADMesh plugin. |
| **No** | Imports the file as-is. |

### Custom color dialog

The shapes palette color picker includes a **Custom color...** button that
opens a dialog with **Use color** and **Cancel**.

## Keyboard shortcuts

Every button above that has a shortcut is listed with its key binding in
[Keyboard Shortcuts](KeyboardShortcuts.md).