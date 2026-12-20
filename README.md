# Progression Resources

Unofficial tools for Progression, ProgressionLESS, and Genesis: offline research snapshots and a searchable Progression catalog, linked both ways. The catalog covers:

- [The Progression Modpack [1.6]](https://steamcommunity.com/workshop/filedetails/?id=3521297585) (1/3 Core)
- [The Progression Content (2/3)](https://steamcommunity.com/workshop/filedetails/?id=3521319712)
- [The Progression Cosmetics (3/3)](https://steamcommunity.com/sharedfiles/filedetails/?id=3637541646)

[Site patch notes](CHANGELOG.md)

**Steam snapshot date: 20 December 2026**

**Known packageIds: 1515 of 1577**

**Unique mods: 1577** — Core 731 · Content 491 · Cosmetics 355 (3 collection pages omitted from the item list)

This is an unofficial helper, not an official Progression site. Categories are inferred from titles and which collection an item sits in.

## This snapshot vs previous catalog

### Added (18)
- Van's Ogrok Xenotype — 3852093405
- HE-Ford Crown Victoria Police Interceptor '99 — 3273137819
- One Meal Per Tile — 3856171598
- Era Influenced Quest Rewards — 3857740303
- HE-Ford F350 Ambulance '90 — 3274067876
- Driveby — 3857557025
- Random Start (Fork) — 3852523584
- Startup Mod Manager — 3856951698
- Orca Shuttle — 3528001139
- Odyssey Patch Continued — 3857082745
- Warcasket Rework — 3852011963
- Non uno Pinata (don't drop items) — 1778821244
- [LFS] UI Rethemed - Research — 3856674104
- Anomaly Patch Continued — 3857082586
- Ogrok Facial Animation — 3855214731
- Odyssey Additions — 3844977589
- Seeba's Vaults Expanded — 3857525458
- Cherry Picker — 3857514251

### Removed (10)
- Cherry Picker — 3521312241
- Cherry picker scroll bars — 3781285156
- Mutator and Landmark Defs for Cherry Picker — 3773922864
- Research Icons — 3688553480
- Research Tab Colors — 3108740804
- Sleek Research Tab — 3752835712
- 1trickPwnyta's Anomaly Patch — 3242000764
- 1trickPwnyta's Odyssey Patch — 3578444636
- Dire Raids (Continued) — 3259909708
- Random Start — 3257028947

### Renamed (1)
- Sensible Factions → Sensible Factions (Legacy) — 3531306011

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
