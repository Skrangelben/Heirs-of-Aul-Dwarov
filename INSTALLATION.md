# Install v0.8.49

**Tested game version** · Europa Universalis IV 1.37.5 on Windows, single player.

## 1. Prepare the two dependencies

Install [Anbennar-PublicFork](https://gitlab.com/anbennar/anbennar-eu4-dev) and [Ancient Knowledge & Technologies](https://steamcommunity.com/sharedfiles/filedetails/?id=2967823492) separately. My launcher lists the latter as **Dwarven Knowledge**, version 1.6. Use the same names to check the playset. I tested the GitLab build of Anbennar-PublicFork. The Steam edition and later updates are untested.

## 2. Copy the mod

1. Close EU4 and the launcher. Back up any existing Heirs installation and saves before replacing a version.
2. [Download the v0.8.49 archive](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/archive/refs/tags/v0.8.49.zip). The notes inside the ZIP predate the public playtest. You can ignore any mention of an invitation.
3. Extract the archive. Open the enclosing folder until you see **both** `Heirs_of_Aul_Dwarov.mod` and `Heirs_of_Aul_Dwarov`.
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

[Compatibility](COMPATIBILITY.md) · [Known issues](KNOWN_ISSUES.md) · [Back to the campaign](README.md)
