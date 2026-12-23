# Known issues and test coverage

## Saving after The Last Bar of Iron

**Open · Could not reproduce in a short v0.8.49 test.** A v0.8.48 session crashed while saving after the iron vote. The session had been running for nearly six hours. The cause is unknown.

We repeated the vote in a prepared copy of an earlier campaign with 16 delegations and seven stones. The vote passed with 9 in favour, 2 against and 5 open. Military power fell from 488 to 468. The save contained the peacetime production bonus in Mithradhûm and tax relief in Verkal Kozenad and Hul-az-Krakazol.

Four manual saves, three reloads and two autosaves completed in one run. The decision and its local effects survived into June. The test used a different day in May and did not repeat the original console commands or the full length of that session. We have no evidence that the earlier crash was caused by the flag count.

If you encounter a crash, keep a separate copy of the last working save and note the steps that led to it. [Report a problem](FEEDBACK.md).

## Other areas to test

- **Supply and bank balance.** Longer campaigns are needed to judge grain shortages, repayment pressure and the value of the night payroll.
- **Window size.** Try the smaller Amlharaz view if the controls are difficult to reach. Include your resolution and UI scale when reporting layout problems.
- **Existing campaigns.** Older records may lack the names of affected holds. A new campaign is recommended.
- **Playsets.** Our test used three mods. See [Compatibility](COMPATIBILITY.md) for known file overlaps.
