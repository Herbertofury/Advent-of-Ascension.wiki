# Extraction and Anima merge implementation · 2026-10-17

The private whole-mod candidate now contains the connected historical Anima growth/harvest/pickup progression, the complete classic extraction-device loop, its canonical ammunition dependency and current upstream extraction block additions. Existing source, art, health-display choices and the verified playable profile are retained. This is implementation progress, not a complete AoA or gameplay-parity certification.

Fifteen changed complete Java owners compile against all 123 actual accepted target-classpath entries, producing 24 diagnostic classes. The full candidate retains 861 source recipes. Diagnostic compilation disables annotation processing; ordinary full native build and runtime remain mandatory.

The first full native Anima run caught a real defect: an empty skill JSON disables the skill, so the registered Anima type was absent from players. The corrected candidate supplies a nonempty native configuration and safely handles intentionally disabled skills. No failed candidate was promoted. Corrected native whole-mod acceptance is running.

The playable profile remains **Advent of Ascension · Current Playtest**, with the same verified v85c JAR and vanilla hearts by default. Original 1.7.10 Anima semantics are the ported core here; later Anima variations, Soul Power/tablets/armour and the full historical/latest union remain explicit reconciliation work.

[Exact candidate/compile/failure evidence hashes](https://github.com/Herbertofury/Advent-of-Ascension/blob/main/development/merge-progress-2026-10-17.json). No original AoA source/assets or modified JAR are uploaded by this progress update.

## Shared XP and pickup corrections

A subsequent native failure exposed the shared strict-greater XP threshold: XP exactly equal to the required total did not level up. The correction adds equality in the common skill owner, preserving curves, caps, abilities, modifiers and persistence. Anima pickup now runs after Minecraft completes its normal owner/delay/inventory checks, keeping normal stats and animation handling.

The current complete candidate contains **862 source recipes**. All **16 changed Java owners** compile against the complete 123-entry accepted native classpath, yielding 26 diagnostic classes. Corrected native acceptance is running with requirements for 96 skill-threshold cases, 46 extraction empty/full-inventory interactions, Anima growth/pickup/sync, Pixon tribute and native arrow wrapping/save cases. These are not yet checked off as passed.

One inherited trader fixture also hit its nine-coordinate search limit in a fresh random seed. Its search now uses additional real native biome samples while retaining every original placement/weighted-selection assertion and recording the measured seed. This is a fixture repair, not a removed gameplay requirement. The verified playable JAR remains unchanged.

## Native progress and fixture corrections

All **96 exact-XP/save cases across 12 native skills** and **20 Anima progression/synchronisation cases** passed. The Anima run also exercised real crop growth, Forge cancellation/ALLOW and native pickup ownership/delay. This is partial native evidence: that whole run later failed when its arrow fixture tried to create an Item after Forge froze its registries, so it was not accepted or promoted.

The offline fake player now uses AoA's actual login handler and a post-login age instead of sending Forge's online network synchronisation through a nonexistent Channel. The arrow fixture now uses the real registered Alacrity Bow and Mecha Crossbow. Every save/XP, wrapping, addon-NBT and gameplay assertion remains. The complete corrected suite is running; the playable v85c profile is unchanged.
