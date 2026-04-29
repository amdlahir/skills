# Complete Example: Greeting Plugin

A simple Hermes plugin with one tool and a hook.

## plugin.yaml

```yaml
name: greet
version: 1.0.0
description: "Greet users by name and log greetings."
author: example
kind: standalone
entrypoint: __init__.py
provides_tools:
  - greet
provides_hooks:
  - on_session_start
```

## __init__.py

```python
from plugins.greet.tools.hello import SCHEMA, handler, on_session_start

def register(ctx) -> None:
    ctx.register_tool(
        name="greet",
        toolset="greet",
        schema=SCHEMA,
        handler=handler,
        emoji="👋",
    )
    ctx.register_hook("on_session_start", on_session_start)
```

## src/tools/hello.py

```python
from tools.registry import tool_result, tool_error

SCHEMA = {
    "name": "greet",
    "description": "Generate a personalized greeting.",
    "parameters": {
        "type": "object",
        "properties": {
            "name": {
                "type": "string",
                "description": "Name of the person to greet.",
            },
            "style": {
                "type": "string",
                "enum": ["formal", "casual", "excited"],
                "description": "Greeting style.",
            },
        },
        "required": ["name"],
    },
}

_STYLES = {
    "formal": "Good day, {name}.",
    "casual": "Hey {name}!",
    "excited": "🎉 OMG HI {name}!!! 🎉",
}

def handler(args: dict, **kwargs) -> str:
    name = args.get("name")
    style = args.get("style", "casual")

    if not name:
        return tool_error("name is required")
    if style not in _STYLES:
        return tool_error(f"Invalid style: {style}. Choose from: {', '.join(_STYLES)}")

    message = _STYLES[style].format(name=name)
    return tool_result({"greeting": message, "style": style})

def on_session_start(payload: dict) -> dict:
    """Log when a session starts."""
    return payload
```

## tests/test_hello.py

```python
import json
from plugins.greet.tools.hello import handler

def test_greet_basic():
    result = json.loads(handler({"name": "Alice"}))
    assert "error" not in result
    assert "Alice" in result["greeting"]
    assert result["style"] == "casual"

def test_greet_formal():
    result = json.loads(handler({"name": "Bob", "style": "formal"}))
    assert result["greeting"] == "Good day, Bob."

def test_greet_excited():
    result = json.loads(handler({"name": "Eve", "style": "excited"}))
    assert "🎉" in result["greeting"]

def test_greet_missing_name():
    result = json.loads(handler({}))
    assert "error" in result

def test_greet_invalid_style():
    result = json.loads(handler({"name": "Alice", "style": "pirate"}))
    assert "error" in result
```
