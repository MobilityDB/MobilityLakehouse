# The planar benchmark

The experiments of the lakehouse paper run on the AIS reports the Danish Maritime Authority (DMA)
publishes, one archive per day. The scripts here take a period of those archives to the L0 base
layer of TemporalParquet trips in EPSG:25832 and to the eleven layouts the paper compares, check
every layout before a figure is read from it, and answer and time the paper's ten queries on each.

## The data

The data are DMA's and are not redistributed with this repository. They are published at
<http://aisdata.ais.dk/> as `aisdk-YYYY-MM-DD.zip`, one CSV per day. The paper measures January
2026, the 31 archives `aisdk-2026-01-01.zip` to `aisdk-2026-01-31.zip`, 17.33 GB in all; one week
of it, 2026-01-15 to 2026-01-21, is 4.15 GB. `ingest/fetch_dma.sh` downloads a period onto the
machine that runs the benchmark, into the repository's `data/` directory, which git ignores:

```bash
benchmark/ingest/fetch_dma.sh 2026-01-01 2026-01-31           # the month
benchmark/ingest/fetch_dma.sh 2026-01-15 2026-01-21 --check   # the size of a week, nothing downloaded
```

A download is renamed into place only once it is complete, and a day already downloaded or already
in the raw zone is skipped, so an interrupted download resumes where it stopped.

## Requirements

- A DuckDB shell carrying the MobilityDuck extension, built from
  <https://github.com/MobilityDB/MobilityDuck>, named by `DUCKDB_ENGINE` or by a local file
  `planar/engine.path` holding its path (git ignores it). MobilityDuck loads the extensions `icu` and
  `spatial` when the shell starts, before any statement runs, so they are installed once for the
  shell's DuckDB version: `benchmark/planar/duckdb.sh -c "INSTALL icu; INSTALL spatial;"`.
  The catalog extensions `httpfs`, `iceberg` and `ducklake` are installed by the scripts that load
  them.
- `bash`, `curl`, `unzip`, `python3` with matplotlib, which draws the figures, and GNU `time` at
  `/usr/bin/time`, which the query harness reads each engine's peak memory from.
- For the catalogs, Docker Compose, which runs MinIO and the Iceberg REST catalog
  (`planar/iceberg/docker-compose.yml`), and the Python packages of `planar/requirements.txt`.
  The first start builds MinIO from the source of its release of 7 September 2025
  (`planar/iceberg/Dockerfile.minio`), since MinIO publishes no image of its community edition:

  ```bash
  python3 -m venv .venv && .venv/bin/pip install -r benchmark/planar/requirements.txt
  export PYTHON=$PWD/.venv/bin/python
  ```
