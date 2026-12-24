# Install v0.8.50

**Target game version** · Europa Universalis IV 1.37.5 on Windows, single player. [What I’ve tested](KNOWN_ISSUES.md).

## 1. Prepare the two dependencies

Install [Anbennar-PublicFork](https://gitlab.com/anbennar/anbennar-eu4-dev) and [Ancient Knowledge & Technologies](https://steamcommunity.com/sharedfiles/filedetails/?id=2967823492) separately. My launcher lists the latter as **Dwarven Knowledge**, version 1.6. Use the same names to check the playset. I tested the GitLab build of Anbennar-PublicFork. The Steam edition and later updates are untested.

## 2. Copy the mod

1. Close EU4 and the launcher. Back up any existing Heirs installation and saves before replacing a version.
2. [Download Heirs_of_Aul_Dwarov-v0.8.50.zip](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/releases/download/v0.8.50/Heirs_of_Aul_Dwarov-v0.8.50.zip) (192 MB). Choose this named asset from the release. GitHub’s automatic source archives also contain documentation.
3. Extract the ZIP. You should see **both** the file `Heirs_of_Aul_Dwarov.mod` and the folder `Heirs_of_Aul_Dwarov`.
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

To check the new version, look for **Consult the Book of Trades** in Decisions. You can compare ideas and policies for free. The hold books appear through the story.

[A life under the mountain](UNDER_THE_MOUNTAIN.md) · [Compatibility](COMPATIBILITY.md) · [Known issues](KNOWN_ISSUES.md) · [Back to the project](README.md)
