# Heating coils (`colossal_reactors:heating_coils`)

Loaded from **`data/<namespace>/load/**/*.json`** by `LoadDataReloadListener`.

Back to [index](README.md).

## Root document

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | Must be `colossal_reactors:heating_coils`. |
| `coils` | array of objects | yes | One object per coil definition. |

## Coil object

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | string (Identifier) | — | **Required.** Coil recipe id (e.g. `colossal_reactors:heating_coil_energy`). Duplicate ids across merged files: **last write wins**. |
| `duration` | int | `60` | Tick duration for one cycle (invalid or ≤0 falls back to 60). |
| `consume` | array | `[]` | Ordered list of **consume options** (see below). |
| `all_sides` | boolean | `false` | Machine-specific flag (`HeatingCoilDefinition`). |
| `no_item` | boolean | `false` | Disallow item input side. |
| `no_fluid` | boolean | `false` | Disallow fluid input side. |
| `no_energy` | boolean | `false` | Disallow energy input side. |

## Consume option object

Each element of `consume` is an object that may contain **one or more** of these blocks (combined into one logical option):

### `fluid`

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Fluid id or `#tag` (leading `#` = fluid tag). |
| `activation` | int | mB threshold for activation. |
| `substain` | int | Sustain rate (**JSON key is `substain`**, matches loader). |

### `item`

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Item id or `#tag`. |
| `activation` | int | Count for activation. |
| `substain` | int | Sustain rate. |

### `energy`

| Field | Type | Description |
|-------|------|-------------|
| `activation` | int | RF for activation. |
| `substain` | int | RF per tick sustain. |

### `burnable`

Object with only `activation` and `substain` (no nested `id`). Extra burnable fuel requirement.

Empty consume entries are skipped. An option with no recognized sub-blocks is dropped.

## Builtin fallback

If no coils load from datapacks, or the builtin file is missing from the scan, the listener loads:

`data/colossal_reactors/load/heating_coils.json`

## Reference code

- `net.unfamily.colossal_reactors.datapack.LoadDataReloadListener`
- `net.unfamily.colossal_reactors.heatingcoil.HeatingCoilLoader`
- `net.unfamily.colossal_reactors.heatingcoil.HeatingCoilDefinition`

## Example

See `data/colossal_reactors/load/heating_coils.json` in the mod jar or sources.