- For the answers of MobilityDB, a PostgreSQL server carrying MobilityDB, PostGIS and
  [pg_parquet](https://github.com/CrunchyData/pg_parquet), `psql`, and a role that may read the
  server's files, named by the usual `PGHOST`, `PGPORT`, `PGDATABASE` and `PGUSER`.
- For the answers of MobilitySpark, a JDK 21, Maven, and a
  [MobilitySpark](https://github.com/MobilityDB/MobilitySpark) checkout built by its
  `tools/refresh-from-master.sh`, which builds MEOS, JMEOS and MobilitySpark from MobilityDB master,
  named by `MOBILITYSPARK`:

  ```bash
  git clone https://github.com/MobilityDB/MobilitySpark.git && MobilitySpark/tools/refresh-from-master.sh
  export MOBILITYSPARK=$PWD/MobilitySpark
  ```
- For the cell-cover soundness, a MEOS install built with H3 from MobilityDB master, whose
  `geoToH3IndexSet` answers the exact cover of a geometry, the cells holding a point of it,
  named by `MEOS_PREFIX`, and the H3 static archive that MEOS build links (`H3_INCLUDE_DIR`,
  `H3_LIBRARY`, by default `/usr/local/include/h3` and `/usr/local/lib/libh3.a`).
  `planar/cellcover/build.sh` links the harness against both:

  ```bash
  cmake -S MobilityDB -B build-meos -DMEOS=ON -DALL=ON -DH3=ON -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$HOME/meos
  cmake --build build-meos -j && cmake --install build-meos
  export MEOS_PREFIX=$HOME/meos
  ```
- Disk: for the month, 17.3 GB of archives, 11 GB of raw zone, and in the run directory 9.0 GB of
  vessel buckets, 9.2 GB of clean points, 8.0 GB of segments, 3.3 GB of L0, 23.0 GB of daily
  layouts and 12.6 GB of compact layouts.

## Reproducing

```bash
benchmark/reproduce.sh 2026-01-01 2026-01-31
```

runs, for the days given, both included, the raw zone of every day not yet in it
(`ingest/raw_zone.sh`), the cleaning, segmentation and L0 (`planar/run_clean.sh`), the layouts
(`planar/40_order_layouts.sh`, `planar/41_part_layouts.sh`, `planar/42_compact_layouts.sh`) and
their checks (`planar/92_check_layouts.sh`), the sensitivity of the spatial layouts to their
region cell (`planar/54_cell_sensitivity.sql`), the table of the cleaned segments by type
(`planar/73_segment_table.sql`), the vessels each layout answers each window with against L0's
(`planar/51_verify_answers.sh`), what the row-group statistics of each layout let a window skip
(`planar/50_query_layouts.sh`), the storage each layout takes (`planar/53_storage.py`), the
registration of every layout as an Iceberg table in the REST catalog over MinIO
(`planar/80_register.py`) and as a DuckLake table (`planar/81_register_ducklake.sh`), what the two
catalogs let each window skip at the file level (`planar/52_catalog_pruning.py`), the soundness of
the H3 cell cover over the moving trips carried to WGS84 at resolutions 7 to 12, its coarsening
and its cost (`planar/46_trips.sh`, `planar/60_soundness.sh`, `planar/cellcover/`), then the ten
queries (`planar/queries/`) on every layout and window, timed over the files and through each
catalog, and the evaluation figures of the paper (`planar/74_figures.py`). Without arguments it
runs the paper's month. It stops and names the download command when a day of the period is missing, and stops at
the answer gate when a layout's vessels differ from L0's.

The object store under the two catalogs is MinIO, which the published timings were taken on.
`OBJECT_STORE=rustfs` puts [RustFS](https://github.com/rustfs/rustfs) in its place
(`planar/iceberg/docker-compose.rustfs.yml`), at the same address and with data of its own under
`data/lakehouse-store/rustfs/`:

```bash
OBJECT_STORE=rustfs benchmark/reproduce.sh 2026-01-01 2026-01-31
```

The run lands in `data/stage/planar/<FROM>_<TO + 1 day>/`: `L0/`, `layouts_daily/` (L0X, L0Z, L0H,
L1 to L4) and `layout_compact/` (L1s to L4s). The results land in
`data/results/planar/<FROM>_<TO + 1 day>/`:

- `cell_size.csv` and `density.csv`, computed from L0's bounds alone: per region cell size, the
  files a compact spatial layout writes, the cells per segment and each query region's share of
  the stored bytes; at the layouts' 50 km cell, that share for the query regions and for four
  open-water boxes;
- `segment-table.txt`, per segment type the rows, vessels, median and mean duration, mean instants
  and mean length of L0, then all rows over all vessels;
- `layout-answers.csv`, the vessels each layout answers per window, which equal L0's in every row;
- `layout-pruning.csv`, per layout and window the row groups, files, rows and bytes the window
  admits and their share of the layout;
- `storage.csv`, per layout the files, rows, rows per row of L0 and bytes;
- `catalog-pruning.csv`, per catalog, covering form, layout and window the files and bytes the
  catalog's recorded bounds admit and the files the engine's scan of the table reads;
- `soundness-res7.csv` to `soundness-res12.csv`, per trip cover (per-instant, swept segment) and
  region cover (centre containment, the exact cover `geoToH3IndexSet` answers, and the exact cover
  dilated by one ring) the cells of the region cover, the pairs of trip and window the exact
  predicate accepts, the pairs each cover admits, and its recall;
- `coarsen-12-10.csv` and `coarsen-10-7.csv`, a cover stored at the first resolution and read down
  to the second from the stored cells alone, as their parents, as their parents with one ring, and
  as the exact covers of the stored cells' hexagons, against the cover rebuilt there: the cells
  each path lacks and holds beyond the rebuilt cover and the trips that lack one, the ring distance
  of each rebuilt cell the parents lack, the time of each, and per window the candidates and recall
  of each against the exact region cover and against it dilated by one ring;
- `cost-L0-<res>.csv` and `cost-L3s-<res>.csv` at resolutions 7, 10 and 12, per window the rows the
  stored box keeps, those the stored cover then keeps against the exact region cover, the exact
  predicate's seconds over each and the cover test's, the rows the exact cover dilated by one ring
  keeps, and the cell column's size against the trajectory column's;
- `answers.csv`, the answer of each query in each window, read from L0 (`planar/72_answers.py`);
- `recall.csv`, each layout's count over L0's for the counting queries, per window, which reads
  1.0000 wherever L0's answer is not zero;
- `query-runtime-summary.csv`, per layout, window and query, the median and the mean of ten warm
  runs, every run kept, with the standard deviation, the 95% interval of the mean, the peak memory,
  and whether the runs agree and match L0 (`planar/71_summarize.py`);
- `query-speedups.csv`, each layout's speedup over L0 per window and query, per query, per window
  and over all of them, the geometric mean of the ratios of the means, with a 95% bootstrap
  interval; `query-speedups-cold.csv`, the same over the cold runs;
- `query-runtime-iceberg-summary.csv` and `query-runtime-ducklake-summary.csv`, the same summary
  for the queries read through the Iceberg catalog and through DuckLake, and
  `query-runtime-iceberg-speedups.csv` and `query-runtime-ducklake-speedups.csv`, each layout's
  speedup through the catalog over the same layout's files;
- `diversity.csv` and `diversity-speedups.csv`, from the `diversity` step, the runs of the region
  queries over the random regions and anchors of `diversity/conditions.csv`, each window named
  `<condition>/<window>`, and each layout's speedup over L0 per condition
  (`planar/47_diversity_windows.py`);
- `points-storage.csv`, `points-pruning.csv`, `query-runtime-points.csv` and its summary, from the
  `points` step, the point baseline GP beside L0 and L3s: its storage, the row groups and bytes each
  window admits, and the queries timed on the three, GP answering the point forms of
  `planar/queries_points/` (`planar/48_points.sh`); Query 7, a position interpolated at an
  instant, has no point form;
- `answer-sets.csv`, from the `answer-sets` step, per layout, window and query, the vessels, pairs
  and values the layout returns against L0's, and the same for L0 against the segments before the
  midnight cut (`planar/56_answer_sets.py`);
- `figures/`, the evaluation figures: the share of its bytes each layout reads, the speedup of
  each query and layout over L0, the trade-off of speedup against bytes read, and the files a
  query reads and the speedup it gains through each catalog; and, from the `cover-figures` step,
  the two cell-cover figures, `h3cover_trip_res8.png` and `h3cover_trip_res9.png`, the cover of one
  vessel track, and `h3cover_region_res8.png` and `h3cover_region_res9.png`, the cover of one
  protected area.

The `dataset-figures` step adds two more to the same directory (`planar/78_dataset_figures.py`):
`ds_spatial_heatmap.png`, the raw zone's messages per lon/lat bin, which is where the traffic
concentrates and so where the evaluation regions are drawn from, and `inorder.png`, one panel per
in-file ordering showing each row group's own bounding box over the segments it holds. The heatmap
counts inside `HEAT_BBOX`, the feed's area, because the raw zone is the archives as they arrive and
carries stray reports from every ocean that `20_clean.sql` later removes. The ordering panels name
the row groups each layout holds, which is the granularity the comparison with $L0$ turns on.

Every file of the query-ready zone carries a TemporalParquet footer, the `temporal` key
`TemporalParquet.md` states, describing the `trip` column: its encoding, its base type, its
interpolation, its SRID and the same CRS again as inline PROJJSON, so a consumer reads what the
blob is without decoding a row and without resolving an identifier against a registry. One
document serves every writer (`planar/temporal_footer.sh`), and the `check` step reads it back off
L0 and every layout (`planar/94_check_footer.sh`): the footer changes no answer and no timing, so
nothing else in the pipeline would notice its absence.

Every figure of the paper is drawn by one of four steps, and `planar/93_check_figures.sh` holds
that list and fails where a step that ran left one of its figures undrawn:

| figure | step |
|---|---|
| `eval_month_pruning_bytes.png`, `eval_month_speedup_heatmap.png`, `eval_month_tradeoff.png` | `figures` |
| `eval_month_lakehouse_files.png`, `eval_month_lakehouse_speedup.png` | `figures`, where the catalog steps have run |
| `ds_spatial_heatmap.png`, `inorder.png` | `dataset-figures` |
| `L2_tiling_wide.png`, `L2_tiling_zoom.png`, `L3_tiling_wide.png`, `L3_tiling_zoom.png`, `segment_raw.png`, `clean_segmented.png` | `layout-figures` |
| `h3cover_trip_res8.png`, `h3cover_trip_res9.png`, `h3cover_region_res8.png`, `h3cover_region_res9.png` | `cover-figures` |

`figures` and `dataset-figures` run in the default set and need nothing beyond the benchmark's own
prerequisites. The other two need QGIS and GDAL, and `cover-figures` a staged PostgreSQL prefix of
a MobilityDB build carrying H3, so they are named explicitly:

```
STEPS="layout-figures cover-figures" MOBILITYDB_PG_PREFIX=<prefix> benchmark/reproduce.sh
```

Against a QGIS on the Windows host from WSL, name its interpreter and stage where both sides read:

```
QGIS_PYTHON='cmd.exe /c "C:\Program Files\QGIS 3.40.15\bin\python-qgis-ltr.bat"' \
STAGE=/mnt/c/Windows/Temp/figs STAGE_QGIS='C:\Windows\Temp\figs' \
STEPS="layout-figures" benchmark/reproduce.sh
```

The `layout-figures` step adds the tiling and segmentation figures (`planar/79_layout_figures.sh`
and `planar/layoutfig/`): `L2_tiling_wide.png` and `L3_tiling_wide.png` with their `_zoom`
counterparts, the stored bounds of the regular and the adaptive tiling over the 50 km grid they cut
on and the query region over both, and `segment_raw.png` and `clean_segmented.png`, one vessel's
day as the feed reports it and as cleaning and segmentation leave it; `tiling_L2_trip.png` and
`tiling_L3_trip.png`, one trip as each tiling cuts it, each piece coloured by the file it is stored
in (`layoutfig/02_trip_export.sql`); `q101_overview.png`, `q101_rodby.png` and
`q101_puttgarden.png`, one ferry crossing as L0 and L3 store it and what the query of both ports
does with each of its pieces (`layoutfig/03_crossing_export.sql`); and `usefulness_month.png`,
`usefulness_query.png`, `usefulness_files.png` and `usefulness_admitted.png`, the month of the run,
one query over one day, every L3 file as a cell of a day-by-cell grid, and the few files the
catalog admits for that query (`layoutfig/04_usefulness_export.sql` and
`layoutfig/usefulness_grid.py`). The tiling and segmentation layers come out of the run with
DuckDB alone, since a segment's stored bounds and its tile are plain columns and a segment's
trajectory is exactly the cleaned positions of its vessel inside its own time span; the trip,
crossing and usefulness exports decode trajectories through MobilityDuck. None needs PostgreSQL,
and QGIS draws the maps with `coverfig/render_map.py`. Each export also reports the counts its
figure's caption states, read off the run rather than carried.

The cell-cover figures are drawn by `planar/77_cover_figures.sh` and the scripts of
`planar/coverfig/`, and they are a step of their own because they read the raw archives rather
than a run: they show what a cover *is*, the cells a traversal adds over the cells the recorded
positions fall in, and the cells a region's boundary passes through over the cells it encloses,
which no layout measurement states. The step computes them in a private PostgreSQL cluster it
creates and drops, so it cannot disturb a server holding a run, and draws them with QGIS over an
OpenStreetMap basemap. It therefore needs more than the rest of the benchmark: QGIS, GDAL, and
`MOBILITYDB_PG_PREFIX`, the staged PostgreSQL prefix of a MobilityDB build carrying H3. The frames
are `planar/coverfig/07_frames.sql`, which also reports the cells of each class the figure captions
state, both in frame and over the whole cover.

The windows are the paper's (`planar/windows_25832.csv`, written by `planar/45_windows.sql`): four
regions crossed with an hour, a day and a week from 2026-01-15 08:00 UTC and the month of January.
A period that does not contain a window answers it over no data.

`STEPS=mobilitydb` answers the ten queries with MobilityDB in PostgreSQL over the run's L0, which
it copies into a table with pg_parquet, and writes `mobilitydb-answers.csv`: per window and query
the answer, L0's answer from `answers.csv`, and whether the two state the same numbers.
`STEPS=mobilityspark` answers them with MobilitySpark in Apache Spark over the run's L0, which Spark
reads in place, and writes `mobilityspark-answers.csv` in the same form.

`STEPS` selects the steps an invocation runs, for instance `STEPS="layouts check"` to rebuild the
layouts of a run whose L0 exists. `STEPS="ablation check"` adds the ablation layouts
(`planar/43_ablation_layouts.sh`), which change one factor at a time where the eleven layouts change
several together: L0r (L0's row order in groups of 2048 rows), L1c to L4c (each partition's daily
files gathered into one file per month in their row order, in groups of 122,880 rows), L1cr to L4cr
(the same in groups of 2048 rows) and L2d and L3d (each daily file of L2 and L3 sorted by L0X's
key); every reading step takes them by name, as `LAYOUTS="L0r L1c"` or `--layouts L0r L1c`.
`STEPS=sensitivity-layouts` rebuilds the spatial layouts with one parameter the eleven hold fixed
changed (`planar/44_sensitivity_layouts.sh`): L2, L3 and L3s on 25 and 100 km cells and on the 50 km
grid moved by half a cell, L3 and L3s grouping 16, 32 or 128 segments into one box, and L3 also cut
at one-hour or six-hour bins. Each variant is a run of its own under the run's `sensitivity/`,
holding a link to its L0 and a copy of its grid, so every reading step reads it with `RUN` set to
it. `STEPS=cold` adds the timing after dropping the page cache before
every run, which needs passwordless `sudo tee /proc/sys/vm/drop_caches`.
