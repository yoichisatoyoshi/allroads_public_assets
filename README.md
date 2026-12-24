# allroads_public_assets

Processed road data used by the AllRoads iOS app, served through GitHub Pages.

## Included Data

| Path | Content | Source | License |
|---|---|---|---|
| `data/overture-tiles/2026-12-16.0/road/` | Road tiles (road name, class, geometry), current version | Overture Maps Transportation, derived from OpenStreetMap | [ODbL 1.0](LICENSES/ODbL-1.0.txt) |
| `data/overture-tiles/2026-12-16.0/manifest.json` | Generation settings and counts, current version | — | — |
| `data/overture-tiles/road/` | Road tiles, previous version (release `2026-04-15.0`) | Same as above | [ODbL 1.0](LICENSES/ODbL-1.0.txt) |
| `data/overture-tiles/manifest.json` | Generation settings and counts, previous version | — | — |

## Attribution and License

© OpenStreetMap contributors, Overture Maps Foundation

All roads in the tiles come from OpenStreetMap, whose data is available under the Open Database License (ODbL) 1.0:
https://www.openstreetmap.org/copyright

The road tiles are a derivative database of that data and are made available under the same license, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
If you use or redistribute them, follow the ODbL, including its attribution and share-alike terms.

See [NOTICE](NOTICE) for the full notices.

## Data Version

| Item | Current | Previous |
|---|---|---|
| Path | `data/overture-tiles/2026-12-16.0/` | `data/overture-tiles/road/` |
| Overture Maps release | `2026-12-16.0` | `2026-04-15.0` |
| Source data downloaded (UTC) | 2026-12-23 | 2026-04-29 |
| Tiles generated | 2026-12-24T00:51:48Z | 2026-04-29T09:33:49Z |
| Requested area | Six rectangles covering Japan (see [processing.md](processing.md)) | 129–146°E, 30–46°N |

Each version has its own folder, and the tiles in a published folder are not replaced.
The current version covers Japan, including Okinawa, Amami, Goto and Ogasawara. The previous version leaves out those islands and includes parts of neighboring countries.
The data is a snapshot and may differ from current roads.

## Access

The base URL is `https://yoichisatoyoshi.github.io/allroads_public_assets/`, followed by a file path in this repository.
To get the whole database free of charge, clone this repository.

Tiles use a 0.05-degree grid and are named `{latIdx}_{lonIdx}.json.gz`, where `latIdx = floor(latitude / 0.05)` and `lonIdx = floor(longitude / 0.05)`.
Each file is a gzip-compressed JSON array. Grid cells without data have no file.

```sh
curl -L https://yoichisatoyoshi.github.io/allroads_public_assets/data/overture-tiles/2026-12-16.0/road/713_2795.json.gz | gunzip
```

See [processing.md](processing.md) for the fields and the processing steps.

## Disclaimer

The data is provided as is, without any warranty of accuracy or completeness.
This repository and the app are not endorsed by OpenStreetMap or the Overture Maps Foundation.
