# Known issues and test coverage

## v0.8.52 early alpha

I’ve started a fresh campaign with Duran in v0.8.52. Much of the new content still needs playtesting, including balance, longer sessions and save stability. Keep separate saves before founding Amldihr and before major votes.

### What I’ve seen

- **Ready missions on other tabs.** The flag tracks your selected tree. If you have taken another hold, check its tab even when there’s no flag. For instance, *Secure the Pass* can be ready in Orlazam while you’re looking at Amldihr.
- **Mission conditions.** Some tooltips list both the original and the dwarven names for an idea group. In those cases the two names are alternatives. A few Orlazam requirements still show internal names.
- **Dwarven Industry.** *The Last Wagon* can appear before you know Er-Natvir or have a working railway. Several events can show a line beginning with `Set ha88_book_industry` in place of part of the story. You don’t need to enter a command.
- **The question mark in the building grid.** This is meant to explain the grid. If it asks you to construct a building, choose *Cancel*.

- **Missing final benefit in the idea picker.** Some groups show an empty *When fully unlocked* box. I found 15 groups with separate completion rules. [Check the intended effects](BOOK_OF_TRADES.md). For example, *The Great Works* needs a working hold with tier II or III aqueduct flow for its local production benefit. I’m still checking the effects in play.
- **Choosing a captain.** An early *Heir needed in Company of Duran Blueshield* asking who follows Captain Duran is an ordinary Anbennar event. In an earlier test, a second event for a *High Priest* replaced an heir at Amldihr’s founding. I changed the transition in v0.8.52. Please tell me if a second appointment still occurs.
- **Seven policies survived a save and reload in v0.8.51.** That was a short test of the previous build. It covered a few pairs and one oath. The revised icons, founding and marriage offer need more time in v0.8.52.

### What I checked in the files

I compared the 2,022 mod files and the outer launcher file with the release ZIP. I checked all 36 groups, their incidents, 630 policy pairs per oath, 190 AKT payment branches and 200 descent timers. I also checked the planner at seven screen widths. These checks cover the files and planner. The game may still behave differently.

### Where feedback helps most

- **At the founding.** Does your existing heir keep their place? An eligible founder may get a separate offer from House Amldihrus about 90 days later. Refusing should carry no penalty.
- **At the bank.** Let a letter wait and reopen it in The Grand Ledger. Tell me if the next one arrives too soon or if the correspondence gets lost among the bank’s other business.
- **Under the mountain.** If the price or duration of an AKT expedition looks wrong, include the idea you have, the stated fee, the actual payment and the time until the company returned.

## Saving after The Last Bar of Iron

**Open · Could not reproduce in a short v0.8.49 test.** A v0.8.48 session crashed while saving after the iron vote. The session had been running for nearly six hours. The cause is unknown.

I repeated the vote in a prepared copy of an earlier campaign with 16 delegations and seven stones. The vote passed with 9 in favour, 2 against and 5 open. Military power fell from 488 to 468. The save contained the peacetime production bonus in Mithradhûm and tax relief in Verkal Kozenad and Hul-az-Krakazol.

Four manual saves, three reloads and two autosaves completed in one run. The decision and its local effects survived into June. The test used a different day in May and did not repeat the original console commands or the full length of that session. I found no evidence linking the earlier crash to the flag count.

If you encounter a crash, keep a separate copy of the last working save and note the steps that led to it. [Report a problem](FEEDBACK.md).

## Other areas to test

- **Supply and bank balance.** Longer campaigns are needed to judge grain shortages, repayment pressure and the value of the night payroll.
- **Window size.** Try the smaller Amlharaz view if the controls are difficult to reach. Include your resolution and UI scale when reporting layout problems.
- **Existing campaigns.** Older records may lack the names of affected holds. A new campaign is recommended.
- **Playsets.** I tested with three mods. See [Compatibility](COMPATIBILITY.md) for known file overlaps.
