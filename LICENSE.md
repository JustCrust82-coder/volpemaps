# Volpe Vision Offline Maps — Data Licence

This licence covers the offline map packages published for Volpe Vision: every
`<state>.volpemap` file (and its `.partNN` pieces), its `<state>.json` description, and
`catalog.json`, as distributed in the releases of this repository (`map-<state>` and `maps-catalog`).

It does **not** cover the Volpe Vision app or the map compiler source code, which are
licensed separately.

## What a package contains

Each package covers one U.S. state or district, generated automatically from OpenStreetMap
by the Volpe Map Compiler. No other data source is mixed in.

| File | What it is |
|---|---|
| `<state>-latest.osm.pbf` | The original OpenStreetMap extract, unmodified, as downloaded from Geofabrik |
| `<state>-latest.osm.pbf.roads.gz` | Drivable roads extracted from that extract |
| `<state>-latest.osm.pbf.graph.sqlite` | Road network, connections and turn restrictions used for routing |
| `<state>-latest.osm.pbf.addresses.sqlite` | Address and place search index |
| `manifest.tsv` | File list with sizes, timestamps and SHA-256 checksums |

A `.volpemap` is a standard ZIP file. Large states are published as `.partNN` pieces; join
them in order to get the `.volpemap`. Packages are rebuilt monthly from the latest data.

## Licence

The map packages are derived from OpenStreetMap data and are made available under the
**Open Data Commons Open Database License (ODbL) v1.0**:

- Summary: https://opendatacommons.org/licenses/odbl/
- Full legal text: https://opendatacommons.org/licenses/odbl/1-0/

As with OpenStreetMap, the individual contents of the database are made available under the
**Database Contents License (DbCL) v1.0**: https://opendatacommons.org/licenses/dbcl/1-0/

The ODbL legal text is the binding licence. The summary below is for convenience only and
does not replace it.

## Required attribution

> Map data © OpenStreetMap contributors, available under the Open Database License (ODbL).
> https://www.openstreetmap.org/copyright

Show this notice wherever the data is used or shown, including:

- in any app, website or device that displays maps, routes or addresses from these packages
  (for example, on the map or navigation screen, or in an About/Credits screen reachable from it);
- alongside any copy or redistribution of the packages;
- in print or other media without links, using the full URL above.

## You may

- **Share:** copy, distribute and use the packages, for any purpose, including commercially.
- **Create:** produce works from them, such as rendered maps, routes, screenshots and directions.
- **Adapt:** modify, transform and build upon them.

## As long as you

- **Attribute:** keep the notice above and make clear the data is available under the ODbL.
- **Share-alike:** if you publicly use or distribute a modified or derived version of these
  databases, you must offer it under the ODbL as well.
- **Keep it open:** if you distribute a version with technical restrictions (such as DRM),
  you must also make an unrestricted version available.

## Sources

- OpenStreetMap: © OpenStreetMap contributors — https://www.openstreetmap.org/copyright
- State extracts downloaded from Geofabrik GmbH — https://download.geofabrik.de/
- Each package's `<state>.json` records its build date and source file details.

## No warranty

The packages are provided **"as is", without warranty of any kind**, including accuracy,
completeness, or fitness for a particular purpose. Roads, turn restrictions, speed estimates
and addresses may be missing, outdated or wrong. They are **not** a certified navigation or
safety system: obey road signs, traffic laws and real-world conditions, and do not interact
with the app while driving.

## References

- OpenStreetMap copyright and license: https://www.openstreetmap.org/copyright
- OpenStreetMap Foundation attribution guideline: https://osmfoundation.org/wiki/Licence/Attribution_Guidelines
- OpenStreetMap Foundation licence and legal FAQ: https://osmfoundation.org/wiki/Licence_and_Legal_FAQ
- Open Database License 1.0, full text: https://opendatacommons.org/licenses/odbl/1-0/
- ODbL human-readable summary: https://opendatacommons.org/licenses/odbl/summary/
- Database Contents License 1.0: https://opendatacommons.org/licenses/dbcl/1-0/
- Geofabrik OpenStreetMap downloads: https://download.geofabrik.de/
- How the packages are built: `.github/workflows/build-maps.yml` in this repository

## Contact

Questions about these packages: open an issue in this repository.
