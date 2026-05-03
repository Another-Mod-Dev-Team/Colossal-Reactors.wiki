# Reactor fuel (`colossal_reactors:fuel`)

Loaded from **`data/<namespace>/recipe/**/*.json`** by `ReactorDataReloadListener` (any subdirectory under `recipe/` is scanned).

Back to [index](README.md).

## Root document

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | Must be `colossal_reactors:fuel`. |
| `entries` | array of objects | yes | One object per fuel definition. |
| `overwritable` | boolean | no (default `true`) | When `false` at **file** root, entries in this file use that default for each entry’s `overwritable` unless the entry overrides. |

## Entry object (`entries[]`)

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `fuel_id` | string (Identifier) | yes | — | Unique id for this fuel (used by rods / controller). |
| `inputs` | array of strings | no | `[fuel_id]` | Item tags or ids accepted as fuel items (`#c:ingots/uranium`, etc.). |
| `output` | string | no | `""` | Waste item id (non-tag) for solid waste; empty allowed per recipe design. |
| `units_per_fuel` | int | no | `1000` | Fuel units granted per one input item. |
| `units_per_waste` | int | no | `units_per_fuel` | Units consumed per one waste item produced. |
| `units_per_item` | int | no | — | **Legacy:** if `units_per_fuel` / `units_per_waste` absent, both fall back to this. |
| `base_rf_per_tick` | double | no | `200.0` | Base RF production scaling input. |
| `base_fuel_units_per_tick` | double | no | `0.03` | Base fuel consumption curve input. |
| `base_mb_per_tick` | double | no | — | **Legacy:** alias for `base_fuel_units_per_tick` if present. |
| `overwritable` | boolean | no | from file `overwritable` | If `false` on an **existing** definition that is already non-overwritable, datapack entry is skipped. |

Merge: `fuel_id` is the map key; later files overwrite earlier definitions when allowed.

## Reference code

- `net.unfamily.colossal_reactors.datapack.ReactorDataReloadListener`
- `net.unfamily.colossal_reactors.fuel.FuelLoader`
- `net.unfamily.colossal_reactors.fuel.FuelDefinition`

## Example (Default Datapack)
```json
{
  "type": "colossal_reactors:fuel",
  "entries": [
    {
      "fuel_id": "colossal_reactors:uranium",
      "inputs": ["#c:ingots/uranium"],
      "output": "colossal_reactors:nuclear_waste",
      "units_per_fuel": 1000,
      "units_per_waste": 1000,
      "base_rf_per_tick": 400.0,
      "base_fuel_units_per_tick": 0.03
    },
    {
      "fuel_id": "colossal_reactors:azurite",
      "inputs": ["#c:ingots/azurite"],
      "output": "colossal_reactors:nuclear_waste",
      "units_per_fuel": 500,
      "units_per_waste": 1500,
      "base_rf_per_tick": 1000.0,
      "base_fuel_units_per_tick": 0.03
    }
  ]
}
```
