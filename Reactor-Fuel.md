# Reactor fuel (`colossal_reactors:fuel`)

Loaded from **`data/<namespace>/recipe/**/*.json`** by `ReactorDataReloadListener` (any subdirectory under `recipe/` is scanned).

Defines fuels accepted in reactor INSERT ports and consumed in fuel rods.

## Root document

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | Must be `colossal_reactors:fuel`. |
| `entries` | array of objects | yes | One object per fuel definition. |
| `overwritable` | boolean | no | Default for entries in this file when an entry omits its own `overwritable`. |

## Entry object (`entries[]`)

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `fuel_id` | string (Identifier) | yes | — | Unique id for **fuel** stored in the controller / rods (consumption, RF curve, insert matching). |
| `waste_id` | string (Identifier) | no | `fuel_id` | Unique id for the **waste buffer** (aggregated waste units). Lets several fuels share one waste pool. |
| `inputs` | array of strings | no | `[fuel_id]` | Item tags/ids (`#c:ingots/uranium`). See [Home](home#material-selectors). |
| `sub_type` | string | no | `item-item` | Input/output medium pairing (see below). |
| `output` | string | no | `""` | **Physical** waste ejected from EXTRACT ports (item id or `%` chemical). |
| `consume` | int | no | `1` | **Input** amount per fuel grant: items, mB gas, or mB fluid needed to grant `units_per_fuel` buffer units. |
| `produce` | int | no | `1` | **Output** amount per waste grant: items or mB ejected per `units_per_waste` buffer units (twin of `consume` on the waste side). |
| `units_per_fuel` | int | no | `1000` | Fuel buffer units granted per `consume` amount of input. |
| `units_per_waste` | int | no | `units_per_fuel` | Waste buffer units accumulated per `units_per_fuel` fuel burned (before `produce` scaling on eject). |
| `base_rf_per_tick` | double | no | `200.0` | Base RF production scaling input. |
| `base_fuel_units_per_tick` | double | no | `0.03` | Base fuel consumption curve input. Higher values consume more fuel; does not directly scale RF output. |
| `overwritable` | boolean | no | from file `overwritable` | If `false` on an **existing** definition that is already non-overwritable, datapack entry is skipped. |

Legacy keys still parsed: `units_per_item` (alias for `units_per_fuel`), `base_mb_per_tick` (alias for `base_fuel_units_per_tick`).

### `consume` and `produce`

| Field | Side | Formula (conceptual) |
|-------|------|----------------------|
| `consume` + `units_per_fuel` | INSERT / burn input | `fuel_units += input_amount × units_per_fuel / consume` |
| `produce` + `units_per_waste` | EXTRACT / waste output | `output_amount = floor(waste_units × produce / units_per_waste)` |

`produce` mirrors `consume`: it is how many items or mB of `output` leave the reactor per chunk of waste buffer, not a separate item id. Defaults to **`1`** when omitted (one waste item per `units_per_waste`, legacy behaviour).

Examples:

- `consume: 1`, `units_per_fuel: 1000` → 1 uranium ingot = 1000 fuel units.
- `produce: 1`, `units_per_waste: 1500` → 1500 waste units eject as **1** waste item/stack.
- `consume: 500`, `produce: 500`, `units_per_fuel: 50000`, `units_per_waste: 50000` → 500 mB fissile fuel in grants 50000 fuel units; 50000 waste units eject as **500 mB** spent fuel gas.

### `fuel_id` vs `waste_id` vs `output`

| Key | Role |
|-----|------|
| **`fuel_id`** | Key for the **fuel** side: INSERT ports add units here; consumption reads from here. One entry per fuel type. |
| **`waste_id`** | Key for the **waste** side: burned fuel adds units here (controller aggregate + rod accumulators). **Not** the item id — a logical buffer name (often mod ids like `colossal_reactors:nuclear_waste`). |
| **`output`** | What actually leaves the reactor on EXTRACT (item or `%` chemical). Can match an item id while `waste_id` stays a separate logical key. |

When **`waste_id` is omitted**, it defaults to **`fuel_id`** (legacy behaviour). Explicit `waste_id` is recommended whenever the physical waste item is shared or when you want fuel accounting separate from waste accounting.

**Shared waste example:** uranium and azurite both set `"waste_id": "colossal_reactors:nuclear_waste"` while keeping different `fuel_id` and `units_per_waste`. Waste from both fuels merges into one buffer; ejection still uses each definition’s `output` and `units_per_waste` when resolving that buffer (see below).

### `sub_type` values (item fuel)

| Value | Meaning |
|-------|---------|
| `item-item` | Solid fuel in, solid waste out (default). |

### Mekanism chemical fuel (2.3.0.0.0)

Requires Mekanism and [gas port support](home#mekanism-chemical-integration-23000).

| Field / value | Use |
|---------------|-----|
| `sub_type`: `chemical-chemical` | Gas fuel in, gas waste out. |
| `inputs` with `%...` | Mek gas accepted on INSERT (e.g. `%mekanism:fissile_fuel`). |
| `output` with `%...` | Chemical waste on EXTRACT (e.g. `%mekanism:spent_nuclear_waste`). |
| `consume` | mB gas per `units_per_fuel` grant (e.g. `500` = 500 mB per grant). |
| `produce` | mB gas per `units_per_waste` ejected (e.g. `500` = 500 mB per grant). |

Other `sub_type` strings containing `chemical` are parsed for mixed port modes on the same release.

Merge: `fuel_id` is the map key; later files overwrite earlier definitions when allowed.

## Waste buffer behaviour (runtime)

1. **Fuel and waste are separate stores.** Controller keeps `fuelEntries` (keyed by `fuel_id`) and `wasteEntries` (keyed by `waste_id`). Waste units are **never** auto-converted into fuel, even when `waste_id` equals `fuel_id`.
2. **On burn**, consumed fuel units are credited to `def.wasteId()`, not `fuel_id` (unless they are the same by default).
3. **On EXTRACT**, the mod resolves a fuel definition from the waste buffer key via `FuelLoader.getDefinitionForWasteBuffer(wasteId)` (matches any entry whose `waste_id` equals the buffer key). That definition supplies `output`, `produce`, `units_per_waste`, and chemical vs solid handling.
4. **INSERT** only accepts real fuel inputs (`inputs` / chemical fuel); waste in ports is not pulled back into the fuel buffer.

### Pack design notes

- **Same `waste_id`, different `units_per_waste`:** allowed (e.g. azurite 1500 vs uranium 1000 per waste item). Ejection uses **one** matching definition for the buffer key; avoid conflicting rates when sharing a `waste_id`, or keep `units_per_waste` aligned across entries that share it.
- **Same physical `output`, different fuels:** use a common `waste_id` so waste pools combine; keep distinct `fuel_id` for RF/consumption curves.
- **`waste_id` ≠ item id:** valid — e.g. `waste_id: colossal_reactors:spent_nuclear_waste` with `output: %mekanism:spent_nuclear_waste` separates logical buffer from Mek chemical id.

### Stale / stuck waste (no auto-migration)

| Situation | Behaviour |
|-----------|-----------|
| **`waste_id` omitted** (buffer key = `fuel_id`) | Waste accumulates under `fuel_id`. Still **not** treated as fuel; only the waste list is used for ejection. |
| **`waste_id` changed** in datapack after a world already has waste | Units stored under the **old** buffer key are **not** remapped. They can remain stuck until manually cleared or until code/data is aligned with the old key. |
| **Buffer key with no matching definition** | Ejection skips that entry (`getDefinitionForWasteBuffer` returns null). |

If you introduce explicit `waste_id` on fuels that previously defaulted to `fuel_id`, expect orphaned waste under the old `fuel_id` keys in existing saves — plan a one-time migration or accept manual cleanup.

## Reference code

- `net.unfamily.colossal_reactors.datapack.ReactorDataReloadListener`
- `net.unfamily.colossal_reactors.fuel.FuelLoader` — parsing, `getDefinitionForWasteBuffer`
- `net.unfamily.colossal_reactors.fuel.FuelDefinition`
- `net.unfamily.colossal_reactors.reactor.ReactorSimulation` — burn → `wasteId`, EXTRACT push
- `net.unfamily.colossal_reactors.blockentity.ReactorControllerBlockEntity` — fuel/waste aggregates

## Example (default datapack)

```json
{
  "type": "colossal_reactors:fuel",
  "entries": [
    {
      "fuel_id": "colossal_reactors:uranium",
      "waste_id": "colossal_reactors:nuclear_waste",
      "inputs": ["#c:ingots/uranium"],
      "consume": 1,
      "output": "colossal_reactors:nuclear_waste",
      "produce": 1,
      "units_per_fuel": 1000,
      "units_per_waste": 1000,
      "base_rf_per_tick": 400.0,
      "base_fuel_units_per_tick": 0.03
    },
    {
      "fuel_id": "colossal_reactors:azurite",
      "waste_id": "colossal_reactors:nuclear_waste",
      "inputs": ["#c:ingots/azurite"],
      "consume": 1,
      "output": "colossal_reactors:nuclear_waste",
      "produce": 1,
      "units_per_fuel": 500,
      "units_per_waste": 1500,
      "base_rf_per_tick": 1000.0,
      "base_fuel_units_per_tick": 0.03
    },
    {
      "fuel_id": "colossal_reactors:mek_fissile",
      "waste_id": "colossal_reactors:spent_nuclear_waste",
      "sub_type": "chemical-chemical",
      "inputs": ["%mekanism:fissile_fuel"],
      "consume": 500,
      "output": "%mekanism:spent_nuclear_waste",
      "produce": 500,
      "units_per_fuel": 50000,
      "units_per_waste": 50000,
      "base_rf_per_tick": 1500.0,
      "base_fuel_units_per_tick": 1.0
    }
  ]
}
```

The `mek_fissile` entry requires **2.3.0.0.0+** and Mekanism loaded.
