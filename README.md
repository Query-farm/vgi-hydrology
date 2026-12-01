<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Delineate Upstream Catchments and Summarize Land Cover in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-hydrology/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-hydrology/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-hydrology/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-hydrology?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/hydrology/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-hydrology</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Upstream catchments and land-cover summaries for monitoring stations, from SQL.
`catchments(...)` delineates each station's upstream drainage polygon on a projected, metre
DEM, and `landcover(...)` returns categorical class counts, areas and coverage fractions inside
each polygon, so the results join straight to your existing tables. Demo datasets ship with the
worker. This is upstream drainage analysis, not flood inundation or hydraulic routing.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/hydrology/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'hydrology' AS hydrology (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-hydrology@v0.3.0 vgi-hydrology-worker'
);

-- Delineate the known synthetic valley
SELECT station_id, cell_count, area_m2
FROM hydrology.main.catchments(
  (
    SELECT * FROM (
      VALUES ('outlet', 500035.0, 4100005.0)
    ) AS gauges(station_id, x, y)
  )
)
ORDER BY station_id;

-- Dominant upstream land-cover class for four gauges on the synthetic
-- valley: the two single-cell side gauges are pure class 10 (west) and
-- class 20 (east), while the nested mid-valley gauge and the outlet are
-- both mostly class 20
WITH basins AS (
  SELECT station_id, area_m2, geometry_wkb
  FROM hydrology.main.catchments(
    (
      SELECT * FROM (
        VALUES ('west', 500015.0, 4100035.0),
          ('mid', 500035.0, 4100035.0),
          ('east', 500055.0, 4100035.0),
          ('outlet', 500035.0, 4100005.0)
      ) AS gauges(station_id, x, y)
    )
  )
  WHERE status = 'ok'
)
SELECT b.station_id, b.area_m2,
  arg_max(l.class_code, l.area_m2) AS dominant_class,
  max(l.fraction_of_valid) AS dominant_share
FROM basins AS b
JOIN hydrology.main.landcover(
  (SELECT station_id, geometry_wkb FROM basins)
) AS l
  ON l.station_id = b.station_id
GROUP BY b.station_id, b.area_m2
ORDER BY b.station_id;

-- Confirm the entire synthetic upstream area has classified land cover
SELECT sum(area_m2), min(coverage_fraction)
FROM hydrology.main.landcover(
  (
    SELECT station_id, geometry_wkb
    FROM hydrology.main.catchments(
      (
        SELECT * FROM (
          VALUES ('outlet', 500035.0, 4100005.0)
        ) AS gauges(station_id, x, y)
      )
    )
    WHERE status = 'ok'
  )
);
```

## Documentation

- **[Orchard: Delineate Upstream Catchments and Summarize Land Cover](https://query.farm/products/orchard/connectors/hydrology/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/hydrology/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
