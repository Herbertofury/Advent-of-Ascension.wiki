# Advent of Ascension · Road to the complete edition

![Advent of Ascension atlas](https://raw.githubusercontent.com/Herbertofury/Advent-of-Ascension/main/docs/atlas-banner.svg)

**Current progress · October 21, 2026**

**Primary playable target:** Minecraft **1.20.1 · Forge 47.4.23 · Java 17**

> **A working development build exists. The complete historical + latest AoA merge is not finished.**
> The full-merge warning is still accurate. It will be cleared only after the missing gameplay is implemented and tested—not because the warning was hidden.

[What works](#what-works-now) · [What is left](#what-still-blocks-the-complete-mod) · [World generation](#are-the-dimensions-actually-generating-terrain) · [Latest evidence](#evidence-and-how-to-read-this-page)

## The answer in one minute

- **You can launch and explore a playable development build.** The cumulative Hunter-policy build, retaining the qualified dungeon work, is installed in the existing Current Playtest and Hari/Vulkan Playtest profiles.
- **The Hunter update is qualified and installed.** Complete native server/client, inherited cage/model checks, production save/restart, required Vulkan, multiplayer transport and the selected older save pass. Updating the two existing profiles preserved all **69 + 732 world/config/user files**, with no new backup copies.
- **All 28 registered AoA dimensions were entered in the actual multiplayer client.** Terrain is independently checked below; this is more than a registration or teleport-only result.
- **The largest unfinished work is connected content and progression:** the remaining historical/latest reconciliation, missing Hunter actors/armor and other outstanding gameplay chains, then complete survival, compatibility and release acceptance.
- **There is no defensible “95% done” number yet.** The final unique-feature denominator has not been fully reconciled and accepted. Builds, wiki pages, screenshots and test-case counts are not a completion percentage.

## What works now

### ✅ The whole-mod build and playable foundation

- [x] Build and run the complete selected Forge project on its real native dedicated server and rendered client.
- [x] Compare every **25,416 JAR member** between the new server/client products; only the recorded manifest build timestamp differs.
- [x] Retain all prior archive paths and the five complete native registry contexts in the admitted candidate.
- [x] Pass the current client's AoA-owned model/resource warning checks with **zero missing-resource warnings**.
- [x] Preserve vanilla hearts as the default, with the optional AoA health displays retained.

This covers the selected target and tested content. It does not mean every feature from every historical release is already merged.

### ✅ Restored realms, dungeons and important regressions

The installed cumulative dungeon build includes **Ancient Cavern and Immortallis**, their restored access/progression work, and the earlier accepted world, block, entity, skill and merchant improvements. Its native dungeon checks cover **52,416 layout cells, 40 cages, 26 merchant offers and 12 progression cases**; Realmshifter checks include all **19 original buybacks**. The installed Hunter update retains that source lineage.

The installed Hunter build also passes **816 template-entity cases across 34 authored entities**, including the repaired special entity anchors and 336 unchanged resident cases. These are bounded native checks, not a claim that every boss has been beaten through natural survival progression.

The corrected final client suite additionally retains **all 60 natural cage scenarios and all six original cage appearances**, with unchanged native spawn rules. Randomized native batches produced 117 admitted mobs in this run; every original cage coordinate/type and every underwater save choice is checked. A previous run's random mob total is not used as a content target.

### ✅ The new Hunter policy core

One canonical Hunter skill in the installed qualified build preserves saved state, synchronization, UI and commands. Fresh players use the current native AoA XP/vanity policy. Recognized older saves retain their historical arithmetic and existing XP without silent rescaling.

- [x] Current policy: all **1,000 threshold levels**, **4,000 progression/save/sync cases**, **11,400 attack gates** and **57 registered later reward owners**.
- [x] Older behavior: **3,200 float-XP cases**, **2,800 Snapshot integer cases**, **8,400 older gates** and all **112 preceding skill-boundary cases** retained.
- [x] Native client, ordinary production, required Hari/Vulkan, multiplayer transport and the selected prior-save check pass for this exact installed build.
- [ ] The complete Hunter family: remaining actors, armor, acquisition, interaction coverage and natural progression.

[Hunter implementation and limits](https://github.com/Herbertofury/Advent-of-Ascension/blob/main/development/HUNTER-POLICY-NATIVE-ADMISSION-2026-10-21.md)

### ✅ Real rendering, multiplayer and one existing save

- [x] **24 actual OpenGL + 24 actual required Vulkan overlay cases**, with graphics state restored.
- [x] Ordinary server starts, saves and restarts cleanly.
- [x] A signed-in multiplayer client visits **all 28 registered AoA dimensions**; inventory survives dedicated-server save/restart/rejoin.
- [x] The new build natively reads all **2,025 chunks** of the selected older playable save and opens its test copy under required Vulkan; all **69 original source files** stay unchanged.
- [x] Every automated client starts muted; actual native master volume is verified at **zero**. Normal player audio choices and all audio assets remain.

The selected save is not every possible world, and transport/render checks are not a complete multiplayer survival playthrough. **A sustained 2,000 FPS result has not been established.**

## Are the dimensions actually generating terrain?

**Yes, in the tested areas of all 28 registered dimensions.** This is now checked beyond simply entering each world:

1. The whole-build native generation test produces **56 FULL chunks**, two per registered dimension, and inspects complete block-state counts.
2. A separate read-only inspection of the **actual saved multiplayer world** reads **252 FULL chunks**: the nine chunks around each actual dimension visit.
3. Every visited area contains generated non-air terrain or its intended structure content. Saved block and biome palettes are read, and the source world files remain unchanged.

Nowhere and dungeon dimensions can intentionally have empty space outside their authored structures. That is preserved; the test does not manufacture land to hide missing generation.

**Still open:** original-versus-target terrain shape, complete biome/ore/structure/decorator parity, more seeds and exploration distances, natural portal/key acquisition and return travel. Non-empty terrain alone does not close those checks.

<details>
<summary><strong>Expand all 28 checked dimensions</strong></summary>

- **Abyss** — 9 nearby FULL production chunks; 575,235 saved non-air block states; 2 separate native generation chunks.
- **Ancient Cavern** — 9 nearby FULL production chunks; 6,097 saved non-air block states; 2 separate native generation chunks.
- **Barathos** — 9 nearby FULL production chunks; 170,237 saved non-air block states; 2 separate native generation chunks.
- **Candyland** — 9 nearby FULL production chunks; 159,960 saved non-air block states; 2 separate native generation chunks.
- **Celeve** — 9 nearby FULL production chunks; 74,186 saved non-air block states; 2 separate native generation chunks.
- **Creeponia** — 9 nearby FULL production chunks; 146,806 saved non-air block states; 2 separate native generation chunks.
- **Crystevia** — 9 nearby FULL production chunks; 180,841 saved non-air block states; 2 separate native generation chunks.
- **Deeplands** — 9 nearby FULL production chunks; 231,905 saved non-air block states; 2 separate native generation chunks.
- **Dustopia** — 9 nearby FULL production chunks; 139,448 saved non-air block states; 2 separate native generation chunks.
- **Ethereus** — 9 nearby FULL production chunks; 13,476 saved non-air block states; 2 separate native generation chunks.
- **Everland** — 9 nearby FULL production chunks; 16,721 saved non-air block states; 2 separate native generation chunks.
- **Gardencia** — 9 nearby FULL production chunks; 170,228 saved non-air block states; 2 separate native generation chunks.
- **Greckon** — 9 nearby FULL production chunks; 210,352 saved non-air block states; 2 separate native generation chunks.
- **Haven** — 9 nearby FULL production chunks; 84,788 saved non-air block states; 2 separate native generation chunks.
- **Immortallis** — 9 nearby FULL production chunks; 4,151 saved non-air block states; 2 separate native generation chunks.
- **Iromine** — 9 nearby FULL production chunks; 170,111 saved non-air block states; 2 separate native generation chunks.
- **Labricon** — 9 nearby FULL production chunks; 53,496 saved non-air block states; 2 separate native generation chunks.
- **Lborean** — 9 nearby FULL production chunks; 884,703 saved non-air block states; 2 separate native generation chunks.
- **Lelyetia** — 9 nearby FULL production chunks; 121,610 saved non-air block states; 2 separate native generation chunks.
- **Lunalus** — 9 nearby FULL production chunks; 13,977 saved non-air block states; 2 separate native generation chunks.
- **Mysterium** — 9 nearby FULL production chunks; 179,654 saved non-air block states; 2 separate native generation chunks.
- **Nowhere** — 9 nearby FULL production chunks; 29,118 saved non-air block states; 2 separate native generation chunks.
- **Playtopia** — 9 nearby FULL production chunks; 44,174 saved non-air block states; 2 separate native generation chunks.
- **Precasia** — 9 nearby FULL production chunks; 287,933 saved non-air block states; 2 separate native generation chunks.
- **Precasia Backup** — 9 nearby FULL production chunks; 283,211 saved non-air block states; 2 separate native generation chunks.
- **Runandor** — 9 nearby FULL production chunks; 229,083 saved non-air block states; 2 separate native generation chunks.
- **Shyrelands** — 9 nearby FULL production chunks; 116,548 saved non-air block states; 2 separate native generation chunks.
- **Vox Ponds** — 9 nearby FULL production chunks; 112,490 saved non-air block states; 2 separate native generation chunks.

These are actual observed counts for the tested regions, not unique-content totals or a guarantee that every biome and structure is complete.

</details>

## What still blocks the complete mod?

These are the **seven remaining work packages**, not seven equally sized tasks. Each needs its own implementation and acceptance evidence.

### 1 · Finish the historical + latest content reconciliation

- [ ] Account for every unique accepted feature from Nevermine 2.5 Snapshot, AoA-Tslat 1.1.3, mature AoA3 3.6.11 and the execution-time latest official AoA.
- [ ] Use proven newer equivalents for shared mobs, models, textures and worldgen; restore unique older features without duplicate playable identities.
- [ ] Resolve renamed/hidden/unfinished content, dependencies and save mappings with source evidence.

The mature-baseline registered-identity work is already accounted for in earlier native checks. That does **not** finish every older experiment, latest improvement or full behavior comparison. The complete remaining unique-feature count is still unquantified.

### 2 · Finish the connected gameplay families

- [ ] Restore the **14 known missing actor identities in the later historical Hunter configuration**, plus any distinct original-only identities that reconciliation requires.
- [ ] Restore and qualify Hunter armor, rewards/acquisition, pet/projectile/drop interactions and the complete natural training route.
- [ ] Finish the outstanding Extraction/Anima/deity consumers, later Foraging balance, master-trader behavior/acquisition and remaining crafting/progression chains.
- [ ] Prove the accepted mobs, equipment, bosses, drops, costs and abilities in real connected play—not just models or isolated callbacks.

<details>
<summary><strong>The 14 known Hunter actor identities</strong></summary>

Bloodmist · Dark Beast · Irkling · Linger · Rammerhead · Roloscope · Skellox · Vertebron · Walker · Headless Destroyer · Reaper Twins · Triclops · Phantom · Shyre Troll.

This is a concrete known missing subset, not an assertion that only fourteen things remain in the entire mod. A same-named weapon or unrelated entity is not treated as the missing creature.

</details>

### 3 · Finish complete world generation and adventure routes

- [ ] Compare historical and newer terrain, biomes, ores, structures, vegetation and spawn behavior; test additional seeds and exploration distances.
- [ ] Reach every accepted realm through its real obtainable key/portal, complete its intended progression and return safely.
- [ ] Confirm all accepted dimensions/features are represented; “28 registered and tested” is not a claim that the entire historical union contains only 28 dimensions.
- [ ] Apply newer generation to new chunks. Preserve existing chunks; any deliberate conversion needs an explicit backed-up migration and rollback.

### 4 · Complete the end-to-end survival and multiplayer acceptance

- [ ] Run the connected adventure from a fresh survival world through equipment, skills, realms, bosses and rewards.
- [ ] Exercise death/recovery, reconnect, server restart, inventories, containers, custom entity/block-entity data and additional existing saves.
- [ ] Close remaining visual/audio/animation/effect comparisons and regression failures with the final exact JAR.

The current multiplayer, earlier family checks and selected 2,025-chunk save are valuable passed foundations, not substitutes for this final playthrough.

### 5 · Qualify optional compatibility and requested presentation choices

- [ ] Curios, Apotheosis, L_Ender's Cataclysm and the relevant actual Noxviola mod set, with optional integrations that do not become mandatory dependencies.
- [ ] Full affected-content Hari/Vulkan rendering and interactions, beyond the passed overlay and travel checks.
- [ ] The accepted optional premium weapon models/animations/handling, keeping original behavior and independently optional reloads.

The user's order remains **get the complete standalone AoA playable first, then finish the broader optional-mod compatibility target**. These requirements remain on the project; they have not been dropped.

### 6 · Measure and improve real performance

- [ ] Benchmark representative terrain exploration, dense combat, bosses, multiplayer and effect-heavy scenes under equivalent workloads.
- [ ] Profile CPU, rendering, allocations, storage and synchronization; improve bottlenecks while retaining the same content and behavior.
- [ ] Verify frame-time consistency and the sustained Hari/Vulkan FPS goal on a stated workload and hardware.

Short movement tests and sampled FPS are not a 2,000 FPS certification.

### 7 · Deliver and qualify the final exact product

- [x] Qualify and promote the cumulative Hunter-policy build into both existing playtest profiles, retaining all prior registry keys and archive paths.
- [ ] Rebuild the final complete mod from retained authorities through the normal whole-project Enderloom workflow; keep focused diagnostic controls available.
- [ ] Verify install/update/rollback, package provenance and every advertised version/loader cell; unsupported cells stay explicitly labeled.
- [ ] Update the player-facing completion status only when the full agreed experience passes. Do not publish restricted original assets or a modified JAR without the appropriate redistribution permission.

## What happens next?

**Current execution:** the cumulative Hunter update is qualified and installed. Continue the missing connected Hunter/content families and full world/progression reconciliation. Work proceeds in complete dependency-connected batches; isolated fixture success does not stand in for merging the whole mod.

The Universal Minecraft/Studio runtime and other Enderloom UI work remain separate tool-development workstreams. Their documentation or implementation does not count as finishing AoA or justify delaying the core playable merge.

**How much remains?** There are seven open completion work packages above, including at least the 14 explicitly identified Hunter actors and their connected systems. Their sizes vary, and the full unique-feature census is not yet accepted. A percentage or same-day completion guarantee would be invented; this page instead records concrete passed results and the work that must still close.

## Evidence and how to read this page

**Green check:** the exact stated scope has implementation and verification evidence. **Open box:** incomplete or not yet proven. A successful build, a source file, a static picture or a wiki checkbox never certifies an entire gameplay feature.

- [Current playability and terrain report](https://github.com/Herbertofury/Advent-of-Ascension/blob/main/development/PLAYABILITY-AND-TERRAIN-2026-10-21.md)
- [Exact factual summary, per-dimension results and local receipt hashes](https://github.com/Herbertofury/Advent-of-Ascension/blob/main/development/verified-playability-2026-10-21.json)
- [Currently installed qualified playtest evidence](https://github.com/Herbertofury/Advent-of-Ascension/blob/main/development/current-playtest.json)
- [Detailed historical acceptance entries](Runtime-Acceptance-Checklist) · [Content specification](Content-Specification) · [Compatibility targets](Compatibility-Targets)
- [Earlier revisions of this progress page](https://github.com/Herbertofury/Advent-of-Ascension/wiki/Progress/_history)

Raw runtime observations are owner-local and retained by hash; independent public game reproduction has not been performed. This page is the **single current overview**. Older dated entries remain useful evidence for their exact scope, but their old “current build” labels do not override this overview.

---

Advent of Ascension is created by **Tslat and contributors**. This independent owner-maintained Enderloom project preserves their credit, original authorities, player choices and save identities. [Official upstream](https://github.com/Tslat/Advent-Of-Ascension) · [Sources and credits](Sources-and-Credits).
