# Known issues and test results

[Heirs of Aul-Dwarov](README.md) · **v0.8.53 early alpha** · [Installation](INSTALLATION.md) · [Compatibility](COMPATIBILITY.md)

**[Report a bug](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/issues/new?template=bug_report.yml)** · **[Suggest an improvement](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/issues/new?template=suggestion.yml)** · [Browse issues](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/issues)

## Things to watch for

| What you see | What to do |
| --- | --- |
| A crash while saving, especially after *The Last Bar of Iron* | Keep a copy of the last working save. Please report the date, last vote or action, time spent in the session and whether this was a manual save or an autosave. |
| Duran’s coronation hasn’t appeared | Close the Company Book and check any open events. Pause manually to read the ceremony. If it stays unanswered for 90 game days, the regular event takes over. Other founders use the regular event. |
| A mission is ready in another hold | When there’s a reward on your current tab, EU4’s own flag takes priority. Otherwise look for the [green pennant](presentation/images/mission-alert.jpg) beside the ordinary alerts. If both are missing, please include the mission name and selected tab. |
| An idea’s final benefit seems to be missing | Check the [conditions for that group](guide/ideas.md). Some effects apply in one province or on a later action. Please report any blank preview you still see. |
| A window extends past the screen | Include your resolution, UI scale and a screenshot. The smaller coronation layouts still need live testing. |

**Saving after the iron vote remains an open question.** A nearly six-hour session in v0.8.48 crashed while saving. A shorter repeat in v0.8.49 succeeded. I haven’t established the cause. Please keep separate saves before major votes.

## What I tested

In a fresh single-player campaign at 1920 × 1080, I used test shortcuts for the territory, cores and technology needed to reach the regular *Refound Amldihr* decision. Duran’s ceremony waited for the book to close. The same heir remained at court, the clerk’s question appeared once and Dwalra’s proposal could be declined. No second coronation appeared by 2 March 1445. I checked the saves before and after the ceremony. This run didn’t include a reload in EU4 or a full conquest.

In a separate test with a prepared save, I claimed *Secure the Pass* in Orlazam, saved and restarted EU4. The reward and the next mission alert both survived the reload. I also checked the ordinary alert taking priority and the layout of Erin’s letter. File checks covered 835 missions across 25 tabs, 36 final benefits and the event conditions. Longer campaigns, multiplayer, upgrades from older versions and other playsets remain unverified.

The game log included checksum warnings for custom interface files across the three mods, including the new ceremony. The window and its button worked in this run. Earlier tests also showed warnings about the heir dialogue and overlapping expedition missions.

## Where another campaign would help

- **Found Amldihr early.** Do Olin’s later entries still reach you in 1447, 1450 and 1457?
- **Try The Great Works.** Compare a working hold before and after tier II or III water reaches it at full pressure.
- **Watch the railway.** Did a story involving Er-Natvir arrive before you discovered the hold or restored a working section?
- **Try the bank or assembly.** Could you tell what you would owe before you agreed?

GitHub reports are public. Please remove personal information from screenshots and logs. A brief description is helpful even when you can’t reproduce the problem.

[What changed](CHANGELOG.md) · [Plans for the holds](guide/plans.md)
