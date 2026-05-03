# Colossal Reactors PackDev Documentation

Colossal Reactors loads custom JSON from two independent **server reload** pipelines:

| Pipeline | Path constant | Scanned path | Purpose |
|----------|---------------|---------------|---------|
| **Load data** | `load` | `data/<namespace>/load/**/*.json` | Heating coil definitions (`colossal_reactors:heating_coils`). |
| **Reactor data** | `recipe` | `data/<namespace>/recipe/**/*.json` | Reactor fuel, coolant, heat sinks, melter recipes, melter heats, radiation scrubber catalysts. |

- **Namespace:** any mod id (`colossal_reactors`, `kubejs`, etc.).
- **Subfolders:** allowed; listeners match by path suffix and root `type` field.
- **Merge order:** multiple files and packs are merged; later resources override earlier ones where the code uses maps (`fuel_id`, `coolant_id`) or **last wins** for heating coil ids. Heat sinks use an ordered list; see [Reactor heat sinks](reactor-heat-sinks.md) for `overwrite`.

Java entry points:

- `net.unfamily.colossal_reactors.datapack.LoadDataReloadListener`
- `net.unfamily.colossal_reactors.datapack.ReactorDataReloadListener`

## Index — one page per JSON `type`

| Page | `type` value | Typical location (mod builtin) |
|------|--------------|--------------------------------|
| [Heating coils](heating-coils) | `colossal_reactors:heating_coils` | `data/colossal_reactors/load/*.json` |
| [Reactor fuel](reactor-fuel) | `colossal_reactors:fuel` | `data/colossal_reactors/recipe/reactor/reactor_fuel.json` |
| [Reactor coolant](reactor-coolant) | `colossal_reactors:coolant` | `data/colossal_reactors/recipe/reactor/reactor_coolant.json` |
| [Reactor heat sinks](reactor-heat-sinks) | `colossal_reactors:heat_sinks` | `data/colossal_reactors/recipe/reactor/reactor_heat_sinks.json`|
| [Melter recipes](melter-recipes) | `colossal_reactors:melter_recipes` | `data/colossal_reactors/recipe/melter/melter_recipes.json` |
| [Melter heats](melter-heats) | `colossal_reactors:melter_heats` | `data/colossal_reactors/recipe/melter/melter_heats.json` |

Other `type` values handled under `recipe/` (same listener, not covered in this folder set): `colossal_reactors:melter_recipes`, `colossal_reactors:melter_heats`, `colossal_reactors:radiation_scrubber_catalysts` — see `ReactorDataReloadListener` and the corresponding loaders in source.

## Conventions

- **Identifiers:** Minecraft 1.21+ style `namespace:path` (NeoForge / Mojang mappings in code use `Identifier`).
- **Tags:** prefix with `#` (e.g. `#c:water`, `#minecraft:ice`).
- **Comments:** JSON has no comments; use a sidecar wiki page or `_comment` keys only if your toolchain strips unknown keys (not supported by default loaders).
