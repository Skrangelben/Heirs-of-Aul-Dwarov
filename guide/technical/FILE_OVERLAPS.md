# Which files overlap with Heirs?

[Back to compatibility and load order](../../COMPATIBILITY.md) · [Download the path-by-path list](file-overlaps.csv)

For **v0.8.52** I compared the same 28 optional mods and patches with the release files. Across 659 matching paths, each of the 28 had at least one difference. BEUA – Ages now differs in one file because the Age of Monsters recognises the second idea in Surveying the Deeps. [Required AKT files are listed separately](../../AKT_INTEGRATION.md).

**Shared** counts matching relative file paths per mod. **Different** counts how many of those files have different contents. For example, ACE and Heirs both supply `missions/Amldihr_Missions.txt`. A file comparison can identify an overlap but cannot tell you whether the combination will crash.

I excluded the required Anbennar and AKT dependencies, mod descriptors and audio files. I compared unpacked Workshop folders and ignored filename case. Mods can also define the same missions, flags or events in files with different names. An unlisted mod may still interact with Heirs.

| Additional mod or patch | Workshop ID | Shared | Different | Example path in Heirs |
|---|---|---:|---:|---|
| 1.37 Doge's Anbennar - Goods & Buildings | 2803852011 | 16 | 16 | `common/buildings/00_buildings.txt` |
| ACE - Anbennar Content Expanded | 3327090985 | 67 | 49 | `missions/Amldihr_Missions.txt` |
| AKT + ACE - Compatibility Patch | 3844956934 | 6 | 5 | `interface/topbar.gui` |
| AKT + Doge's Goods & Buildings - Compatibility Patch | 3844957212 | 5 | 3 | `common/buildings/00_buildings.txt` |
| AKT + GUIbennar: Reborn - Compatibility Patch | 3844958412 | 4 | 3 | `interface/topbar.gui` |
| AKT + More Artillery Names - Compatibility Patch | 3844958221 | 1 | 1 | `common/technologies/mil.txt` |
| All Dwarven Missions Combined - Continued | 3534446875 | 15 | 15 | `missions/Amldihr_Missions.txt` |
| Anbennar - Cannorian Monuments | 2811184350 | 7 | 7 | `common/great_projects/anb_great_projects.txt` |
| Anbennar - Dwarven Monuments | 2791499822 | 36 | 35 | `common/great_projects/anb_great_projects.txt` |
| Anbennar - Haless & Aelantir Monuments | 2826077458 | 7 | 7 | `common/great_projects/anb_great_projects.txt` |
| Anbennar - Krakdhumvror Ice-Craft Magic | 3842478438 | 12 | 12 | `interface/topbar.gui` |
| Anbennar - Larger Government Modifiers Box | 3722813172 | 1 | 1 | `interface/countrygovernmentview.gui` |
| Anbennar - Magic on Topbar | 3804681037 | 1 | 1 | `interface/topbar.gui` |
| Anbennar - More Artillery Names Submod | 3136132030 | 37 | 37 | `common/technologies/mil.txt` |
| Anbennar Racial Buildings | 3026327981 | 16 | 16 | `interface/provinceview.gui` |
| Anbennar – Racial Idea Groups (Submod) | 3568709278 | 2 | 1 | `decisions/DiggyDiggyHole.txt` |
| Anbennar: Magisterium Rework | 3818931353 | 32 | 32 | `interface/topbar.gui` |
| BEUA - Ages | 3779297673 | 183 | 1 | `common/ages/beua_1_Age_of_Monsters.txt` |
| BEUA - Ideas | 3748145220 | 7 | 5 | `common/defines/beua_ideas_defines.lua` |
| BEUA - Ideas & Dwarven Knowledge Compatch | 3848955414 | 7 | 1 | `common/technologies/adm.txt` |
| Eborthil Expanded | 3816622795 | 7 | 7 | `interface/provinceview.gui` |
| GUIbennar: Reborn | 3738185020 | 48 | 10 | `interface/topbar.gui` |
| Hold of Amldihr | 3393503483 | 125 | 19 | `missions/Amldihr_Missions.txt` |
| Magisterium Expanded | 3816622106 | 6 | 6 | `interface/topbar.gui` |
| Relics of Anbennar + AKT/GUIbennar - Compatibility Patch | 3845918060 | 2 | 2 | `interface/topbar.gui` |
| Relics of Anbennar - Updated | 3840298303 | 3 | 3 | `interface/topbar.gui` |
| Sarhal Monuments - Anbennar submod | 3424791106 | 3 | 3 | `common/scripted_effects/anb_scripted_effects_for_magic_spells.txt` |
| The Asra Bank | 3816621563 | 3 | 3 | `interface/provinceview.gui` |
