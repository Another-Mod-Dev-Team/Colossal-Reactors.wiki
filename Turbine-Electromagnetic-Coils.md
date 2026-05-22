# Turbine Electromagnetic Coils (`colossal_reactors:elec_coils`)

Loaded from **`data/<namespace>/recipe/**/*.json`** by `ReactorDataReloadListener`.

Defines which blocks placed in the turbine **coil zone** (ring around the rotor) contribute to generator efficiency. Empty/air cells use config `turbine_empty_coil_efficiency`.

Builtin fallback: `data/colossal_reactors/recipe/turbine/elec_coils.json` is loaded when the scan finds no coils or misses the builtin file.

## Root document

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | Must be `colossal_reactors:elec_coils`. |
| `entries` | array of objects | yes | Ordered list of coil material definitions. |
| `overwrite` | boolean | no | If `true`, clears previously loaded entries from earlier files before appending this file's entries. |

## Entry object (`entries[]`)

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `valid_blocks` | array of strings | yes | — | Block ids or `#block` tags matched in the coil zone. |
| `eff_coe` | double | no | `1.0` | Base efficiency coefficient for this material. |
| `eff_max` | double | no | `eff_coe` | Maximum efficiency cap for this material. |

Entries with empty `valid_blocks` are skipped. An entry that only lists `minecraft:air` is ignored (air is handled by the synthetic default).

Merge: entries are **appended** in file scan order unless `overwrite` clears the list. First matching definition wins at runtime when resolving a block state.

## Reference code

- `net.unfamily.colossal_reactors.datapack.ReactorDataReloadListener`
- `net.unfamily.colossal_reactors.turbine.ElecCoilLoader`
- `net.unfamily.colossal_reactors.turbine.ElecCoilDefinition`

## Example (default datapack)

```json
{
  "type": "colossal_reactors:elec_coils",
  "entries": [
    {
      "valid_blocks": ["#c:storage_blocks/graphite"],
      "eff_coe": 0.5,
      "eff_max": 0.66
    },
    {
      "valid_blocks": ["#c:storage_blocks/iron"],
      "eff_coe": 0.66,
      "eff_max": 0.75
    },
    {
      "valid_blocks": ["#c:storage_blocks/gold"],
      "eff_coe": 0.9,
      "eff_max": 1.3
    },
    {
      "valid_blocks": ["#c:storage_blocks/netherite"],
      "eff_coe": 1.15,
      "eff_max": 1.5
    }
  ]
}
```
