---
title: "Item models must take every texture from one atlas"
minecraft_versions: ["26.3"]
pack_format: 97
paper_api_version: "26.3"
verified_by: "server/screenshots/ability-models/block-texture-models.png (snake model bakes after the fix; client log showed the failure before)"
sources:
  - "Client log, net.minecraft.client.renderer.item.CuboidItemModelWrapper.validateAtlasUsage (26.3)"
date: 2026-12-09
---

# Item models must take every texture from one atlas

An item model (`assets/<ns>/models/...` used through an item definition) may reference textures from the
**block atlas** (`textures/block/...`, including vanilla `block/obsidian` etc.) or from the **item atlas**
(`textures/item/...`), but not both. Mixing them fails at bake time and the item shows the magenta/black
missing-model cube:

```
Unable to bake item model: 'zodiac:ability_snake'
java.lang.IllegalStateException: Multiple atlases used in model, expected minecraft:textures/atlas/items.png,
but also got minecraft:textures/atlas/blocks.png
```

`gate_resource_pack` does not catch this: every referenced texture exists, so the pack passes.

## How to do it

- A model built only from vanilla block textures (`"block/spruce_log"`, `"block/sweet_berry_bush_stage3"`, ...)
  bakes fine. No need to copy vanilla textures into the pack; the client supplies them.
- A model with its own painted texture: keep every face on that texture (or on other `item/` textures). Paint
  small accents (here, the snake's red tongue) into a spare region of the same texture instead of borrowing a
  block texture.
- Putting a custom texture under `textures/block/` should place it in the block atlas so it can mix with vanilla
  block textures. **Unproven.**
- After a pack change, search the client's `logs/latest.log` for `Unable to bake item model`.
