# Convert to Bowler script

Convert selected objects into an editable Groovy script without installing an
external editor plugin. The script becomes part of your model's timeline: its
results replace the selected objects, while unselected objects stay unchanged.

## Convert selected objects

1. Open your project in **Advanced mode**.
2. Select one or more objects to convert. The button is disabled without a
   selection.
3. Click **Convert Object to Bowler Script** in the toolbar, next to **Convert Object to
   OpenSCAD**. Like the OpenSCAD conversion button, it is hidden in Basic mode.
4. Find the generated `.groovy` script and its companion `.3mf` file beside your
   project's `.doodle` file. See [Where Are My Files](where-are-my-files.md) for
   help locating your project.

![Convert to Bowler script toolbar icon](../img/bowler-script.png)

The initial script loads the selected geometry from the companion 3MF and returns
it. Conversion preserves the mesh detail. To change the result, edit the script
rather than looking for a conversion parameter in the shape customization panel.

## Edit the generated script

Open the generated `.groovy` file in a text editor. Keep its existing geometry
loading section, then modify the geometry it returns. Save your changes and
regenerate the project to see the result. The returned shapes replace the objects
selected when the conversion step was created; this is not an extra copy placed
on top of the original selection.

The generated script uses the project supplied in `args` to find the companion
file beside the `.doodle` file. Keep that project-relative lookup rather than
replacing it with an absolute path to your own computer. Running the script
outside CaDoodle without its project argument is not the same workflow.

Start with a small edit and inspect the result before adding more transformations.
Only run scripts you understand and trust: Groovy code executes with the
application's permissions. Keep a backup of your script before experimenting.

## Regeneration and project files

Each regeneration refreshes the companion `.3mf` from the geometry entering this
timeline step, then runs the existing `.groovy` script. Your saved script edits
are preserved; the script is not replaced by the initial template on each run.
This lets upstream modeling changes flow through your custom script.

- Edit the **Groovy script**, not the generated 3MF: changes made directly to the
  3MF will be overwritten on the next regeneration.
- Keep the `.doodle`, `.groovy`, and companion `.3mf` together when moving or
  sharing the project. Do not rename or remove companion files independently.
- Save script changes before regenerating. If the result is unexpected, check
  your latest edit and the geometry entering the conversion step.
- Use [Timeline](Timeline.md) to understand where the conversion sits in your
  modeling history.

The companion 3MF carries mesh geometry, not a reconstruction of editable CAD
features. Fine detail and large meshes can make loading and scripted processing
slower. If you need a lighter input, use [Simplify Mesh](SimplifyMesh.md) before
conversion, checking small holes, thin walls, and mating surfaces afterward.
Simplification trades detail for a smaller mesh; conversion itself does not make
that tradeoff automatically.

For Blender, FreeCAD, or OpenSCAD instead, see
[Convert to External Editors](ConvertToExternalEditors.md). Those workflows need
their external plugins; **Convert Object to Bowler Script** does not.
