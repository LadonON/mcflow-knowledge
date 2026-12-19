---
title: "Ability arrows: fixed damage, homing, bow refunds and followers"
minecraft_versions: ["26.3"]
paper_api_version: "26.3"
verified_by: "SagittariusTest; server/screenshots/sagittarius/*.png; bot checks on 2026-12-10 (Devil's Eye 20->12 HP, Volcanic Dart 20->10 HP, Fiery Feathers 10 arrows landed, 3 shots from 1 arrow); gate_performance zodiac-sagittarius, gate_memory with /ability 3"
sources:
  - "paper-api 26.3.build.273 (javap): EntityShootBowEvent, AbstractArrow, Display#setTeleportDuration, LivingEntity#setNoDamageTicks"
date: 2026-12-10
---

# Ability arrows: fixed damage, homing, bow refunds and followers

How dev.zodiacsmp.zodiac.kit.Sagittarius fires arrows that behave as the ability text says.

## Fixed damage

Vanilla arrow damage scales with speed. To get an exact value, launch with `player.launchProjectile(Arrow.class, velocity)` and store the damage in the arrow's PDC. Then in `EntityDamageByEntityEvent` (with `ignoreCancelled = true`, so a cancel from the trust listener still wins), call `event.setDamage(stored)`. Armour still reduces it. This was checked in game: 8 HP stored took a bot from 20 to 12 HP.

## Several hits in a row

A target is immune for about 10 ticks after each hit, so most of a volley of arrows does nothing. The i-frames are only set after the damage event, so `setNoDamageTicks(0)` has to run one tick later (`runTask`). For direct `target.damage(x, source)` calls you can clear them right away. With this, five phoenix hits of 4 HP took a bot from 20 HP to about 1.5.

## Homing

Each tick, set `velocity = normalize(heading*(1-t) + toTarget*t) * speed`. With t = 0.35 and a speed of at least 1.6, ten arrows reach a target 16 blocks away. Pick the target once, at cast: the enemy nearest the crosshair inside a 25° cone, within 40 blocks, in line of sight.

## Infinity on 26.3: refund, don't use setConsumeItem

`EntityShootBowEvent#setConsumeItem(false)` is deprecated since 1.20.5. On 26.3 it **does not keep the arrow**: a bot with one arrow was left with none after one shot. `setConsumeArrow` is deprecated too. What works is to set the arrow's pickup to `CREATIVE_ONLY` (no duplication) and give `ammo.asOne()` back one tick later. Checked: 3 shots from 1 arrow.

## A display that follows a projectile

Don't mount a display on an arrow. With an `ItemDisplay` passenger, the arrow stayed where it was launched and timed out. Spawn the display separately with `setTeleportDuration(1)` and `teleport` it to the arrow every tick. For wobble, change the display's transformation, not the arrow's velocity: random velocity shoves made a dart miss a player it was aimed at.

## Cleanup

Set `setPersistent(false)` on arrows and displays. Remove an arrow when it hits a block (`ProjectileHitEvent`) or after 80 ticks in flight. One repeating task per cast cancels itself when its arrows are gone. In gate_memory, the CraftTask count stayed at 4.
