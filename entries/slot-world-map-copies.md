---
title: "Map copies as slots in one void world"
minecraft_versions: ["26.3"]
paper_api_version: "26.3"
verified_by: "plugins/Extraction bot scenario (46 checks) and load runs with 75 and 125 slots, 2026-12-23"
sources:
  - "FastAsyncWorldEdit 2.16.3 jar: com.sk89q.worldedit.extent.clipboard.Clipboard#paste"
  - "paper-26.3-277.jar"
date: 2026-12-23
---

# Map copies as slots in one void world

Paste every private map copy into its own slot of one persistent, empty world, and paste over it again after use.

- **Generate the surroundings once and save them.** Loading a chunk that was never generated pulls in many half-finished neighbours. With 128 slots and a 2 GB heap that filled the memory (about 79,000 chunks held). A saved chunk loads alone. Re-pasting 125 slots of 96x96 takes about 25 seconds at startup.
- **Paste on one thread.** Many edits at once compete for memory.
- **Fill generated clipboards with air.** A `BlockArrayClipboard` stores blocks that were never set as `__reserved__`, and `pasteAir` skips those. The previous build then shows through. Call `clipboard.setBlocks(region, BlockTypes.AIR.getDefaultState())` first.
- **Remove entities in `EntitiesLoadEvent`.** If the server stops during a raid, its items and enemies are saved with the world and appear in the next raid in that slot. Slots in use stay loaded through chunk tickets, so anything read from disk is left over. This also means schematics can't bring their own entities.
- **Queue the starts.** Loading 125 slots in one second gave ticks averaging 638 ms. Five a second gave 32-47 ms, apart from one garbage collection pause.
- **Queue the endings too.** Ending 61 raids in one tick ran a 2 GB heap out of memory.
