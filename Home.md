# Colossal Reactors PackDev Documentation

From **2.4.0.0.0**, Colossal datapack JSON is registered as native Minecraft **RecipeType** entries under `data/<namespace>/recipe/**/*.json`. On reload, `ColossalRecipeData` reads `RecipeManager` and applies definitions into runtime loaders (gameplay, JEI, EMI, REI, KubeJS recipe schemas).

| Source | Path | Purpose |
|--------|------|---------|
| **Recipes (primary)** | `data/<namespace>/recipe/**/*.json` | All Colossal types: fuel, coolant, heat sinks, turbine generation, elec coils, melter recipes, melter heats, radiation scrubber catalysts, **heating coils** (`colossal_reactors:heating_coils`). |
| **Load data (retrocompat)** | `data/<namespace>/load/**/*.json` | Legacy heating coil files only (**from 2.4**); merged on reload alongside recipe-loaded coils. Prefer `recipe/` for new packs. |

Java entry points:

- `net.unfamily.colossal_reactors.crafting.ColossalRecipeData`
- `net.unfamily.colossal_reactors.crafting.ModColossalRecipes`
- `net.unfamily.colossal_reactors.datapack.LoadDataReloadListener` (legacy `load/` heating coils)

Reload in-game: `/reload` (vanilla datapack reload).

## Required mods (from **2.4.0.0.0**)

| Mod id | Minimum version | Notes |
|--------|-----------------|-------|
| `iska_lib` (Iskandert Library) | **1.12.0.1.0** | Required dependency; recipe bundle splitting and shared APIs. |
| `another_config_manager` | 1.0.0.0.0 | **ACM** — in-game config browser (required). |
| `fusion` | 1.2.0 | Reactor glass / casing connected textures (unchanged). |

Optional clients: **JEI** (both lines); **EMI** and **REI** on the **1.21.1** line (no public EMI NeoForge 26.x artifact yet — REI helpers on 26 are prepared but not compiled until EMI/REI APIs ship). GuideME optional. Mekanism port integration depends on the Minecraft/NeoForge line (below).

## Mod versions

Feature availability by **Colossal Reactors** release (NeoForge builds; semver is shared across supported MC lines):

| From version | Features |
|--------------|----------|
| **2.2.0.0.0** | **Turbine** multiblock, turbine builder, datapack `colossal_reactors:turbine_generation` and `colossal_reactors:elec_coils` (steam → RF via **fluid** ports). Reactor fuel **`sub_type`**, **`consume`**, **`produce`**, and **`fluid`** sides on reactor resource ports (e.g. `fluid-fluid` fuel). |
| **2.3.0.0.0** | **Mekanism** on reactor and turbine ports: `%` selectors, gas tanks, **`chemical`** in fuel `sub_type`, coolant `outputs` (liquid + gas), turbine Mek steam input and dual condensate `outputs`. Requires Mekanism loaded (**1.21.1 line only** — see below). |
| **2.4.0.0.0** | **Native datapack RecipeTypes** under `recipe/` (KubeJS recipe schemas shipped in mod). **Iskandert Library ≥ 1.12.0.1.0** and **ACM** required. **EMI / REI** for Colossal recipe types on **1.21.1** (alongside JEI; JEI + vanilla recipe sync on **26.1.2**). Reactor and turbine **builder simulators** show **consumption / production ratio**. Reactor simulation **caps non-adjacent heat sink** contribution at **4× rod count**. **Heating coils** canonical in `recipe/` (`entries` bundle); **`load/` retrocompat** on reload (new coil ids still need a full game restart for blocks). |

Pages below mark **from 2.2.0.0.0**, **from 2.3.0.0.0**, or **from 2.4.0.0.0** only on those features.

## Material selectors

Used in `inputs`, `output`, and `outputs` across fuel, coolant, and turbine JSON:

| Prefix | Meaning | Example |
|--------|---------|---------|
| `#` | Item or fluid **tag** (fluid tag is tried first) | `#c:water`, `#c:ingots/uranium` |
| plain id | Registry id (item or fluid, resolved at parse time) | `minecraft:water`, `colossal_reactors:gas_fluid_steam` |
| `%` | Mekanism **chemical** (gas) id or tag; requires Mekanism loaded | `%mekanism:steam`, `%mekanism:fissile_fuel` |

- Reactor/turbine **liquid** ports use fluid selectors (`#` or plain fluid id).
- Legacy single `output` still works for liquid-only.

### Mekanism chemical integration (from **2.3.0.0.0**)

Requires Mekanism loaded on the **Minecraft 1.21.1 / NeoForge 21.1** Colossal line. The **NeoForge 26.1.2** Colossal **2.4** build does **not** include this reactor/turbine port integration.

| Colossal line | Mek reactor/turbine port integration |
|---------------|--------------------------------------|
| **MC 1.21.1** (NeoForge 21.1) | **Yes** — gas tanks, `%` selectors, chemical fuel/coolant/turbine datapack fields when Mekanism is installed. |
| **MC 26.1.2** (NeoForge 26.1) | **No** — do not rely on `%` or Mek gas/liquid port behaviour from 2.3 on this line. |

On the **1.21.1** line: resource ports gain a **gas** tank and solid/liquid/gas toggles on EXTRACT/EJECT. Use `%` in datapack `inputs` / `output` / `outputs`. The `outputs` array (max one liquid + one gas): first non-`%` entry = liquid, first `%` entry = gas. Reactor INSERT/EXTRACT/EJECT accepts matching Mek fluids and chemicals per fuel/coolant definition.

## Index

### Reactor

| Page | `type` value | Typical location (mod builtin) |
|------|--------------|--------------------------------|
| [Heating Coils](heating-coils) | `colossal_reactors:heating_coils` | `data/colossal_reactors/recipe/heating_coils.json` (legacy: `data/colossal_reactors/load/heating_coils.json`) |
| [Reactor Fuel](reactor-fuel) | `colossal_reactors:fuel` | `data/colossal_reactors/recipe/reactor/reactor_fuel.json` |
| [Reactor Coolant](reactor-coolant) | `colossal_reactors:coolant` | `data/colossal_reactors/recipe/reactor/reactor_coolant.json` |
| [Reactor Heat Sinks](reactor-heat-sinks) | `colossal_reactors:heat_sinks` | `data/colossal_reactors/recipe/reactor/reactor_heat_sinks.json` |

### Turbine (from **2.2.0.0.0**)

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
