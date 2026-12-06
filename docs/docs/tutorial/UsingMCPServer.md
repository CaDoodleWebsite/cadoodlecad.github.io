# Using the MCP Server

CaDoodle's built-in Model Context Protocol (MCP) server lets a compatible AI
client or script inspect and edit the active project. It supports modeling
operations, project files, editable scripts, the timeline, the workplane,
Robot Lab, camera control, and screenshots.

Start here to connect a client. For complete tool arguments and results, use the
[MCP API reference](../developer/MCPReference.md). For an end-to-end script
workflow, see [Modeling and Scripts with MCP](MCPScripting.md).

## Enable the server

1. Open CaDoodle and create or open a project.
2. Open **Settings**, then the **Server** tab.
3. Find **Model Context Protocol Server on port** and note the displayed port.
4. Select **Start server** and allow the server to start.

The server is disabled by default. CaDoodle randomly selects its MCP port when
it first starts and saves that port for subsequent launches. The port stays the
same until you change it in **Settings → Server**, so use the port shown in your
installation instead of assuming a fixed default. Settings accepts ports from
1024 through 65000. If you change the port while the server is running, stop
and start it again before reconnecting your client with the new port.

The endpoint is:

```text
http://127.0.0.1:<your-port>/mcp
```

Use **Streamable HTTP** in your MCP client. This is an HTTP endpoint, rather
than a command to launch a stdio server. Keep CaDoodle running while the client
uses it. A browser navigation to `/mcp` sends a GET request and returns HTTP
405; use an MCP client or POST requests instead.

## Connect an MCP client

Add a server named `cadoodle` in your client's MCP settings, choose its HTTP or
Streamable HTTP transport, and enter the endpoint above. Client configuration
formats differ; clients that use `mcpServers` and a `type: http` entry commonly
accept the following structure:

```json
{
  "mcpServers": {
    "cadoodle": {
      "type": "http",
      "url": "http://127.0.0.1:13220/mcp"
    }
  }
}
```

Replace `13220` with your configured port and check your client's configuration
reference for its exact keys. No token is required. Connect or refresh the
server's tools after updating CaDoodle so the client discovers new capabilities.

For a first read-only check, ask the client to call `get_current_state`,
`get_csgs`, and `get_operation_types`. The last tool returns the modeling
operations supported by the running application and their parameter schemas.

## Verify the connection with curl

These examples use a POSIX shell and curl. Set the port to the one in Settings:

```sh
MCP_PORT=13220
MCP_URL="http://127.0.0.1:${MCP_PORT}/mcp"
```

Initialize the connection:

```sh
curl -i "$MCP_URL" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl-example","version":"1.0"}}}'
```

The response identifies the server as `cadoodle` and includes an
`Mcp-Session-Id` header. The current implementation does not require that ID
on subsequent requests. MCP clients should still handle the initialization
sequence and session headers according to their transport implementation.

Send the initialized notification, then discover tools:

```sh
curl -i "$MCP_URL" \
  -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'

curl "$MCP_URL" \
  -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

The notification returns HTTP 202 with no response body. Read the current
project state with a tool call:

```sh
curl "$MCP_URL" \
  -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_current_state","arguments":{}}}'
```

Most tool results contain JSON encoded inside `result.content` text blocks.
Read those blocks as well as `result.isError`; some older tools return an
`error` field without setting `isError`. HTTP 200 alone does not establish that
a modeling operation succeeded. `take_screenshot` also returns an MCP image
block when capture succeeds. The [API reference](../developer/MCPReference.md)
explains response and error handling.

## Available workflows

| Task | Tools to start with |
| --- | --- |
| Inspect geometry and selection | `get_current_state`, `get_csgs`, `get_selected` |
| Select objects | `select_csgs` (empty `names` clears selection) |
| Discover and apply modeling operations | `get_operation_types`, `add_operation` |
| Edit dimensions and generated parameters | `get_parameters`, `set_parameter`, `set_bounds` |
| Find and insert palette shapes | `get_shapes_palette`, `add_shape_by_name` |
| Store, read, and edit project scripts | `submit_script_file`, `list_script_files`, `read_script_file`, `update_script_file` |
| Create, open, save, and export projects | `list_projects`, `new_project`, `open_project`, `save_project`, `export_project` |
| Control history | `undo`, `redo`, `set_timeline_position`, `unfreeze_timeline`, `remove_operation`, `regenerate` |
| Position the workplane | `get_workplane`, `set_workplane` |
| Discover Robot Lab choices | `get_robot_options` |
| Frame and capture a model | `move_camera`, `get_camera_state`, `take_screenshot` |

The API controls modeling and project workflows. Theme changes, CSS reloads,
file dialogs, and interactive mouse picking remain UI actions. Explicit poses
replace mouse picks for operations such as Bézier loft.

## Access and trusted code

The server binds to `127.0.0.1` and has no authentication. Processes that can
reach its port can change the active project. Script submission and repository
script imports execute code with CaDoodle's permissions. Project opening,
exports, and screenshot paths refer to files on the computer running CaDoodle.

Use trusted MCP clients and review scripts before submitting them. Avoid
exposing this endpoint through a proxy, tunnel, or public port. Localhost binding
is not an authorization boundary, and the server allows cross-origin HTTP
requests. Disable the server in Settings when you no longer need access.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| Connection refused | Confirm CaDoodle is running, **Start server** is selected, and the client uses the displayed port. Check the application log for a port conflict. |
| HTTP 404 | Include `/mcp` in the URL. |
| HTTP 405 | Use HTTP POST or a Streamable HTTP client. The optional GET/SSE listener is unavailable. |
| Client expects a server command | Choose an HTTP-capable MCP client or its HTTP transport setting. |
| API or project is not ready | Open a project, wait for loading or regeneration to finish, then retry. |
| A tool is missing | Refresh the client's tool list. Confirm the running CaDoodle version includes that tool; restarting an older binary will not add it. |
| Operation parameters are rejected | Read the operation's `inputSchema` from `get_operation_types`. Generated shape parameters belong in `set_parameter`. |
| An object name or timeline index no longer works | Read `get_csgs` and `get_current_state` again after changes. Indexes can shift when operations are removed or inserted. |
| Script produces a pink cube | Check the application log and script source. The kernel can substitute fallback geometry after script errors. |
| Blender or FreeCAD export fails | Install/configure the exporter through CaDoodle's UI and confirm its external application is available. |
| Screenshot does not show an expected change | Inspect geometry, use `move_camera` with `preset: "fit"`, and capture again after modeling completes. |

See [Modeling and Scripts with MCP](MCPScripting.md) for mutation examples and
[the API reference](../developer/MCPReference.md) for limitations and error
semantics.
