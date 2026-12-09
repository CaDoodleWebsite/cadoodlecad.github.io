# Import and Export

Import brings external models and scripts into your project. Export writes
your model out to other applications and formats.

## Import

Click **Import** to open a file chooser filtered to CaDoodle-compatible
files. The accepted formats include:

- STL
- SVG
- GROOVY scripts
- OBJ
- 3MF
- STEP
- BLEND (Blender)
- FCStd (FreeCAD)
- SCAD (OpenSCAD)
- ZIP archives
- `.doodle` project files

The imported file becomes shapes on the workspace. STL files with mesh
problems trigger the repair dialog, described in the [Interface
Guide](InterfaceGuide.md).

## Export

Click **Export...** to open the export window. Choose the formats you want;
the window writes the model to the selected outputs, including STL and the
project source. Blender and FreeCAD formats require their plugins to be
installed. See [Plugin Architecture](PluginArchitecture.md) for setup.

## Notes

- Import and Export are not timeline operations; they act on the current
  state of the project.
- The same operations are available through the MCP server as `export_project`
  and file imports. See [Modeling and Scripts with MCP](MCPScripting.md).