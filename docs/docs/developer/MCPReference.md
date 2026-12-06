# MCP API reference

CaDoodle exposes 32 tools over MCP for scene inspection, modeling, scripts, projects, Robot Lab, and the 3D view. This reference describes the current server implementation. Use [MCP server setup](../tutorial/UsingMCPServer.md) to connect and [MCP scripting](../tutorial/MCPScripting.md) for the script workflow.

Clients SHOULD refresh `tools/list` after reconnecting or updating CaDoodle. Call `get_operation_types` for the installed operation schemas instead of inferring parameters from UI labels.

## Transport and protocol

The endpoint is `http://127.0.0.1:<port>/mcp`. CaDoodle randomly selects the port on first start, persists it for later starts, and lets you change it in Settings. Use that configured port instead of assuming a fixed desktop default. After changing the port while the server is running, disable and re-enable the server to apply it. The server binds to IPv4 loopback and rejects non-loopback peers. It exposes host-local capabilities without authentication. Script and repository operations execute trusted code with the application's permissions; clients MUST obtain trusted source code before submitting it.

| HTTP request | Behavior |
| --- | --- |
| `POST /mcp` | UTF-8 JSON-RPC request; replies as `application/json; charset=utf-8` |
| `GET /mcp` | HTTP 405; no SSE listener or event stream |
| `OPTIONS /mcp` | HTTP 204 with CORS headers |
| Other methods on `/mcp` | HTTP 405, including `DELETE` |
| `GET /` | Plain-text endpoint hint |

Send `Content-Type: application/json`. CORS allows any origin and the headers `Content-Type`, `Accept`, `Mcp-Session-Id`, and `MCP-Protocol-Version`. A single initialize request receives a generated `Mcp-Session-Id` response header, but subsequent requests are not checked against a session store. All clients operate on the same active application project. Tool calls are serialized across clients; UI activity can still cause a busy-project error.

### Initialization

Request:

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"cad-integration","version":"1.0"}}}
```

The result includes `protocolVersion`, `capabilities: {"tools":{}}`, `serverInfo: {"name":"cadoodle","version":"1.0.0"}`, and an `instructions` string. Requested versions `2025-03-26` and `2024-11-05` are echoed. Other or omitted versions receive `2024-11-05`.

Send the initialized notification after initialization:

```json
{"jsonrpc":"2.0","method":"notifications/initialized"}
```

| JSON-RPC method | Parameters and result |
| --- | --- |
| `initialize` | Negotiation as above |
| `notifications/initialized` | Ignored; no response body |
| `notifications/cancelled` | Ignored; does not cancel executing work |
| `ping` | Returns `{}` |
| `tools/list` | Returns `{ "tools": [...] }`; each entry has `name`, `description`, `inputSchema`; no pagination |
| `tools/call` | `name` and optional object `arguments`; returns tool content |

Resources, prompts, subscriptions, progress reporting, and other methods are not implemented. Unknown methods with an ID return JSON-RPC error `-32601`. Unknown notifications receive no response. A request with an ID but no method returns `-32600`. Supported request methods SHOULD always carry an ID; the implementation does not consistently suppress their replies when an ID is omitted.

POST also accepts a JSON array of requests and returns an array of responses. A batch with no responses, or an ignored notification, receives HTTP 202 with no body. Normal JSON-RPC results and protocol errors use HTTP 200. A parsed non-object/non-array payload receives HTTP 400 with `-32700`; malformed JSON and exceptions in HTTP handling currently receive HTTP 500 with `-32603` instead of a uniform parse-error response.

### Tool calls and results

```json
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_selected","arguments":{}}}
```

Example response when nothing is selected:

```json
{"jsonrpc":"2.0","id":2,"result":{"content":[{"type":"text","text":"{\"selected\":[]}"}]}}
```

Most tools return one text block containing serialized JSON. Parse `content[].text` as JSON for these results. `take_screenshot` can also return an image block. There is no `structuredContent` field or advertised output schema. Success normally omits `isError`, rather than setting it to `false`.

Tool exceptions return a text message instead of JSON:

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"Error: Unknown tool: unknown_tool"}],"isError":true}}
```

API failures commonly return JSON text containing `{"success":false,"error":"..."}` and set `result.isError` to `true`. Some inspection functions instead return an `error` field without `success:false`; these do **not** automatically set `isError`. `get_camera_state` can similarly return `success:true` with an error inside `camera`. Clients MUST check both the MCP error flag and the decoded payload before using a result. API-not-ready and missing-tool-name failures occur outside tool dispatch and return JSON-RPC `-32603`.

