# Modeling and Scripts with MCP

Use this guide after [connecting an MCP client](UsingMCPServer.md). The examples
change the active CaDoodle project. Create a test project with `new_project`
before experimenting, and save any work you want to retain before switching
projects.

Examples below show the `params` object of a JSON-RPC `tools/call` request.
An MCP client can call the named tool directly with its `arguments`. For curl,
wrap an example in the following envelope and POST it to your `/mcp` endpoint:

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "name": "get_current_state",
    "arguments": {}
  }
}
```

Read each response before issuing a dependent request. Most results are JSON
inside text content blocks. Stop on `isError: true`, `success: false`, or an `error` field in the decoded
result. Inspect the error before continuing with an assumed object name or index.

## Discover objects and operations

1. Call `get_current_state` to inspect the active project and timeline.
2. Call `get_csgs` for actual object names and geometry details.
3. Call `get_operation_types` for supported operation names and their
   `inputSchema` definitions.
4. Use `add_operation` with parameters from the selected schema.
5. Read the resulting scene again, then use `take_screenshot` to inspect it.

For example, to change an existing object to a colored solid:

```json
{
  "name": "add_operation",
  "arguments": {
    "operationType": "ToSolid",
    "params": {
      "names": ["object-name"],
      "color": "#3388cc"
    }
  }
}
```

Replace `object-name` with a name from `get_csgs`. Display names and internal
object names can differ; use the returned internal name for operations.

For palette geometry, call `get_shapes_palette`, choose a returned name or
description, and pass it to `add_shape_by_name`. Discover available palette
entries instead of assuming that every installation has the same catalog.

### Transforms and workplanes

Modeling distances are millimeters and angles are degrees. Modeling transform
objects use `x`, `y`, `z`, `rotateTilt`, `rotateAzimuth`, and `rotateElevation`.
The legacy aliases `rotateX`, `rotateY`, and `rotateZ` correspond to azimuth,
elevation, and tilt, respectively; they are not Cartesian Euler rotations.

Workplane and Robot Lab poses use `x`, `y`, `z`, `tilt`, `azimuth`, and
`elevation` instead. `set_workplane` replaces the entire pose: omitted
coordinates are zero. An empty argument object resets it to the origin.

For a drop to the workplane, use `MoveCenter` with `drop: true` and the names
of the objects to move. Submit one operation per object when each object
should independently touch the plane. A multi-object move uses a shared
translation. Consult the operation schema for an explicit `workplane` pose.

Bézier loft uses two object names and two explicit world-space contact
transforms in place of the UI's two surface clicks. Local Z defines each
contact's outward normal. Use the field names in the `BezierLoft` schema
returned by `get_operation_types`.

### Generated parameters

Some controls appear only after an operation generates its shapes. Call
`get_parameters` on the resulting object's `csgName`, then call `set_parameter`
with the returned parameter key and desired value. A unique parameter-name
suffix is also accepted; ambiguous suffixes are rejected.

Numeric parameter reads currently expose the stored raw value, while numeric
writes use the parameter's millimeter setter. Do not assume every numeric
value returned by `get_parameters` is already in millimeters.

This is how to edit fillet size and face choices, linear pattern counts and
spacing, and radial pattern counts and radius. Avoid adding guessed fields to
`add_operation`; unsupported operation parameters are rejected.

## Submit a project script

Script tools execute trusted code on the computer running CaDoodle with the
application's permissions. Only submit code you have reviewed and trust.

Create geometry from a Groovy script:

```json
{
  "name": "submit_script_file",
  "arguments": {
    "filename": "part.groovy",
    "contents": "import eu.mihosoft.vrl.v3d.Cube\nreturn new Cube(20).toCSG()\n"
  }
}
```

The tool writes UTF-8 source alongside the active `.doodle` file and adds an
`AddFromFile` operation to the timeline. The response includes `operationIndex`,
`operationName`, `operationType`, `filename`, and the host-local `path`.
Keep the returned index for subsequent reads and edits.

The stored filename has an operation-specific prefix. Submitting
`part.groovy` again creates a separate source file and operation instead of
replacing the earlier submission. To change an existing script, use
`update_script_file`.

A submission filename must be a filename with an extension supported by the
running application's scripting engines. Paths, directory separators, and
nested `.doodle` files are rejected. The project must be initialized and idle.

## Read and update an existing script

Call `list_script_files` to find project-owned sources and their current
operation indexes. This also discovers direct `AddFromFile` imports made
through the UI.

Read a source using its index. In this example, replace `3` with the index
returned for your file:

```json
{
  "name": "read_script_file",
  "arguments": {"operationIndex": 3}
}
```

The response includes the complete `contents`. Update it by sending a full
replacement, rather than a patch:

```json
{
  "name": "update_script_file",
  "arguments": {
    "operationIndex": 3,
    "contents": "import eu.mihosoft.vrl.v3d.Cube\nreturn new Cube(30).toCSG()\n"
  }
}
```

Updating writes to the same source file and regenerates from its existing
operation, including downstream geometry. It preserves the timeline cursor.
Regeneration must be enabled. Refresh the script list after timeline insertions
or removals because indexes can change.

The file tools access regular files owned by the active project. They reject
symlink targets and paths outside the project. Listing can include imported
binary geometry, but reading requires valid UTF-8 and updating also requires
a supported script filename. Nested project files are not editable scripts.

### Script failures

The geometry kernel can catch a script error and return a pink fallback cube.
Successful file storage and completed regeneration do not prove that the code
executed successfully. Inspect `get_csgs`, a screenshot, and the application
log before accepting the result.

If regeneration fails after a write, the edited source remains on disk. Read
it back, correct it, and update the same operation. Do not resubmit repeatedly
unless you intend to create additional operations.

## Timeline control

Use `undo` and `redo` to move through history, or `set_timeline_position` with
an `operationIndex` to display the scene through a specific operation. Operation
indexes are zero-based. The returned `currentOperationIndex` is the kernel's
cursor, the count of applied operations, rather than the index of the last
operation.

`remove_operation` permanently removes an operation from the current timeline;
`regenerate` recomputes geometry and moves the cursor to the end, unlike a script
update, which preserves the cursor. `unfreeze_timeline` clears a frozen operation
and reloads the project. See the [reference](../developer/MCPReference.md) for
their different identifier fields. Read fresh timeline state before using an
index obtained prior to another edit.

## Save and export

Call `save_project` to save the active `.doodle` project and obtain its path.
Use `list_projects` to discover local projects and `open_project` with a
host-local `.doodle` path or project source ZIP to switch projects.
`new_project` and `open_project` clear the selection.

To export visible geometry and project source:

```json
{
  "name": "export_project",
  "arguments": {
    "directory": "/path/to/new-export-directory",
    "formats": ["stl", "step"],
    "source": true,
    "notes": true,
    "manifold": true
  }
}
```

Choose an output directory that does not already exist, has an existing parent,
and is outside the project directory. All paths belong to the CaDoodle host.
Available geometry formats are `stl`, `obj`, `svg`, `3mf`, `step`, `blend`, and
`freecad`. Source export produces a ZIP; notes export includes BOM information.

Set export options explicitly for reproducible workflows. Install and configure
Blender or FreeCAD exporters in the UI before requesting their formats.
External editable conversion operations also require their applications.
At least one geometry format, source export, or notes export must be requested;
`manifold: true` requires `stl` in `formats`.
Kernel export and geometry failures are not uniformly propagated as tool
errors, so inspect the returned output files before distributing them.

## Capture the result

Center the model in the camera:

```json
{
  "name": "move_camera",
  "arguments": {"preset": "fit"}
}
```

Then capture a PNG:

```json
{
  "name": "take_screenshot",
  "arguments": {"width": 1280, "height": 720}
}
```

The result includes an image content block and text metadata containing the
saved path. To choose a location, supply `path` with an absolute PNG path on
the CaDoodle host. Capture shows the live 3D view, rather than the entire
application window.

For repeatable issue reports, record `get_camera_state`, the current geometry
and timeline state, and the source script alongside the screenshot. Camera
presets include `home`, `front`, `left`, `back`, `right`, `top`, `bottom`, and
`fit`. The `fit` preset recenters the camera but retains its current zoom and
orientation; set `zoom` explicitly if the model is clipped or too small.
`move_camera` normally waits for the focus animation, up to `timeoutMs`
(default 30000). Reaching that wait limit can still return success before the
animation finishes.

## Robot Lab

Call `get_robot_options` before constructing Robot Lab operations. Its catalog
may require network access. Use the returned limb names and controller types
with the `MakeRobot`, `AddRobotLimb`, `AddRobotController`, and `ModifyLimb`
operation schemas from `get_operation_types`. Robot poses use the same
`tilt`, `azimuth`, and `elevation` naming as workplane poses.

For every tool's parameters, output fields, and limitations, continue to the
[MCP API reference](../developer/MCPReference.md).
