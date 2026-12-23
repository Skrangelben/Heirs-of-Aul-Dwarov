# Compatibility & load order

**Heirs of Aul-Dwarov · v0.8.49 private alpha · EU4 1.37.5**

For your first campaign, create a fresh playset with **just these three mods**, in this order.

1. Anbennar-PublicFork
2. Dwarven Knowledge (AKT, version 1.6 in our test)
3. Heirs of Aul-Dwarov

We recommend starting a new campaign. [Installation guide](INSTALLATION.md). We tested the PublicFork build of Anbennar. Compatibility with other builds and existing campaigns is unverified.

## Why keep the playset small?

**Shared files.** Heirs uses its own versions of the top bar, province window, dwarven missions and several other systems. An extra mod can replace one of those files. A campaign may start normally and still have missing buttons or the wrong mission tree. Changing the load order only changes which version wins.

**Script flags.** EU4 scripts use named flags to remember things like a choice you made years ago. Our short test on a prepared early campaign recorded **30,175 distinct flag names**. Our measuring tool reads up to **32,768 entries**. The game's exact limit is unconfirmed, and the number of registered names can grow during play. We recommend leaving other gameplay mods off, even if they share no files with Heirs.

## What should I leave disabled?

| If you usually play with… | Why we recommend a separate playset |
|---|---|
| ACE, Hold of Amldihr, All Dwarven Missions Combined – Continued | All three supply different versions of the Amldihr mission file. |
| GUIbennar: Reborn, Magic on Topbar, Larger Government Modifiers Box | They replace parts of the interface Heirs uses. |
| The Asra Bank, Relics of Anbennar – Updated, Krakdhumvror Ice-Craft Magic | Heirs already adapts parts of these systems. The standalone versions also share files with Heirs. |
| Dwarven Monuments, Doge’s Goods & Buildings, Anbennar Racial Buildings, BEUA – Ideas | Their project, building or technology files overlap with ours. |
| BEUA – Ages | The shared files in the versions we compared were identical. Heirs already includes them. |
| Compatibility patches for other AKT combinations | Those patches target different playsets. Some edit the same interface and technology files again. |

These are file comparisons of the versions available to us. We have not playtested every combination. [See the complete comparison](FILE_OVERLAPS.md) for individual mods and file names.

**Music packs are optional.** We found no shared game file paths with Anbennar Flavour Music, Anbennar – Dwarven Music or Anbennar – Insyaa Music Pack. We left them off for the stability test. Other cosmetic mods can still change interface files.

## If something goes wrong

Please tell us your EU4 and mod versions, the full load order, the country and date, and what you clicked just before the problem. A screenshot helps with missing buttons. For a crash, keep a copy of the last working save. If possible, try the same steps in a fresh three-mod playset. Keep your original campaign and its playset intact.

**Known issue under investigation.** A v0.8.48 test session crashed while saving after *The Last Bar of Iron*. In a short v0.8.49 test we repeated the vote in a prepared campaign and successfully saved, reloaded and advanced into the next month. The original cause remains unknown. We have no evidence linking that crash to the flag count.