### Types, names, and indexes

The tool tables below list the advertised input schema. “None” means an empty argument object. Required arguments have no default; optional defaults describe runtime behavior because tool schemas do not publish JSON Schema `default` values. Use JSON numbers for `number` and `integer`, JSON booleans for `boolean`, and arrays for `string[]`.

Top-level tool schemas do not prohibit extra properties, and the dispatcher is not a general JSON Schema validator. Clients SHOULD send only advertised fields. In particular, modeling-operation schemas perform stricter validation than many other tools.

- A **CSG name** is the machine name returned by `get_csgs`, `get_current_state`, or `addedNames`. A user-defined display name is different.
- An **operation index** is a zero-based position in the timeline. Refresh indexes after insertion or deletion.
- `operationId` and `sourceOperationId` are **strings** containing an index, such as `"3"`, or an operation name. Index strings are preferred.
- `currentOperationIndex` is the kernel cursor, the number of applied operations. It is not the same coordinate as a zero-based operation index.
- Filesystem paths refer to the **CaDoodle host**, not the MCP client. No file upload/download transport is implied.
- Modeling translation is in millimeters; rotations are in degrees. Parameter database values have separate read/write semantics described below.

## Scene and selection tools

| Tool | Arguments | Decoded result and behavior |
| --- | --- | --- |
| `get_current_state` | None | `initialized`; when initialized, also `operationCount`, `currentOperationIndex`, `projectName`, `operations`, `csgs`. No top-level `success` field is required. |
| `get_csgs` | None | `success:true`, `csgs` with geometric details for the current timeline state |
| `get_selected` | None | `{ "selected": string[] }`, from the current UI selection snapshot |
| `select_csgs` | Required `names: string[]` | Queues replacement of UI selection; `[]` clears it. Returns `success`, `selected` echoing the input. Hidden objects and grouped members without always-show status are skipped. Use `get_selected` to confirm the resulting asynchronous selection. |

`get_current_state.operations` entries contain `index`, `type`, optional `name`, and optional `addedNames`. Its `csgs` entries contain `name`, `isGroup`, `isInGroup`, `isHidden`, and `isLocked`.

`get_csgs.csgs` entries contain `name`, `isGroup`, `vertexCount`, `isHidden`, `isLocked`, and `isHole`. A group result has `groupName` equal to its name; a grouped member can have `inGroup:true` without a parent identifier. `bounds`, when available, contains `minX`, `minY`, `minZ`, `maxX`, `maxY`, `maxZ` from the CSG's axis-aligned bounds. Hidden and grouped objects can be present; this is not only the visible export list.

## Modeling and parameter tools

| Tool | Arguments | Decoded result and behavior |
| --- | --- | --- |
| `get_operation_types` | None | Array of `{type, description, inputSchema}` for 35 supported operations; see the catalog below |
| `add_operation` | Required `operationType: string`; optional `params: object`, default `{}` | Creates and applies one operation; waits for its thread. Returns `success`, `operationType`, `addedNames`. Does not return an operation index. |
| `get_parameters` | Required `csgName: string` | `success:true`, `parameters`, an object mapping full parameter keys to raw numeric database values or strings |
| `set_parameter` | Required `csgName: string`, `parameterName: string`, `value: string` | Sets a parameter and waits for regeneration/idle. Returns `success`, `csgName`, resolved full `parameterName`, applied `value`, `message`. |
| `set_bounds` | Required `csgName: string`; required numbers `minX`, `minY`, `minZ`, `maxX`, `maxY`, `maxZ` | Appends a `Resize` operation in the current workplane frame. Returns `success`, `csgName`, input `bounds`, `message`. |
| `get_shapes_palette` | None | `success:true`, `categories`, each with `category` and `items` |
| `add_shape_by_name` | Required `name: string` | Fuzzy-matches a palette script basename or description and adds it at the current workplane. Returns `success`, `shapeName`, `git`, `file`, `addedNames`; attempts to select added objects. |
| `get_robot_options` | None | `success:true`, `limbs: string[]`, `controllers: string[]`; exact catalog choices for Robot Lab operations. May access the network. |

