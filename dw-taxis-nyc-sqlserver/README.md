🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# 🚕 NYC yellow taxi 2024 data warehouse in SQL Server

A data warehouse in **T-SQL on SQL Server 2025 Express** with the **41,169,720 yellow taxi trips** of New York City in 2024
(12 official TLC Parquet files). It includes an **incremental, idempotent month-by-month load** with auditing, a star schema,
a fact table **partitioned by month with an ordered clustered columnstore index**, a **sliding window** that moves millions of
rows in milliseconds, quality rules with **quarantine**, **reconciliation to the cent against the Parquet files** and business
analysis with **window functions**, plus views ready for Power BI.

![SQL Server](https://img.shields.io/badge/SQL%20Server-2025%20Express-CC2927?logo=microsoftsqlserver&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-columnstore%20%7C%20partitions%20%7C%20windows-blue)
![Trips](https://img.shields.io/badge/trips-41%2C169%2C720-success)
![Checks](https://img.shields.io/badge/quality%20checks-27%2F27%20OK-brightgreen)
![Tests](https://img.shields.io/badge/pytest-37%20passing-brightgreen)

---

## 📌 Problem

The Taxi and Limousine Commission (TLC) publishes every yellow taxi trip: about **3.4 million rows per month**. An operations
or regulatory team needs to answer **when and where there is demand, which routes concentrate trips, how tips behave, how much
the airports weigh and whether the price per mile is rising**. It has to be done on a modest server (SQL Server Express, one
effective core for queries, ~1.4 GB buffer pool) and with data that **is not clean**:

- Trips dated **2002, 2008 or 2026** inside the January 2024 file.
- Drop-offs **before** the pickup, trips **longer than 6 hours** and speeds **above 80 mph**.
- **733 thousand** records with negative amounts (dispute reversals and voids), distances of **312,722 miles** and fares of
  **$5,000** for 0 miles.
- 10% of rows with no passenger count or rate code (`payment_type = 0`, flex fare).

And SQL Server **cannot read Parquet**.

## 🏗️ Architecture

```mermaid
flowchart LR
    A[NYC TLC<br/>12 Parquet · 41.2 M trips] -->|descargar_datos.py<br/>Parquet → CSV + control totals| B[data/raw/*.csv<br/>cifras_control.json]
    B -->|BULK INSERT<br/>one month at a time| C[(stg.viaje)]
    C -->|fn_viajes_clasificados<br/>9 rules| D[(qa.cuarentena_viaje<br/>784,650 trips)]
    C -->|work table + CHECK<br/>+ ordered columnstore| E[etl.viaje_carga]
    E -->|TRUNCATE partition + SWITCH<br/>12–221 ms| F[(dw.fact_viaje<br/>40.4 M · 14 partitions<br/>columnstore)]
    G[(dw.dim_fecha · dim_hora · dim_zona<br/>dim_proveedor · dim_tipo_pago · dim_tarifa)] --- F
    F --> H[(mart.*<br/>8 analyses with<br/>window functions)]
    F & H --> I[rpt · 20 views] --> J[Power BI]
    B -. control totals .-> K[qa.sp_validar_calidad<br/>27 checks]
    F & D --> K
    C -. audit .-> L[(qa.auditoria_carga)]
```

| Layer | Contents |
|---|---|
| `stg` | One month of the CSV, with the source types and no constraints (nonsense must reach the rules, not break the load). Emptied at the end of each load |
| `qa` | Control totals for each Parquet file, the **load log**, quality rules (stored as data), **quarantine** and check results |
| `dw` | `fact_viaje` (grain: one trip) partitioned by month with a **clustered columnstore `ORDER (recogida)`** + 6 dimensions |
| `mart` | 8 analytical tables: monthly KPIs, peak hours, daily seasonality, routes, tips by payment and by zone, airports, price per mile |
| `rpt` | 20 Spanish-named views for Power BI (star schema + marts + data governance) |
| `lab` | Sliding window and rowstore vs. columnstore comparison |

## ✅ Run results (real figures)

| Metric | Value |
|---|---|
| Trips in the 12 Parquet files for 2024 | **41,169,720** (680 MB as Parquet, 5 GB as CSV) |
| Trips in the fact table | **40,385,070** (98.09%) |
| Trips in quarantine | **784,650** (1.91%), each with the rule that stopped it |
| Reconciliation Parquet = fact + quarantine | rows, total, fare, tip and distance **to the cent** in all 12 months: difference **0** |
| Quality checks | **27 of 27 OK** |
| Automated tests (pytest) | **37 pass**: conversion, independent reconciliation, negative test, idempotency, forced reload, partitions, columnstore, windows, views |
| Fact table in columnstore | **1.13 GB** (30 bytes per trip), 44 row groups, 12 partitions with data + 2 empty |
| Incremental load | ~3–4 min per month; the partition `SWITCH`, **12–221 ms** |
| Sliding window (move 2.9 M rows out and back) | **17 ms** across 6 operations |
| Columnstore vs. rowstore (warm) | **7.6× to 60×** faster and **3.4×** smaller |

## ⚙️ Incremental, idempotent and audited load

`etl.sp_cargar_mes '2024-03'` does everything for one month, and `etl.sp_cargar_pendientes` loops over all 12:

1. If that month is already loaded with the **same `sha256`** of the Parquet file → `OMITIDO` (skipped), unless `@forzar = 1`.
2. `BULK INSERT` of the CSV into staging and **row-count reconciliation against the Parquet file** before touching the model.
3. Classification with a single function (`etl.fn_viajes_clasificados`): anything that breaks a rule goes to quarantine; the
   rest goes to a work table with the **same structure as the fact** (`SELECT TOP 0 INTO`), a `CHECK` on the month range and
   its ordered columnstore.
4. In one transaction: `TRUNCATE TABLE dw.fact_viaje WITH (PARTITIONS (n))` + `ALTER TABLE … SWITCH TO … PARTITION n`.
   **Reloading a month replaces its whole partition: it never duplicates.**

![Load times](reports/figures/10_tiempos_de_carga.png)

| Stage (average per month, ~3.4 M rows) | Time |
|---|---:|
| `BULK INSERT` of the CSV (~420 MB) | ~60 s |
| Quality rules → quarantine + work table | ~48 s |
| Ordered columnstore index (`MAXDOP 1`) | ~105 s |
| Partition `TRUNCATE` + `SWITCH` | **12–221 ms** |

**A real robustness test:** the PC rebooted in the middle of the December load. The log was left with that load `EN CURSO`
(in progress) and the December partition empty (the `SWITCH` is the last step and is atomic, so the fact table is never half
loaded). On the next run the procedure marked the interrupted load as `ERROR`, **skipped the 11 months already loaded** (same
`sha256`) and loaded December in 133 s. Everything is recorded in `rpt.auditoria_cargas`, including the interrupted load. The
automated tests also **force a reload of February** (`@forzar = 1`, 52 s) and check that the fact, the quarantine and the 27
checks stay identical.

## 🧹 Quality: quarantine and reconciliation against the source

The rules live in `qa.regla_calidad` (with their thresholds): changing a threshold requires no code change. Each trip gets
**the first rule it breaks**. Nothing is deleted.

| Rule | What it detects | Trips | % of total |
|---|---|---:|---:|
| R01 Date outside the period | Pickup outside the file's month (2002, 2008, 2009, 2026...) | 420 | 0.001% |
| R02 Non-positive duration | Drop-off equal to or before pickup | 13,510 | 0.03% |
| R03 Excessive duration | More than 6 hours (meter left running; most show ~24 h) | 21,994 | 0.05% |
| R04 Negative amount | Negative fare or total: dispute reversals and voids, not trips (−$16.7 M) | **733,732** | 1.78% |
| R05 Impossible distance | Negative or > 200 miles (there is one of 312,722) | 1,073 | 0.003% |
| R06 Impossible speed | Average above 80 mph | 12,056 | 0.03% |
| R07 Impossible fare | > $1,000, or > $250 for under 2 miles | 1,865 | 0.005% |
| R08 / R09 | Zone outside the catalog / required fields null | 0 | — |
| **Total in quarantine** | | **784,650** | **1.91%** |

**Monthly reconciliation against the Parquet files** (`rpt.cuadre_fuente`). The control totals are computed by Python with
Arrow, without going through SQL Server, and for each of the 12 months the following holds with **difference 0**:

- Parquet rows = fact + quarantine;
- sums of `total_amount`, `fare_amount`, `tip_amount` and `trip_distance` **to the cent** ($1,145,869,125.72 in total);
- null passenger counts;
- trips outside the month counted by Python = trips that rule R01 sends to quarantine in SQL (two independent
  implementations that agree).

![Quality and quarantine](reports/figures/08_calidad_cuarentena.png)

`qa.sp_validar_calidad` runs **27 checks** (reconciliation, audit, partitions, columnstore with no delta stores, rules,
referential integrity, marts that reconcile with the fact) and raises `THROW` if any fails: **27 of 27 OK**.

## 🗂️ Partitions, columnstore and sliding window

`pf_mes` is `RANGE RIGHT` on `fecha_key` (YYYYMMDD), with one boundary per month: **14 partitions**, 12 with data and **an empty
one at each end**. The empty ends are what make `SPLIT` and `MERGE` metadata-only operations.

**12-month sliding window** (`etl.sp_ventana_deslizante`), demonstrated on the real fact table and undone afterwards
(`lab.sp_demo_ventana_deslizante`):

| Step | Operation | Rows | Time |
|---|---|---:|---:|
| 2025-01 arrives: prepare its partition and an empty one to the right | `SPLIT RANGE (20250201)` | 0 | 2 ms |
| 2024-01 leaves to an archive table | `SWITCH PARTITION 2 TO dw.fact_viaje_archivo_202401` | **2,923,191** | **3 ms** |
| Close the gap on the left | `MERGE RANGE (20240101)` | 0 | 1 ms |
| Undo: reopen January | `SPLIT RANGE (20240101)` | 0 | 3 ms |
| January returns to the fact (with a trusted `CHECK`) | `SWITCH … TO dw.fact_viaje PARTITION 2` | **2,923,191** | **7 ms** |
| Remove the test boundary | `MERGE RANGE (20250201)` | 0 | 1 ms |

Six operations, **17 ms in total** (`reports/tablas/ventana_deslizante_log.csv`), to move almost 3 million rows out and back.
The procedures **abort** if a `SPLIT` or `MERGE` would move data.

### Rowstore vs. columnstore (the same 40.4 M rows)

Lab `lab.sp_comparar_almacenamiento`: the same table in three formats and 6 typical BI queries, each run cold
(`DBCC DROPCLEANBUFFERS`) and warm (best of 3).

| Storage | Space | Bytes per trip | Build time |
|---|---:|---:|---:|
| Rowstore (clustered B-tree, no compression) | 3.86 GB | 102.6 | 120 s |
| Rowstore + `DATA_COMPRESSION = PAGE` | 1.81 GB | 48.0 | 339 s |
| **Ordered clustered columnstore** | **1.13 GB** | **30.2** | ~105 s per month |

| Query (warm, ms) | Rowstore | Rowstore PAGE | **Columnstore** | Rowstore ÷ columnstore |
|---|---:|---:|---:|---:|
| C1 Trips and revenue per month | 14,532 | 19,875 | **800** | 18× |
| C2 Tip % by payment type | 13,289 | 20,307 | **452** | 29× |
| C3 Top 10 origin-destination routes | 10,061 | 16,633 | **1,329** | 7.6× |
| C4 Peak hours (join with `dim_fecha`) | 14,514 | 18,733 | **949** | 15× |
| C5 One month (filter on the partition key) | 631 | 1,040 | **36** | 18× |
| C6 Two hours of July 4 (filter on `recogida`) | 4,040 | 3,978 | **67** | **60×** |

Cold, the gap is similar: the rowstore reads **509,769 pages** (3.9 GB) from disk for any aggregation and the columnstore
between 1,400 and 11,000 in C1–C5 (40,747 in C6, mostly read-ahead). Three conclusions:

- **PAGE saves space but costs CPU**: it takes half the space of the uncompressed rowstore but is 30% to 65% slower warm (C1 to
  C5), because it decompresses every page it reads. The columnstore is smaller **and** faster because it compresses per
  column and runs in batch mode.
- **C6 shows segment elimination from `ORDER (recogida)`**: `SET STATISTICS IO` reports *Segment reads 1, segment skipped 43*.
  The rowstore, clustered on `fecha_key`, has no index on `recogida` and scans all 40 M rows.
- **Express effectively uses a single core**: CPU time is almost equal to elapsed time in every measurement. Even so, the
  columnstore answers any aggregation over the year in under 1.5 s.

During the lab the data file grew to **7.0 GB** (columnstore + rowstore copy + PAGE rebuild), still below the 10 GB in the
brief. The copy is dropped at the end.

![Rowstore vs. columnstore](reports/figures/09_rowstore_vs_columnstore.png)

## 📊 Findings

| Metric (valid 2024 trips) | Value |
|---|---|
| Trips | **40,385,070** (~110 thousand per day) |
| Total revenue collected | **$1,159 M** |
| Average ticket | **$28.71** (from $27.42 in January to $29.46 in December) |
| Average distance | **3.36 miles** |
| Recorded tips | **$136 M** (almost all by card: $132.9 M of $136 M) |

![Monthly KPIs](reports/figures/01_kpi_mensual.png)

**1. The peak hour is 6 p.m. every weekday, and 2 p.m. on Sundays.** Thursday at 6 p.m. is the busiest hour of the week
(**9,174 trips per hour** on average). Traffic shows on weekdays: from 3 p.m. to 6 p.m. the average speed drops to **~10 mph**,
against **~22 mph** at 4 a.m. The quietest hour of the year is Tuesday at 3 a.m. (194 trips per hour).

![Peak hours](reports/figures/02_horas_pico.png)

**2. Seasonality: summer and holidays empty the taxis; December fills them.** October is the month with the most demand (**121
thousand trips per day**) and August the least (94 thousand, the same as January). The 5 record days are in the Christmas
season (peak: **Friday, December 13, 156,648 trips**). Christmas (−54% vs. an average Wednesday), July 4 (−50%) and
Thanksgiving (−38%) are the emptiest days. Columbus Day and Veterans Day, by contrast, do not lower demand (+5% and +3%): they
are holidays on which the city works.

![Daily seasonality](reports/figures/03_estacionalidad_diaria.png)

**3. The yellow taxi is a Manhattan service, and an Upper East Side one in particular.** **88.6%** of trips start in Manhattan
and 9.3% in Queens (almost all airports). There are 50,406 origin-destination pairs with trips, but **505 routes (1%) account
for half of all trips** and 1,516 for 80%. The 4 most frequent routes are within the Upper East Side (South ↔ North, ~1 mile,
~$15).

![Top routes](reports/figures/04_rutas_top.png)

**4. Tips: 22% by card, with a huge geographic gap.** 75% of trips are paid by card, 94% of those leave a tip, and the tip
equals **22.0% of the fare**. Cash records 0%, but that is a gap in the data (the meter does not record it), not stinginess.
By pickup zone (card only), Upper East Side South and the Upper West Side leave **~24.6%**, while Brooklyn zones such as
Brownsville, East Flatbush or Canarsie leave **less than 1%**: almost nobody adds a tip on the screen there.

![Tips](reports/figures/05_propinas.png)

**5. Airports are 10.1% of trips but 27.6% of revenue.** JFK generates **2.26 M trips (5.6%) and 16.3% of revenue** with an
average ticket of **$83.65** (flat $70 fare to Manhattan + tolls and surcharges). LaGuardia brings 10.1% of revenue and Newark
1.2% with the highest ticket ($126.94). At JFK and LaGuardia, yellow taxis mostly **pick up** passengers (1.79 M departures
from JFK vs. 352 thousand arrivals). Newark is the reverse: 101 thousand trips to the airport and only 419 from it, because it
is in New Jersey, outside TLC jurisdiction. In July JFK reaches 18.9% of the month's revenue (summer tourism).

![Airports](reports/figures/06_aeropuertos.png)

**6. The price per mile rises because traffic is slower, not because the fare changed.** On the standard rate (unchanged in
2024), the base fare per mile for short trips (0.5–2 miles) rose from **$8.40 in January to $9.60 in December (+14.3%)**, while
their average speed fell from **7.9 to 6.4 mph**. The meter charges by distance or by time stopped or crawling, so a slower
trip costs more per mile. Summer is the proof: in July and August traffic eases (7.5–7.6 mph) and the price per mile **drops**
($8.61–8.69). For trips over 10 miles the effect is smaller (+5.0%).

![Price per mile](reports/figures/07_precio_por_milla.png)

## 🧠 Technical decisions

| Decision | Why |
|---|---|
| **Parquet → CSV with PyArrow**, money cast to `DECIMAL(12,2)` before writing | SQL Server cannot read Parquet. Converting the `double` to cents before the CSV makes Python's control total and SQL's sum **exact to the cent**, not "almost equal". The script counts values with more than 2 decimals (0 in 2024) and fails if a date carries fractional seconds |
| `pc.cast(timestamp, string)` instead of `strftime` | Same text, 0.3 s instead of 70 s per column: converting a month takes ~15 s (it would be ~190 s with `strftime`) |
| `BULK INSERT … FORMAT = 'CSV', ROWTERMINATOR = '0x0a'` | PyArrow writes `\n` line endings; without the explicit terminator SQL Server fails with the cryptic error 7301 (`IID_IColumnsInfo`) |
| **Monthly partition + `SWITCH`** to load | Reloading a month means replacing a partition: idempotent by construction, and the fact is never half loaded. The `sha256` in the log avoids reloading what did not change |
| **Clustered columnstore `ORDER (recogida)`** (SQL Server 2022+) | ~30 bytes per trip and batch mode. The ordering makes each segment cover a narrow date range, so date and hour filters skip whole segments |
| **Empty ends** on the partition function | `SPLIT` and `MERGE` on empty partitions are metadata only; on partitions with data they move rows. The procedures verify this and abort |
| **No declared foreign keys** on the fact | `SWITCH` requires identical tables, and validating FKs on every 3.5 M-row load is expensive. Integrity is verified by 3 checks after each load |
| TLC **natural keys** in the dimensions (`smallint`/`tinyint`) | Direct lineage with the source; an undocumented code enters as an **inferred member** instead of losing the trip |
| Null surcharges (`congestion_surcharge`, `Airport_fee`) → 0 in the fact | They are only null on flex-fare records; they do not affect the control totals (total, fare, tip and distance) |
| A single classification function for quarantine and fact | The two branches cannot use different criteria: fact + quarantine always add up to the file |
| Marts computed in **one aggregated pass** + windows over the result | Window functions run over hundreds or thousands of aggregated rows, not 40 M. All marts compute in ~1 min |
| `APPROX_PERCENTILE_CONT` for medians | `PERCENTILE_CONT` sorts millions of rows per group and spills to `tempdb` on Express |
| Zone exposed **twice** in `rpt` (pickup and drop-off) | Role-playing dimension: in Power BI it avoids inactive relationships and `USERELATIONSHIP` |
| 10 GB? | The brief assumed Express's 10 GB limit. **SQL Server 2025 Express raises it to 50 GB** (I checked by creating a 12 GB database). Either way the design fits comfortably: the full fact takes **1.13 GB**, the database uses **1.2 GB** and the data file peaked at **7.0 GB** (during the rowstore lab, which is dropped afterwards) |

## ⚠️ Limitations

- **Yellow taxis only.** The data do not include green taxis or for-hire vehicles (FHV), that is, **neither Uber nor Lyft**,
  which today carry most of the city's trips. The conclusions on demand, peak hours and price describe the yellow taxi, not
  mobility in New York.
- **One year only (2024).** Seasonality is seen over a single cycle: calendar effects cannot be separated from a trend or
  compared with other years.
- **Measured on one machine.** All timings (load, `SWITCH`, sliding window, rowstore vs. columnstore) come from a Ryzen 5 4600G
  with SQL Server 2025 Express and a ~1.4 GB buffer pool. They are useful to compare formats with each other, not as absolute
  figures on other hardware. Warm queries are the best of 3 attempts; cold ones are a single measurement.
- **The quarantine rules are my own criteria.** The thresholds (6 hours, 80 mph, 200 miles, $1,000) are reasonable but not
  official; changing them moves the line between fact and quarantine (they are in `qa.regla_calidad`). Negative amounts (R04)
  are set aside as reversals, so the analyzed revenue does not net them out.
- **Cash tips are not recorded**, so the average tip underestimates what is actually left; the zone analysis uses card
  payments only.
- **No declared foreign keys** on the fact (required for `SWITCH`): referential integrity depends on the quality checks, not on
  the engine.

## 📈 Power BI views (`rpt`)

| View | Use |
|---|---|
| `rpt.fact_viajes` + `dim_fecha`, `dim_hora`, `dim_zona_origen`, `dim_zona_destino`, `dim_proveedor`, `dim_tipo_pago`, `dim_tarifa` | Star schema (DirectQuery on the columnstore) |
| `rpt.kpi_mensual`, `rpt.demanda_diaria`, `rpt.horas_pico` | Demand and seasonality (Import: a few KB) |
| `rpt.rutas_top`, `rpt.aeropuertos`, `rpt.propinas_por_pago`, `rpt.propinas_por_zona`, `rpt.precio_por_milla` | Business analysis |
| `rpt.auditoria_cargas`, `rpt.cuarentena_por_mes`, `rpt.cuadre_fuente`, `rpt.benchmark_almacenamiento` | Data governance and performance |

## 🚀 How to reproduce

Full guide, with 12 interview questions: **[docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md)** (Spanish).

```powershell
# 1. Environment and data (~5 min: 12 Parquet files, ~680 MB → 12 CSV, ~5 GB)
py -3.14 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python scripts\descargar_datos.py

# 2. Read permission on data\ for the SQL Server service account
icacls data /grant 'NT Service\MSSQL$SQLEXPRESS:(OI)(CI)RX' /T

# 3. Full T-SQL pipeline (~45 min of loading + ~20 min for the rowstore/columnstore lab)
#    The launcher resolves the folder path and passes it to sqlcmd as the "Proyecto" variable
.\ejecutar.ps1                  # add -SinBenchmark to skip the lab

# 4. Figures and tests
.venv\Scripts\python scripts\generar_graficos.py
.venv\Scripts\python -m pytest
```

Without the launcher, step 3 is equivalent to this `cmd` command (the folder path is a parameter; the quotes around the value
are required and the path cannot contain spaces):

```bat
sqlcmd -S "localhost\SQLEXPRESS" -E -C -I -b -f 65001 -v Proyecto="%CD%" BenchmarkCompleto=1 -i sql\00_EJECUTAR_TODO.sql
```

`BenchmarkCompleto=0` skips the rowstore/columnstore lab.

## 📁 Structure

```
├── ejecutar.ps1                 launcher: resolves the path and runs the full pipeline
├── LICENSE                      MIT (code)
├── data/
│   ├── raw/                     Parquet and CSV (not in Git)
│   └── cifras_control.json      rows, sums and sha256 of each Parquet file (computed with Arrow)
├── docs/GUIA_PASO_A_PASO.md     step-by-step run and interview questions
├── reports/
│   ├── figures/                 10 figures generated from the rpt views
│   └── tablas/                  results as CSV (reconciliation, quarantine, routes, peak hours, benchmark...)
├── scripts/
│   ├── descargar_datos.py       download, Parquet → CSV, control totals
│   ├── generar_graficos.py      figures and tables from SQL Server
│   └── conexion.py
├── sql/
│   ├── 00_EJECUTAR_TODO.sql     full pipeline (SQLCMD mode)
│   ├── 01–02                    database, staging, control totals (OPENJSON), audit
│   ├── 03–04                    dimensions, partitioned fact + columnstore, rules, quarantine
│   ├── 05                       idempotent incremental load (BULK INSERT → SWITCH)
│   ├── 06                       sliding window (SPLIT / SWITCH / MERGE)
│   ├── 07                       analysis with window functions (mart.*)
│   ├── 08                       Power BI views
│   ├── 09                       27 quality checks
│   ├── 10–11                    rowstore vs. columnstore lab and sliding window demo
│   └── 12                       queries behind each finding
└── tests/                       pytest: conversion, reconciliation, negative test, idempotency, reload, partitions, views
```

## 📚 Data source and license

**NYC Taxi & Limousine Commission – TLC Trip Record Data** (Yellow Taxi, January to December 2024):
[official page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) ·
[data dictionary](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf) · files
`https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-MM.parquet` and
[zones](https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv).
New York City open data, free to use under the [NYC Open Data Terms of Use](https://www.nyc.gov/home/terms-of-use.page).
Amounts in US dollars. The records do not identify passengers or drivers.

**Licenses:** the **code** in this repository is [MIT](LICENSE); the TLC **data** keep their own terms of use (above) and are
not redistributed here: they are downloaded with `scripts/descargar_datos.py`.

## 👤 Author

**Erick Guarnizo** · Systems Engineer · [LinkedIn](https://www.linkedin.com/in/erick-g-571a7b3b4)
