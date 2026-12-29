# Backlog

Deferred work and known bugs, not yet scheduled. Work that has a
[GitHub issue](https://github.com/open-renewables/barra2-dl/issues) is tracked there, not here: when an item gets an
issue, keep the detail in the issue and remove it from this file. Pick an item up by following the flow in
[README.md](README.md); remove it here when it ships. Known bugs are pinned by strict `xfail` tests, which will
fail loudly once the bug is fixed, so remove the `xfail` in the same change.

## Known bugs

None.

## Manual checks owed

- Windographer import of a nearest-node and an `average4` csv with the metadata header (RFC-007 acceptance). Follow
  [`testing/manual-checks.md`](testing/manual-checks.md) and record the result in its table. If Windographer doesn't
  read the location, time step or time zone, take it to RFC-006. Deferred from 0.9.0: the owner has imported csv files
  into Windographer successfully before, but the current header (24 lines, or 28 for `average4`) has not been tested.

## Deferred features (from existing `Todo` notes)

- Reuse a covering file for a `nearest_nodes` lookup of a nearby point (today each distinct point has its own pair of
  small files in `<cache>/nodes`).
- Download only new data using the existing time range, with a validity check for files
  downloaded in the last three months.

## Deferred features (from slice 2b)

- csv output for a boundary (one csv per used node, or the site mean only).
- Boundaries of several parts (`MultiPolygon`, several features): today refused, one site per part.
- Shapefile and KMZ boundaries, and polygons across the antimeridian.
- A node-inside-polygon filter, the alternative to the cell-overlap inclusion rule.
- Listing the nodes of a plain box `area` in the run summary. The GUI has no plain box, so nothing needs it (dropped with slice 5).

## Deferred features (from the GUI, slice 5 retired)

- Mast-list CSV import in the notebook GUI, for analysts who keep masts in a spreadsheet. A `project.toml` with one `[[site]]` per
  mast does the same today. Needs a decision on columns, header and whether a row makes a site or chosen nodes.
- An optional node layer in the GUI map: the BARRA2 grid nodes around a site or area plus a margin, from the server, never a stored
  file. Find nodes and the polygon preview already show the nodes a site plans to use. The internal fixed-field fetch takes a box,
  so the lookup can reuse it.

## Deferred features (from the RFC roadmap)

The detail is in the [roadmap](requirements/wind-engineering-roadmap-prd.md).

- Export to wind-engineering software: Windographer, WAsP `.tab`, openWind, WindPRO (RFC-006,
  [section 3.3](requirements/wind-engineering-roadmap-prd.md#33-export-to-wind-engineering-software)).
- Derived variables: air density, shear, veer and hub-height speed
  ([section 3.4](requirements/wind-engineering-roadmap-prd.md#34-derived-variables)).
- Data-quality and summary report
  ([section 3](requirements/wind-engineering-roadmap-prd.md#3-opportunities-ranked), item 9).

## Deferred refactoring

- One assembly of the Dataset layout in `merge.py`. Heights, period variables, wind and the weighted mean are each written
  twice: for pandas series (`nearest`, `average4`, `nodes`) and for xarray grids (`area`, polygon). Do it just before the first
  derived variable, which would otherwise be written twice too. No output should change, apart from the rule below.
  - First choose one rule for missing values, because the two differ. Where a used node has no value, the `average4` and
    `nodes` mean is missing, but the site mean of a boundary is taken over the remaining nodes without saying so. Suggested
    rule: the mean is missing, since a changing set of nodes can put false steps in a wind record. BARRA2 documents gaps at
    150 m and 200 m over high ground on AUS-11; a check of 36 nodes around Mt Kosciuszko for January 2023 found none.
  - Where every node is missing, the series route drops the time and the grid route keeps it as missing.

## Tooling and process (from the scratch-cookiecutter-uv template review)

- Ruff niceties from the template: `fix = true`, `format.preview`.
- Add the `pretty-format-json` pre-commit hook if JSON files are added.