`set_parameter.value` is advertised as a **string**, although runtime also accepts a JSON number. For schema-compatible requests, send numeric millimeters as a string, for example `"12.5"`. Numeric writes call the parameter's millimeter setter; numeric reads expose its raw integer `getValue()` representation, rather than a guaranteed millimeter conversion. Do not assume a numeric read can be written back unchanged as millimeters.

Parameter names can be a full key or a unique suffix, including case-insensitive suffix matches. Ambiguous suffixes fail. Missing parameters can return an `available` list. Retrieve keys from the target's current geometry; they can change after regeneration. Fillet size/faces/up-down/inner-outer and pattern counts/spacing/radius are generated shape parameters, not extra `add_operation` fields.

`set_bounds` requires each maximum to be at least its minimum and rejects locked or non-scalable objects. Its bounds use the current workplane frame, while `get_csgs` reports direct CSG bounds; account for a rotated workplane instead of blindly copying bounds between these tools.

The palette comes from the local cached shapes repository. Missing content can yield an empty category list. Items preserve repository metadata, commonly `git`, `file`, `description`, `order`, and `sweep`; they do not have a fixed shape schema. Fuzzy matching can select an unexpected item, so inspect `shapeName`, `git`, and `file`. Palette additions use `Sweep` for sweep entries and `AddFromScript` otherwise, with BOM prevention enabled.

### Operation discovery and invocation

Use the discovered `type` verbatim as `operationType`. The type reported by a timeline/kernel operation need not be the same public alias, particularly `Fillet`.

```json
{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"get_operation_types","arguments":{}}}
```

After obtaining an existing CSG name, a color operation has this shape. Replace `object-name` with that discovered name:

```json
{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"add_operation","arguments":{"operationType":"ToSolid","params":{"names":["object-name"],"color":"#3388cc"}}}}
```

The dispatcher also merges operation fields supplied directly in `arguments`, with nested `params` taking precedence. Use the documented nested form for schema-compatible integrations. Unknown operation types, unknown operation parameter names, null parameter values, non-finite numbers, invalid enums, and fractional integer fields are rejected.

### Shared operation types and defaults

The catalog uses these abbreviations:

| Type | Definition |
| --- | --- |
| `names` | For the 31 general modeling operations, a string or array of strings. This also applies to `bounds`, `toExtrude`, and `toFillet`. |
| `transform` | Object of optional numeric translation/rotation fields listed below; no extra keys |
| `alignment` | String enum `positive`, `negative`, `middle` |
| `axis` | String enum `x`, `y`, `z` |
| `pose` | Robot Lab object of optional numbers `x`, `y`, `z`, `tilt`, `azimuth`, `elevation`; omitted components are zero; no extra keys |

Every operation schema has `additionalProperties:false`. Fields are optional unless the catalog marks them required. Most general-operation `names` fields are optional in the schema, but the MCP layer does **not** fill them from UI selection. Pass target names explicitly for useful modeling results. Robot Lab is the exception: its omitted `names` uses the current selection.

Optional values not explicitly defaulted below are left at the installed kernel operation's defaults. Discovery does not expose those defaults. The current kernel initializes these settings as follows; specify values when repeatable behavior across versions matters.

| Operation | Current kernel defaults |
| --- | --- |
| `Group` | `intersect:false`, `hull:false` |
| `WireMeshView` | `toMesh:false` |
| `ExtrudeSurface` | `sweep:false`, `defz:0`, `defrad:10`, `defstep:64`, `defangle:90`, `defSpiral:0` |
| `Sweep` | `defz:0`, `defrad:10`, `defstep:64`, `defangle:360`, `defSpiral:0` |
| `Simplify` | `simplify:0.5`, `normalAngle:60`; all other numeric controls `0` |
| `BezierLoft` | `sectionCount:12`, `handleExtensionPolicy:"EXTEND_OUTWARD_TO_ENDPOINT_DISTANCE"` |
| `SetMaterial` | Omitted settings retain existing target metadata; nonpositive `infillPercent` and `density` also leave those values unchanged. |

#### Modeling transforms

A `transform` supports exactly these optional **number** fields:

- Translation: `x`, `y`, `z`; aliases `translateX`, `translateY`, `translateZ` take precedence over the corresponding short names.
- Rotation: `rotateTilt`, `rotateAzimuth`, `rotateElevation`.
- Legacy rotation aliases: `rotateX` maps to azimuth, `rotateY` to elevation, `rotateZ` to tilt. The named rotation fields take precedence. These aliases are **not Cartesian Euler angles**.

