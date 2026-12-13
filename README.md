# Progression Resources

Unofficial tools for Progression, ProgressionLESS, and Genesis: offline research snapshots and a searchable Progression catalog, linked both ways. The catalog covers:

- [The Progression Modpack [1.6]](https://steamcommunity.com/workshop/filedetails/?id=3521297585) (1/3 Core)
- [The Progression Content (2/3)](https://steamcommunity.com/workshop/filedetails/?id=3521319712)
- [The Progression Cosmetics (3/3)](https://steamcommunity.com/sharedfiles/filedetails/?id=3637541646)

[Site patch notes](CHANGELOG.md)

**Steam snapshot date: 13 December 2026**

**Known packageIds: 1525 of 1569**

**Unique mods: 1569** — Core 731 · Content 484 · Cosmetics 354 (3 collection pages omitted from the item list)

This is an unofficial helper, not an official Progression site. Categories are inferred from titles and which collection an item sits in.

## This snapshot vs previous catalog

### Added (21)
- Z Search Menu Interaction — 3853282348
- Techwear — 3806038418
- Cornerstone Points in Scenario Editor — 3855264675
- Lean-To — 3853053398
- Vanilla Ranching Expanded - More Livestock Feratypes — 3850946049
- Vanilla Ranching Expanded — 3850550231
- Hozen Xenotype — 3822149552
- Vanilla Ranching Expanded - Corgis Herd — 3845093290
- [LFS] UI Rethemed - Plants — 3854696459
- Holsters - Hide When Washing (Dubs Bad Hygiene Patch) — 3852894179
- Small Authoritarian Shelf — 3852896023
- VFE Classical - Senator Portrait Fix — 3854071532
- Cybranian - Curse of Midas — 3541207216
- Pause other settlements simulation [Continued] — 3834741337
- Cybranian - Ideology Biomes — 3852869737
- Reminiscent Style Pack — 3818904844
- [LFS] UI Rethemed - Saves — 3853842975
- Cybranian - Anomaly Janus Mask — 3852312543
- Maker Record — 3850181130
- [LFS] UI Rethemed - Assign — 3852278467
- Hozen Facial Animation — 3822248591

### Removed (7)
- No Modlist on Loading — 3618480405
- RimSaves — 1713367505
- Nice Plants Menu — 3685058533
- Apparel Policy Builder — 3761873351
- Vanilla Factions Expanded - Classical - No Auto Research — 3757952859
- Pause other settlements simulation — 3526657761
- BorderCollies — 2261957667

### Renamed (4)
- Roo's Minotaur Xenotype Expanded (1.6) → Roo's Minotaur Xenotype Expanded (Continued) — 3550835154
- Against All Odds [v2.0] [1.6] → Against All Odds [1.7] — 3552336221
- 更好的开发者模式/BetterDevMode → [ZL]BetterDevMode — 3744475229
- [TW1.7]工业风格 Industrialism Style → [1.7]Industrialism Style — 3676411167

### Newly unavailable (0)
- None

## Open the site

- Live site (GitHub Pages): https://cruesoe.github.io/progression-resources/
- Or open `index.html` from this repo.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Home page |
| `catalog.html` | Searchable catalog, refreshed from Steam every Sunday |
| `research.html` | Research viewer for Progression, ProgressionLESS, and the published Genesis pack |
| `research/tree.json`, `research/summary.json` | Research tree data, rebuilt from the mods' files when the pack changes |
| `backup/progression_collections_categorized.xlsx` | Spreadsheet backup |
| `backup/progression_collections_categorized.txt` | Plain-text grouped list |
| `backup/progression_modpack_mods.txt` | Core pack numbered list |
| `backup/progression_packageids.csv` | Title / workshop ID / packageId table |

## Research editions

- **Progression:** the three published Progression collections.
- **ProgressionLESS:** those collections with published ProgressionLESS replacements; incompatible items declared by the replacements are excluded.
- **Genesis:** the published [Genesis Steam collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3798004429), not the current active game list or Genesis: Core development work.

The viewer reads RimWorld 1.7 XML and applies Research: Organized's offline layout, adapted to 24 projects per column. Runtime-generated research and unsupported custom patch operations may differ from the game. Unreadable collection items are reported in each edition; they are not silently treated as verified. Combined and tabbed layouts support search, mod highlighting, project links, and the optional coordinate grid.

Run `python .github/scripts/check_research.py` to check edition data, layout coordinates, and cross-page counts. The catalog refreshes weekly; research snapshots have a separate build date.

## Enable GitHub Pages (if the live URL 404s)

Repo **Settings → Pages → Build and deployment**

- Source: **Deploy from a branch**
- Branch: `main` / `/ (root)`

## Snapshot notes

- packageIds filled 2026-11-24
- Steam Web API snapshot 2026-11-24
- packageId from RimSort steamDB.json; existing overlay/catalog packageIds kept when RimSort has no row
- packageIds are supplemented from the synced mods' About.xml metadata.
- Research sources are synced from Steam Workshop. Unavailable downloads and unsupported operations remain explicit in the research metadata.
