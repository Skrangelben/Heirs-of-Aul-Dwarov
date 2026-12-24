# Where Heirs meets AKT

**Heirs of Aul-Dwarov v0.8.50** · [The campaign and the vision](UNDER_THE_MOUNTAIN.md) · [Installation](INSTALLATION.md) · [Full file comparison](akt-files.csv)

Thank you, **haito3200**, for [Ancient Knowledge & Technologies](https://steamcommunity.com/sharedfiles/filedetails/?id=2967823492). When I first played with the railway I wanted to know where the trains were going and who was waiting at the other end. That question shaped the campaign.

I built this version against **Dwarven Knowledge 1.6** and the GitLab build of **Anbennar-PublicFork**. Load Heirs last. Everything I changed lives in Heirs. Leave the Workshop installation of AKT intact.

## Three places to try the integration

### 1. Work a railway from both ends

In Er-Natvir, open **Dwarven Hall → Dwarovar Wonders → Railway Control Center**. At Tier I, Amldihr can open **Freight & Supply**. The tab moves beside the level and construction status at Tier III. Select a line on the map, then cycle through the receiving holds. The two selections are independent.

Pick a working grain depot and trace its route to Orlazam. If a section closes, check the line report and use **Open Operations**. It should select the same line on AKT’s board. Reopen it if you can, then follow the line back. A working local station can still be cut off farther down the track.

| What to check | What I expect |
|---|---|
| Grain | One store per depot. The Night Payroll can protect one connected depot for an extra month. A siege draws grain immediately. |
| Water | One reserve at Hul-Jorkad. Pressure at the works and delivery to a particular hold are separate questions. The Royal Relief Service needs a working route. |
| Industry | The industrial timetable benefits holds reachable from Er-Natvir. A local station can retain its own benefits during a break in through traffic. |

[Railway effects](Heirs_of_Aul_Dwarov/common/scripted_effects/heirs_railway.txt) · [Freight reports](Heirs_of_Aul_Dwarov/common/scripted_effects/heirs_freight.txt) · [Granaries](Heirs_of_Aul_Dwarov/common/scripted_effects/heirs_granaries.txt) · [The Grand Ledger](Heirs_of_Aul_Dwarov/common/scripted_effects/heirs_ledger.txt)

### 2. Take Exploration into a hold

With the third Exploration idea, **Overseas Exploration**, a qualifying player receives **The Deep Survey** rebate on an AKT Hold Exploration payment. Bring the full amount. A 25-ducat charge returns 2, a 200-ducat charge returns 20. The refund is rounded down to whole ducats and capped at 100 per payment.

This is the new shared file in v0.8.50. The change follows the original charge in 190 places across 13 effects. Removing the rebate clauses in the build check reconstructed the original AKT 1.6 file byte for byte. If AKT changes that file, I need to compare it again before carrying the edits forward.

[Payment effects](Heirs_of_Aul_Dwarov/common/scripted_effects/DA_Hold_Exploration_window_effects.txt) · [Eligibility](Heirs_of_Aul_Dwarov/common/scripted_triggers/heirs_trades.txt)

### 3. Take an AKT idea group

Medicine, Mechanics, Arcane Arts, Alchemy and Metallurgy each have an extra benefit, an incident and a policy pairing in Heirs. For instance, **A Spare for Every Winch** gives −5% construction time with the third Mechanics idea while the Railway Control Center is operating. I’d particularly like to hear if a benefit survives the loss of the service it depends on.

[The Book of Trades](BOOK_OF_TRADES.md) · [Modifiers](Heirs_of_Aul_Dwarov/common/triggered_modifiers/heirs_trades.txt) · [Policies](Heirs_of_Aul_Dwarov/common/policies/heirs_trades.txt)

## Shared files in the versions I compared

I found **120 shared game file paths**. Of these, **102 were byte-for-byte identical** and **18 differed**. The [comparison table](akt-files.csv) gives both SHA-256 values for every shared path. It excludes descriptors, audio and the two mods’ unrelated files. These counts apply to the copies I compared, and may change with Workshop updates.

The links below open the versions shipped in Heirs. Some differences come from adapting other mods. A difference here does not establish a conflict or who wrote a particular line.

| Area | Files with different contents |
|---|---|
| Hold exploration and legendary encounters | [Exploration payments](Heirs_of_Aul_Dwarov/common/scripted_effects/DA_Hold_Exploration_window_effects.txt), [encounter results](Heirs_of_Aul_Dwarov/common/scripted_effects/DA_Legendary_Encounter_effects.txt) |
| Hold events | [Er-Natvir](Heirs_of_Aul_Dwarov/events/DA_Hold_Er_Natvir.txt), [Khugdihr](Heirs_of_Aul_Dwarov/events/DA_Hold_Khugdihr.txt) |
| Technology | [Administrative](Heirs_of_Aul_Dwarov/common/technologies/adm.txt), [diplomatic](Heirs_of_Aul_Dwarov/common/technologies/dip.txt), [military](Heirs_of_Aul_Dwarov/common/technologies/mil.txt) |
| Buildings, policies and modifiers | [Buildings](Heirs_of_Aul_Dwarov/common/buildings/00_buildings.txt), [policies](Heirs_of_Aul_Dwarov/common/policies/DA_00_adm_policies.txt), [static modifiers](Heirs_of_Aul_Dwarov/common/static_modifiers/zzzzzz_DA_static_modifiers.txt) |
| Interface | [Province controls](Heirs_of_Aul_Dwarov/common/custom_gui/DA_provinceview.txt), [province window](Heirs_of_Aul_Dwarov/interface/provinceview.gui), [top bar](Heirs_of_Aul_Dwarov/interface/topbar.gui), [macro builder](Heirs_of_Aul_Dwarov/interface/macrobuildinterface.gui) |
| Backgrounds, map and English text | [Ideas](Heirs_of_Aul_Dwarov/gfx/interface/country_ideas_view_bg.dds), [province](Heirs_of_Aul_Dwarov/gfx/interface/provinceview_bg_new.dds), [map objects](Heirs_of_Aul_Dwarov/map/ambient_object.txt), [English overrides](Heirs_of_Aul_Dwarov/localisation/replace/DA_replace_l_english.yml) |

Matching paths are only one way for mods to interact. Missions, events and interface controls can also refer to the same names across different files. The [comparison with optional mods](FILE_OVERLAPS.md) is separate.

If you spot anything odd, a screenshot of the affected window, the in-game date and the step just before it happened would help me follow it up. [Send feedback](FEEDBACK.md).