All omitted transform components are zero. `{}` is an identity transform. A supplied partial workplane replaces the plane with that partial pose; it does not merge coordinates with the current plane. An omitted operation `workplane` uses the current selection-session workplane, or origin if that session is unavailable.

Workplane tools and Robot Lab use the separate `tilt`/`azimuth`/`elevation` vocabulary. Do not put those unprefixed fields in general modeling transforms.

### General operation catalog

All fields in each row are the complete allowed parameter set. `names: names` denotes the string-or-array type above.

| Operation | Parameters | Semantics and special rules |
| --- | --- | --- |
| `Align` | `names: names`, `bounds: names`, `workplane: transform`, `x/y/z: alignment` | Align target objects; `bounds` supplies reference object names, not numeric bounds. |
| `Delete` | `names: names` | Delete targets. |
| `Hide` | `names: names` | Hide targets. |
| `Show` | `names: names` | Show targets. |
| `Lock` | `names: names` | Lock targets. |
| `UnLock` | `names: names` | Unlock targets; spelling is case-sensitive. |
| `ToHole` | `names: names` | Mark targets as holes. |
| `ToSolid` | `names: names`, `color: string` | Mark targets as solid; optional JavaFX web-style color such as `#3388cc`. |
| `WireMeshView` | `names: names`, `toMesh: boolean` | `true` requests wire mesh; `false` requests filled rendering. |
| `Group` | `names: names`, `intersect: boolean`, `hull: boolean` | Group/union, intersection, or hull through the kernel flags. |
| `Xor` | `names: names` | Exclusive-or operation. |
| `UnGroup` | `names: names` | Ungroup targets. |
| `BreakUp` | `names: names` | Break apart targets. |
| `LinearDistribution` | `names: names`, `workplane: transform` | Linear pattern; edit generated parameters for counts and spacing. |
| `RadialDistribution` | `names: names`, `workplane: transform` | Radial pattern; edit generated parameters for count and radius. |
| `Mirror` | `names: names`, `mirrorPlane: axis`, `location: axis`, `workplane: transform` | `location` is an axis alias here, **not** a transform. `mirrorPlane` wins when both are supplied. |
| `MoveCenter` | `names: names`, `workplane: transform`, `location: transform`, `drop: boolean`; also all transform fields directly | Move/rotate targets, or drop to workplane. See placement rules below. |
| `Paste` | `names: names`, `location: transform`; also all transform fields directly | Duplicate targets. Defaults to a translation of `(20,0,0)` when neither location nor direct transform fields is supplied. |
| `Resize` | `names: names`, `workplane: transform`, `height: transform`, `leftFront: transform`, `rightRear: transform`, numeric `minX/minY/minZ/maxX/maxY/maxZ` | Supply all three corner transforms or all six bounds; details below. |
| `ExtrudeSurface` | `names: names`, `toExtrude: names`, `toFillet: names`, `workplane: transform`, `sweep: boolean`, numbers `defz`, `defrad`, `defstep`, `defangle`, `defSpiral` | Extrusion or surface sweep; workplane is the slice plane. Targets prefer `toExtrude`, then alias `toFillet`; an empty target set falls back to `names`. |
| `Fillet` | `names: names`, `toFillet: names`, `workplane: transform` | Fillet/chamfer geometry. Uses `toFillet`, falling back to `names` when empty. No `radius` or `size` operation field; edit generated parameters. |
| `Simplify` | `names: names`; numbers `simplify`, `smoothOut`, `smoothness`, `refineToLength`, `refineToTolerance`, `normalAngle`; integers `calculateNormals`, `smoothByNormals`, `refine` | Passes settings to kernel simplification/refinement setters. No additional numeric ranges are advertised. |
| `SetMaterial` | `names: names`, `materialType: string`, `material: string`, `infillPercent: number`, `density: number` | Sets material metadata through kernel setters; no material enumeration is exposed. |
| `SetUserDefinedName` | **Required** `target: string`, **required** `newUserDefinedName: string` | Both must be nonempty; changes a display name. Uses `target` instead of `names`. |
| `BezierLoft` | **Required** `object1: string`, `object2: string`, `contact1: transform`, `contact2: transform`; optional `sectionCount: integer`, `handleExtensionPolicy: string` | Contacts are world-space poses; local Z supplies each outward normal. Policy enum: `DISABLED`, `EXTEND_OUTWARD_TO_ENDPOINT_DISTANCE`. |
| `AddFromFile` | **Required** `path: string`; `location: transform`, `preventBoM: boolean` | Copy a host-local source into the project and import it. Location defaults to current workplane; BOM prevention defaults to `false`. |
| `Sweep` | **Required** `path: string`; `location: transform`, `preventBoM: boolean`; numbers `defz`, `defrad`, `defstep`, `defangle`, `defSpiral` | Import an SVG sweep profile. Location defaults to current workplane; BOM prevention defaults to `false`. |
| `AddFromScript` | **Required** `git: string`, **required** `file: string`; `location: transform`, `preventBoM: boolean` | Load and execute a repository script when added to the project; location defaults to current workplane. |
| `ConvertToBlender` | `names: names` | Convert to an external editable file; requires the corresponding application. |
| `ConvertToFreeCAD` | `names: names` | Convert to an external editable file; requires the corresponding application. |
| `ConvertToOpenSCAD` | `names: names` | Convert to an external editable file; requires the corresponding application. |

