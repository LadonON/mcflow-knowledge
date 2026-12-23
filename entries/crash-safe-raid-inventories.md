---
title: "Crash-safe raid inventories without duplicated gear"
minecraft_versions: ["26.3"]
paper_api_version: "26.3"
verified_by: "PlayerStoreTest, ItemsTest, and a killed server process with two bots in a raid, 2026-12-23"
sources:
  - "paper-26.3 API: ItemStack#serializeItemsAsBytes, ItemStack#editPersistentDataContainer"
date: 2026-12-23
---

# Crash-safe raid inventories without duplicated gear

The database owns the items. On join, clear the player's inventory and rebuild it from their row.

1. Write inventory, pouch and stash in one transaction, so an item is never in two places.
2. Before a raid, save the row with the raid's id and wait for the write. Don't save again until the player gets out, dies or leaves.
3. A row that still has a raid id at join means the server stopped during that raid. Give back what the row holds.
4. Put a random id on every unstackable item when a raid starts and when a player gets out. When someone extracts, store the ids they carried under that raid, and leave those out of refunds.

`Set.of(...).contains(null)` throws, so check for items without an id before looking them up.

Run all database work on one thread in call order. A player who rejoins at once then reads their latest save.

Stackable items have no id and can still be duplicated when a teammate carries them out before the crash.
