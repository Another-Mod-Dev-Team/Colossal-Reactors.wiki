# Turbine generation (`colossal_reactors:turbine_generation`)

Loaded from **`data/<namespace>/recipe/**/*.json`** by `ReactorDataReloadListener`.

Defines how a **turbine** converts incoming steam (fluid and/or Mek gas) into RF and optional condensate (water, Mek water vapor, etc.). Matched against fluid/gas in turbine INSERT ports.

Builtin fallback: if no datapack entry loads, the mod applies internal defaults (`#c:steam`, mod steam fluid, Mek steam) and loads `data/colossal_reactors/recipe/turbine/turbine_generation.json` when missing from the scan.

## Root document

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | Must be `colossal_reactors:turbine_generation`. |
| `entries` | array of objects | yes | One object per generation profile. |
| `overwritable` | boolean | no | Default for entries in this file. |

## Entry object (`entries[]`)

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `coolant_id` | string (Identifier) | yes | — | Unique id for this profile (JSON key name is historical; not reactor coolant). Default builtin id: `colossal_reactors:water`. |
| `inputs` | array of strings | no | `["#c:steam"]` | Steam sources: fluid tag/id and/or Mek gas (`%mekanism:steam`). See [Home](home#material-selectors). |
| `output` | string | no | `""` | Legacy single **liquid** output (condensate), e.g. `minecraft:water`. |
| `outputs` | array of strings | no | from `output` | Liquid + gas outputs (e.g. `minecraft:water` and `%mekanism:water_vapor`). |
| `rf_production` | double | no | config `turbine_default_rf_per_steam_mb` | **RF per mB steam** consumed (not per bucket). JEI may show per-bucket for readability (`× 1000`). |
| `overwritable` | boolean | no | from file | If `false` on an existing non-overwritable definition, entry is skipped. |

Merge: `coolant_id` (generation id) is the map key; internal defaults are registered first, then datapack entries override when allowed.

## Simulation notes

- Turbine controller picks the generation definition matching steam in ports (fluid tag/id or Mek chemical).
- RF output scales with `rf_production`, rotor/blade geometry, and elec coil efficiency in the coil zone (see [Turbine Elec Coils](turbine-elec-coils)).
- Extract ports emit liquid and/or gas according to `outputs` when Mekanism is present.

## Reference code

- `net.unfamily.colossal_reactors.datapack.ReactorDataReloadListener`
- `net.unfamily.colossal_reactors.turbine.TurbineGenerationLoader`
- `net.unfamily.colossal_reactors.turbine.TurbineGenerationDefinition`
- `net.unfamily.colossal_reactors.turbine.TurbineSimulation`

## Example (default datapack)

```json
{
  "type": "colossal_reactors:turbine_generation",
  "entries": [
    {
      "coolant_id": "colossal_reactors:water",
      "inputs": [
        "#c:steam",
        "colossal_reactors:gas_fluid_steam",
        "%mekanism:steam"
      ],
      "output": "minecraft:water",
      "outputs": ["minecraft:water", "%mekanism:water_vapor"],
      "rf_production": 4
    }
  ]
}
```
