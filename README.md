# PoB Redux build corpus

[![Builds: 6,821](https://img.shields.io/badge/builds-6%2C821-2a2a30?style=flat-square)](manifest.json)
[![Snapshots: 15](https://img.shields.io/badge/snapshots-15-2a2a30?style=flat-square)](manifest.json)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-2a2a30?style=flat-square)](LICENSE)

6,821 Path of Building builds sampled from the Path of Exile 2 and Path of Exile 1 league ladders.
[PoB Redux](https://github.com/pobredux/pob-redux) tests its calculation engine and optimisers against these
characters.

Each build is a standard Path of Building XML file with its passive tree, skills and items, paired with the
stats Path of Building calculated for it. Account and character names are not included, and creator build
guides are left out.

## Contents

Click any snapshot for its summary (`analysis.md`), or read [`manifest.json`](manifest.json) for paths and
counts.

| Game | League | Snapshots | Builds | Usable |
|---|---|---|---:|---:|
| Path of Exile 2 | Conquerors of Wraeclast | [`hour-6`](poe2/conquerors-of-wraeclast/hour-6/analysis.md), [`hour-12`](poe2/conquerors-of-wraeclast/hour-12/analysis.md), [`hour-18`](poe2/conquerors-of-wraeclast/hour-18/analysis.md), [`day-1`](poe2/conquerors-of-wraeclast/day-1/analysis.md), [`day-2`](poe2/conquerors-of-wraeclast/day-2/analysis.md), [`day-3`](poe2/conquerors-of-wraeclast/day-3/analysis.md), [`2026-12-23`](poe2/conquerors-of-wraeclast/2026-12-23/analysis.md), [`2026-12-27`](poe2/conquerors-of-wraeclast/2026-12-27/analysis.md) | 4,384 | 4,231 |
| Path of Exile 2 | Forbidden Rites | [`day-1`](poe2/forbidden-rites/day-1/analysis.md), [`week-1`](poe2/forbidden-rites/week-1/analysis.md), [`2026-09-17`](poe2/forbidden-rites/2026-09-17/analysis.md) | 1,093 | 1,078 |
| Path of Exile 1 | Covens | [`day-1`](poe1/covens/day-1/analysis.md), [`day-2`](poe1/covens/day-2/analysis.md), [`2026-11-25`](poe1/covens/2026-11-25/analysis.md) | 1,008 | 996 |
| Path of Exile 1 | Allflame | [`2026-09-27`](poe1/allflame/2026-09-27/analysis.md) | 336 | 327 |

A snapshot holds the top ladder characters of every ascendancy at one moment in the league. Relative names
(`hour-6`, `day-1`, `week-1`) come from poe.ninja's time machine; dated names (`2026-12-23`) are live ladder
pulls started that day.

## Sampling

Each snapshot targets up to 8 Softcore, 4 Hardcore and 4 SSF characters per ascendancy, plus unascended base
classes where the ladder lists them. Every ascendancy uses the same cap, so build counts do not reflect
league-wide playrate.

Path of Exile 2 exports from poe.ninja omit campaign quest resistances and Spirit. Uncapped elemental
resistances or negative unreserved Spirit in `stats` come from that missing quest data, while the gear, skills
and tree match the character. Every `stats` block comes from running the XML through Path of Building
Community's engine via PoB Redux.

## Layout

```
manifest.json                 all snapshots, paths, build counts and league splits
poe2/                         Path of Exile 2
poe1/                         Path of Exile 1
  <league>/
    <snapshot>/
      builds/<id>.xml         Path of Building build file
      index.json              one entry per build
      analysis.md             typical stats, main skills and passives per ascendancy
```

Any file in `builds/` opens directly in Path of Building or PoB Redux.

## Using the dataset

Clone without full git history:

```sh
git clone --depth 1 https://github.com/pobredux/corpus-public.git
```

List every snapshot and its usable build count from `manifest.json` with [jq](https://jqlang.org):

```sh
jq -r '.snapshots[] | "\(.path)\t\(.usable)/\(.builds)"' manifest.json
```

A build is usable for testing when it has no `flags` and no `duplicateOf`. List the usable Lich builds from
one snapshot with their XML paths:

```sh
jq -r '.builds[] | select(.ascendancy == "Lich" and (.flags | length) == 0 and .duplicateOf == null)
  | "builds/\(.id).xml  level \(.level)  \(.mainSkill)"' poe2/conquerors-of-wraeclast/2026-12-23/index.json
```

## Format

`manifest.json` holds `totalBuilds`, `totalUsable` and a `snapshots` array. Each entry has `game`, `league`,
`snapshot`, `path`, `index`, `analysis`, `builds`, `usable` and `leagueTypes` (`SC`, `HC`, `SSF`).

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
| `stats` | Stats calculated by Path of Building (life, energy shield, resistances, DPS, effective HP, attributes) |
| `flags` | Why the build is not usable for testing: `no-dps`, `no-skills` or `empty-tree` |
| `duplicateOf` | `id` of an identical build in the same snapshot, or `null` |
| `nearDuplicateOf` | `id` of an almost identical build in the same snapshot, or `null` |

## Maintenance

This repository is an anonymised copy of the private test corpus used by PoB Redux, published as a courtesy
for other tool developers. Snapshots land when PoB Redux needs them, on no fixed schedule. Issues and pull
requests are not accepted; the format and contents stay tied to PoB Redux's own test corpus.

## License

Released under [CC BY 4.0](LICENSE). You may use, share and adapt this dataset for any purpose if you credit
it as:

> PoB Redux build corpus, https://github.com/pobredux/corpus-public
