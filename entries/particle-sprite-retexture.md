---
title: "Retextured particle sprites for tintable ability effects"
minecraft_versions: ["26.3"]
pack_format: 97
paper_api_version: "26.3"
verified_by: "server/screenshots/sagittarius-v2/devils-eye-helix-2.png, volcanic-flight.png (Bliss sprites drawn in game, tinted per ability); gate_resource_pack pass"
sources:
  - "26.3 client jar: assets/minecraft/particles/*.json (which sprite set each particle uses)"
  - "paper-api 26.3.build.273 (javap): Particle.DustTransition, Particle.Spell, ENTITY_EFFECT takes Color"
date: 2026-12-10
---

# Retextured particle sprites for tintable ability effects

Zodiac copies the Bliss pack's white particle sprites over vanilla's (`tools/build_pack.py` `bliss_particles`). Because the sprites are white, the colour in the particle data tints them, so one sprite set serves every ability.

## Which particles use which sprite set (26.3 client jar)

- `generic_0..7`: dust, dust_color_transition, smoke, large_smoke, poof, cloud, white_smoke, portal, snowflake and others. Replacing these changes vanilla smoke and poof for everyone on the pack.
- `effect_0..7`: effect, entity_effect, ambient_entity_effect. Bliss draws these as curls.
- `spell_0..7`: instant_effect and witch. Bliss draws these as stars.

## Data per particle (Paper 26.3)

- `DUST_COLOR_TRANSITION`: `new Particle.DustTransition(from, to, size)`, which fades from one colour to another over its life.
- `ENTITY_EFFECT`: a `Color`. The curls drift upward.
- `INSTANT_EFFECT`: `new Particle.Spell(color, power)`.

## Pitfalls

- Don't spawn trail particles within about 2 blocks of the shooter's eye. Close up they fill the screen, and the client dropped to about 10 FPS when a helix was drawn just in front of the camera. Start a trail from the arrow's position after its first tick.
- A helix around a fast arrow should be drawn along the whole stretch the arrow covered that tick, from last tick's position to this one. Carry the angle over to the next tick so the strands stay continuous. It needs about 10 points per block per strand to read as a spiral; 4 looked like scattered dots.

## Slow motion that leaves players free (proven 2026-12-10, sagittarius-v3/phoenix-wing-ribbons.png)

`ServerTickManager.setFrozen(true)` freezes every entity except players. `stepGameIfFrozen(1)` every N ticks then runs the world at 1/N speed. Plugin scheduler tasks still run on every real tick while the world is frozen, so each ability task returns early unless `isRunningNormally()` is true. Otherwise the effects drift away from the frozen arrows.
