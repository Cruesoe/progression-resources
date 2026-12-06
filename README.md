# Progression Resources

Unofficial tools for Progression, ProgressionLESS, and Genesis: offline research snapshots and a searchable Progression catalog, linked both ways. The catalog covers:

- [The Progression Modpack [1.6]](https://steamcommunity.com/workshop/filedetails/?id=3521297585) (1/3 Core)
- [The Progression Content (2/3)](https://steamcommunity.com/workshop/filedetails/?id=3521319712)
- [The Progression Cosmetics (3/3)](https://steamcommunity.com/sharedfiles/filedetails/?id=3637541646)

[Site patch notes](CHANGELOG.md)

**Steam snapshot date: 6 December 2026**

**Known packageIds: 1532 of 1555**

**Unique mods: 1555** — Core 730 · Content 476 · Cosmetics 349 (3 collection pages omitted from the item list)

This is an unofficial helper, not an official Progression site. Categories are inferred from titles and which collection an item sits in.

## This snapshot vs previous catalog

### Added (17)
- [LFS] UI Rethemed - Colonist Portrait — 3847790828
- Stash Search — 3843116764
- [TW1.7]工业风格 Industrialism Style — 3676411167
- [CF] VRE - Fungoid Better Head Parts — 3847678223
- [LFS] UI Rethemed - Info Card — 3843294270
- Actually Vanilla Music Expansion 2 — 3850654299
- [LFS] UI Rethemed - Inspector Tabs — 3825029855
- [LFS] UI Rethemed - Schedule — 3844746798
- Weathering — 3850358035
- [LFS] UI Rethemed - Loading Screen — 3850563963
- UI Rethemed Notifications - Music Manager Integration — 3844912151
- Morton's Styles Frigid — 3847022757
- Hatshots — 3848833161
- Warehouse Storage — 3519963835
- Cute Chicks and Hatchlings — 3849284863
- Titan Vehicles (Continued) — 3837999796
- Show Me Gif — 3847973873

### Removed (16)
- [LTO] Colony Groups — 2345493945
- Alternate Research Projects — 3332424173
- BetterInfoCard — 2890920739
- BetterInspectCard — 3538143191
- Bio Tab+ — 3781978940
- Chronos Pointer - Schedule Menu Enhancement — 3408065390
- Colonist Bar Dividers — 3749216803
- Colored Categories — 3323569935
- Modern Social Tab — 3740700588
- Nice Inventory Tab — 3609897594
- Sleek Work Schedule Tab — 3742689571
- Useful Marks in Colony Groups — 3720856279
- Medieval Overhaul ReGrowth 2 Patch [DEPRECATED] — 3648522175
- Oxygen Detector — 3587621326
- True RPG Inventory — 3744201621
- Work History — 3727287885

### Renamed (4)
- Don‘t Swim in Marsh → Dont Swim in Marsh — 3648932221
- Mid-Save-Saver Continued → Mid-saver Saver — 3261311100
- [CNEIO] More Reasonable Mortars → More Reasonable Mortars — 3586669021
- Sensible Factions (Faction distributor) → Sensible Factions — 3531306011

### Newly unavailable (2)
- Colony Epitaph — 3788718474
- TakeCover — 3749200746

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
