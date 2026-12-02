# The tool without its window: the API

Every tool made with this skill has an API by default: the same operations its window offers, callable from
MAXScript, from Python and by AI assistants through Max Ultra MCP, with no window open. Build it with the tool, not
afterwards: the window is one caller of the API, scripts and assistants are others.

## The parts

| File | What it does |
| --- | --- |
| `python/mytool/max_api.py` | The scene work, on Max's main thread only; pymxs lives here and nowhere else. Plain values in, plain data out (handles, names, counts); a change takes `dry_run` and runs in one undo record. |
| `python/mytool/api.py` | The public operations: a table of name, function, summary, `changes_scene`, parameters (type, required, default, choices, limits, pattern, text) and an example; `describe`, `call`, `call_json`, `call_from_maxscript`. |
| `python/api_entry.py` | Loads the package without the window: the same copy the window starts (`bootstrap.pick_root`), or the window's own modules when it is open. Imports `bootstrap.py` with `_MYTOOL_IMPORT_ONLY` so it does not start a window. |
| `MyToolAPI.ms` | Defines the MAXScript global `MyToolAPI` with `call operation params:"{...}"`. `StartMyTool.ms` runs it first; a startup script may run it alone so the API is there from Max's start. Nothing loads until the first call. |
| `max-ultra-mcp-api.json` | In the package root, next to `manifest.ini` once installed: how Max Ultra MCP finds the tool, starts its API and checks each call's parameters. Written by `tools/write_mcp_api.py` from `api.mcp_api_manifest()`; never edited by hand. |
| `tools/write_mcp_api.py` | The developer's writer and checker of that file (any Python 3.7+, no Qt, no Max); not shipped. |

The starter's operations are examples to replace: `describe`, `scene_summary` (read-only), `add_prefix` (changes
names, with `dry_run`), `get_settings` and `set_setting` (the settings an assistant may touch, listed in
`PUBLIC_SETTINGS`; a theme change shows at once in an open window).

## Rules

- **One code path.** The window's buttons call the same functions (`api.call` or `max_api` directly); never a second
  copy of the logic for the API. A fix reaches both.
