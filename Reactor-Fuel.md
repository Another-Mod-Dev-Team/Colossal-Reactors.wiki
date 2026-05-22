# Reactor fuel (`colossal_reactors:fuel`)

Loaded from **`data/<namespace>/recipe/**/*.json`** by `ReactorDataReloadListener` (any subdirectory under `recipe/` is scanned).

Defines fuels accepted in reactor INSERT ports and consumed in fuel rods (items, fluids, or Mek gases depending on `sub_type`).

## Root document

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | Must be `colossal_reactors:fuel`. |
| `entries` | array of objects | yes | One object per fuel definition. |
| `overwritable` | boolean | no | Default for entries in this file when an entry omits its own `overwritable`. |

## Entry object (`entries[]`)

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `fuel_id` | string (Identifier) | yes | — | Unique id for this fuel (used by rods / controller). |
| `inputs` | array of strings | no | `[fuel_id]` | Item tags/ids (`#c:ingots/uranium`) or Mek gas (`%mekanism:fissile_fuel`). See [Home](home#material-selectors). |
| `sub_type` | string | no | `item-item` | Input/output medium pairing, e.g. `chemical-chemical` for gas fuel and gas waste. |
| `output` | string | no | `""` | Waste: item id, or `%mekanism:spent_nuclear_waste` for chemical waste. |
| `units_per_fuel` | int | no | `1000` | Fuel units granted per `consume` amount of input. |
| `consume` | int | no | `1` | Input amount per grant: items, mB gas, or mB fluid (e.g. `500` = 500 mB Mek gas per `units_per_fuel`). |
| `units_per_waste` | int | no | `units_per_fuel` | Fuel units consumed per one waste item/stack produced. |
| `base_rf_per_tick` | double | no | `200.0` | Base RF production scaling input. |
| `base_fuel_units_per_tick` | double | no | `0.03` | Base fuel consumption curve input. Higher values consume more fuel; does not directly scale RF output. |
| `overwritable` | boolean | no | from file `overwritable` | If `false` on an **existing** definition that is already non-overwritable, datapack entry is skipped. |

Legacy keys still parsed: `units_per_item` (alias for `units_per_fuel`), `base_mb_per_tick` (alias for `base_fuel_units_per_tick`).

### `sub_type` values

| Value | Meaning |
|-------|---------|
| `item-item` | Solid fuel in, solid waste out (default). |
| `chemical-chemical` | Mek gas fuel in (`%...` inputs), gas waste out (`%...` output). |
| Other combinations | Parsed when `sub_type` contains `chemical` for the corresponding side; used for mixed port modes. |

Merge: `fuel_id` is the map key; later files overwrite earlier definitions when allowed.

## Reference code

- `net.unfamily.colossal_reactors.datapack.ReactorDataReloadListener`
- `net.unfamily.colossal_reactors.fuel.FuelLoader`
- `net.unfamily.colossal_reactors.fuel.FuelDefinition`

## Example (default datapack)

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
    },
    {
      "fuel_id": "colossal_reactors:mek_fissile",
      "sub_type": "chemical-chemical",
      "inputs": ["%mekanism:fissile_fuel"],
      "output": "%mekanism:spent_nuclear_waste",
      "units_per_fuel": 500,
      "units_per_waste": 500,
      "consume": 500,
      "base_rf_per_tick": 1500.0,
      "base_fuel_units_per_tick": 1.0
    }
  ]
}
```
