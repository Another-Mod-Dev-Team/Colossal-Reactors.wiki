# Colossal Reactors PackDev Documentation

Colossal Reactors loads custom JSON from two independent **server reload** pipelines:

| Pipeline | Path constant | Scanned path | Purpose |
|----------|---------------|---------------|---------|
| **Load data** | `load` | `data/<namespace>/load/**/*.json` | Heating coil definitions (`colossal_reactors:heating_coils`). |
| **Reactor data** | `recipe` | `data/<namespace>/recipe/**/*.json` | Reactor fuel, coolant, heat sinks, turbine generation, elec coils, melter recipes, melter heats, radiation scrubber catalysts. |

Java entry points:

- `net.unfamily.colossal_reactors.datapack.LoadDataReloadListener`
- `net.unfamily.colossal_reactors.datapack.ReactorDataReloadListener`

Reload in-game: `/reload` (vanilla datapack reload) or `/colossal_reactors reload` where supported for external script folders.

## Material selectors

Used in `inputs`, `output`, and `outputs` across fuel, coolant, and turbine JSON:

| Prefix | Meaning | Example |
|--------|---------|---------|
| `#` | Item or fluid **tag** (fluid tag is tried first) | `#c:water`, `#c:ingots/uranium` |
| plain id | Registry id (item or fluid, resolved at parse time) | `minecraft:water`, `colossal_reactors:gas_fluid_steam` |
| `%` | Mekanism **chemical** (gas) id or tag; requires Mekanism loaded | `%mekanism:steam`, `%mekanism:fissile_fuel` |

- Reactor/turbine **liquid** ports use fluid selectors (`#` or plain fluid id).
- With Mekanism, resource ports expose a **gas** tank; use `%` selectors for chemical input/output.
- `outputs` array (max one liquid + one gas): first non-`%` entry = liquid output, first `%` entry = gas output. Legacy single `output` still works for liquid-only.

## Index

### Reactor

| Page | `type` value | Typical location (mod builtin) |
|------|--------------|--------------------------------|
| [Heating Coils](heating-coils) | `colossal_reactors:heating_coils` | `data/colossal_reactors/load/heating_coils.json` |
| [Reactor Fuel](reactor-fuel) | `colossal_reactors:fuel` | `data/colossal_reactors/recipe/reactor/reactor_fuel.json` |
| [Reactor Coolant](reactor-coolant) | `colossal_reactors:coolant` | `data/colossal_reactors/recipe/reactor/reactor_coolant.json` |
| [Reactor Heat Sinks](reactor-heat-sinks) | `colossal_reactors:heat_sinks` | `data/colossal_reactors/recipe/reactor/reactor_heat_sinks.json` |

### Turbine

| Page | `type` value | Typical location (mod builtin) |
|------|--------------|--------------------------------|
| [Turbine Generation](turbine-generation) | `colossal_reactors:turbine_generation` | `data/colossal_reactors/recipe/turbine/turbine_generation.json` |
| [Turbine Elec Coils](turbine-elec-coils) | `colossal_reactors:elec_coils` | `data/colossal_reactors/recipe/turbine/elec_coils.json` |

### Other (`recipe/` pipeline)

| Page | `type` value | Typical location (mod builtin) |
|------|--------------|--------------------------------|
| [Melter Recipes](melter-recipes) | `colossal_reactors:melter_recipes` | `data/colossal_reactors/recipe/melter/melter_recipes.json` |
| [Melter Heats](melter-heats) | `colossal_reactors:melter_heats` | `data/colossal_reactors/recipe/melter/melter_heats.json` |
| [Radiation Scrubber Catalysts](radiation-scrubber-catalysts) | `colossal_reactors:radiation_scrubber_catalysts` | `data/colossal_reactors/recipe/colossal_reactors:radiation_scrubber_catalysts.json` |
