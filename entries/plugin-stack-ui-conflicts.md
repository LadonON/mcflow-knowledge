---
title: "Menu, item name and boss bar conflicts with WorldGuard, Nexo and HUD plugins"
minecraft_versions: ["26.3"]
paper_api_version: "26.3"
verified_by: "Real 26.3 client screenshots before and after each fix, 2026-12-23"
sources:
  - "In-game tests with WorldGuard 7.0.22, Nexo 1.31 and MythicHUD 1.3.5"
date: 2026-12-23
---

# Menu, item name and boss bar conflicts with WorldGuard, Nexo and HUD plugins

Bots passed every check while these three faults were visible on a real screen.

- **WorldGuard's deny message.** Opening a plugin menu from a barrel in a protected region also printed "Sorry, but you can't open that here", even though the menu opened. Handle the click at `EventPriority.LOWEST` and cancel it there. WorldGuard then stays quiet.
- **Nexo item names.** With `ItemUpdater.update_items` on, Nexo resets an item's name to the `itemname` in its own config when the player rejoins. Don't set another name on top of a Nexo item in Java. Put the final name, small caps included, in the Nexo file. Saved and new items then stack.
- **Boss bar colour.** On the test server, a colour change to a bar already on screen never reached the client, even with vanilla `/bossbar`. Hiding the bar, changing the colour and showing it again works. Which plugin drops the update wasn't isolated; MythicHUD is the likely one.
