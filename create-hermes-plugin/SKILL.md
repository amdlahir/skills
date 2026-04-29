---
name: create-hermes-plugin
description: Scaffold new Hermes agent plugins with proper plugin.yaml manifest, register(ctx), tool schemas, handler contracts, hooks, and project structure. Use when user wants to create a new Hermes plugin, build a Hermes tool, add hooks to Hermes, or mentions Hermes plugin development.
---

# Create Hermes Plugin

Scaffold a new Hermes agent plugin following the official plugin architecture.

## Quick Start

1. Ask the user for: plugin name, kind (standalone/backend/exclusive), and what tools/hooks it needs
2. Create the project structure (see below)
3. Generate all files

## Project Structure

```
<plugin-name>/
├── __init__.py          # register(ctx) entry point
├── plugin.yaml          # Manifest
├── pyproject.toml       # Build config
├── src/
│   ├── __init__.py
│   └── tools/           # Tool handlers + schemas
│       └── <tool>.py
└── tests/
    └── test_<tool>.py
```

Minimum viable: `__init__.py` + `plugin.yaml`

## plugin.yaml

```yaml
name: <plugin-name>
version: 0.1.0
description: "<one-line description>"
author: <author>
kind: standalone            # standalone | backend | exclusive
entrypoint: __init__.py
provides_tools:             # declarative only
  - <tool_name>
provides_hooks:             # declarative only
  - <hook_name>
requires_env:               # if needed
  - API_KEY_ENV_VAR
```

**Kinds:**
- `standalone` (default) — opt-in via `plugins.enabled` in config
- `backend` — pluggable backend, selected via `<category>.provider` config
- `exclusive` — exactly one active provider (e.g., memory), activated via `<category>.provider`

## register(ctx) Pattern

`__init__.py` must export a `register` function:

```python
def register(ctx) -> None:
    ctx.register_tool(name=..., toolset=..., schema=..., handler=..., ...)
    ctx.register_hook("hook_name", callback)
    ctx.register_command("cmd-name", handler=handler, description=...)
```

**PluginContext API:**

| Method | Purpose |
|---|---|
| `register_tool(name, toolset, schema, handler, ...)` | Register a tool |
| `register_hook(hook_name, callback)` | Register a lifecycle hook |
| `register_command(name, handler, description)` | Register slash command |
| `register_cli_command(name, help, setup_fn)` | Register CLI subcommand |
| `register_skill(name, path)` | Register bundled skill |
| `inject_message(content, role)` | Inject message into conversation |
| `dispatch_tool(name, args)` | Dispatch a tool call |

## Tool Registration

```python
ctx.register_tool(
    name="my_tool",            # Required — unique tool name
    toolset="my_plugin",       # Required — grouping name
    schema=MY_SCHEMA,          # Required — OpenAI function-calling schema
    handler=my_handler,        # Required — (args: dict, **kwargs) -> str
    check_fn=None,             # Optional — returns bool; False hides tool
    is_async=False,            # Optional — set True for async handlers
    requires_env=None,         # Optional — list of env var names
    emoji="🔧",               # Optional — display emoji
)
```

## Tool Schema (OpenAI function-calling format)

```python
SCHEMA = {
    "name": "my_tool",
    "description": "What this tool does.",
    "parameters": {
        "type": "object",
        "properties": {
            "param_name": {
                "type": "string",        # string | number | integer | boolean | array | object
                "description": "Param description.",
                "enum": ["a", "b"],     # Optional — constrained values
            },
        },
        "required": ["param_name"],     # Optional — defaults to all required
    },
}
```

**Types:** `string`, `number`, `integer`, `boolean`, `array`, `object`

## Handler Contract

```python
from tools.registry import tool_result, tool_error

def my_handler(args: dict, **kwargs) -> str:
    param = args.get("param_name")
    if not param:
        return tool_error("param_name is required")
    result = do_something(param)
    return tool_result({"key": result})
```

**Rules:**
- Must return a **JSON string**
- Use `tool_result(data)` or `tool_error(message)` helpers
- Dispatcher catches all exceptions → `{"error": "Tool execution failed: ..."}`
- Async handlers: set `is_async=True`, use `async def`

## Hook System

```python
def my_hook(payload: dict) -> dict | None:
    # Return modified payload to alter behavior
    # Return None for no-op
    return payload

ctx.register_hook("post_tool_call", my_hook)
```

**Available hooks:**

| Hook | Fires when |
|---|---|
| `pre_tool_call` | Before tool dispatch (return dict with `block: True` + `message` to block) |
| `post_tool_call` | After tool returns |
| `pre_llm_call` | Before LLM call (inject context via payload) |
| `post_llm_call` | After LLM response |
| `on_session_start` | Session begins |
| `on_session_end` | Session ends |
| `pre_agent_spawn` | Before sub-agent creation |
| `post_agent_spawn` | After sub-agent created |
| `on_tool_error` | Tool raises exception |
| `on_config_load` | Config loaded |
| `on_plugin_load` | Plugin loaded |
| `on_memory_store` | Before memory write |
| `on_memory_retrieve` | Before memory read |
| `on_message_receive` | Incoming message |
| `on_message_send` | Outgoing message |

## check_fn — Conditional Tool Availability

Gate tools behind auth/config:

```python
def _is_available() -> bool:
    try:
        return bool(os.environ.get("MY_API_KEY"))
    except Exception:
        return False

ctx.register_tool(..., check_fn=_is_available)
```

When `check_fn` returns `False`, tool is hidden from model but still registered.

## Bridge Pattern — Wrapping Legacy Handlers

For existing `(conn, params) -> dict` handlers:

```python
def _bridge_handler(args: dict, **kwargs) -> str:
    conn = get_connection()  # your DB/API connection
    result = legacy_handler(conn, args)
    return tool_result(result)

ctx.register_tool(
    name="legacy_tool",
    toolset="my_plugin",
    schema=SCHEMA,
    handler=_bridge_handler,
)
```

## pyproject.toml Template

```toml
[project]
name = "hermes-plugin-<name>"
version = "0.1.0"
description = "<description>"
requires-python = ">=3.10"
dependencies = []

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src"]
```

## Installation

```bash
# User plugins path
~/.hermes/plugins/<name>/

# Bundled plugins path
<hermes-repo>/plugins/<name>/

# Or via pip entry point in pyproject.toml
[project.entry-points."hermes_agent.plugins"]
<name> = "src"
```

## Examples

See [EXAMPLES.md](EXAMPLES.md) for a complete mortgage calculator plugin with real schemas, handlers, and tests.

## Workflow Checklist

Before finishing, verify:
- [ ] `plugin.yaml` has required fields (name, version, kind)
- [ ] `__init__.py` exports `register(ctx)`
- [ ] All tool schemas follow OpenAI function-calling format
- [ ] All handlers return JSON strings via `tool_result()` / `tool_error()`
- [ ] Tool names don't shadow built-in tools from other toolsets
- [ ] `is_async=True` set for async handlers
- [ ] `check_fn` used for conditionally available tools
- [ ] Test stubs created for each tool
- [ ] `pyproject.toml` includes build config
