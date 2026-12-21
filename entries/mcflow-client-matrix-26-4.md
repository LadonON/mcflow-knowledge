---
title: "Building the mcflow Fabric client through Minecraft 26.4"
minecraft_versions: ["26.3", "26.4"]
pack_format: 97
paper_api_version: "26.3"
verified_by: "mcflow PR #9, Fabric client matrix run 50815364921, and local Gradle builds for 1.17, 1.20.3, 1.21.2, 26.1, 26.3 and 26.4"
sources:
  - "https://meta.fabricmc.net/v2/versions/game"
  - "https://fabricmc.net/2026/12/08/264.html"
  - "https://github.com/LadonON/mcflow/actions/runs/50815364921"
date: 2026-12-21
---

# Building the mcflow Fabric client through Minecraft 26.4

mcflow's Stonecutter build discovers targets from `client-mod/versions/<version>/gradle.properties`. CI uses six slices for the 35 stable Java Edition targets from 1.17 through 26.4. Check each requested JAR after `collectJars` because Stonecutter includes the 26.3 source project in every slice. A successful 26.3 build alone cannot prove a slice produced all its JARs.

Use Fabric Loom 1.19.7 and JDK 25 with the existing Gradle 9.9.1 wrapper. Loom 1.19.4 failed during 26.4 setup when parsing the Mojang-suffixed LWJGL version. Minecraft 26.4 also makes `AbstractWidget.visible` protected. Keep the existing field read on older targets and use `isVisible()` for 26.4 in the Stonecutter compatibility adapter.

These checks prove compilation. The 26.4 Vulkan recording path needs a live client test.
