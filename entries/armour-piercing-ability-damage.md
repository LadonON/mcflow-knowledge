---
title: "Armour-piercing ability damage with damage modifiers"
minecraft_versions: ["26.3"]
paper_api_version: "26.3"
verified_by: "In game 2026-12-10 against a Mannequin in unbreakable netherite with Protection IV: Devil's Eye set to 5 HP took exactly 5.0; Phoenix Strike at 5 x 1.8 HP took exactly 9.0"
sources:
  - "paper-api-26.3.build.273-stable.jar: org.bukkit.event.entity.EntityDamageEvent (setDamage(DamageModifier, double), isApplicable)"
date: 2026-12-10
---

# Armour-piercing ability damage with damage modifiers

Use this to make an ability deal exact hearts whatever the target wears.

1. Set the base damage at normal priority with `event.setDamage(double)`, for example from a value stored in the arrow's PDC.
2. In an `EntityDamageByEntityEvent` handler at `EventPriority.HIGH`, call `event.setDamage(DamageModifier.ARMOR, 0)` and `event.setDamage(DamageModifier.MAGIC, 0)`, each guarded by `isApplicable`. `MAGIC` is where the Protection enchantment's reduction goes. Resistance (`RESISTANCE`) and absorption still apply.
3. To mark a direct `LivingEntity.damage(amount, source)` call, set a boolean field around the call. The event fires inside the call, on the same thread.

`DamageModifier` is deprecated, so the handler needs `@SuppressWarnings("deprecation")`. It still works in 26.3.

Pitfall: an arrow with `setFireTicks` sets the target alight when it hits, and the burn adds about 1 heart a second on top of the tuned damage. Cancel `EntityCombustByEntityEvent` when the combuster is one of your arrows, so the arrows burn only for show.
