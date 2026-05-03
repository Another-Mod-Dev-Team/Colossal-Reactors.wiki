# Radiation scrubber catalysts (`colossal_reactors:radiation_scrubber_catalysts`)

## When this datapack matters (important)

The **Radiation Scrubber** feature is meant for **Mekanism** integration (radiation / polonium gas handling, chemical capability on the block). In the mod, that path is wired when **Mekanism is loaded** (e.g. chemical capability registration uses reflection on Mekanism).

Additionally, **`ENABLE_RADIATION_MANAGEMENT`** must be **`true`** in the Colossal Reactors config (`dev` → `004_enable_radiation_management` / radiation management flag). When that flag is **off**, related recipes/content are gated (see `RadiationManagementCondition`, creative tab entries, GuideMe optional chapter).

**Summary:** treat this JSON as **pack dev for the radiation-management + Mekanism scenario**. The file may still be **parsed on every server datapack reload** if it exists under `recipe/` (values are applied to `RadiationScrubberCatalystsLoader`); gameplay relevance is when you actually use the Radiation Scrubber with Mekanism and the config enabled.

Back to [README](README.md).

---

## Path and loader

- **Path:** `data/<namespace>/recipe/**/*.json` (same global `recipe/` scan as fuel, melter, etc.).
- **Listener:** `ReactorDataReloadListener` → `RadiationScrubberCatalystsLoader.parseFromRoot` / `applyLoaded`.
- **Builtin fallback:** if nothing loads, the listener can pull `data/colossal_reactors/recipe/radiation_scrubber_catalysts.json` (see listener source).

## Root document

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | `colossal_reactors:radiation_scrubber_catalysts` |
| `entries` | array of objects | yes | Merged across files (see below). |

## Entry object (`entries[]`)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `catalysts` | array of strings | no | Item ids or `#item_tags` accepted as catalyst in the scrubber slot. Strings are trimmed and appended to the global list. |
| `mult` | int | no | Radiation removal effectiveness: **last non-negative value in file scan order wins** (listener stores `radiationScrubberMult`; see `ReactorDataReloadListener`). Used as multiplier with base removal in `RadiationScrubberBlockEntity`. |
| `gas_mult` | int | no | Gas destruction multiplier when a catalyst is present; **last value ≥ 1 wins**, else default `1`. |

Loader javadoc: multiple files/entries merge — **catalysts concatenated**, **last `mult` / `gas_mult` wins** for the numeric globals.

## Reference code

- `net.unfamily.colossal_reactors.radiation_scrubber.RadiationScrubberCatalystsLoader`
- `net.unfamily.colossal_reactors.blockentity.RadiationScrubberBlockEntity`
- `net.unfamily.colossal_reactors.Config.ENABLE_RADIATION_MANAGEMENT`
- `net.unfamily.colossal_reactors.data.RadiationManagementCondition`

## Builtin example
```json
{
  "type": "colossal_reactors:radiation_scrubber_catalysts",
  "entries": [
    {
      "catalysts": ["#c:dusts/boron"],
      "mult": 100,
      "gas_mult": 10
    }
  ]
}
```
