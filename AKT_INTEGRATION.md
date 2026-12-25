# Where Heirs meets AKT

**Heirs of Aul-Dwarov v0.8.52 · Early alpha** · [The campaign and the vision](UNDER_THE_MOUNTAIN.md) · [Installation](INSTALLATION.md) · [Full file comparison](guide/technical/akt-files.csv)

**AKT** handles hold exploration, the five schools and the railway controls. **Heirs** uses those systems in the campaign. You can shorten a survey through an idea group, trace a grain shortage to a closed line or ask the Asra Bank to finance a depot.

Thank you to **haito3200** for [Ancient Knowledge & Technologies](https://steamcommunity.com/sharedfiles/filedetails/?id=2967823492). These are three ways to try the two mods together. I’m still testing how they interact in longer campaigns.

I built this version against **Dwarven Knowledge 1.6** and the GitLab build of **Anbennar-PublicFork**. Load Heirs last. Everything I changed lives in Heirs. Leave the Workshop installation of AKT intact.

For a new campaign, pick the **Company of Duran Blueshield** in 1444. Open **Racial Heritage → Dwarves → Dwarven Hall** from AKT’s top bar. The company and the refounded Amldihr both have a dwarven primary culture. I expect the same hall to stay available through the change of government.

## Three things to try in a campaign

### 1. Work a railway from both ends

In Er-Natvir, open **Dwarven Hall → Dwarovar Wonders → Railway Control Center**. At Tier I, Amldihr can open **Freight & Supply**. The tab moves beside the level and construction status at Tier III. Select a line on the map, then cycle through the receiving holds. The two selections are independent.

Pick a working grain depot and trace its route to Orlazam. If a section closes, check the line report and use **Open Operations**. It should select the same line on AKT’s board. Reopen it if you can, then follow the line back. A working local station can still be cut off farther down the track.

| What to check | What I expect |
|---|---|
| Grain | One store per depot. The Night Payroll can protect one connected depot for an extra month. A siege draws grain immediately. |
| Water | One reserve at Hul-Jorkad. Pressure at the works and delivery to a particular hold are separate questions. The Royal Relief Service needs a working route. |
| Industry | The industrial timetable benefits holds reachable from Er-Natvir. A local station can retain its own benefits during a break in through traffic. |

[Railway effects](Heirs_of_Aul_Dwarov/common/scripted_effects/heirs_railway.txt) · [Freight reports](Heirs_of_Aul_Dwarov/common/scripted_effects/heirs_freight.txt) · [Granaries](Heirs_of_Aul_Dwarov/common/scripted_effects/heirs_granaries.txt) · [The Grand Ledger](Heirs_of_Aul_Dwarov/common/scripted_effects/heirs_ledger.txt)

### 2. Send a survey down an old shaft

Choose **Surveying the Deeps** in the diplomatic column. In AKT’s **Hold Exploration**, check the fee and the time before sending the company down.

| Milestone | What to look for |
|---|---|
| Third idea, *The Deep Survey* | Bring the full fee. You get 10% back after payment, rounded down to whole ducats and capped at 100. A fee of 25 returns 2. A fee of 200 returns 20. |
| Completed group, *A Second Reading* | New descents take 10% less time, rounded to whole days. A 20-day descent takes 18. The delay before the report arrives stays the same. |
| A paid survey with the group complete | +5% Mechanics experience for two years. A second survey renews the benefit. |

The distinction that matters to me is between **digging a new level** and **exploring a level**. This bonus speeds up the second job. It leaves the construction project and passive digging alone.

I checked 190 payment branches and 200 alternate descent timers in the files. I’d like to hear what you paid and how long your company actually spent below.

[Expedition effects](Heirs_of_Aul_Dwarov/common/scripted_effects/DA_Hold_Exploration_window_effects.txt) · [Displayed times](Heirs_of_Aul_Dwarov/customizable_localization/DA_Hold_Exploration_custom_loc.txt) · [Refund eligibility](Heirs_of_Aul_Dwarov/common/scripted_triggers/heirs_trades.txt) · [Descent eligibility](Heirs_of_Aul_Dwarov/common/scripted_triggers/heirs_mountain.txt)

### 3. Plan around an AKT school

**Medicine, Mechanics, Arcane Arts, Alchemy and Metallurgy** are five of the 36 available groups. Each has an incident in Heirs and a policy with every other group. The five school emblems are AKT’s artwork. Heirs includes smaller copies of the experience icons so that they fit the idea slots.

Try completing **Arcane Arts**, **Fortress Ideas** and **The Great Works**. These three policies show how a national benefit can work alongside something that depends on a particular hold.

| Policy | Groups | What to check |
|---|---|---|
| The Weightless Keystones | The Great Works + Arcane Arts | −5% construction cost and −25% state maintenance. |
| Runes Above the Lintel | Arcane Arts + Fortress Ideas | +5% Arcane Arts experience. A working AKT runic fort also gives +5% local garrison growth. |
| The Cistern Watch | The Great Works + Fortress Ideas | −5% fort maintenance nationally. Working holds with tier II or III aqueduct flow also gain +10% local garrison growth. |

[Download the offline planner](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/releases/download/v0.8.52/Ideas-v0.8.52.html) and click **Try a fortress plan** to see all three. The [group guide](BOOK_OF_TRADES.md) also lists final benefits that EU4 can leave blank in the selection screen. [Policy table](guide/Policies-v0.8.52.csv) · [Local conditions](Heirs_of_Aul_Dwarov/common/province_triggered_modifiers/heirs_mountain.txt) · [Heirs policies](Heirs_of_Aul_Dwarov/common/policies/heirs_trades.txt)

## Shared files in the versions I compared

I found **129 shared game file paths**. Of these, **102 were byte-for-byte identical** and **27 differed**. The [comparison table](guide/technical/akt-files.csv) gives both SHA-256 values for every shared path. It excludes descriptors, audio and the two mods’ unrelated files. These counts apply to the copies I compared, and may change with Workshop updates.

The links below open the versions shipped in Heirs. Some differences come from adapting other mods. A difference here does not establish a conflict or who wrote a particular line.

| Area | Files with different contents |
|---|---|
| Hold exploration and legendary encounters | [Exploration effects](Heirs_of_Aul_Dwarov/common/scripted_effects/DA_Hold_Exploration_window_effects.txt), [descent times](Heirs_of_Aul_Dwarov/customizable_localization/DA_Hold_Exploration_custom_loc.txt), [encounter results](Heirs_of_Aul_Dwarov/common/scripted_effects/DA_Legendary_Encounter_effects.txt) |
| Hold events | [Er-Natvir](Heirs_of_Aul_Dwarov/events/DA_Hold_Er_Natvir.txt), [Khugdihr](Heirs_of_Aul_Dwarov/events/DA_Hold_Khugdihr.txt) |
| Technology | [Administrative](Heirs_of_Aul_Dwarov/common/technologies/adm.txt), [diplomatic](Heirs_of_Aul_Dwarov/common/technologies/dip.txt), [military](Heirs_of_Aul_Dwarov/common/technologies/mil.txt) |
| Buildings, policies and modifiers | [Buildings](Heirs_of_Aul_Dwarov/common/buildings/00_buildings.txt), [ADM](Heirs_of_Aul_Dwarov/common/policies/DA_00_adm_policies.txt), [DIP](Heirs_of_Aul_Dwarov/common/policies/DA_00_dip_policies.txt) and [MIL policies](Heirs_of_Aul_Dwarov/common/policies/DA_00_mil_policies.txt), [static modifiers](Heirs_of_Aul_Dwarov/common/static_modifiers/zzzzzz_DA_static_modifiers.txt) |
| Ideas and icons | [AKT idea requirements](Heirs_of_Aul_Dwarov/common/scripted_triggers/DA_Idea_groups_triggers.txt) and the [five fitted experience icons](Heirs_of_Aul_Dwarov/gfx/interface/ideas_EU4) for Alchemy, Arcane Arts, Mechanics, Medicine and Metallurgy |
| Interface | [Province controls](Heirs_of_Aul_Dwarov/common/custom_gui/DA_provinceview.txt), [province window](Heirs_of_Aul_Dwarov/interface/provinceview.gui), [top bar](Heirs_of_Aul_Dwarov/interface/topbar.gui), [macro builder](Heirs_of_Aul_Dwarov/interface/macrobuildinterface.gui) |
| Backgrounds, map and English text | [Ideas](Heirs_of_Aul_Dwarov/gfx/interface/country_ideas_view_bg.dds), [province](Heirs_of_Aul_Dwarov/gfx/interface/provinceview_bg_new.dds), [map objects](Heirs_of_Aul_Dwarov/map/ambient_object.txt), [English overrides](Heirs_of_Aul_Dwarov/localisation/replace/DA_replace_l_english.yml) |

Matching paths are only one way for mods to interact. Missions, events and interface controls can also refer to the same names across different files. The [comparison with optional mods](guide/technical/FILE_OVERLAPS.md) is separate.

If you spot anything odd, a screenshot of the affected window, the in-game date and the step just before it happened would help me follow it up. [Send feedback](FEEDBACK.md).
