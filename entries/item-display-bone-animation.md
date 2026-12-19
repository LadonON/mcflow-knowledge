---
title: "Bone animation with one ItemDisplay per bone"
minecraft_versions: ["26.3"]
pack_format: 97
paper_api_version: "26.3"
verified_by: "server/screenshots/ability-models/firehorse-side.png, phoenix-flap-a.png, phoenix-flap-b.png, coralwall-grown-3.png; RigAnimationTest; dixel_anim.selftest"
sources:
  - "26.3 client jar: net.minecraft.client.renderer.entity.DisplayRenderer$ItemDisplayRenderer (Y half turn inside the entity transform)"
  - "26.3 client jar: net.minecraft.client.model.animal.equine.AbstractEquineModel (horse boxes, read with javap)"
date: 2026-12-10
---

# Bone animation with one ItemDisplay per bone

A model split into one item model per bone (each bone's elements in the rest pose, all sharing one texture)
animates with one ItemDisplay per bone, all spawned at the same location. Every tick, set each display's
transformation with interpolation delay 0 and duration 1. The client smooths between ticks.

## The transform

The item renderer draws model point p (in 0..16 model pixels) as `F (p/16 - 1/2)`, where `F = diag(-1, 1, -1)`.
`ItemDisplayRenderer` adds that half turn about y inside the display's transformation. To show a bone that moves
p to `s R p + b` (model pixels), give the display:

- left rotation `F R F` (as a quaternion);
- scale `s` (uniform);
- translation `F (s R (8, 8, 8) + b - (8, 8, 8)) / 16` blocks;
- right rotation identity.

Model +z ends up at entity -z. With the display's yaw set to the player's yaw, the model's -z side faces where the
player looks.

Chain the bones child first: for each bone from the leaf to the root, `M = s_i R_i`, then
`A = M A`, `b = M (b - pivot_i) + pivot_i + move_i`. Then use A and b in the formulas above.

## Pitfalls

- An element outside -16..32 is rejected. The vanilla horse's ears reach y 33.7, so store the model sunk 2 px and
  add the lift back to b when baking.
- Imported Blockbench group origins are not always joints. The SamusDev hawk's wing groups pivot 9 px above the
  wings and swing instead of flapping. Set the pivots at the shoulders by hand.
- A display's scale applies before its left rotation. That is fine for uniform scale only. Non-uniform scale on a
  rotated bone would need the right rotation.
- Item models still can't mix the block and item atlases (item-model-single-atlas).
