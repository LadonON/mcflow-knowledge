---
title: "Keeping a soulbound item inside its owner's inventory"
minecraft_versions: ["26.3"]
paper_api_version: "26.3"
verified_by: "Bot test 2026-12-09 (RuneTester: Q-drop, number key into crafting grid, cursor into grid, drop outside window, /kill); ZodiacPluginTest#runeCannotBeDropped, #ensureRuneRemovesCopies"
sources:
  - "paper-api-26.3.build.273-stable.jar (javap: InventoryClickEvent, InventoryDragEvent, PlayerDeathEvent, InventoryAction)"
date: 2026-12-09
---

# Keeping a soulbound item inside its owner's inventory

Pattern used for the Zodiac rune (`RuneGuard` + `Runes.ensureRune`): the real state lives in the player's PDC, the item is a rebuildable view marked with a PDC key holding the owner's UUID.

## Proven on 26.3

- `PlayerDropItemEvent` cancel: Q from the hotbar and the drop key in the inventory keep the item.
- `InventoryClickEvent`: when the clicked item, the cursor, the number-key hotbar item or the offhand (F) is the marked item, cancel if the top inventory isn't `InventoryType.CRAFTING` (the player's own view), if the slot type is `CRAFTING` (2x2 grid), or the action name contains `BUNDLE`. A mineflayer bot's number-key and cursor clicks into raw slots 1-2 were refused; the client's click then times out waiting for a slot update, which is the sign it was cancelled.
- Clicking outside the window (slot -999) with the item on the cursor dropped nothing: no item entity appeared (`execute ... if entity @e[type=item]` → failed).
- `PlayerDeathEvent`: `getDrops().removeIf(isMarked)` left no item entity. Changing the player's inventory during the death event (re-adding the item) left it in the inventory after death, so the dead player still held exactly one.
- Duplicate cleanup: scan `getContents()`, keep the first owned copy, clear the rest; rebuild it from the PDC.

## Not proven yet

Chests and other containers (logic covers them via the top-inventory check), bundles, item frames, armour stands, decorated pots, shelves, creative mode (creative inventory clicks go through `InventoryCreativeEvent` and can clone or delete the item; `ensureRune` restores it on the next join or respawn).