`MoveCenter` defaults to an identity location when no location/direct transform fields are supplied. `location` takes precedence over direct fields for both `MoveCenter` and `Paste`. `drop:true` is mutually exclusive with `location` and every direct transform field; its optional workplane sets the drop plane. A multi-object drop uses a shared kernel translation. For independent placement onto a plane, submit one drop operation per object.

`Resize` rejects a partial corner set or partial bounds set. Bounds maxima must be at least their corresponding minima. If both complete forms are present, the corner form wins. Bounds map to `rightRear=(minX,minY,minZ)`, `leftFront=(maxX,maxY,minZ)`, and `height=(0,0,maxZ)` in the workplane frame. Neither form is schema-required, but supply a complete form to specify a resize.

The `defz`, `defrad`, `defstep`, `defangle`, and `defSpiral` fields are kernel extrusion/sweep settings. Their spellings and numeric types are part of the API; the discovery schema does not define ranges or publish defaults. Current kernel defaults are listed above. Do not infer extra sweep or fillet setters from UI controls.

`AddFromFile` and `Sweep` require an existing local file and an active project. Importing a source already directly in the project uses a separate operation-owned filename; importing that project's own `.doodle` is rejected. These tools copy/import files rather than replacing the active project. Use `open_project` to switch projects.

### Robot Lab operation catalog

Robot `names` is an optional **array of nonempty strings** with at least one item, rather than the general-operation string-or-array type. If omitted, the current selection must be nonempty. Select base/limb parts appropriate to the operation.

| Operation | Parameters | Semantics and defaults |
| --- | --- | --- |
| `MakeRobot` | `names: string[]` | Make selected/named objects a robot base. |
| `AddRobotLimb` | `names: string[]`, **required** `option: string`, `location: pose` | Exact limb name from `get_robot_options`; location defaults to origin. Applies the UI limb rotation offset automatically. |
| `AddRobotController` | `names: string[]`, **required** `option: string`, `location: pose` | Exact controller type from `get_robot_options`; location defaults to origin, without the limb rotation offset. |
| `ModifyLimb` | `names: string[]`, `base: pose`, `tip: pose`, `elbow: pose` | At least one pose is required. `tip` requires an existing robot limb in the active project and runs inverse kinematics; an unsolved tip fails. |

Robot poses are absolute UI placement poses, with millimeters and degrees. Catalog names are matched exactly; unknown or ambiguous options fail. Catalog access can require a network connection, and applying an addition can load CAD/scripts.

## Project tools

| Tool | Arguments | Decoded result and behavior |
| --- | --- | --- |
| `list_projects` | None | Array of `{name, path, timeCreated}` for local projects; no success wrapper |
| `new_project` | None | Creates and switches to a new project; returns `success`, `name`, `path`, `timeCreated` |
| `open_project` | Required `path: string` | Opens a `.doodle` or imports a source `.zip`; returns the same fields as `new_project` |
| `save_project` | None | Saves the active project; returns `success`, absolute `path` |
| `export_project` | Required `directory: string`; optional `formats: string[]` default `[]`; optional booleans `source`, `notes`, `manifold`, each default `false` | Exports selected categories of output; returns `success`, absolute `directory`, and `files: string[]` of output paths |

