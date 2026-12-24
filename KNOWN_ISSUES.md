# Known issues and test coverage

## v0.8.50 public alpha

The 60 automated checks I ran cover game files, simulated choices and interface previews. I also compared the unpacked release with the 1,990 files intended for distribution. A complete campaign and a long save-and-reload test with v0.8.50 are still outstanding.

- **At the founding.** Check that the right ruler meets the clerk, the title appears once and the succession stays intact.
- **At the bank.** Let a letter wait and reopen it in The Grand Ledger. Tell me if the next one arrives too soon or if the correspondence gets lost among the bank’s other business.
- **Under the mountain.** If the price of an AKT expedition looks wrong, include the idea you have, the listed fee and the amount that left your treasury.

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
