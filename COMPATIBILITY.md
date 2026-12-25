# Compatibility & load order

**Heirs of Aul-Dwarov · v0.8.53 early alpha · EU4 1.37.5**

For your first campaign, create a fresh playset with **just these three mods**, in this order.

1. [Anbennar-PublicFork](https://gitlab.com/anbennar/anbennar-eu4-dev)
2. [Ancient Knowledge & Technologies](https://steamcommunity.com/sharedfiles/filedetails/?id=2967823492) (Dwarven Knowledge 1.6 in my launcher)
3. Heirs of Aul-Dwarov

Please [start a fresh campaign](INSTALLATION.md). Keep [v0.8.52](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/releases/tag/v0.8.52) or [the matching earlier version](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/releases) for an ongoing save. Campaigns started before v0.8.53 may lack the records that drive later events. I used the GitLab build of Anbennar-PublicFork. I haven’t verified the Steam edition or multiplayer.

I compared the Heirs files with AKT 1.6 again for this release. The 129 shared paths include exploration timing, all three policy files, idea requirements and the five resized experience icons. [See the integration guide and all shared AKT files](AKT_INTEGRATION.md).

## Why keep the playset small?

**Shared files.** Heirs uses its own versions of the top bar, province window, dwarven missions and several other systems. An extra mod can replace one of those files. A campaign may start normally and still have missing buttons or the wrong mission tree. Changing the load order only changes which version wins.

**Script flags.** EU4 scripts use named flags to remember things like a choice you made years ago. In my v0.8.49 test with the three mods above, all four readings of a prepared campaign on 4 May 1445 showed **30,175 distinct flag names**. My measuring tool reads up to **32,768 entries**. The game's exact limit is unconfirmed, and the number of registered names can grow during play. I recommend leaving other gameplay mods off, even if they share no files with Heirs.

## What should I leave disabled?

| If you usually play with… | Why I recommend a separate playset |
|---|---|
| ACE, Hold of Amldihr, All Dwarven Missions Combined – Continued | All three supply different versions of the Amldihr mission file. |
| GUIbennar: Reborn, Magic on Topbar, Larger Government Modifiers Box | They replace parts of the interface Heirs uses. |
| The Asra Bank, Relics of Anbennar – Updated, Krakdhumvror Ice-Craft Magic | Heirs already adapts parts of these systems. The standalone versions also share files with Heirs. |
| Dwarven Monuments, Doge’s Goods & Buildings, Anbennar Racial Buildings, BEUA – Ideas | Their project, building or technology files overlap with those in Heirs. |
| BEUA – Ages | Heirs includes the age files and adapts one Age of Monsters condition for Surveying the Deeps. |
| Compatibility patches for other AKT combinations | Those patches target different playsets. Some edit the same interface and technology files again. |

I compared the files in the versions available to me. I haven’t playtested every combination. [See the complete comparison](guide/technical/FILE_OVERLAPS.md) for individual mods and file names.

**Music packs are optional.** I found no shared game file paths with Anbennar Flavour Music, Anbennar – Dwarven Music or Anbennar – Insyaa Music Pack. I left them off for the stability test. Other cosmetic mods can still change interface files.

[Known issues and test results](KNOWN_ISSUES.md) · [Player guide](guide/README.md)

**[Report a bug](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/issues/new?template=bug_report.yml)** · **[Suggest an improvement](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/issues/new?template=suggestion.yml)** · [Browse issues](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/issues)
