# Complete Example: Mortgage Calculator Plugin

A real-world Hermes plugin with multiple tools, schemas, and handlers.

## plugin.yaml

```yaml
name: mortgage
version: 1.0.0
description: "Singapore property financial calculators — BSD, ABSD, stamp duty, loan affordability."
author: example
kind: standalone
entrypoint: __init__.py
provides_tools:
  - calc_bsd
  - calc_absd
  - calc_stamp_duty
  - calc_loan_affordability
requires_env: []
```

## __init__.py

```python
from plugins.mortgage.tools.stamp_duty import (
    SCHEMA as BSD_SCHEMA,
    handler as bsd_handler,
)
from plugins.mortgage.tools.stamp_duty import (
    SCHEMA as ABSD_SCHEMA,
    handler as absd_handler,
)

def register(ctx) -> None:
    ctx.register_tool(
        name="calc_bsd",
        toolset="mortgage",
        schema=BSD_SCHEMA,
        handler=bsd_handler,
        emoji="💰",
    )
    ctx.register_tool(
        name="calc_absd",
        toolset="mortgage",
        schema=ABSD_SCHEMA,
        handler=absd_handler,
        emoji="💰",
    )
```

## src/tools/stamp_duty.py

```python
from tools.registry import tool_result, tool_error

SCHEMA = {
    "name": "calc_bsd",
    "description": "Calculate Buyer's Stamp Duty (BSD) for a property purchase.",
    "parameters": {
        "type": "object",
        "properties": {
            "property_price": {
                "type": "number",
                "description": "Property purchase price in SGD.",
            },
            "property_type": {
                "type": "string",
                "enum": ["hdb", "condo", "ec", "landed", "commercial"],
                "description": "Property type.",
            },
        },
        "required": ["property_price", "property_type"],
    },
}

# BSD rate tiers
_BSD_RATES = [
    (180000, 0.01),
    (180000, 0.02),   # 180,001 – 360,000
    (640000, 0.03),   # 360,001 – 1,000,000
    (float("inf"), 0.04),  # > 1,000,000
]

def _calc_bsd(price: float) -> float:
    remaining = price
    duty = 0.0
    for tier_amount, rate in _BSD_RATES:
        taxable = min(remaining, tier_amount)
        duty += taxable * rate
        remaining -= taxable
        if remaining <= 0:
            break
    return round(duty, 2)

def handler(args: dict, **kwargs) -> str:
    price = args.get("property_price")
    prop_type = args.get("property_type")

    if not price or price <= 0:
        return tool_error("property_price must be a positive number")
    if prop_type not in ("hdb", "condo", "ec", "landed", "commercial"):
        return tool_error(f"Invalid property_type: {prop_type}")

    bsd = _calc_bsd(float(price))

    return tool_result({
        "property_price": price,
        "property_type": prop_type,
        "bsd": bsd,
        "bsd_rate": f"{(bsd / float(price)) * 100:.2f}%",
    })
```

## tests/test_stamp_duty.py

```python
import json
from plugins.mortgage.tools.stamp_duty import handler, _calc_bsd

def test_calc_bsd_basic():
    result = json.loads(handler({
        "property_price": 500000,
        "property_type": "condo",
    }))
    assert "error" not in result
    assert result["bsd"] == 10200.0  # 1800 + 3600 + 4200 + 600

def test_calc_bsd_invalid_price():
    result = json.loads(handler({
        "property_price": -100,
        "property_type": "condo",
    }))
    assert "error" in result

def test_calc_bsd_missing_price():
    result = json.loads(handler({
        "property_type": "condo",
    }))
    assert "error" in result

def test_calc_bsd_tiers():
    assert _calc_bsd(100000) == 1000.0
    assert _calc_bsd(180000) == 1800.0
    assert _calc_bsd(360000) == 5400.0
```
