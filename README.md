# PoB Redux build corpus

A dataset of 6,324 Path of Building builds from the Path of Exile 2 and Path of Exile 1 league ladders.
[PoB Redux](https://github.com/pobredux/pob-redux) uses it to test its calculations and optimisers against real
characters.

Each build is a Path of Building XML file with the character's passive tree, skills and items. An index lists
every build with the stats Path of Building calculated for it. Account and character names are not included.

## Contents

| Game | League | Snapshots | Builds |
|---|---|---|---:|
| Path of Exile 2 | Conquerors of Wraeclast | `hour-6`, `hour-12`, `hour-18`, `day-1`, `day-2`, `day-3`, `2026-12-23` | 3,887 |
| Path of Exile 2 | Forbidden Rites | `day-1`, `week-1`, `2026-09-17` | 1,093 |
| Path of Exile 1 | Covens | `day-1`, `day-2`, `2026-11-25` | 1,008 |
| Path of Exile 1 | Allflame | `2026-09-27` | 336 |

A snapshot holds the top ladder characters of every ascendancy at one moment in the league. Its name says when it
was taken: `day-1` means one day after the league started, and `2026-09-17` means on that date.

## Layout

```
poe2/                         Path of Exile 2
poe1/                         Path of Exile 1
  <league>/
    <snapshot>/
      builds/<id>.xml         Path of Building build file
      index.json              one entry per build
      analysis.md             typical stats, main skills and passives per ascendancy
```

Each file in `builds/` is a standard Path of Building build file, in the same format that Path of Building saves.

## Index format

`index.json` holds the snapshot's `game`, `league` and `snapshot`, and a `builds` array with one entry per build:

| Field | Description |
|---|---|
| `id` | Build file name in `builds/`, without `.xml` |
| `className` | Base class |
| `ascendancy` | Ascendancy class, or `None` for a character that has not ascended |
| `level` | Character level |
| `leagueType` | `SC` (Softcore), `HC` (Hardcore) or `SSF` (Solo Self-Found) |
| `mainSkill` | Main skill selected in Path of Building |
| `minion` | `true` when minion DPS is higher than the character's own DPS |
| `gear` | `full` when rare items have their mods, `bases` when rare items have only their base type, `none` when only flasks or charms are equipped |
| `pointsSpent` | Passive points allocated |
| `stats` | Stats calculated by Path of Building, such as life, energy shield, resistances, DPS and effective HP |
| `flags` | Why the build is not usable for testing: `no-dps`, `no-skills` or `empty-tree` |
| `duplicateOf` | `id` of an identical build in the same snapshot, or `null` |
| `nearDuplicateOf` | `id` of an almost identical build in the same snapshot, or `null` |

A build is usable for testing when it has no `flags` and no `duplicateOf`. For example, to list the usable Lich
builds of one snapshot with [jq](https://jqlang.org):

```sh
jq -r '.builds[] | select(.ascendancy == "Lich" and (.flags | length) == 0 and .duplicateOf == null)
  | "\(.id)  level \(.level)  \(.mainSkill)"' poe2/conquerors-of-wraeclast/day-3/index.json
```

## License

The corpus is released under [CC BY 4.0](LICENSE). You may use, share and adapt it for any purpose if you credit
it as:

> PoB Redux build corpus, https://github.com/pobredux/corpus-public
