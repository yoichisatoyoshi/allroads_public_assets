# Processing Steps

How the road tiles in `data/overture-tiles/road/` are made from Overture Maps data.

## Source

| Item | Value |
|---|---|
| Theme / type | transportation / segment |
| Release | `2026-04-15.0` |
| Downloaded (UTC) | 2026-04-29 09:04 |
| Bounding box | 129.0–146.0°E, 30.0–46.0°N |
| Format | GeoParquet, downloaded with the `overturemaps` command-line tool 0.20.0 |

Overture keeps each release public for up to 60 days, so this release can no longer be downloaded from Overture.

## Steps

The GeoParquet file is read with DuckDB 1.5.2 and its `spatial` extension.

1. Select the rows that meet all of these conditions:
   - `subtype` is `road`
   - `names.primary` or the name of the first entry in `routes` is present
   - `class` is present and is not `footway`, `path`, `steps` or `pedestrian`
2. Set the road name to `names.primary`, or to the name of the first route if there is no primary name.
3. Reorder the coordinates to latitude, longitude and round them to six decimal places. Lines are not simplified.
4. Find the 0.05-degree grid cells each road passes through and put the whole road in every one of those tiles. Roads are not cut at cell boundaries, and a road that extends beyond the bounding box is kept in full. Cells are found by sampling points along each line, so a cell that a road only clips at a corner may be missed.
5. Sort each tile by ID and write it as a JSON array, compressed with gzip level 9, to `{latIdx}_{lonIdx}.json.gz`, where `latIdx = floor(latitude / 0.05)` and `lonIdx = floor(longitude / 0.05)`.

## Fields

| Field | Content |
|---|---|
| `id` | Overture ID |
| `name` | Road name |
| `class` | Road class |
| `coords` | Array of `[latitude, longitude]` |
| `route` | Name of the first route. Present only when it differs from `name` |

All other source fields are left out.

## Result

| Item | Value |
|---|---:|
| Roads | 1,468,761 |
| Tiles | 19,802 |
| Entries in all tiles | 1,553,461 |
| Total size | 160,892,879 bytes |

A road can be in more than one tile, so there are more entries than roads.
`data/overture-tiles/manifest.json` records the generation time, settings and counts.
