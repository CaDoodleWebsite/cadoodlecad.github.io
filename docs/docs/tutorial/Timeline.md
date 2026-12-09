# Timeline

The timeline panel lists every step of your project, from the first shape to
the most recent operation. Open it with the **Timeline** button in the side
drawer.

## How to use it

- Click a step to inspect the model as it looked at that point.
- Move the timeline cursor to branch from an earlier step. Editing after the
  cursor replaces the work that followed it.
- **Undo** (`Ctrl` + `Z`) and **Redo** (`Ctrl` + `Y`) step backward and
  forward through the history.

## Editing with a conflict

When an edit conflicts with later steps, CaDoodle asks how to proceed with
the Change Options dialog:

- **Continue** applies the change and erases the conflicting later work.
- **Insert** adds the change at the current position and keeps the steps after
  it.
- **Abort** cancels the edit.

The dialog's behavior is configurable in Settings, where you can choose to
always ask, always insert, or always continue and erase.

## Notes

- Every toolbar operation appears as a timeline step, so the timeline is the
  full history of your model.
- The timeline state can also be read and controlled through the MCP server
  with `get_current_state`, `set_timeline_position`, `undo`, and `redo`. See
  [Modeling and Scripts with MCP](MCPScripting.md).