# Processing Steps

How the road tiles in `data/overture-tiles/2026-12-16.0/road/` are made from Overture Maps data.
The differences for the previous version in `data/overture-tiles/road/` are listed at the end.

## Source

| Item | Value |
|---|---|
| Theme / type | transportation / segment |
| Release | `2026-12-16.0` |
| Downloaded (UTC) | 2026-12-23 23:49–23:52 |
| Bounding boxes | See below |
| Format | GeoParquet, downloaded with the `overturemaps` command-line tool 2.2.0 |

| Bounding box | Main area |
|---|---|
| 122.5–132.0°E, 23.5–30.0°N | Okinawa, Daito, Amami, Tokara |
| 128.0–129.0°E, 31.5–34.0°N | Western Goto, Danjo Islands |
| 129.0–131.0°E, 30.0–34.9°N | Western Kyushu, Tsushima, Iki |
| 131.0–146.0°E, 30.0–41.0°N | Eastern Kyushu to Honshu, Izu Islands |
| 139.0–146.0°E, 41.0–45.6°N | Northern tip of Aomori, Hokkaido |
| 141.0–142.5°E, 24.0–28.0°N | Ogasawara, Iwo Jima |

Overture keeps each release public for up to 60 days. After that, a release can no longer be downloaded from Overture.

## Steps

The GeoParquet files are read with DuckDB 2.0.1 and its `spatial` extension.

1. Select the rows that meet all of these conditions:
   - `subtype` is `road`
   - `names.primary` or the name of the first entry in `routes` is present
   - `class` is present and is not `footway`, `path`, `steps`, `pedestrian` or `unknown` (almost all `unknown` roads are under construction)
2. Remove the parts whose `road_flags` contain `is_under_construction` or `is_abandoned`. If only part of a road is removed, keep the longest remaining part. If nothing remains, leave the road out.
3. Set the road name to `names.primary`, or to the name of the first route if there is no primary name. Then:
   - If the name has no Japanese characters, use a Japanese name from `names.common`, `names.rules` or, when the number matches, `routes`. If there is none, keep the name.
   - If the name joins several names with `;`, keep one. For `motorway`, use the first name that contains `自動車道` or `高速`, or else the first name. For other roads, use the name with the number of a current national route in `routes`, then a name found in a prefectural route name, and otherwise the first name.
4. Set the route name to the first of these that exists:
   - the name of the first route whose name contains a national route number (`国道N号`)
   - `国道N号` made from the number of the first route whose network is `JP:national` and whose `ref` is a plain number
   - the name of the first route
5. Reorder the coordinates to latitude, longitude and round them to six decimal places. Lines are not simplified.
6. Find the 0.05-degree grid cells each road passes through and put the whole road in every one of those tiles. Roads are not cut at cell boundaries, and a road that extends beyond a bounding box is kept in full. A road in more than one bounding box is stored once per tile. Cells are found by sampling points along each line, so a cell that a road only clips at a corner may be missed.
7. Sort each tile by ID and write it as a JSON array, compressed with gzip level 9, to `{latIdx}_{lonIdx}.json.gz`, where `latIdx = floor(latitude / 0.05)` and `lonIdx = floor(longitude / 0.05)`.

## Fields

| Field | Content |
|---|---|
| `id` | Overture ID |
| `name` | Road name |
| `class` | Road class |
| `coords` | Array of `[latitude, longitude]` |
| `route` | Route name chosen in step 4. Present only when it differs from `name` |

All other source fields are left out.

## Result

| Item | Value |
|---|---:|
| Roads | 1,388,547 |
| Tiles | 16,310 |
| Entries in all tiles | 1,463,810 |
| Total size | 149,708,921 bytes |

A road can be in more than one tile, so there are more entries than roads.
`data/overture-tiles/2026-12-16.0/manifest.json` records the generation time, settings, counts and data sources. All roads come from OpenStreetMap (ODbL-1.0).

## Previous Version

The tiles in `data/overture-tiles/road/` were made with the same steps, except for the following.

| Item | Value |
|---|---|
| Release | `2026-04-15.0` |
| Downloaded (UTC) | 2026-04-29 09:04 |
| Bounding box | 129.0–146.0°E, 30.0–46.0°N |
| Tools | `overturemaps` 0.20.0, DuckDB 1.5.2 |
| Roads under construction, abandoned roads and `class` = `unknown` | Included |
| `name` | `names.primary` or the name of the first route, unchanged |
| `route` | Name of the first route |
| Roads / tiles / entries | 1,468,761 / 19,802 / 1,553,461 |
| Total size | 160,892,879 bytes |

`data/overture-tiles/manifest.json` records its generation time, settings and counts.
