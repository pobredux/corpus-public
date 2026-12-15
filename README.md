# PoB Redux build corpus

Path of Building builds of Path of Exile 2 and Path of Exile 1 ladder characters, used to test
[PoB Redux](https://github.com/pobredux/pob-redux). Account and character names are removed.

## Layout

```
<game>/<league>/<snapshot>/
  builds/<id>.xml   Path of Building build files
  index.json        one entry per build: class, ascendancy, level, league type, main skill and stats
  analysis.md       typical stats, main skills and passives per ascendancy
```

`<game>` is `poe2` or `poe1`. A snapshot is named by how far into the league it was taken (`hour-6`, `day-1`,
`week-1`) or by the date it was taken. One character can appear in several snapshots.

The stats in `index.json` come from Path of Building. `flags` marks builds that are not usable for testing, such
as `no-dps`. `duplicateOf` and `nearDuplicateOf` point to another build in the same snapshot.

## License

[CC BY 4.0](LICENSE). Use, share and change it freely. Credit it as
"PoB Redux build corpus (https://github.com/pobredux/corpus-public)".