New/open clear selection and the existing view, switch the active project, and initialize it before returning. Busy or uninitialized current projects prevent switching. Source ZIP import creates a uniquely suffixed directory in the CaDoodle workspace; the archive must have exactly one top-level `.doodle` file.

Export rules:

- `directory` is the new output directory itself, not an existing parent. Its parent must already exist, and the output must be outside the active project directory.
- `formats` accepts exactly `stl`, `obj`, `svg`, `3mf`, `step`, `blend`, `freecad`; duplicates are removed. Geometry export uses visible parts.
- `source:true` saves the project and packages its directory as a source ZIP, including project assets. `notes:true` copies BOM note and CSV files.
- Select at least one geometry format, `source`, or `notes`.
- `manifold:true` requires `stl` and enables non-manifold-triangle prevention for the export.
- Install Blender/FreeCAD exporters through the UI before requesting `blend`/`freecad`. No installation dialog is provided through MCP.
- Export configures each visible CSG's export formats and filename-derived name; refresh scene names afterward if needed. A failed export can leave a partial output directory.

Example tool arguments, assuming the host directory `/home/user/exports` already exists and `bracket` does not:

```json
{"directory":"/home/user/exports/bracket","formats":["stl","step"],"source":true,"notes":true,"manifold":true}
```

## Timeline and workplane tools

| Tool | Arguments | Decoded result and behavior |
| --- | --- | --- |
| `undo` | None | Undoes one operation; returns `success`, `currentOperationIndex`. Fails at the undo boundary. |
| `redo` | None | Reapplies the next operation; returns `success`, `currentOperationIndex`. Fails at the redo boundary. |
| `set_timeline_position` | Required `operationIndex: integer` | Shows the timeline through that zero-based operation; returns `success`, kernel `currentOperationIndex`. Valid input is `0` through `operationCount-1`. |
| `unfreeze_timeline` | Required `operationIndex: integer` | Clears a frozen operation and reloads the project; returns `success`. Index must exist. |
| `remove_operation` | Required `operationId: string` | Deletes an indexed/named operation; returns `success`, `removedIndex`, `removedType`, `message`. Cannot remove the timeline's only operation. |
| `regenerate` | Optional `sourceOperationId: string`, default current operation | Regenerates from that operation, then moves the visible timeline to its end. Returns `success`, `sourceIndex`, `sourceType`, `message`. |
| `get_workplane` | None | Returns `success`, numeric `x`, `y`, `z`, `azimuth`, `elevation`, `tilt` |
| `set_workplane` | Optional numbers `x`, `y`, `z`, `azimuth`, `elevation`, `tilt`, each default `0` | Replaces the active plane; returns the same fields as `get_workplane`. `{}` resets to origin. |

Timeline/workplane controls require an initialized, idle project. Workplane values must be finite; unknown coordinate keys fail. Setting the plane does not append a modeling operation. Workplane rotations use unprefixed named angles, unlike general modeling transforms.

When `regenerate` receives an explicit source ID, `sourceIndex` is the resolved zero-based index. When omitted, the implementation reports the kernel current cursor in that field. Do not use the omitted-source result as a stable operation identifier. Regeneration's end-of-timeline behavior differs from `update_script_file`, which preserves the prior cursor.

## Script file tools

See [MCP scripting](../tutorial/MCPScripting.md) for a complete submit/edit workflow. These tools write and execute source on the CaDoodle host.

| Tool | Arguments | Decoded result and behavior |
| --- | --- | --- |
| `submit_script_file` | Required `filename: string`, `contents: string` | Stores UTF-8 source beside the active `.doodle`, adds a real `AddFromFile`, waits for its thread, and returns a file descriptor |
| `list_script_files` | None | `success:true`, `files`, an array of descriptors for direct `AddFromFile` timeline operations, including UI imports |
| `read_script_file` | Required `operationIndex: integer` | Returns a descriptor plus complete UTF-8 `contents` |
| `update_script_file` | Required `operationIndex: integer`, `contents: string` | Replaces the existing source, regenerates from the same operation, and returns a descriptor. Preserves the timeline cursor. Empty replacement contents are allowed. |

A descriptor contains `success:true`, `operationIndex`, `operationType`, `operationName`, `filename` relative to the project root, and absolute `path`. The stored filename includes an operation-specific prefix. Reusing a submitted filename creates a separate source instead of replacing an earlier submission.