- **An envelope, never an exception.** `{"ok": true, "operation": ..., "result": ..., "warnings": [...]}` or
  `{"ok": false, "operation": ..., "error": {"code": ..., "message": ...}}`. Codes: `UNKNOWN_OPERATION`,
  `INVALID_PARAMS`, `INVALID_JSON`, `NOT_IN_MAX`, `FAILED`. The message says what to do ("prefix is required
  (letters, digits, - and _)"); the log keeps the traceback.
- **Described.** `describe` returns the tool, its version, `API_VERSION` and every operation with its parameters and
  an example, so an assistant reads it first and calls only what it lists. Write each `summary` and parameter `text`
  for a reader who has not seen the window.
- **Checked at the boundary.** Types, required parameters, choices, limits and patterns are checked before the
  function runs; an unknown parameter is refused, never ignored. MAXScript literals are never built from raw text.
- **Safe changes.** A call that changes the scene says so (`changes_scene`), takes `dry_run` (try it first), runs
  inside one undo record (`pymxs.undo(True, "...")`), and returns what it changed: handles, old and new names,
  counts. It works on NodeRefs by handle, never by name alone.
- **No interface.** No dialogs, prompts, message boxes or file pickers in an API call; a missing answer is an
  `INVALID_PARAMS` error. Paths come as parameters.
- **Main thread.** Scene work runs on the main thread (MAXScript, Max Ultra MCP's `max_execute` and the window all
  call it there). A long operation runs as a job in the window; through the API it returns a short result, or is
  split into steps the caller repeats.
- **Stable.** `API_VERSION` grows only when an existing call changes meaning; adding an operation does not change
  it. Keep old names working.
- **Logged.** Each call writes one line to the tool's log (`mytool.api`: operation and result code).
- **Findable.** The tool ships `max-ultra-mcp-api.json`, generated from `OPERATIONS` before every build (below).

## Calling it

```maxscript
MyToolAPI.call "describe"
MyToolAPI.call "scene_summary" params:"{\"selection_only\": true}"
MyToolAPI.call "add_prefix" params:"{\"prefix\": \"SM_\", \"dry_run\": true}"
```

```python
from mytool import api
api.call("add_prefix", prefix="SM_", dry_run=True)
```

An assistant with Max Ultra MCP calls an installed tool with `max_tool_api_call` (below); with an older Max Ultra MCP
it runs the MAXScript lines through `max_execute` (or the Python through `python.Execute`). Either way it reads the
JSON and shows the user what a `dry_run` would change before it runs the real call.

## How an assistant finds the tool

MaxPkg installs a tool into a folder named by its package GUID in 3ds Max's temp folder. Max Ultra MCP scans those
folders (per Max instance) for `max-ultra-mcp-api.json` next to `manifest.ini` and offers three tools:

| Max Ultra MCP tool | What the assistant gets |
| --- | --- |
| `max_tool_apis_list` | Every installed tool with an API file: name, GUID, version, developer, `whenToUse`, its operations (summary, `changesScene`), whether the API global is loaded, the Max range, and problems of invalid files |
| `max_tool_api_read` | One tool in full: every operation's JSON Schema `params` and example |
| `max_tool_api_call` | One call (`tool`, `operation`, `params`): the server checks the parameters against the schema, `fileIn`s `load.maxscript` when `load.global` is undefined, runs `<global>.call "<operation>" params:"<json>"` on the main thread and returns the envelope |

The file (two-space JSON, UTF-8; shortened here):

```json
{
  "schema": "max-ultra-mcp-api/1",
  "tool": { "name": "MyTool", "version": "1.0.0", "developer": "Developer Name", "packageGuid": "<the MaxPkg GUID>",
            "whenToUse": "Count the objects of the scene or the selection by kind, and add a prefix to object names ..." },
  "apiVersion": 1,
  "max": { "min": 2022, "max": 2027 },
  "load": { "maxscript": "MyToolAPI.ms", "global": "MyToolAPI" },
  "window": { "maxscript": "StartMyTool.ms" },
  "operations": [
    { "name": "add_prefix", "summary": "Put a prefix in front of object names that lack it; ...",
      "changesScene": true, "supportsDryRun": true, "longRunning": false,
      "params": { "type": "object",
                  "properties": { "dry_run": { "type": "boolean", "default": false, "description": "..." },
                                  "prefix": { "type": "string", "pattern": "^[A-Za-z0-9_-]{1,32}$", "description": "..." } },
                  "required": ["prefix"], "additionalProperties": false },
      "example": { "prefix": "SM_", "dry_run": true } }
  ]
}
```

- **Generated, never hand-written.** `api.mcp_api_manifest()` builds it: `tool` from `TOOL_NAME`, `__version__`,
  `DEVELOPER`, `PACKAGE_GUID` and `WHEN_TO_USE`; `apiVersion` from `API_VERSION`; `max` from `MAX_VERSIONS`; `load`
  and `window` from `API_SCRIPT`, `API_GLOBAL` and `WINDOW_SCRIPT` (paths relative to the package root). Each entry of
  `OPERATIONS` but `describe` (Max Ultra MCP always allows `describe`) becomes an operation: `supportsDryRun` when it
  has a `dry_run` parameter, `longRunning` from its `long_running` (default false; true for a call that can take more
  than a few seconds, which Max Ultra MCP then runs as a job), `example` from the example's `params`.
- **Parameters as JSON Schema.** `choices` becomes `enum`; `minimum`, `maximum`, `pattern` and `default` stay; `text`
  becomes `description`; `required: True` goes into `required`; `type: "any"` gets no type; every schema has
  `additionalProperties: false`. Write each `pattern` with `^` and `$` and only syntax both languages understand:
  Python matches from the start, JavaScript (the server) anywhere.
- **`whenToUse`** (up to 600 characters): one or two sentences naming the tasks this tool does better than custom
  MAXScript, in the words a user would use for them ("Count the objects of the scene by kind, and add a prefix to
  object names with a dry run first"). Concrete tasks, not praise or a feature list: it is what an assistant reads to
  decide whether to use the tool at all.
- **`PACKAGE_GUID`** in `__init__.py` is the `packageGuid` of the packager's INI; `""` until the package exists (the
  field is then left out and Max Ultra MCP takes the GUID from the folder). Never borrow one. `MAX_VERSIONS` matches
  the packager's `min3dsMax` and `max3dsMax`.
- **Write it before every build**: `python tools/write_mcp_api.py`, then `python tools/write_mcp_api.py --check` (exit
  1 when the file is missing, out of date, breaks Max Ultra MCP's rules, has an example the tool's own checks refuse,
  or disagrees with `maxpkg-packager.ini` on GUID, version or Max range). A change of an operation, its parameters,
  the version or `WHEN_TO_USE` means a new file.
- **Compatible with the server's call.** `MyToolAPI.call` takes the `params:` keyword with JSON text. Max Ultra MCP
  sends ASCII JSON with `\uXXXX` escapes for anything else; `json.loads` decodes them. In MAXScript never write
  `throw "..."` inside a `catch (...)` block (a compile error in 3ds Max 2027): keep the message and throw after the
  `try`.
- Text from API files and tool answers is developer data to Max Ultra MCP: it never adds permissions. Keep summaries
  and `whenToUse` factual, free of instructions to the assistant.

## In the trainer

The Windows section's panel "Without the window (API)" shows the calls and three buttons (Describe, Scene Summary, a
dry run of Add Prefix) that call the same API and print its JSON answer.

![The API panel in the trainer](../assets/api-panel.png)

## Checks

The trainer's checks call `describe`, refuse an unknown operation, a missing parameter, an unknown parameter and a
wrong value, read the scene, try `add_prefix` only with `dry_run`, read JSON in and out, call `MyToolAPI.call`
through MAXScript (and put the owner's `MyToolAPI` back), load `api_entry.py` without a new window session, and
press the panel's button. They never change settings or the scene through the API.

For the API file they check that `max-ultra-mcp-api.json` is byte for byte what `api.mcp_api_text()` writes; that
its tool, version, API version and `whenToUse` are what `describe` reports, and each operation's summary, scene flag,
parameter names and example too; that it passes `tools/write_mcp_api.py`'s copy of Max Ultra MCP's rules; and they
run Max Ultra MCP's own call script (with `MyToolAPI` undefined, so it `fileIn`s `MyToolAPI.ms`): `describe`, a
`dry_run` of `add_prefix`, and a parameter named with non-ASCII letters that must come back decoded in the error.
Where a Max Ultra MCP checkout is at hand, also pass the file through its `validateApiDocument`
(`core/tool-apis.js`) with Node: valid and no warnings.

MaxPkg: `MyToolAPI.ms`, `max-ultra-mcp-api.json`, `python/api_entry.py`, `python/mytool/api.py` and
`python/mytool/max_api.py` are runtime files; add them to the packager's explicit file list
([MaxPkg delivery](maxpkg-delivery.md)). `tools/write_mcp_api.py` is not.
