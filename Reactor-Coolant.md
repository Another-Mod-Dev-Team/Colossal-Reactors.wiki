# Reactor coolant (`colossal_reactors:coolant`)

Loaded from **`data/<namespace>/recipe/**/*.json`** by `ReactorDataReloadListener`.

Back to [index](README.md).

## Root document

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | Must be `colossal_reactors:coolant`. |
| `entries` | array of objects | yes | One object per coolant definition. |
| `overwritable` | boolean | no (default `true`) | File-level default for entry `overwritable`. |

## Entry object (`entries[]`)

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `coolant_id` | string (Identifier) | yes | — | Unique id (e.g. `colossal_reactors:water`). |
| `inputs` | array of strings | no | `[coolant_id]` | Fluid tags or ids for port / matching (`#c:water`). |
| `output` | string | no | `""` | Output fluid id or tag (e.g. `#c:steam`). |
| `rf_increment_percent` | int | no | `0` | RF production modifier (percent semantics in `CoolantDefinition`). |
| `mb_decrement_percent` | int | no | `100` | |
| `reduce_rf_production` | boolean | no | from `consumes_fluid_for_steam` legacy | Water-style mode: RF → steam conversion path. |
| `consumes_fluid_for_steam` | boolean | no | — | **Legacy:** if `reduce_rf_production` absent, this sets it. |
| `rf_to_coolant_factor` | double | no | `0.45` | RF per mB coolant for steam conversion / stability. |
| `steam_per_coolant` | double | no | `1.0` | Steam mB per mB coolant consumed. |
| `overheating` | double | no | `1.0` | Thermal / stability channel when reactor unstability is enabled (see simulation). |
| `fluid_color` | string (`#RRGGBB`) or int | no | builtin water tint | ARGB bar color for input fluid. |
| `output_color` | string or int | no | builtin steam tint | ARGB for output / steam display. |
| `overwritable` | boolean | no | from file | Same merge rule as fuel. |

Merge: `coolant_id` is the map key.

## Reference code

- `net.unfamily.colossal_reactors.datapack.ReactorDataReloadListener`
- `net.unfamily.colossal_reactors.coolant.CoolantLoader`
- `net.unfamily.colossal_reactors.coolant.CoolantDefinition`

## Example (Default Datapack)

```json
{
  "type": "colossal_reactors:coolant",
  "entries": [
    {
      "coolant_id": "colossal_reactors:water",
      "inputs": ["#c:water"],
      "output": "#c:steam",
      "rf_increment_percent": 0,
      "mb_decrement_percent": 100,
      "reduce_rf_production": true,
      "rf_to_coolant_factor": 0.45,
      "steam_per_coolant": 1.0,
      "overheating": 0.26
    }
  ]
}
```
