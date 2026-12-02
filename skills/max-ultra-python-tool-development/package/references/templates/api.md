# Template: The API (the tool without its window)

The tool's operations for MAXScript, Python and AI assistants through Max Ultra MCP, with no window open (see [the API](../api.md)). `MyToolAPI.ms` defines `MyToolAPI.call operation params:"{...}"`; `api_entry.py` loads the package the window starts, or the window's own modules; `api.py` holds the operations with checked parameters, `describe`, the envelope and the JSON and MAXScript entry points; `max_api.py` does the scene work on the main thread only, with `dry_run` and one undo record for changes. The window calls the same functions. `tools/write_mcp_api.py` (a developer's tool, not shipped) writes `max-ultra-mcp-api.json` into the project root from `api.mcp_api_manifest()`, so Max Ultra MCP finds the installed tool ([finding the tool](../api.md#how-an-assistant-finds-the-tool)).

Copy into the tool's project at the shown path and rename as described in [starter templates](../starter-templates.md); replace the example operations with the tool's own. Verified inside 3ds Max 2022 (Python 3.7.9 / PySide2 5.15.1) and 3ds Max 2027 (Python 3.13.9 / PySide6 6.8.3) through Max Ultra MCP (the trainer's checks, and `MyToolAPI.call "describe"` sent through `max_execute`). The API file's writer and checks were run with Python 3.7.9 and 3.13.9 outside Max, the file passed Max Ultra MCP's own validator, and Max Ultra MCP's generated call script was run inside 3ds Max 2027 (see [evidence](../evidence.md#version-140)).

## `MyToolAPI.ms`

```maxscript
-- MyTool API for MAXScript and AI assistants (through Max Ultra MCP): the tool's operations without its window.
-- StartMyTool.ms runs this file; a startup script may run it alone, so the API is there from the start of 3ds Max.
-- Every call returns JSON text: {"ok": true, "result": ...} or {"ok": false, "error": {"code": ..., "message": ...}}.
--   MyToolAPI.call "describe"                                                -- what the tool can do
--   MyToolAPI.call "scene_summary" params:"{\"selection_only\": true}"
--   MyToolAPI.call "add_prefix" params:"{\"prefix\": \"SM_\", \"dry_run\": true}"
global MyToolAPIRequest
global MyToolAPIResult
global MyToolAPI

struct MyToolAPIStruct
(
    loader,
    fn call operation params:"{}" =
    (
        python.ExecuteFile loader  -- Loads the package once; the window's own copy when it is open
        MyToolAPIRequest = "{\"operation\": \"" + operation + "\", \"params\": " + params + "}"
        MyToolAPIResult = undefined
        python.Execute "from mytool import api as _mytool_api\n_mytool_api.call_from_maxscript()"
        MyToolAPIResult
    )
)

(
    local loaderPath = (getFilenamePath (getThisScriptFileName())) + @"python\api_entry.py"
    if not doesFileExist loaderPath do
        throw "MyTool API loader is missing. Restore the complete tool folder."
    MyToolAPI = MyToolAPIStruct loader:loaderPath
)
```

## `python/api_entry.py`

```python
"""Loads MyTool's API without its window (MyToolAPI.ms runs this file before every call; after the first it does
nothing). It uses the same copy of the tool the window starts (bootstrap.pick_root: an installed update when it is
newer, else the copy next to the launcher), and when the window is open, the window's own modules. It opens no
window and touches no scene.
"""

import importlib.util
import os
import sys

HERE = os.path.dirname(os.path.abspath(__file__))
PACKAGE = "mytool"


def _bootstrap():
    """bootstrap.py as a library: pick_root only, without starting the window."""
    spec = importlib.util.spec_from_file_location("_mytool_bootstrap_lib", os.path.join(HERE, "bootstrap.py"))
    module = importlib.util.module_from_spec(spec)
    module._MYTOOL_IMPORT_ONLY = True  # bootstrap.py starts the window unless this is set
    spec.loader.exec_module(module)
    return module


def load():
    if PACKAGE in sys.modules:  # The window's session (or an earlier call) has it already
        return sys.modules[PACKAGE]
    root = _bootstrap().pick_root(os.path.dirname(HERE))
    folder = os.path.join(root, "python", PACKAGE)
    spec = importlib.util.spec_from_file_location(PACKAGE, os.path.join(folder, "__init__.py"),
                                                  submodule_search_locations=[folder])
    package = importlib.util.module_from_spec(spec)
    sys.modules[PACKAGE] = package
    try:
        spec.loader.exec_module(package)
    except Exception:
        del sys.modules[PACKAGE]  # Never leave a half-loaded package behind
        raise
    return package


load()
```

## `python/mytool/api.py`

```python
"""The tool without its window: a small, stable API for scripts, MAXScript and AI assistants (through Max Ultra MCP).

Every operation of the tool is an operation here too, and the window calls the same functions (max_api.py for scene
work), so a fix reaches both. The rules:

* Plain data in, plain data out. Every call returns an envelope and never raises:
  {"ok": true, "operation": ..., "result": ..., "warnings": [...]} or
  {"ok": false, "operation": ..., "error": {"code": ..., "message": ...}}.
* describe() says what the tool can do: each operation's purpose, whether it changes the scene, its parameters with
  type, default, limits and text, and an example. An assistant reads it first and calls only what it lists.
* Parameters are checked here (type, required, choices, limits); an unknown parameter is refused, never ignored.
* An operation that changes the scene takes dry_run and says what it would change; the real run is one undo record
  and returns what it changed (handles, names, counts) for checks.
* No dialogs, no prompts, no windows: a missing answer is an error with a clear message.
* Main thread only for scene work (MAXScript, Max Ultra MCP's max_execute and the window all run there).
* API_VERSION grows only when an existing call changes meaning; a new operation does not change it.
* Max Ultra MCP finds the installed tool by max-ultra-mcp-api.json in its package folder: mcp_api_manifest() builds
  it from OPERATIONS and tools/write_mcp_api.py writes it before every build. Never edit that file by hand.

From Python: `from mytool import api; api.call("scene_summary", selection_only=True)`.
From MAXScript (after MyToolAPI.ms ran, which the launcher does): `MyToolAPI.call "describe"` or
`MyToolAPI.call "add_prefix" params:"{\"prefix\": \"SM_\", \"dry_run\": true}"`; both return JSON text.
"""

import json
import logging
import re
import sys
import traceback

from . import DEVELOPER, MAX_VERSIONS, PACKAGE_GUID, TOOL_NAME, __version__
from . import max_api, settings

API_VERSION = 1
LOG = logging.getLogger("mytool.api")

# How an AI assistant finds this tool through Max Ultra MCP (max_tool_apis_list shows it next to every installed
# tool): one or two sentences on the tasks it does better than custom MAXScript, in the user's words for them.
WHEN_TO_USE = ("Count the objects of the scene or the selection by kind, and add a prefix to object names with a "
               "dry run first and one undo record. Prefer it to custom MAXScript for these tasks.")
MCP_API_FILE = "max-ultra-mcp-api.json"  # In the package root, next to manifest.ini (written, never hand-edited)
MCP_API_SCHEMA = "max-ultra-mcp-api/1"
API_SCRIPT, API_GLOBAL = "MyToolAPI.ms", "MyToolAPI"  # Starts the API without the window
WINDOW_SCRIPT = "StartMyTool.ms"  # Opens the tool

# The settings an assistant may read and change; window positions and counters stay the tool's own.
PUBLIC_SETTINGS = {
    "theme": {"type": "string", "choices": ("graphite", "max", "burgundy", "coffee", "teal", "forest", "plum"),
              "text": "The colour theme of the tool's windows"},
    "ui_scale": {"type": "string", "choices": ("auto", "1.0", "1.25", "1.5", "1.75", "2.0"),
                 "text": "Interface size: auto, or a factor"},
    "auto_update": {"type": "boolean", "text": "Check for a newer version at start and install it"},
    "donate_reminders": {"type": "boolean", "text": "Show the donation reminder now and then"},
}


class ApiError(Exception):
    def __init__(self, code, message):
        Exception.__init__(self, message)
        self.code = code


# The operations ------------------------------------------------------------------------------------------------------
def _describe():
    return {"tool": TOOL_NAME, "version": __version__, "api_version": API_VERSION, "when_to_use": WHEN_TO_USE,
            "operations": [dict(name=name, **{key: value for key, value in entry.items() if key != "function"})
                           for name, entry in sorted(OPERATIONS.items())]}


def _session_settings():
    """The running window's settings when it is open (so a change shows there at once), else the file's."""
    state = sys.modules.get("_mytool_session")
    owner = getattr(state, "owner", None)
    prefs = getattr(owner, "prefs", None)
    if prefs is not None and hasattr(prefs, "get") and hasattr(prefs, "set"):
        return prefs, owner
    return settings.Settings().load(), None


def _get_settings():
    prefs, _owner = _session_settings()
    return {key: prefs.get(key) for key in sorted(PUBLIC_SETTINGS)}


def _set_setting(key, value):
    spec = PUBLIC_SETTINGS.get(key)
    if spec is None:
        raise ApiError("INVALID_PARAMS", "Unknown setting {!r}; the settings are: {}".format(
            key, ", ".join(sorted(PUBLIC_SETTINGS))))
    _check_value("value", value, spec)
    prefs, owner = _session_settings()
    before = prefs.get(key)
    theme = getattr(owner, "theme", None)
    if key == "theme" and theme is not None and hasattr(theme, "select"):
        problem = theme.select(value)  # Every open window takes the theme at once, then it is saved
        if problem and "not saved" not in problem:
            raise ApiError("FAILED", problem)
        applied = True
    elif owner is not None and hasattr(owner, "set_preference"):
        owner.set_preference(key, value)  # Saved; a change of interface size shows at the next start
        applied = False
    else:
        prefs.set(key, value)
        prefs.save()
        applied = False
    return {"key": key, "from": before, "to": value, "applied_now": applied}


OPERATIONS = {
    "describe": {
        "function": _describe, "summary": "What this tool can do: every operation with its parameters.",
        "changes_scene": False, "params": {}, "example": {"operation": "describe"}},
    "scene_summary": {
        "function": max_api.scene_summary, "summary": "Count the objects of the scene or the selection by kind.",
        "changes_scene": False,
        "params": {"selection_only": {"type": "boolean", "default": False,
                                      "text": "Count only the selected objects"}},
        "example": {"operation": "scene_summary", "params": {"selection_only": True}}},
    "add_prefix": {
        "function": max_api.add_prefix,
        "summary": "Put a prefix in front of object names that lack it; one undo record. Try dry_run first.",
        "changes_scene": True, "long_running": False,  # long_running: Max Ultra MCP runs it as a job
        "params": {"prefix": {"type": "string", "required": True, "pattern": "^[A-Za-z0-9_-]{1,32}$",
                              "text": "Letters, digits, - and _ (1-32)"},
                   "selection_only": {"type": "boolean", "default": True,
                                      "text": "Only the selected objects; false renames every object"},
                   "dry_run": {"type": "boolean", "default": False, "text": "Only say what would change"}},
        "example": {"operation": "add_prefix", "params": {"prefix": "SM_", "dry_run": True}}},
    "get_settings": {
        "function": _get_settings, "summary": "The tool's settings an assistant may read.",
        "changes_scene": False, "params": {}, "example": {"operation": "get_settings"}},
    "set_setting": {
        "function": _set_setting, "summary": "Change one setting; an open window applies it at once.",
        "changes_scene": False,
        "params": {"key": {"type": "string", "required": True, "choices": tuple(sorted(PUBLIC_SETTINGS)),
                           "text": "The setting"},
                   "value": {"type": "any", "required": True, "text": "Its new value (see get_settings)"}},
        "example": {"operation": "set_setting", "params": {"key": "theme", "value": "max"}}},
}


# Checking and calling ------------------------------------------------------------------------------------------------
_TYPES = {"string": str, "boolean": bool, "integer": int, "number": (int, float)}


def _check_value(name, value, spec):
    kind = spec.get("type", "any")
    if kind != "any":
        wanted = _TYPES[kind]
        if kind in ("integer", "number") and isinstance(value, bool) or not isinstance(value, wanted):
            raise ApiError("INVALID_PARAMS", "{} must be a {}".format(name, kind))
    if "choices" in spec and value not in spec["choices"]:
        raise ApiError("INVALID_PARAMS", "{} must be one of: {}".format(name, ", ".join(map(str, spec["choices"]))))
    if "minimum" in spec and value < spec["minimum"] or "maximum" in spec and value > spec["maximum"]:
        raise ApiError("INVALID_PARAMS", "{} must be between {} and {}".format(
            name, spec.get("minimum", "-"), spec.get("maximum", "-")))
    if "pattern" in spec:
        if not re.match(spec["pattern"], value):
            raise ApiError("INVALID_PARAMS", "{}: {}".format(name, spec.get("text", "wrong form")))


def _arguments(entry, params):
    specs = entry["params"]
    unknown = sorted(set(params) - set(specs))
    if unknown:
        raise ApiError("INVALID_PARAMS", "Unknown parameter(s): {}; this operation takes: {}".format(
            ", ".join(unknown), ", ".join(sorted(specs)) or "nothing"))
    arguments = {}
    for name, spec in specs.items():
        if name in params:
            _check_value(name, params[name], spec)
            arguments[name] = params[name]
        elif spec.get("required"):
            raise ApiError("INVALID_PARAMS", "{} is required ({})".format(name, spec.get("text", "")))
        elif "default" in spec:
            arguments[name] = spec["default"]
    return arguments


def call(operation, **params):
    """Run one operation; returns the envelope (see the module), never raises."""
    envelope = {"ok": False, "operation": operation}
    try:
        entry = OPERATIONS.get(operation)
        if entry is None:
            raise ApiError("UNKNOWN_OPERATION", "No operation {!r}; describe lists them: {}".format(
                operation, ", ".join(sorted(OPERATIONS))))
        function = entry["function"]
        result = function(**_arguments(entry, params))
        envelope.update(ok=True, result=result, warnings=[])
    except ApiError as error:
        envelope["error"] = {"code": error.code, "message": str(error)}
    except max_api.NotInMax as error:
        envelope["error"] = {"code": "NOT_IN_MAX", "message": str(error)}
    except Exception as error:  # The caller gets a clear error; the log keeps the traceback
        LOG.error("API %s failed\n%s", operation, traceback.format_exc())
        envelope["error"] = {"code": "FAILED", "message": "{}: {}".format(type(error).__name__, error)}
    LOG.info("API %s: %s", operation, "ok" if envelope["ok"] else envelope["error"]["code"])
    return envelope


def call_json(text):
    """JSON in ({"operation": ..., "params": {...}}), JSON out (the envelope)."""
    try:
        request = json.loads(text or "{}")
        if not isinstance(request, dict) or not isinstance(request.get("params", {}), dict):
            raise ValueError("expected {\"operation\": ..., \"params\": {...}}")
    except ValueError as error:
        return json.dumps({"ok": False, "operation": None, "error": {"code": "INVALID_JSON", "message": str(error)}})
    return json.dumps(call(request.get("operation", "describe"), **request.get("params", {})), ensure_ascii=False)


# Max Ultra MCP's API file --------------------------------------------------------------------------------------------
def _json_schema(specs):
    """The parameter specs above as the JSON Schema subset Max Ultra MCP checks before it calls the tool."""
    properties, required = {}, []
    for name, spec in sorted(specs.items()):
        schema = {}
        if spec.get("type", "any") != "any":
            schema["type"] = spec["type"]
        if "choices" in spec:
            schema["enum"] = list(spec["choices"])
        for key in ("minimum", "maximum", "pattern", "default"):
            if key in spec:
                schema[key] = spec[key]
        if spec.get("text"):
            schema["description"] = spec["text"]
        properties[name] = schema
        if spec.get("required"):
            required.append(name)
    schema = {"type": "object", "properties": properties}
    if required:
        schema["required"] = required
    schema["additionalProperties"] = False
    return schema


def mcp_api_manifest():
    """The content of max-ultra-mcp-api.json, built from OPERATIONS (describe is always callable, so not listed)."""
    tool = {"name": TOOL_NAME, "version": __version__}
    if DEVELOPER:
        tool["developer"] = DEVELOPER
    if PACKAGE_GUID:
        tool["packageGuid"] = PACKAGE_GUID
    tool["whenToUse"] = WHEN_TO_USE
    manifest = {"schema": MCP_API_SCHEMA, "tool": tool, "apiVersion": API_VERSION}
    if MAX_VERSIONS:
        manifest["max"] = {"min": MAX_VERSIONS[0], "max": MAX_VERSIONS[-1]}
    manifest["load"] = {"maxscript": API_SCRIPT, "global": API_GLOBAL}
    manifest["window"] = {"maxscript": WINDOW_SCRIPT}
    manifest["operations"] = [
        {"name": name, "summary": entry["summary"], "changesScene": bool(entry["changes_scene"]),
         "supportsDryRun": "dry_run" in entry["params"], "longRunning": bool(entry.get("long_running", False)),
         "params": _json_schema(entry["params"]), "example": dict(entry.get("example", {}).get("params", {}))}
        for name, entry in sorted(OPERATIONS.items()) if name != "describe"]
    return manifest


def mcp_api_text():
    """The file's exact text: two-space JSON, UTF-8, one newline at the end, so a rebuild gives the same bytes."""
    return json.dumps(mcp_api_manifest(), indent=2, ensure_ascii=False) + "\n"


def write_mcp_api_json(path):
    """Write max-ultra-mcp-api.json to `path` (the package root's file); returns the path."""
    with open(path, "w", encoding="utf-8", newline="\n") as handle:
        handle.write(mcp_api_text())
    return path


def call_from_maxscript():
    """MyToolAPI.call in MyToolAPI.ms: the request waits in the MAXScript global MyToolAPIRequest (JSON text); the
    answer goes to MyToolAPIResult (JSON text)."""
    import pymxs
    runtime = pymxs.runtime
    runtime.MyToolAPIResult = call_json(str(runtime.MyToolAPIRequest))
```

## `python/mytool/max_api.py`

```python
"""Scene work, on 3ds Max's main thread only: pymxs lives here and nowhere else in the tool.

The window and the API (api.py) both call these functions, so the tool has one code path for every operation. Each
function takes plain values and returns plain data: what it found or what it changed (handles, names, counts), never
a Qt object. A function that changes the scene takes dry_run and does its changes inside one undo record, so Ctrl+Z
takes back the whole operation.

Never call these from a worker thread; a job that needs scene data gets it here first and passes plain data on.
"""


class NotInMax(RuntimeError):
    """pymxs is missing: the code runs outside 3ds Max (a unit test, a plain Python)."""


def _runtime():
    try:
        import pymxs
    except ImportError:
        raise NotInMax("This needs 3ds Max (pymxs is not available)")
    return pymxs, pymxs.runtime


def _nodes(rt, selection_only):
    return list(rt.selection) if selection_only else list(rt.objects)


def scene_summary(selection_only=False):
    """How many objects the scene (or the selection) holds, by kind. Read-only."""
    _pymxs, rt = _runtime()
    nodes = _nodes(rt, selection_only)
    kinds = {}
    for node in nodes:
        kind = str(rt.superClassOf(node))
        kinds[kind] = kinds.get(kind, 0) + 1
    return {"objects": len(nodes), "by_kind": kinds, "selected": int(rt.selection.count),
            "scene": str(rt.maxFilePath) + str(rt.maxFileName) or ""}


def add_prefix(prefix, selection_only=True, dry_run=False):
    """Put `prefix` in front of the names of the selected objects (or of every object) that do not start with it
    yet. With dry_run nothing changes and the result says what would. One undo record for the whole operation."""
    pymxs, rt = _runtime()
    planned = []
    for node in _nodes(rt, selection_only):
        name = str(node.name)
        if not name.startswith(prefix):
            planned.append((int(rt.getHandleByAnim(node)), name, prefix + name))
    if planned and not dry_run:
        with pymxs.undo(True, "Add prefix"):
            for handle, _old, new in planned:
                node = rt.maxOps.getNodeByHandle(handle)
                if node is not None:
                    node.name = new
    return {"dry_run": bool(dry_run), "count": len(planned),
            "changed": [{"handle": handle, "from": old, "to": new} for handle, old, new in planned]}
```

## `tools/write_mcp_api.py`

```python
"""Write (or check) max-ultra-mcp-api.json, the file by which Max Ultra MCP finds MyTool's API (any Python 3.7+, no
Qt, no 3ds Max):

    python tools/write_mcp_api.py           write it into the project root (the package root once installed)
    python tools/write_mcp_api.py --check   change nothing; exit 1 when the file is missing, out of date or invalid

The content comes from python/mytool/api.py (mcp_api_manifest: OPERATIONS, API_VERSION, WHEN_TO_USE) and
python/mytool/__init__.py (TOOL_NAME, __version__, DEVELOPER, PACKAGE_GUID, MAX_VERSIONS). Run it before every build
and add the file to the packager's file list. The checks mirror Max Ultra MCP's own rules for the file; when the
packager's INI is found (maxpkg-packager.ini, or --ini), its packageGuid, version and 3ds Max range must agree.
"""

import argparse
import importlib.util
import io
import json
import os
import re
import sys

ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
PACKAGE = "mytool"
GUID = re.compile(r"^\{?([0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12})\}?$", re.I)
IDENTIFIER = re.compile(r"^[A-Za-z_][A-Za-z0-9_]{0,63}$")
OPERATION = re.compile(r"^[A-Za-z][A-Za-z0-9_]{0,63}$")
SCHEMA_KEYS = {"type", "enum", "const", "minLength", "maxLength", "pattern", "minimum", "maximum", "exclusiveMinimum",
               "exclusiveMaximum", "minItems", "maxItems", "items", "properties", "required", "additionalProperties",
               "description", "default", "title", "examples", "format"}


def load_api():
    """mytool.api from this project, loaded by path (importing the package is passive: no window, no scene)."""
    folder = os.path.join(ROOT, "python", PACKAGE)
    spec = importlib.util.spec_from_file_location(PACKAGE, os.path.join(folder, "__init__.py"),
                                                  submodule_search_locations=[folder])
    package = importlib.util.module_from_spec(spec)
    sys.modules[PACKAGE] = package
    spec.loader.exec_module(package)
    from mytool import api
    return api


def text_of(value, field, maximum, problems, required=False):
    if value is None and not required:
        return
    if not isinstance(value, str) or not value.strip() or len(value) > maximum:
        problems.append("{} must be text of 1-{} characters".format(field, maximum))


def script_path(value, field, problems):
    parts = re.split(r"[\\/]", value) if isinstance(value, str) else []
    if (not parts or os.path.isabs(value) or ":" in value or ".." in parts
            or os.path.splitext(value)[1].lower() not in (".ms", ".mse")):
        problems.append("{} must be a .ms or .mse path inside the package".format(field))
    elif not os.path.isfile(os.path.join(ROOT, *parts)):
        problems.append("{} names a file the project does not have: {}".format(field, value))


def schema_problems(schema, field, problems):
    for key in sorted(set(schema) - SCHEMA_KEYS):
        problems.append("{} uses {!r}, which Max Ultra MCP does not check".format(field, key))
    if "pattern" in schema:
        if not schema["pattern"].startswith("^") or not schema["pattern"].endswith("$"):
            problems.append("{}.pattern must start with ^ and end with $ (Python matches from the start only, "
                            "JavaScript anywhere)".format(field))
        if "(?P" in schema["pattern"]:
            problems.append("{}.pattern uses Python-only syntax".format(field))
    for name, child in schema.get("properties", {}).items():
        schema_problems(child, "{}.{}".format(field, name), problems)


def problems_of(document, api):
    """Max Ultra MCP's rules for the file (core/tool-apis.js, validateApiDocument), plus the tool's own checks."""
    problems = []
    if document.get("schema") != "max-ultra-mcp-api/1":
        problems.append('schema must be "max-ultra-mcp-api/1"')
    tool = document.get("tool") or {}
    text_of(tool.get("name"), "tool.name", 80, problems, required=True)
    text_of(tool.get("whenToUse"), "tool.whenToUse", 600, problems, required=True)
    text_of(tool.get("version"), "tool.version", 40, problems)
    text_of(tool.get("developer"), "tool.developer", 120, problems)
    if "packageGuid" in tool and not GUID.match(str(tool["packageGuid"])):
        problems.append("tool.packageGuid must be the MaxPkg package GUID")
    version = document.get("apiVersion")
    if not isinstance(version, int) or isinstance(version, bool) or version < 1:
        problems.append("apiVersion must be a positive integer")
    years = document.get("max", {})
    for key in ("min", "max"):
        if key in years and not (isinstance(years[key], int) and 2000 <= years[key] <= 2100):
            problems.append("max.{} must be a 3ds Max release year".format(key))
    if years.get("min", 0) > years.get("max", 9999):
        problems.append("max.min must not exceed max.max")
    load = document.get("load") or {}
    script_path(load.get("maxscript"), "load.maxscript", problems)
    if not IDENTIFIER.match(str(load.get("global", ""))):
        problems.append("load.global must be a MAXScript identifier of at most 64 characters")
    if "window" in document:
        script_path(document["window"].get("maxscript"), "window.maxscript", problems)
    operations = document.get("operations")
    if not isinstance(operations, list) or not 1 <= len(operations) <= 100:
        problems.append("operations must hold 1-100 entries")
        return problems
    seen = set()
    for index, entry in enumerate(operations):
        field = "operations[{}]".format(index)
        name = entry.get("name", "")
        if not OPERATION.match(str(name)):
            problems.append("{}.name must start with a letter: letters, digits and _ (at most 64)".format(field))
        if name.lower() in seen:
            problems.append("{}.name {!r} is duplicated".format(field, name))
        seen.add(name.lower())
        text_of(entry.get("summary"), field + ".summary", 400, problems, required=True)
        for flag in ("changesScene", "supportsDryRun", "longRunning"):
            if not isinstance(entry.get(flag), bool):
                problems.append("{}.{} must be true or false".format(field, flag))
        params = entry.get("params") or {}
        if params.get("type") != "object" or params.get("additionalProperties") is not False:
            problems.append(field + '.params must be an object schema with "additionalProperties": false')
        schema_problems(params, field + ".params", problems)
        if entry.get("supportsDryRun") and "dry_run" not in params.get("properties", {}):
            problems.append(field + " supports a dry run without a dry_run parameter")
        if entry.get("changesScene") and not entry.get("supportsDryRun"):
            problems.append(field + " changes the scene without dry_run")
        operation = api.OPERATIONS.get(name)
        if operation is None:
            problems.append("{} {!r} is not in api.OPERATIONS".format(field, name))
            continue
        try:  # The example must pass the tool's own checks (and so Max Ultra MCP's)
            api._arguments(operation, entry.get("example", {}))
        except api.ApiError as error:
            problems.append("{}.example: {}".format(field, error))
    listed = set(api.OPERATIONS) - {"describe"}
    if listed != seen:
        problems.append("operations differ from api.OPERATIONS: {}".format(", ".join(sorted(listed ^ seen))))
    return problems


def read_ini(path):
    """The packager's INI (UTF-16 with a BOM, or UTF-8): {key: value} of its [settings] section."""
    raw = io.open(path, "rb").read()
    text = raw.decode("utf-16") if raw[:2] in (b"\xff\xfe", b"\xfe\xff") else raw.decode("utf-8-sig")
    values, section = {}, ""
    for line in text.splitlines():
        line = line.strip()
        if line.startswith("["):
            section = line.strip("[]").lower()
        elif "=" in line and section == "settings":
            key, value = line.split("=", 1)
            values[key.strip()] = value.strip()
    return values


def ini_problems(document, ini):
    problems = []
    tool, years = document["tool"], document.get("max", {})
    guid = ini.get("packageGuid", "")
    if guid and GUID.match(guid):
        if not tool.get("packageGuid"):
            problems.append("PACKAGE_GUID is empty; set it to the packager's packageGuid")
        elif GUID.match(tool["packageGuid"]).group(1).lower() != GUID.match(guid).group(1).lower():
            problems.append("PACKAGE_GUID differs from the packager's packageGuid")
    for ini_key, value in (("version", tool.get("version")), ("min3dsMax", years.get("min")),
                           ("max3dsMax", years.get("max"))):
        if ini.get(ini_key) and value is not None and ini[ini_key] != str(value):
            problems.append("{} is {} in the packager's INI and {} in the tool".format(ini_key, ini[ini_key], value))
    return problems


def main():
    parser = argparse.ArgumentParser(description=__doc__.split("\n\n")[0])
    parser.add_argument("--check", action="store_true", help="only check the file; exit 1 when it is out of date")
    parser.add_argument("--ini", help="the packager's INI (default: maxpkg-packager.ini in the project root)")
    options = parser.parse_args()
    api = load_api()
    target = os.path.join(ROOT, api.MCP_API_FILE)
    text = api.mcp_api_text()
    document = json.loads(text)
    problems = problems_of(document, api)
    ini_path = options.ini or os.path.join(ROOT, "maxpkg-packager.ini")
    if os.path.isfile(ini_path):
        problems += ini_problems(document, read_ini(ini_path))
    if options.check:
        current = io.open(target, encoding="utf-8").read() if os.path.isfile(target) else None
        if current != text:
            problems.append("{} is {}; run python tools/write_mcp_api.py".format(
                api.MCP_API_FILE, "missing" if current is None else "out of date"))
    if problems:
        print("\n".join("problem: " + problem for problem in problems))
        return 1
    if not options.check:
        api.write_mcp_api_json(target)
    print("{} {}: {} operations".format(api.MCP_API_FILE, "is current" if options.check else "written",
                                        len(document["operations"])))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```
