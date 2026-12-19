---
title: "custom_model_data floats with a range_dispatch item definition, and private-use lore glyphs"
minecraft_versions: ["26.3"]
pack_format: 97
paper_api_version: "26.3"
verified_by: "server/screenshots/zodiac-lore/hotbar-name.png, server/screenshots/zodiac-lore/lore-glyphs-chat.png, server/screenshots/cooldown-hud/cancer-reverify.png, ZodiacPluginTest.everySignAndTierUsesTheBuiltLoreAndModelData"
sources:
  - "https://minecraft.wiki/w/Items_model_definition"
  - "https://minecraft.wiki/w/Data_component_format#custom_model_data"
  - "paper-api-26.3.build.273-stable.jar (javap: io.papermc.paper.datacomponent.item.CustomModelData)"
date: 2026-12-09
---

# custom_model_data floats with a range_dispatch item definition, and private-use lore glyphs

## Model data

- In 26.3, `custom_model_data` is lists (`{floats:[8700.0]}`), not an int. Paper: `CustomModelData.customModelData().addFloat(8700f).build()` on `DataComponentTypes.CUSTOM_MODEL_DATA`.
- The pack overrides the base item's definition (`assets/minecraft/items/heart_of_the_sea.json`) with
  `{"model":{"type":"minecraft:range_dispatch","property":"minecraft:custom_model_data","index":0,"entries":[{"threshold":8700,"model":{...}},...],"fallback":{vanilla}}}`.
  `range_dispatch` picks the highest threshold <= the value. Add one entry just past the last real value that points back at the vanilla model, or every higher value would show the last custom model.
- The old `overrides` in `models/item/*.json` (pack format 9 era) no longer apply.

## Lore glyphs from an ItemsAdder setup

- Hand-built items can be copied exactly out of the world: read the region file's block entities (`Items[].components`) with nbtlib after `save-all flush`, and convert NBT byte flags (`bold: 1b`) to JSON booleans. Adventure's Gson parser rejects a component with no content key (vanilla defaults `text` to `""`), so add `"text": ""` where it's missing.
- The private-use characters (U+E0xx) that ItemsAdder assigned need bitmap providers in `minecraft:default`. No mapping file survived, so each glyph was matched to the PNG named after the text that follows it in the lore (e.g. U+E04F before "Double Time" → `doubletime.png`). Lore icons used height 8 / ascent 7 (ItemsAdder `scale_ratio: 8`), banners height 9 / ascent 8.
- Still unproven: which art originally stood behind U+E0E3–E0E5. They're mapped to the item-tag badges (common / rare / legendary) and read correctly in the lore, but the owner hasn't confirmed it.
