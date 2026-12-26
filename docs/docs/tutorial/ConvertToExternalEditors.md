# Convert to External Editors

The three convert buttons hand the selected object to Blender, FreeCAD, or
OpenSCAD for further editing. Each converter needs its plugin installed; see
[Plugin Architecture](PluginArchitecture.md) for setup.

To edit selected geometry with Groovy inside your project's timeline instead,
use [Convert to Bowler script](BowlerScript.md), next to OpenSCAD in Advanced
mode. It requires no external plugin and preserves your script edits when the
project regenerates.

## How to use them

1. Select the object you want to convert.
2. Click **Convert Object to Blender**, **Convert Object to FreeCAD**, or
   **Convert Object to OpenSCAD**.
3. CaDoodle shows a splash frame while the conversion runs, then opens the
   result in that application.

## What happens

CaDoodle exports the selected geometry into the target application's native
format and launches it. The conversion runs as a timeline operation, so the
step appears in your project history.

- **Blender**: converts to a `.blend` scene. Blender must be installed
  through the plugin system.
- **FreeCAD**: converts to an `.FCStd` document.
- **OpenSCAD**: converts to a `.scad` file.

## Notes

- Conversion can take a while on dense meshes; the splash frame keeps the app
  responsive during the run.
- After editing in the external application, save and re-import the file with
  **Import** to bring the result back into CaDoodle.
- If the conversion fails, check that the plugin for that application is
  installed and its executable is reachable. See
  [Using the MCP Server](UsingMCPServer.md) for how export failures are
  reported.