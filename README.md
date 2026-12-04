# Volpe Maps

Free offline road maps for the **Volpe Vision** app: one package per U.S. state, rebuilt every
month from the latest [OpenStreetMap](https://www.openstreetmap.org/) data.

**Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available
under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).**
See [LICENSE.md](LICENSE.md) for terms, attribution and references.

## Download

| What | Where |
|---|---|
| A state's map | [Releases](../../releases): `map-<state>`, e.g. `map-texas` → `texas.volpemap` |
| Index of all states | [`maps-catalog`](../../releases/tag/maps-catalog) release → `catalog.json` |

Each release also has `<state>.json` (size, build date, SHA-256 checksum) and `LICENSE-MAP-DATA.md`.

States larger than GitHub's 2 GiB file limit are split into `<state>.volpemap.part00`, `.part01`, …
Join them in order to get the `.volpemap`:

```sh
cat texas.volpemap.part* > texas.volpemap          # Linux / macOS
copy /b texas.volpemap.part00+texas.volpemap.part01 texas.volpemap   # Windows
```

## Install in the app

1. Download `<state>.volpemap` to your phone.
2. In Volpe Vision open **Routes / Navigation**, tap the map wrench, then **IMPORT VOLPEMAP PACKAGE** and pick the file.
3. The app checks every file's checksum and installs the map; it works fully offline afterwards.

## What's inside a package

A `.volpemap` is a ZIP file containing the original Geofabrik OpenStreetMap extract, the drivable
roads, a routing graph with turn restrictions, an address and place search index, and a
checksummed manifest. Details: [LICENSE.md](LICENSE.md#what-a-package-contains).

## How the maps are built

[`.github/workflows/build-maps.yml`](.github/workflows/build-maps.yml) runs monthly and on demand
(**Actions → Build offline maps → Run workflow**, optionally naming states like `texas,oklahoma`). For each state it:

1. downloads `<state>-latest.osm.pbf` from [Geofabrik](https://download.geofabrik.de/) and verifies its MD5;
2. builds roads, the routing graph with turn restrictions, and the address index with the Volpe Map Compiler;
3. runs an address search and a test route (from [`regions.txt`](regions.txt));
4. packages the map, re-checks it with the app's own installer code, and publishes it here.

To add a state, add its slug to [`regions.txt`](regions.txt).

## Not for safety-critical navigation

OpenStreetMap is built by volunteers and may be incomplete or out of date. Routes and addresses
can be wrong. Obey road signs and traffic laws, and don't operate the app while driving.
