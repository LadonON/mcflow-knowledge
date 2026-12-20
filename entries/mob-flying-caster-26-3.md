---
title: "Hitboxes on bones that turn, and volleys that all count, for Infinity Engine mobs on Paper 26.3"
minecraft_versions: ["26.3"]
paper_api_version: "26.3"
verified_by: "Infinity Engine milestone 8 checkpoint, 2026-12-20: Hollow Astronomer, box positions compared with the exported keyframes over two attacks (content/mobs/hollow_astronomer/tests/live_boxes.txt), a bot hitting every part and the air beside it (hit_parts.txt, hit_parts_summon.txt), bolts at four distances (bolts.txt) and against a bot stepping aside (homing.txt)"
sources:
  - "content/mobs/hollow_astronomer/reuse-test.md"
  - "content/mobs/hollow_astronomer/art/src/export_bbmodel.py"
  - "content/mobs/hollow_astronomer/mob.yml"
date: 2026-12-20
---

# Hitboxes on bones that turn, and volleys that all count

## Put hitboxes on bones that don't turn

BetterModel 3.8.0 places the box of a strongly turning bone far from where the client draws the bone. In a staff-raising cast, the right hand's box was 2.1 blocks off on average and 3.3 at worst. The cause isn't known. These don't explain it: ignoring the parent's rotation, a flattened skeleton, a different rotation order.

What works, in the model file alone:

1. For each part to hit, add an invisible bone (`box_hand_right`) beside the body's root, not under the arm.
2. In every animation, key its position to where the part's centre is at that moment. Never key its rotation.
3. List those bones under `hitboxes` in `build.json` and leave the real limbs out.

On the same cast the hand's box was then 0.03 blocks off on average. In the fastest single tick of another cast, limbs still trailed by up to 1.1 blocks and the staff tip by 2.2. Cover a long thin part with several small boxes, because boxes don't turn.

Each box costs a bone and two server entities, and a mob has at most 32.

## Space out a volley

A hurt player is immune for 10 ticks. Three projectiles fired together landed on one tick and did the damage of one. Fired at 1.1, 1.8 and 2.2 s they landed 11 or 12 ticks apart at 7, 12, 16 and 23 blocks, and each did its damage. A gap of 0.55 s wasn't enough while the staff was moving: the second bolt caught up and landed 8 ticks after the first.

## Homing in game

At 12 blocks a second and 130 degrees a second, from 15 blocks away, all three bolts hit a player who stepped 3 to 8 blocks aside early. Stepping 5 or 8 blocks aside 0.8 to 0.9 s after the first bolt made one of three miss.
