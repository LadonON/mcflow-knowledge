---
title: "Multi-part action-bar HUD from font glyphs, spacers and shifted ascents"
minecraft_versions: ["26.3"]
pack_format: 97
paper_api_version: "26.3"
verified_by: "server/screenshots/cooldown-hud/sagittarius-cooling-v3.png, server/screenshots/cooldown-hud/sagittarius-locked.png, server/screenshots/cooldown-hud/sagittarius-xp-bars-clear.png, gate_resource_pack pass 2026-12-09, ZodiacPluginTest.cooldownHudShowsOnlyWhileCoolingAndBriefly"
sources:
  - "https://minecraft.wiki/w/Font"
  - "adventure-api-5.2.0.jar (javap: net.kyori.adventure.text.format.ShadowColor)"
date: 2026-12-09
---

# Multi-part action-bar HUD from font glyphs, spacers and shifted ascents

Used for the Zodiac cooldown HUD (`plugins/zodiac/.../ability/CooldownHud.java`, pack font `assets/zodiac/font/hud.json`, layout `layouts/cooldown-hud.layout.md`).

## How it works

- Put the HUD glyphs in their own font (`zodiac:hud`), so private-use code points can be reused there without clashing with `minecraft:default`. Text components switch fonts per part: `Component.text(glyph).font(Key.key("zodiac:hud"))`. Timers stay in the default font.
- **Vertical position comes from `ascent`.** A bitmap glyph's top is drawn at `lineTop + 7 - ascent`. Negative ascents push a glyph down by any amount (bar: height 5, ascent -8 puts its top 15 px below the line top). Upward shifts are capped because `ascent <= height`. A 16 px icon with ascent 11 sits centred on 8 px text.
- **Horizontal layout comes from a `space` provider.** Map powers of two to ±1…128 px (`{"type":"space","advances":{"":-1,...}}`) and add them up server-side. To stack parts in one column, draw the top part, move back by its exact width, then draw the bottom part.
- **A glyph's advance is its trimmed width + 1.** The client measures a bitmap glyph up to its rightmost non-transparent pixel column, so a 16 px icon with an empty right column advances 16, not 17. Compute advances from the PNG's bounding box at build time (`Image.getbbox()[2] + 1`). Transparent columns on the left still count, so a bar with 2 empty left columns draws 2 px in from its column start.
- **Default-font widths** for the timer text: digits and the capitals in READY / EN advance 6, `:` 2, space 4. Check the table against the real `ascii.png` (the mockup script asserts it).
- The text colour multiplies a glyph's texture: grey icons for a locked state need only `NamedTextColor.DARK_GRAY`. Bitmap glyphs get a drop shadow like text. Turn it off per part with `.shadowColor(ShadowColor.none())` (Adventure 4.18+, present in Paper 26.3).
- Fonts merge across packs. A pack that overrides `minecraft:font/default.json` with only its own providers still keeps vanilla's characters.

## Animated XP-style bars (second version)

- One shared track glyph (outline plus notches) and one greyscale fill glyph per filled width (`fill1`..`fill39`). Draw the track, move back with a negative spacer, then draw the fill tinted with the text colour. One track and 39 fills cover every sign; colour comes from the component, not the texture.
- Animation is server-side: the plugin re-sends the action bar every 2 ticks with a frame counter. The ready state lifts the colour toward white and back over 16 frames, and a 3 px translucent "shine" glyph sweeps along the bar. A cooling bar carries the shine at its leading edge. Bitmap font textures can't animate through `.mcmeta`.
- Half-size icons: point the provider at the same 16x16 art with `height: 8`. The advance scales too: `round(rightmost opaque column * height / art height) + 1`.
- A glyph that should start 3 px below the line top needs ascent 4, so its height must be at least 4 even if the art is 3 rows. Pad the PNG with a transparent bottom row. `gate_resource_pack` rejects ascent > height, and the client would draw missing-glyph boxes.
- The chat background dims anything on the action-bar line under it. Check colours once chat has faded.

## Fitting the screen

- The action-bar line top is `guiHeight - 72`, centred on the string's total advance. The smallest GUI is 426 px wide (1280x720 at Auto = scale 3). A 4-column, 323 px row fits; a 2x2 grid of 16 px icons did not fit vertically above the hearts and armour row (top at `guiHeight - 49`).
- Resend the action bar every 10 ticks while it should show. When updates stop, it fades out on its own.

## Pitfalls hit

- Test clocks near 0 make a never-used cooldown (`readyAt = 0`) look like it "just finished" inside a linger window. Use realistic epoch millis in tests.
