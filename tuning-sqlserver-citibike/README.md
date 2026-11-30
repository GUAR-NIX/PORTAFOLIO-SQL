🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# SQL Server performance lab with Citi Bike New York (January–March 2024)

[![SQL Server](https://img.shields.io/badge/SQL_Server-2025_Express-CC2927?logo=microsoftsqlserver&logoColor=white)](sql/00_EJECUTAR_TODO.sql)
[![Data](https://img.shields.io/badge/NYC_trips_Jan–Mar_2024-6%2C672%2C881-0f4c81)](data/cifras_control.json)
[![Experiments](https://img.shields.io/badge/Experiments-E1–E9_(26_variants)-15803d)](sql/06_laboratorio_tuning.sql)
[![Checks](https://img.shields.io/badge/QA_checks-40%2F40_OK-16a34a)](sql/08_calidad_y_reconciliacion.sql)
[![Tests](https://img.shields.io/badge/pytest-34_tests-0284c7)](tests/)

**Question:** how much do response time and pages read change when the physical design is chosen well (heap, covering
indexes, filtered indexes, columnstore) and when the query is rewritten (SARGable predicates, window functions, `CROSS APPLY`,
set-based operations), and how much of the improvement comes from each change?

**Data:** 6,672,881 trips of **Citi Bike New York** (main system, not Jersey City) from January, February and March 2024,
published by Lyft at [s3.amazonaws.com/tripdata](https://s3.amazonaws.com/tripdata/index.html). After cleaning, **6,653,987
valid trips** remain (99.72%). One quarter is used instead of the full year so that the four physical copies of the table being
compared fit comfortably in SQL Server Express: the database takes about 6 GB (SQL Server 2025 Express allows up to 50 GB per
database, not 10 GB) and each experiment takes minutes instead of hours.

**Method:** each variant runs once to compile and warm up, 5 times **warm** and 5 times **cold** (`CHECKPOINT` +
`DBCC DROPCLEANBUFFERS` before each run). The **median** is reported. Logical reads, CPU, memory and duration (in microseconds)
come from `sys.dm_exec_query_stats` (or `sys.dm_exec_procedure_stats` for the E8 cursor); variants with `OPTION (RECOMPILE)` do
not stay in those views and are measured with the `sys.dm_exec_requests` counters and the clock. The actual plan comes from
`sys.dm_exec_query_plan_stats`. All variants of an experiment return the same rows and the same checksum (verified by
`qa.sp_validar_calidad`).

> The figures in the Spanish README are written by `scripts/generar_readme.py` from `reports/` and
> `data/cifras_control.json`, and a test checks that it matches those files; this English page is a translation of the same
> run. Machine: Windows 11 Pro, 12 logical threads and 32 GB of RAM, with SQL Server 2025 Express (which uses at most 4 cores and
> ~1.4 GB of data cache). Milliseconds depend on the machine; logical reads hardly do.

---

## 1. Results in one line

In all nine experiments the tuned variant reads between **92.50%** and **99.96%** fewer pages than the original and returns
exactly the same result. The big speedups appear when the original query scans the whole table and the tuned one reads a few
pages (E1, E7); when both versions scan the same data, the gain comes from CPU and is moderate (E6: 1.8x warm). The 2×2 designs
of E2 and E7 (section 4) separate how much comes from the index and how much from the rewrite.

![Before and after in E1–E9](reports/figures/01_antes_despues_lecturas_y_tiempo.png)

## 2. Architecture

```mermaid
flowchart LR
    subgraph S3["Source: Citi Bike / Lyft (S3)"]
        Z["3 monthly NYC ZIPs<br/>202401 · 202402 · 202403<br/>(1,244 MB)"]
    end
    subgraph ING["Ingestion and cleaning"]
        PY["scripts/descargar_datos.py<br/>1,285 MB TSV + SHA-256<br/>cifras_control.json"]
        STG["stg.viaje_crudo<br/>BULK INSERT (17.0 s)<br/>6,672,881 rows"]
        LMP["limpio.viaje<br/>7 quality rules + Haversine<br/>6,653,987 valid"]
    end
    subgraph LAB["Physical lab (same rows)"]
        H["lab.viaje_heap"]
        RN["lab.viaje_rowstore_nocov<br/>indexes without INCLUDE"]
        RC["lab.viaje_rowstore<br/>INCLUDE + filtered"]
        CCI["lab.viaje_columnstore"]
        SD["lab.serie_diaria_estacion<br/>station × day, no gaps"]
    end
    subgraph PERF["Measurement and control"]
        EXP["perf.medicion (260 runs)<br/>perf.experimento_resultado<br/>Query Store + .sqlplan plans"]
        QA["qa.sp_validar_calidad<br/>40/40 checks OK"]
    end
    DW["dw.fact_viaje (columnstore)<br/>+ dimensions"]
    Z --> PY --> STG --> LMP
    LMP --> H & RN & RC & CCI
    RC --> SD
    LMP --> DW
    H & RN & RC & CCI & SD --> EXP --> QA
    DW --> QA
```

## 3. Experiments E1–E9

Median of 5 runs per mode. "Δ reads" and "x" compare with the **Before** row of the same experiment.

| Exp. | Role | Variant | Main operator (actual plan) | Mode | Logical reads | ms warm | ms cold | Memory KB | Δ reads | x warm | x cold |
| :--- | :--- | :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| E1 | Before | Heap with no indexes | `Table Scan (heap)` | Row | 78,325 | 755 | 939 | 0 | — | — | — |
| E1 | Intermediate | Non-covering index (forced with INDEX()) | `Index Seek + Key Lookup` | Row | 35,174 | 24.0 | 453 | 0 | 55.1% | 31.4x | 2.1x |
| E1 | **After** | Covering index with INCLUDE | `Index Seek` | Row | 65 | 2.17 | 3.16 | 0 | 99.92% | 347x | 297x |
| E2 | Before | Heap + YEAR()/MONTH()/DAY() | `Table Scan (heap)` | Row | 78,325 | 1,609 | 1,817 | 0 | — | — | — |
| E2 | Rewrite only | Heap + range >= / < | `Table Scan (heap)` | Row | 78,325 | 687 | 856 | 0 | 0.00% | 2.3x | 2.1x |
| E2 | Index only | clustered by date + YEAR()/MONTH()/DAY() | `Clustered Index Scan` | Row | 78,470 | 1,337 | 1,525 | 0 | -0.19% | 1.2x | 1.2x |
| E2 | **After** | clustered by date + range >= / < | `Clustered Index Seek` | Row | 5,874 | 84.3 | 99.8 | 0 | 92.5% | 19.1x | 18.2x |
| E3 | Before | Heap (row mode) | `Table Scan (heap)` | Row | 78,325 | 1,877 | 2,100 | 1,104 | — | — | — |
| E3 | Intermediate | Rowstore with clustered index | `Clustered Index Scan` | Row | 78,470 | 1,653 | 1,830 | 1,088 | -0.19% | 1.1x | 1.1x |
| E3 | **After** | Clustered Columnstore (CCI) | `Columnstore Index Scan` | Batch | 1,859 | 56.0 | 73.3 | 3,168 | 97.6% | 33.5x | 28.7x |
| E4 | Before | No filtered index | `Clustered Index Scan` | Row | 78,470 | 360 | 524 | 0 | — | — | — |
| E4 | **After** | Filtered index WHERE es_miembro = 0 AND duracion_seg >= 1800 | `Index Scan of the filtered index` | Row | 644 | 17.1 | 19.7 | 0 | 99.18% | 21.1x | 26.6x |
| E5 | Before | Plan compiled for @p = 80,000 and reused with @p = 1,200 | `Index Seek + Key Lookup` | Row | 2,722,865 | 1,923 | 4,878 | 1,024 | — | — | — |
| E5 | **After** | OPTION (RECOMPILE): a new plan on every execution | `Clustered Index Scan` | Row | 78,516 | 412 | 578 | — | 97.1% | 4.7x | 8.4x |
| E5 | Alternative | OPTION (OPTIMIZE FOR UNKNOWN): plan for an average value | `Clustered Index Scan` | Row | 78,470 | 406 | 569 | 0 | 97.1% | 4.7x | 8.6x |
| E6 | Before | Correlated subquery | `Clustered Index Scan + Seek per row (Nested Loops)` | Row | 689,333 | 1,101 | 1,112 | 0 | — | — | — |
| E6 | **After** | Window function AVG() OVER (ROWS 6 PRECEDING) | `Clustered Index Scan + Window Spool` | Row | 693 | 599 | 601 | 0 | 99.90% | 1.8x | 1.9x |
| E7 | Before | Heap + ROW_NUMBER() | `Table Scan (heap) + Sort` | Row | 78,325 | 3,888 | 4,078 | 22,024 | — | — | — |
| E7 | Rewrite only | Heap + CROSS APPLY TOP (10) | `Table Scan (heap) per station + Sort` | Row | 783,250 | 8,726 | 8,886 | 1,024 | -900.0% | 0.5x | 0.5x |
| E7 | Index only | (station, date) + ROW_NUMBER() | `Index Seek + Sort` | Row | 1,236 | 300 | 313 | 21,352 | 98.4% | 13.0x | 13.1x |
| E7 | **After** | (station, date) + CROSS APPLY TOP (10) | `Index Seek + Top (10) per station` | Row | 31 | 0.17 | 3.53 | 0 | 99.96% | 23,420x | 1,157x |
| E8 | Before | FAST_FORWARD cursor row by row | `FAST_FORWARD cursor (row by row)` | Row | 419,053 | 4,650 | 5,069 | 0 | — | — | — |
| E8 | **After** | SUM() OVER (ROWS UNBOUNDED PRECEDING) in a single query | `Clustered Index Scan + Window Spool` | Row | 693 | 233 | 237 | 0 | 99.83% | 19.9x | 21.4x |
| E9 | Reference | Original plan compiled with @p = 1,200 | `Clustered Index Scan` | Row | 78,470 | 407 | 570 | 0 | 97.1% | 4.7x | 8.7x |
| E9 | Before | Regression: plan recompiled with @p = 80,000 | `Index Seek + Key Lookup` | Row | 2,722,865 | 1,910 | 4,982 | 1,024 | — | — | — |
| E9 | **After** | sp_query_store_force_plan: original plan forced | `Clustered Index Scan` | Row | 78,470 | 406 | 569 | 0 | 97.1% | 4.7x | 8.8x |

What each one measures (details in [docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md), Spanish):

- **E1** · trips from the busiest station in March (11,022 rows). The forced non-covering index reads **0.4 times** the heap's
  pages because of the *Key Lookups*; the index with `INCLUDE` reads 65.
- **E2 / E7** · 2×2 designs (section 4).
- **E3** · aggregation of the quarter's 6,653,987 rows: the columnstore reads 1,859 pages against 78,470 for the rowstore and
  runs in *batch* mode.
- **E4** · casual riders' trips of 30 min or more (114,724 rows): the filtered index reads 644 pages.
- **E5** · *parameter sniffing* (section 5).
- **E6** · 7-day moving average over 206,479 station-day combinations. The table has every day of the quarter, so the subquery
  and `AVG() OVER (ROWS 6 PRECEDING)` give the same result; a check verifies it row by row with `EXCEPT`.
- **E8** · running total per station: a `FAST_FORWARD` cursor takes 4,650 ms warm; the same logic with `SUM() OVER` takes
  233 ms.
- **E9** · induced regression and plan forced with Query Store (section 5).

The actual plans for every variant are in [`reports/planes/`](reports/planes/) (`.sqlplan`, they open in SSMS or Azure Data
Studio).

![Every cold and warm run](reports/figures/03_frio_vs_caliente_dispersion.png)

## 4. Isolating the effect of each change

**E2 · one-week filter.** `YEAR()/MONTH()/DAY()` on the column vs. a `>= / <` range, each with and without a clustered index on
date:

| Change applied | Variant | Logical reads | % of baseline | ms warm | ms cold | x warm |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| None | Heap + YEAR()/MONTH()/DAY() | 78,325 | 100.0% | 1,609 | 1,817 | 1.0x |
| Rewrite only | Heap + range >= / < | 78,325 | 100.0% | 687 | 856 | 2.3x |
| Index only | clustered by date + YEAR()/MONTH()/DAY() | 78,470 | 100.2% | 1,337 | 1,525 | 1.2x |
| Index + rewrite | clustered by date + range >= / < | 5,874 | 7.5% | 84.3 | 99.8 | 19.1x |

**E7 · last 10 trips of the 10 busiest stations.** `ROW_NUMBER()` vs. `CROSS APPLY (SELECT TOP (10) …)`, with and without an
index on `(estacion_origen_id, fecha_inicio)`:

| Change applied | Variant | Logical reads | % of baseline | ms warm | ms cold | x warm |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| None | Heap + ROW_NUMBER() | 78,325 | 100.0% | 3,888 | 4,078 | 1.0x |
| Rewrite only | Heap + CROSS APPLY TOP (10) | 783,250 | 1,000.0% | 8,726 | 8,886 | 0.5x |
| Index only | (station, date) + ROW_NUMBER() | 1,236 | 1.6% | 300 | 313 | 13.0x |
| Index + rewrite | (station, date) + CROSS APPLY TOP (10) | 31 | 0.04% | 0.17 | 3.53 | 23,420x |

In **E2** neither the rewrite alone nor the index alone reduces the pages read (100.0% and 100.2% of the baseline): a range is
useless on an unordered heap, and a function on the column prevents an index seek. The rewrite alone does save CPU (from 1,609
to 687 ms warm) because it stops evaluating three functions per row. Reads only drop when both changes are combined (7.5%).

In **E7** the index alone already lowers reads to 1.6% (300 ms) and `CROSS APPLY` on the index leaves them at 0.04% (0.17 ms
warm and 3.53 ms cold: with so few pages, almost all the cold time is reading them from disk). Without the index, `CROSS
APPLY` is worse than the original query: it scans the heap once per station (783,250 reads, 8,726 ms).

![2×2 design](reports/figures/02_aislamiento_indice_vs_reescritura.png)

## 5. Parameter sniffing and a plan forced with Query Store

**E5.** The query `WHERE duracion_seg >= @p` is first compiled with `@p = 80,000` s: the optimizer estimates 871 rows and
chooses *Index Seek + Key Lookup*. Reusing that plan with `@p = 1,200` s processes 853,566 rows, one lookup per row: 2,722,865
logical reads (34.7 times those of the scan plan) and 1,923 ms. With `OPTION (RECOMPILE)` it drops to 412 ms (4.7x) and with
`OPTIMIZE FOR UNKNOWN` to 406 ms (4.7x).

**E9.** Same query, same text, three steps (query_id 44 in Query Store):

| Step | Situation | plan_id | Forced? | Operator | Logical reads | ms warm | ms cold |
| :---: | :--- | ---: | :---: | :--- | ---: | ---: | ---: |
| 1 | Original plan compiled with @p = 1,200 | 46 | No | `Clustered Index Scan` | 78,470 | 407 | 570 |
| 2 | Regression: plan recompiled with @p = 80,000 | 47 | No | `Index Seek + Key Lookup` | 2,722,865 | 1,910 | 4,982 |
| 3 | sp_query_store_force_plan: original plan forced | 46 | Yes | `Clustered Index Scan` | 78,470 | 406 | 569 |

The regression makes the query 4.7 times slower warm. After `sp_query_store_force_plan`, plan 46 is applied even when the
query is recompiled with the atypical value. At the end of the lab the forcing is removed (`sp_query_store_unforce_plan`) so
the database is left as it was.

![Sniffing and Query Store](reports/figures/06_parameter_sniffing_y_query_store.png)

## 6. The Key Lookup tipping point

The 8 busiest stations, with windows from 1 to 91 days (logical reads of one execution; they are deterministic):

| Window | Rows | % of table | Heap (scan) | Forced Seek + Key Lookup | Non-covering rowstore (optimizer's choice) | Covering index | Columnstore |
| :--- | ---: | ---: | ---: | ---: | :--- | ---: | ---: |
| 1 day | 950 | 0.01% | 78,325 | 3,678 | 558 · Clustered Index Seek (date range) | 558 | 2,470 |
| 7 days | 10,490 | 0.16% | 78,325 | 34,086 | 4,948 · Clustered Index Seek (date range) | 1,013 | 2,056 |
| 14 days | 22,985 | 0.34% | 78,325 | 73,914 | 10,721 · Clustered Index Seek (date range) | 1,013 | 2,056 |
| 30 days | 48,100 | 0.72% | 78,325 | 153,969 | 21,219 · Clustered Index Seek (date range) | 1,013 | 3,849 |
| 60 days | 108,179 | 1.63% | 78,325 | 345,471 | 47,146 · Clustered Index Seek (date range) | 1,013 | 7,150 |
| 91 days (quarter) | 175,748 | 2.64% | 78,325 | 560,847 | 17,144 · Intersection of 2 indexes | 1,013 | 10,166 |

With few rows, seeking in the index and doing one lookup per row reads less than scanning the heap. The crossover lies between
14 and 30 days, around **0.37%** of the table. With the full quarter the forced lookup reads 560,847 pages, 7.2 times the heap
scan (78,325); the covering index, 1,013. The optimizer, when it can choose, uses the clustered index on date and does not fall
into the trap.

![Tipping point curve](reports/figures/04_curva_tipping_point.png)

## 7. Disk space and load time

| Design | Table | Data (MB) | Secondary indexes (MB) | Total (MB) | Bytes per row | Compression vs. heap |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| Heap with no indexes (baseline) | `lab.viaje_heap` | 611.6 | 0.0 | 611.6 | 96.4 | 1.00x |
| Rowstore B-Tree + non-covering indexes | `lab.viaje_rowstore_nocov` | 613.0 | 303.5 | 916.5 | 96.6 | 1.00x |
| Rowstore B-Tree + covering INCLUDE index + filtered | `lab.viaje_rowstore` | 613.0 | 296.2 | 909.3 | 96.6 | 1.00x |
| Clustered Columnstore Index (CCI) | `lab.viaje_columnstore` | 188.9 | 0.0 | 188.9 | 29.8 | 3.24x |

The secondary indexes add 303.5 MB on the non-covering table (two indexes: by station and date, and by duration) and 296.2 MB
on the tuned one (covering with `INCLUDE` + filtered); the columnstore stores the same table in 188.9 MB vs. 611.6 MB for the
heap (3.24x).

Copying the 6,653,987 rows into a test table (median of 3 runs in rotating order):

| Strategy | INSERT (s) | CREATE INDEX (s) | Total (s, median) | Range of the 3 runs (s) |
| :--- | ---: | ---: | ---: | ---: |
| Heap with no indexes | 4.5 | 0.0 | 4.5 | 4.4 – 5.1 |
| Clustered + INSERT, then CREATE of 2 secondary indexes | 16.5 | 23.8 | 40.3 | 39.5 – 40.7 |
| Clustered + 2 secondary indexes created before the INSERT | 64.0 | 0.0 | 64.0 | 62.8 – 65.7 |

Loading with the indexes already created takes 14.3 times as long as loading a heap and 1.59 times as long as loading first and
creating the indexes afterwards.

![Storage and load](reports/figures/05_almacenamiento_y_tiempo_de_carga.png)

## 8. Analytics for the quarter

Queries on the star schema (`dw.fact_viaje` in columnstore). It is a winter quarter: it shows the month-to-month trend and daily
patterns, not the year's seasonality.

- **Volume:** 6,653,987 valid trips; by start date, January 1,881,782, February 2,115,986 and March 2,655,855 (March has 41.1%
  more trips than January). Another 364 trips in the January file started on December 31, 2023.
- **E-bikes and members:** 64.5% of trips were on e-bikes (January 64.2%, March 64.7%) and 86.8% were by subscribed members.
- **Hours:** Monday to Friday there are two peaks, 8 a.m. (422,915 trips in the quarter) and 5 p.m. (492,268); on weekends the
  peak is at 2 p.m. Weekend trips last 12.8 min on average vs. 11.0 min on weekdays (16% longer).
- **Rebalancing:** the morning and afternoon balances have a correlation of -0.84 across stations: those that empty in the
  morning tend to fill in the afternoon.

| Morning | Station | ID | Arrivals − departures 6–10 a.m. | Arrivals − departures 4–8 p.m. |
| :--- | :--- | :--- | ---: | ---: |
| Empties | W 43 St & 10 Ave | `6756.01` | -3,429 | +2,878 |
| Empties | E 20 St & FDR Dr | `5886.13` | -3,365 | +1,538 |
| Empties | FDR Drive & E 35 St | `6230.04` | -2,803 | +2,200 |
| Fills | North Moore St & Greenwich St | `5470.12` | +5,994 | -5,903 |
| Fills | 1 Ave & E 68 St | `6822.09` | +5,361 | -5,081 |
| Fills | E 47 St & Park Ave | `6584.12` | +4,875 | -4,231 |

- **Most frequent route:** Central Park S & 6 Ave → Central Park S & 6 Ave (1,891 trips).

| | |
| :---: | :---: |
| ![Trips per month](reports/figures/07_viajes_por_mes_y_ebikes.png) | ![Hourly profile](reports/figures/08_perfil_horario_laboral_vs_finde.png) |
| ![Station imbalance](reports/figures/09_desbalance_estaciones_y_rutas.png) | ![Quality](reports/figures/10_calidad_y_controles.png) |

## 9. Quality and reconciliation

- Of 6,672,881 raw rows, 18,894 are flagged with an exclusion reason and kept in `limpio.viaje` (none is deleted). The counts
  per reason in SQL Server match the ones pandas computes on the original CSV files
  ([`docs/cifras_control.md`](docs/cifras_control.md)).
- `qa.sp_validar_calidad`: 40 of 40 checks OK (reconciliation, model integrity, result equivalence in every experiment,
  expected direction of each improvement and Query Store).
- ETL timings: `BULK INSERT` 17.0 s, cleaning 1,189.3 s, full benchmark 7.8 min.

## 10. Structure

```text
tuning-sqlserver-citibike/
├── descargar_datos.py                 # Shortcut to scripts/descargar_datos.py
├── LICENSE                            # MIT (code)
├── requirements.txt                   # Pinned versions
├── data/
│   ├── cifras_control.json            # Counts, SHA-256 and exclusion reasons computed in Python
│   ├── muestra_citibike_2024T1.csv    # 150 rows per month (in Git)
│   └── raw/                           # Ignored by Git: citibike_2024T1.tsv (1,285 MB)
├── sql/
│   ├── 00_EJECUTAR_TODO.sql           # sqlcmd orchestrator
│   ├── 01_crear_base.sql              # Database, schemas, Query Store, LAST_QUERY_PLAN_STATS
│   ├── 02_staging_y_carga.sql         # stg.viaje_crudo + BULK INSERT
│   ├── 03_limpieza.sql                # 7 quality rules + Haversine → limpio.viaje
│   ├── 04_modelo_estrella.sql         # dw.dim_* + dw.fact_viaje (columnstore)
│   ├── 05_estructuras_laboratorio.sql # 4 physical designs, dense daily series, load times
│   ├── 06_laboratorio_tuning.sql      # Measurement harness, E1–E9, tipping point, Query Store
│   ├── 07_vistas_analiticas.sql       # rpt.* views
│   └── 08_calidad_y_reconciliacion.sql# qa.sp_validar_calidad
├── scripts/
│   ├── conexion.py                    # pyodbc with Windows authentication
│   ├── descargar_datos.py             # Download, TSV, sample and control totals
│   ├── ejecutar_sql.py                # Runs sqlcmd with the project path
│   ├── generar_graficos.py            # reports/tablas, reports/planes, resultados.json and figures
│   ├── generar_notebooks.py           # Builds and runs the 3 notebooks
│   └── generar_readme.py              # The Spanish README, from docs/plantilla_README.md
├── notebooks/                         # 01 ingestion · 02 lab · 03 analytics (executed)
├── reports/
│   ├── tablas/                        # CSV exported from rpt.* and qa.*
│   ├── planes/                        # Actual .sqlplan plans for every variant
│   ├── figures/                       # 10 figures
│   └── resultados.json
├── docs/
│   ├── GUIA_PASO_A_PASO.md            # Explanation of each experiment and interview questions
│   ├── cifras_control.md              # Ingestion audit (generated)
│   └── plantilla_README.md            # Template for the Spanish README
└── tests/
    ├── test_descarga.py               # Quality rules in Python and control totals
    ├── test_pipeline_sql.py           # Live database: checks, equivalence, Query Store, reports/
    └── test_readme_cifras.py          # Spanish README = template + reports/
```

## 11. How to reproduce

Requirements: Windows, SQL Server Express with a `localhost\SQLEXPRESS` instance, `sqlcmd` and Python 3.14. About 4 GB free
for the ZIPs and the TSV and about 7 GB for the database.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\pip.exe install -r requirements.txt

# 1. Download the 3 NYC ZIPs (~1,244 MB) and build the TSV. With --cache, already downloaded ZIPs are reused.
.\.venv\Scripts\python.exe descargar_datos.py

# 2. Full pipeline in SQL Server (about 40 min: ~20 of cleaning and ~8 of benchmark)
.\.venv\Scripts\python.exe scripts\ejecutar_sql.py

# 3. Tables, plans and figures → notebooks → README
.\.venv\Scripts\python.exe scripts\generar_graficos.py
.\.venv\Scripts\python.exe scripts\generar_notebooks.py
.\.venv\Scripts\python.exe scripts\generar_readme.py

# 4. Tests
.\.venv\Scripts\python.exe -m pytest
```

`DBCC DROPCLEANBUFFERS` empties the data cache of **the whole instance**: run the lab only on a local test instance.

## 12. Limitations

- One machine and a single pipeline run: milliseconds change with the hardware and with whatever the system is doing at the
  time; that is why medians are reported, the spread is shown (figure 03) and logical reads accompany them.
- "Cold" mode empties the data cache, but not the operating system's or the disk's; on a server with slower disks the cold/warm
  gap would be larger.
- One winter quarter: the business conclusions do not extend to the rest of the year.
- SQL Server Express limits memory and cores; on larger editions the optimizer may choose different parallel plans.

## 13. Source and license

- **Data:** **Citi Bike New York** trips, published by Lyft Bikes and Scooters, LLC (the system operator) at
  [s3.amazonaws.com/tripdata](https://s3.amazonaws.com/tripdata/index.html), files `202401`, `202402` and
  `202403-citibike-tripdata.zip`.
- **Data license:** the operator keeps ownership of the data and licenses them under the
  [Citi Bike Data License Agreement](https://citibikenyc.com/data-sharing-policy): they can be downloaded, analyzed and used for
  any lawful purpose, commercial or not, but they **cannot** be hosted, published or sold as a stand-alone dataset, cannot be
  linked with customers' personal data, and no endorsement by the operator may be implied nor the Citi Bike brand used without
  permission. This repository does not redistribute the data: the full TSV is generated with `descargar_datos.py`, and
  `data/muestra_citibike_2024T1.csv` is only an illustrative extract of 450 trips (150 per month) used as a sample (a test
  checks that it exists and is small). The other files in `reports/` are aggregates and measurements, not individual trips.
  The terms may change: always check the current version.
- **Code:** [MIT](LICENSE), copyright 2026 Erick Guarnizo. The data keep their own license, described above. This project is
  independent and has no relationship with Citi Bike or Lyft.

## 14. Author

**Erick Guarnizo** · Systems Engineer · [LinkedIn](https://www.linkedin.com/in/erick-g-571a7b3b4)