Submission accepts a filename rather than a path. Path separators, drive prefixes, nested `.doodle` submissions, and extensions unsupported by the installed scripting engine are rejected. There is no MCP tool that lists supported script extensions. Read/update address direct `AddFromFile` operations only, not `AddFromScript`, `Sweep`, subclasses, or arbitrary paths.

All source access is constrained to regular project-owned files without symlink components. Listing can include binary geometry imports; reading requires valid UTF-8. Updating additionally validates the file extension and rejects malformed existing UTF-8, nested `.doodle` files, busy projects, or disabled regeneration before writing.

Example submission arguments:

```json
{"filename":"part.groovy","contents":"import eu.mihosoft.vrl.v3d.Cube\nreturn new Cube(20).toCSG()\n"}
```

A successful storage/regeneration result does **not** certify script evaluation. The kernel can catch script errors and produce a pink fallback cube. Inspect geometry, screenshots, and the application log. If execution/regeneration fails after a write, source remains on disk for correction; the API does not promise rollback.

## Camera and screenshot tools

| Tool | Arguments | Decoded result and behavior |
| --- | --- | --- |
| `get_camera_state` | None | `success:true`, `camera` with `x`, `y`, `z`, `panAngle`, `tiltAngle`, `zoom`; `camera.error` can appear if the view is unavailable |
| `move_camera` | Optional `preset: string`; optional numbers `x`, `y`, `z`, `tilt`, `azimuth`, `elevation`, `zoom`; optional `timeoutMs: integer`, default `30000` | Moves the view and waits for the focus animation thread. Returns `success`, optional normalized `preset`, and `camera`. At least one preset/position/angle/zoom input is needed. |
| `take_screenshot` | Optional `width: integer`, `height: integer`, `path: string` | Captures the live 3D view. Returns PNG image content plus JSON text metadata: `success`, absolute `path`, `width`, `height`, `bytes`, `mimeType:"image/png"`. |

Camera presets are `home`, `front`, `left`, `back`, `right`, `top`, `bottom`, and `fit`; runtime also accepts `ortho` as a `home` alias. Preset names are trimmed and case-normalized. Presets center on the current focus. `home` uses tilt/azimuth/elevation `(0,15,-45)` and zoom `-700`. `fit` recenters while retaining current orientation and zoom; it does not calculate a new zoom-to-bounds value.

Explicit values override the preset. Omitted position components preserve the preset position, or the current position when no preset supplies one. If **any** explicit angle is supplied, omitted angles become zero. If no explicit angles or orientation preset is supplied, orientation remains unchanged. Zoom defaults to current zoom unless the preset provides one. An empty `move_camera` object fails. `timeoutMs` limits the thread wait, but reaching that limit does not itself produce an error or prove animation completion.

The implementation also recognizes nested camera `position` and `orientation` objects, but they are absent from the advertised tool schema. Integrations SHOULD use the advertised flat fields instead.

Screenshot dimensions default independently to live engine dimensions. Nonpositive supplied dimensions also use engine dimensions; a resulting dimension below 10 falls back to 1280 for width or 720 for height. Provide an absolute PNG path for a persistent host-local file; parent directories are created. Omitted or empty `path` uses a temporary file scheduled for deletion at application exit.

On success, the first screenshot content block is normally `{ "type":"image", "mimeType":"image/png", "data":"<base64 PNG>" }`, followed by JSON text metadata. The image is included when the saved path is a regular file. Screenshot output covers the live 3D scene, rather than an arbitrary desktop capture.

## Integration limits

- There is no batch transaction, dry-run mode, rollback guarantee, or idempotency key. After a timeout/interruption with unknown completion, inspect the scene and timeline before retrying a mutation.
- Kernel geometry, exporter, and script failures are not uniformly propagated. Treat success as completion of the wrapper's workflow, then verify the intended result.
- Local file imports, scripts, repository code, robot catalogs, and external conversions have different environmental requirements. A connected MCP endpoint does not imply an available catalog, exporter, or external application.
- Desktop presentation settings, interactive mouse picking, and file dialogs are outside the API. Explicit contact transforms and filesystem paths replace those interactions where supported.
- The installed schemas are authoritative. Use discovery for tool/operation compatibility, explicit target names for modeling, and inspection after mutations rather than assumptions about generated names or indexes.
