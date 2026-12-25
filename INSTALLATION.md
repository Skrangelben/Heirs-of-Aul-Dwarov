# Install Heirs of Aul-Dwarov v0.8.53

[Home](README.md) · [Compatibility](COMPATIBILITY.md) · [Known issues](KNOWN_ISSUES.md) · [Report a bug](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/issues/new?template=bug_report.yml)

**Early alpha for new campaigns.** I tested EU4 1.37.5 on Windows in single player. To continue a campaign, keep its original playset and [matching release](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/releases).

## 1. Get the three mods

| Load order | Where to get it | What to look for |
| --- | --- | --- |
| 1 | [Anbennar-PublicFork](https://gitlab.com/anbennar/anbennar-eu4-dev) | I used the GitLab build. Compatibility with the Steam edition is unverified. |
| 2 | [Ancient Knowledge & Technologies](https://steamcommunity.com/sharedfiles/filedetails/?id=2967823492) | Listed as **Dwarven Knowledge** in my launcher, version 1.6. |
| 3 | **[Heirs_of_Aul_Dwarov-v0.8.53.zip](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/releases/download/v0.8.53/Heirs_of_Aul_Dwarov-v0.8.53.zip)** | The playable ZIP is about 219 MB. The guides and GitHub’s source archives are separate downloads. |

## 2. Install Heirs

1. Close EU4 and the launcher. Back up your saves. If you have an earlier copy of Heirs, move its folder and matching `.mod` file out of your active mod directory together.
2. Extract the named ZIP above. Copy the folder and the outer `.mod` file directly into your EU4 user mod directory. Keep both names unchanged.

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

If the launcher can’t find Heirs, look for a second enclosing folder or a hidden `.txt` extension. The outer descriptor should contain `path="mod/Heirs_of_Aul_Dwarov"`.

## 3. Start with Duran

Create a fresh playset with only the three mods above in that order. Choose **Company of Duran Blueshield** in **1444**. Close the country overview if it covers the Company Book. You can reopen it from **National Decisions → Read Duran’s Company Book**.

The first spread is *Under the mountain*. At ADM 4, look for *Fortress Ideas* and *Surveying the Deeps*. If you refound Amldihr as Duran, put the book down to see the coronation. Pause the game while you read.

The [planner and event book](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/releases/download/v0.8.53/Ideas-v0.8.53.html) and [illustrated tour](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/releases/download/v0.8.53/Tour-v0.8.53.html) are optional. Open each downloaded HTML file in a browser. Keep them outside your mod folder.

<details>
<summary>Check the ZIP contents and SHA-256</summary>

The ZIP contains 2,115 files inside the mod folder plus the outer launcher file.

`e4ebcdc6b31e05821998ff51986342fb4dfd432c67770d04fb947b858895a540`

</details>

[All guides](guide/README.md) · [Suggest an improvement](https://github.com/Skrangelben/Heirs-of-Aul-Dwarov/issues/new?template=suggestion.yml)
