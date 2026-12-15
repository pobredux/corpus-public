# PoB Redux build corpus

A dataset of 5,876 Path of Building builds from the Path of Exile 2 and Path of Exile 1 league ladders.
[PoB Redux](https://github.com/pobredux/pob-redux) uses it to test its calculations and optimisers against real
characters.

Each build is a Path of Building XML file with the character's passive tree, skills and items. An index lists
every build with the stats Path of Building calculated for it. Account and character names are not included.

## Contents

| Game | League | Snapshot | Builds | Usable |
|---|---|---|---:|---:|
| Path of Exile 2 | Conquerors of Wraeclast | `hour-6` | 565 | 543 |
| | | `hour-12` | 576 | 554 |
| | | `hour-18` | 576 | 556 |
| | | `day-1` | 576 | 546 |
| | | `day-2` | 584 | 550 |
| | | `day-3` | 562 | 553 |
| | Forbidden Rites | `day-1` | 357 | 357 |
| | | `week-1` | 368 | 359 |
| | | `2026-09-17` | 368 | 362 |
| Path of Exile 1 | Covens | `day-1` | 336 | 334 |
| | | `day-2` | 336 | 331 |
| | | `2026-11-25` | 336 | 331 |
| | Allflame | `2026-09-27` | 336 | 327 |
| **Total** | | | **5,876** | **5,703** |

Each snapshot holds the highest-ranked characters of every ascendancy at one point in a league: about half
Softcore, a quarter Hardcore and a quarter Solo Self-Found. A snapshot named `hour-6`, `day-1` or `week-1` was
taken that long after the league started. A snapshot named by a date was taken on that date. One character can
appear in more than one snapshot.

A build is usable when it has no `flags` and is not a duplicate.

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

For example, to list the usable Lich builds of one snapshot with [jq](https://jqlang.org):

```sh
jq -r '.builds[] | select(.ascendancy == "Lich" and (.flags | length) == 0 and .duplicateOf == null)
  | "\(.id)  level \(.level)  \(.mainSkill)"' poe2/conquerors-of-wraeclast/day-3/index.json
```

## License

The corpus is released under [CC BY 4.0](LICENSE). You may use, share and adapt it for any purpose if you credit
it as:

> PoB Redux build corpus, https://github.com/pobredux/corpus-public
