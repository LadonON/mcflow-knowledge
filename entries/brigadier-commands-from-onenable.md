---
title: "Brigadier commands registered from onEnable (plugin.yml plugin)"
minecraft_versions: ["26.3"]
paper_api_version: "26.3"
verified_by: "ZodiacPluginTest#trustCommandAndLockedAbility; server/screenshots/zodiac-core/chat-replies.png"
sources:
  - "https://docs.papermc.io/paper/dev/command-api/basics/registration/"
  - "https://docs.papermc.io/paper/dev/command-api/basics/requirements/"
  - "https://docs.papermc.io/paper/dev/command-api/arguments/entity-player/"
date: 2026-12-09
---

# Brigadier commands registered from onEnable (plugin.yml plugin)

A plain `plugin.yml` plugin (no `paper-plugin.yml`, no bootstrapper) can register Brigadier commands:

```java
getLifecycleManager().registerEventHandler(LifecycleEvents.COMMANDS,
        event -> commands.register(event.registrar()));
// ...
registrar.register(Commands.literal("ability")
        .requires(src -> src.getSender() instanceof Player)
        .then(Commands.argument("slot", IntegerArgumentType.integer(1, 4)).executes(ctx -> { ... }))
        .build(), "description");
```

- Leave the commands out of `plugin.yml`'s `commands:`. Declare permission nodes under `permissions:` with a default and check them in `requires(...)`.
- `ArgumentTypes.player()` → `ctx.getArgument("player", PlayerSelectorArgumentResolver.class).resolve(ctx.getSource()).getFirst()`.
- For offline names use `StringArgumentType.word()` + `.suggests(...)` and `Bukkit.getOfflinePlayerIfCached(name)`.
- **MockBukkit 4.134.1 (mockbukkit-v26.3)** runs these trees end to end: `player.performCommand("trust Bob")` reached the executor and `ArgumentTypes.player()` resolved. Messages sent on join are queued first, so drain `nextComponentMessage()` before reading a command's reply.
- Proven in game: `/trust list`, `/ability 4`, `/zodiac` and an op-only `admin` subtree all ran from the real client and from RCON.
