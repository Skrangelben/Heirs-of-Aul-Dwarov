# Install v0.8.52

**Early alpha · Please start a new campaign.** Idea groups and policies changed between v0.8.50 and v0.8.52. To finish a v0.8.50 campaign, [keep the previous release](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/releases/tag/v0.8.50) and its original playset. I haven’t tested a conversion of existing saves.

**Target game version** · Europa Universalis IV 1.37.5 on Windows, single player. [What I’ve tested](KNOWN_ISSUES.md).

## 1. Prepare the two dependencies

Install [Anbennar-PublicFork](https://gitlab.com/anbennar/anbennar-eu4-dev) and [Ancient Knowledge & Technologies](https://steamcommunity.com/sharedfiles/filedetails/?id=2967823492) separately. My launcher lists the latter as **Dwarven Knowledge**, version 1.6. Use the same names to check the playset. I tested the GitLab build of Anbennar-PublicFork. The Steam edition and later updates are untested.

## 2. Copy the mod

1. Close EU4 and the launcher. Back up any existing Heirs installation and saves before replacing a version.
2. [Download Heirs_of_Aul_Dwarov-v0.8.52.zip](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/releases/download/v0.8.52/Heirs_of_Aul_Dwarov-v0.8.52.zip) (196 MB). Choose this named asset from the release. GitHub’s automatic source archives also contain documentation.
3. Move the old Heirs folder and its outer .mod file out of your active mod directory. Copying over an old folder can leave four retired scripts in play. Extract the ZIP. You should see **both** the file `Heirs_of_Aul_Dwarov.mod` and the folder `Heirs_of_Aul_Dwarov`.
4. Copy just those two items into the `mod` folder of your EU4 user directory. Keep their names unchanged. The resulting Windows layout should look like this.

```text
Documents/Paradox Interactive/Europa Universalis IV/mod/
├── Heirs_of_Aul_Dwarov.mod
└── Heirs_of_Aul_Dwarov/
    ├── descriptor.mod
    ├── common/
    ├── events/
    ├── gfx/
    └── …
```

The outer descriptor uses `path="mod/Heirs_of_Aul_Dwarov"`. If the launcher cannot find the mod, check for a second enclosing folder and make sure Windows has not added a hidden `.txt` extension.

## 3. Start a campaign

Use a fresh playset with **Anbennar-PublicFork → Dwarven Knowledge → Heirs of Aul-Dwarov**. Leave extra submods and compatibility patches disabled for this first run.

Start as the **Company of Duran Blueshield** in 1444. Close the country overview if it covers the book. Later you can open it again from **Decisions → Read Duran’s Company Book**.

At **ADM 4**, look for **Fortress Ideas** in the military column and **Surveying the Deeps** in the diplomatic column. The company should have ten groups in each column before choosing any. The comparison guide has moved out of Decisions. [Browse it on GitHub](BOOK_OF_TRADES.md) or [download the offline planner](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/releases/download/v0.8.52/Ideas-v0.8.52.html). The optional HTML and CSV files stay outside the mod folder.

**Optional integrity check** · The mod ZIP contains 2,022 files inside the mod folder and one portable .mod file beside it. Its SHA-256 digest is

`55da819074c3ddc7aebaa63bb777bc6510ecfb65357e61b93a072582a4ad6da8`

[A life under the mountain](UNDER_THE_MOUNTAIN.md) · [Compatibility](COMPATIBILITY.md) · [Known issues](KNOWN_ISSUES.md) · [Back to the project](README.md)
