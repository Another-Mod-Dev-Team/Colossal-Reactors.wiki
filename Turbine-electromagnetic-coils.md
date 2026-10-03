# Turbine electromagnetic coils (`colossal_reactors:elec_coils`)

> **From version 2.2.0.0.0.**

Loaded from **`data/<namespace>/recipe/**/*.json`** as `colossal_reactors:elec_coils` recipes. Applied at reload by `ColossalRecipeData` from `RecipeManager` (**from 2.4.0.0.0**).

**Recipe ids:** each `entries[]` element becomes a progressive RecipeManager holder (`<filePath>_<index>`). Same id for KubeJS / JEI / EMI / REI — see [Home → Recipe ids](home#recipe-ids-kubejs--viewers--from-24000).

Defines which blocks placed in the turbine **coil zone** (the hollow ring around the rotor, between blades and casing) count as electromagnetic coil material and how much they contribute to **coil efficiency** — a direct multiplier on RF output.

Builtin fallback: `data/colossal_reactors/recipe/turbine/elec_coils.json` is loaded when the scan finds no coils or misses the builtin file.

## How coil efficiency works

When the turbine structure is validated, the mod scans every **non-air** block in the coil zone. For each block it looks up `eff_coe` and `eff_max` from the matching datapack entry (first matching `valid_blocks` wins).

Then it computes a single **coil efficiency** value used at runtime:

\[
\text{coilEff} = \min\left(\frac{\sum \text{eff\_coe}}{N},\ \frac{\sum \text{eff\_max}}{N}\right)
\]

where \(N\) = number of non-air coil blocks (air gaps in the ring are **not** counted).

That value multiplies RF production together with blade efficiency and steam rate (`TurbineProductionMath`):

\[
\text{RF/tick} \propto \text{steam} \times \text{rf\_per\_mB} \times \text{coilEff} \times \text{bladeEff}
\]

So **coilEff = 1.0** means “full” coil contribution; **0.5** means half the RF you would get with the same steam and blades at 1.0. The turbine controller GUI shows this value after validation.

### What `eff_coe` and `eff_max` mean

| Field | Role | Intuition |
|-------|------|-----------|
| **`eff_coe`** | **Efficiency coefficient** — per-block contribution to the *average target* efficiency. | For a ring filled entirely with one material, this is effectively the coil efficiency you get (as long as `eff_coe ≤ eff_max`). Higher = more RF from the same steam. |
| **`eff_max`** | **Efficiency limiter** — per-block contribution to the *average cap*. | Participates in the `min(...)` above. On a **uniform** ring it is usually **above** `eff_coe`, so it does not limit. It **does** matter when you **mix** coil tiers: a low `eff_max` material pulls the average cap down and can cap `coilEff` below the average coefficient. |

**Uniform ring (one material everywhere):**  
`coilEff ≈ eff_coe` (because `avg(eff_coe) ≤ avg(eff_max)`).

**Mixed ring:** both fields are averaged **by block count**. Example — half graphite, half netherite:

- `avg(eff_coe) = (0.5 + 1.15) / 2 = 0.825`
- `avg(eff_max) = (0.66 + 1.5) / 2 = 1.08`
- `coilEff = min(0.825, 1.08) = **0.825**`

Replacing only some layers with a cheaper coil lowers RF roughly in proportion to how many blocks you swapped.

**No coil blocks** (empty coil zone, or only air in the zone): uses config `turbine` → `coil` → `000_emptyCoilEfficiency` (default **0.3**), not the datapack entry values.

**Partial fill:** only placed blocks enter the average; unfilled air cells are ignored. Ten netherite blocks in a zone that could hold twenty still give `coilEff = 1.15` for those blocks — but you should fill the zone for a valid build.

### Default datapack — full ring of one material

Approximate **coilEff** if every coil cell uses the same tier (builtin `elec_coils.json`):

| Material (tag) | `eff_coe` | `eff_max` | **coilEff** | RF vs empty (0.3) |
|----------------|-----------|-----------|-------------|-------------------|
| `#c:storage_blocks/graphite` | 0.50 | 0.66 | **0.50** | ~1.67× |
| `#c:storage_blocks/iron` | 0.66 | 0.75 | **0.66** | ~2.2× |
| `#c:storage_blocks/tin` | 0.75 | 0.80 | **0.75** | 2.5× |
| `#c:storage_blocks/aluminum` | 0.80 | 0.90 | **0.80** | ~2.67× |
| `#c:storage_blocks/copper_all` | 0.80 | 1.00 | **0.80** | ~2.67× |
| `#c:storage_blocks/silver` | 0.90 | 1.00 | **0.90** | 3× |
| `#c:storage_blocks/gold` | 0.90 | 1.30 | **0.90** | 3× |
| `#c:storage_blocks/electrum` | 1.00 | 1.30 | **1.00** | ~3.33× |
| `#c:storage_blocks/netherite` | 1.15 | 1.50 | **1.15** | ~3.83× |

Values are **multipliers**, not percents: `1.15` is +15% vs a nominal `1.0` tier, not “115%”.

### Pack design tips

- Raise **`eff_coe`** to make a tier attractive when used as the **only** coil material.
- Set **`eff_max` > eff_coe`** to leave headroom in the formula; for a single-tier ring the limiter rarely binds.
- Lower **`eff_max`** on cheap coils if you want mixed rings to be penalized more when players blend tiers.
- JEI shows both numbers per entry (“Efficiency coefficient” / “Efficiency limiter”).
- The **turbine builder** preview assumes a **full** ring of the selected coil type and uses `min(eff_coe, eff_max)` for that type — it does not simulate mixed materials.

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
| `eff_coe` | double | no | `1.0` | Efficiency **coefficient** per block (see above). |
| `eff_max` | double | no | `eff_coe` | Efficiency **limiter** per block (see above). |

Entries with empty `valid_blocks` are skipped. An entry that only lists `minecraft:air` is ignored (air is handled by the synthetic default).

Merge: entries are **appended** in file scan order unless `overwrite` clears the list. First matching definition wins at runtime when resolving a block state.

## Reference code

- `net.unfamily.colossal_reactors.crafting.ColossalRecipeData`
- `net.unfamily.colossal_reactors.turbine.ElecCoilLoader`
- `net.unfamily.colossal_reactors.turbine.ElecCoilDefinition`
- `net.unfamily.colossal_reactors.turbine.TurbineValidation` (coil efficiency aggregation)
- `net.unfamily.colossal_reactors.turbine.TurbineProductionMath`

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
