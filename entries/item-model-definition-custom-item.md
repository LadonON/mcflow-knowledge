---
title: "Custom item textures with the item_model component and item model definitions"
minecraft_versions: ["26.3"]
pack_format: 97
paper_api_version: "26.3"
verified_by: "server/screenshots/zodiac-core/inventory-rune.png, server/screenshots/zodiac-core/energy5-rune-chat.png"
sources:
  - "https://minecraft.wiki/w/Items_model_definition"
  - "https://minecraft.wiki/w/Pack_format"
  - "paper-api-26.3.build.273-stable.jar (javap: io.papermc.paper.datacomponent.DataComponentTypes, ItemLore)"
date: 2026-12-09
---

# Custom item textures with the item_model component and item model definitions

No CustomModelData. The item names its model directly; the pack maps that id to a model.

## Plugin side

```java
ItemStack item = ItemStack.of(Material.HEART_OF_THE_SEA);
item.setData(DataComponentTypes.ITEM_MODEL, Key.key("zodiac", "rune/leo_1"));
item.setData(DataComponentTypes.ITEM_NAME, Component.text("Leo Rune", color));
item.setData(DataComponentTypes.LORE, ItemLore.lore(List.of(line1, line2)));
item.setData(DataComponentTypes.MAX_STACK_SIZE, 1);
```

- To change the look (here: an energy tier), build a new stack with another `ITEM_MODEL` key and put it back in the same slot. Proven: the texture swapped in the open inventory right after an admin command.
- The key can contain a path (`rune/leo_1`).
- `ItemLore` has `lore(List<? extends ComponentLike>)` and a builder (`addLine`). Lore lines are italic unless you set `decoration(ITALIC, false)`.

## Pack side (format 97)

```
pack.mcmeta                                  {"pack": {"description": "...", "min_format": 97, "max_format": 97}}
assets/zodiac/items/rune/leo_1.json          {"model": {"type": "minecraft:model", "model": "zodiac:item/rune/leo_1"}}
assets/zodiac/models/item/rune/leo_1.json    {"parent": "minecraft:item/generated", "textures": {"layer0": "zodiac:item/rune/leo_1"}}
assets/zodiac/textures/item/rune/leo_1.png   16x16 RGBA
```

- `min_format`/`max_format` as plain integers (97) loaded fine on the 26.3 client; `pack_format` is not used.
- Palette (mode P) source PNGs were converted to RGBA by the generator; untested whether P mode works directly.
- `gate_resource_pack` checks every reference in this chain.
