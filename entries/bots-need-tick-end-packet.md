---
title: "Test bots need a tick-end packet on 26.3"
minecraft_versions: ["26.3"]
paper_api_version: "26.3"
verified_by: "plugins/Extraction load runs 2026-12-23: 150 bots, 0 kicked"
sources:
  - "paper-26.3-277.jar: net.minecraft.server.network.ServerGamePacketListenerImpl#handleMovePlayer (receivedPositionThisTick)"
date: 2026-12-23
---

# Test bots need a tick-end packet on 26.3

Paper 26.3 kicks a player with `multiplayer.disconnect.invalid_player_movement` when a second position packet arrives before the client has sent its tick-end packet. Mineflayer (speaking 26.1 through ViaBackwards) never sends one, so bots get kicked after their second position packet.

Send `tick_end` with an empty body after every `position` and `position_look`:

```js
const write = bot._client.write.bind(bot._client)
bot._client.write = (name, data) => {
  write(name, data)
  if (/^position/.test(name)) write('tick_end', {})
}
```

Before this, load runs lost bots above about 75 players. With it, 150 stayed connected.

Unproven: whether mcflow's own `bot_swarm` drops bots for the same reason.
