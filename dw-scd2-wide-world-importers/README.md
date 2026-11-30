🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# WideWorldImporters: incremental DW and SCD type 2 in SQL Server

A reproducible data warehouse built from the official **WideWorldImporters** OLTP database. It models sales, purchases and
daily inventory, keeps customer and product history with SCD2, loads increments using watermarks and exposes views in `rpt`
ready for Power BI.

![SQL Server](https://img.shields.io/badge/SQL%20Server-2025%20Express-CC2927?logo=microsoftsqlserver&logoColor=white)
![Tests](https://img.shields.io/badge/pytest-6%20passing-brightgreen)
![Quality](https://img.shields.io/badge/checks-18%2F18%20OK-brightgreen)

## Measured results

Real local run on the official backup restored clean, followed by a simulation of changes (`sql/08_simular_cambios.sql`):

| Metric | Result |
|---|---:|
| Sales lines | 228,280 = 228,265 from the backup + 15 simulated |
| Purchase lines | 8,367 |
| Daily stock snapshots | 227 |
| Customer versions | 713 = 663 initial + 50 created by the simulation |
| Product versions | 327 = 227 initial + 100 created by the simulation |
| Full load (median of 5) | 2,979.3 ms; 228,265 sales lines |
| Incremental with no changes (median of 5) | 26.8 ms; 0 rows and 0 versions |
| Incremental for a typical day (median of 5) | 106.5 ms; 210 lines, 5 customers and 5 products changed |
| Incremental for the simulation (1 run) | 119 ms; 15 lines, 50 + 100 new versions |
| Products with inventory coverage computed | 227 of 227 (median 5,452.7 days) |
| Checks | 18 OK, 0 FAIL |
| Tests | 6 pass |

The figures are generated from the database, not typed by hand: [metricas.json](reports/metricas.json),
[checks](reports/tablas/controles_calidad.csv), [runs](reports/tablas/ejecuciones.csv),
[timings](reports/tablas/tiempos_carga_resumen.csv) and [stock](reports/tablas/stock_cobertura.csv).

**228,280 lines vs. the 228,265 in the [profile](docs/perfil_oltp.md).** The profile was taken on the freshly restored
backup; the simulation adds 5 invoices with 15 lines (827.25 USD). In [ventas_anuales.csv](reports/tablas/ventas_anuales.csv)
those lines are shown separately, with `origen = simulación SQL_03` and year 2026 (the run date); they are not WWI sales and
figure 1 excludes them. The year 2016 in the backup only covers January to May.

![Sales per year](reports/figures/01_ventas_por_anio.png)

### The historical vs. current difference is a demonstration, not a finding

The simulation deliberately changes the category of the first 50 customers (all were *Novelty Shop* and become *Agent*) to
prove that SCD2 works. That is why, when sales are attributed to today's category, *Novelty Shop* loses 15,563,997.65 USD
(18,029 lines) that move to *Agent*. The test script creates that difference, not the business: what it shows is that each
fact keeps the customer version that was valid when it was invoiced.

- The 18,029 lines before the change still point to the original version (historical category *Novelty Shop*).
- Only the 15 simulated lines, invoiced after the change, use the new versions: 827.25 USD with historical category *Agent*.

Details in [categorias_historica_actual.csv](reports/tablas/categorias_historica_actual.csv) and `scd2_demo` in
[metricas.json](reports/metricas.json).

![History vs. current category](reports/figures/02_scd2_historica_vs_actual.png)

### SCD2 versions: closes and opens

Each change in a tracked attribute closes the current version and opens a new one. `audit.ejecucion` counts both separately:

| Run | Customer closes | Customer opens | Product closes | Product opens |
|---|---:|---:|---:|---:|
| Full load | 0 | 663 (initial versions) | 0 | 227 (initial versions) |
| Simulation incremental | 50 | 50 | 100 | 100 |

In other words, the simulation creates **50 new customer versions and 100 product versions**. Each new version means one close
and one open, so adding both columns would count 100 and 200: the correct number is the opens.

### Load times

[`scripts/medir_tiempos.py`](scripts/medir_tiempos.py) repeats each scenario 5 times and stores every run in
[tiempos_carga.csv](reports/tablas/tiempos_carga.csv). The "typical day" copies, as today's invoices, those of a real day in the
backup with the median number of lines per day (210) and changes 5 customers and 5 products. Everything happens inside a
transaction that is rolled back, so the source is not altered. The duration is the one `etl.sp_cargar` records in
`audit.ejecucion`. The first incremental with no changes took 283.4 ms with a cold cache; that is why the median is reported.

![Full and incremental loads](reports/figures/03_tiempos_carga.png)

### Inventory coverage and turnover

`rpt.stock_actual` computes the units sold in the 365 days before the **date the stock snapshot describes**: `LastEditedWhen`
of `Warehouse.StockItemHoldings`, 2016-05-31, which matches the last sale in the backup. Anchoring it to the run date (2026)
would leave the window empty, because the backup ends in 2016. It also sums by product, not by version, to include sales of
products with SCD2 history.

All 227 products have coverage and turnover. The values are high (median 5,452.7 days; only 12 products at 90 days or less)
because the source inventory is high: 221 of 227 products have stock above their target. For example, product 1 has 175,609
units, a target of 100 and 1,763 sold in the year. It is a property of the sample data, not a calculation error.

## Architecture

```mermaid
flowchart LR
 A[WWI OLTP restored] --> B[stg: views over the OLTP]
 B --> C[etl.sp_cargar]
 C --> D[dw: 6 dimensions + 3 facts]
 C --> E[audit: watermarks, runs, checks]
 D --> F[rpt: Power BI views]
 F --> G[CSV + PNG]
```

**`stg` are views, not tables.** The restored OLTP lives on the same instance, so `etl.sp_cargar` reads customers, products,
sales lines, purchase lines and stock through `stg` views. The views fix the column contract and the grain without duplicating
about 230 thousand rows, and the watermark is applied when they are read. The small reference tables (cities, employees,
suppliers, categories) are read directly. If the source were on another server, `stg` would be materialized as landing tables.

The full grain and diagram are in [docs/modelo_datos.md](docs/modelo_datos.md); the profile of the four OLTP areas is in
[docs/perfil_oltp.md](docs/perfil_oltp.md) (both in Spanish).

## Reproduce

```powershell
py -3.14 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python scripts\descargar_datos.py
icacls data\raw /grant 'NT Service\MSSQL$SQLEXPRESS:(OI)(CI)RX' /T
$bak=(Resolve-Path data\raw\WideWorldImporters-Full.bak); $variable='BackupPath="'+$bak+'"'
sqlcmd -S "localhost\SQLEXPRESS" -E -C -b -v $variable -i sql\01_restaurar_fuente.sql
.venv\Scripts\python scripts\medir_tiempos.py
sqlcmd -S "localhost\SQLEXPRESS" -E -C -I -b -f 65001 -i sql\00_EJECUTAR_TODO.sql
sqlcmd -S "localhost\SQLEXPRESS" -E -C -I -b -f 65001 -i sql\08_simular_cambios.sql
.venv\Scripts\python scripts\generar_reportes.py
.venv\Scripts\python -m pytest
```

`medir_tiempos.py` is optional and must run before `00_EJECUTAR_TODO.sql`, because it rebuilds `DW_WWI` several times. If the
source already contains the simulation, it refuses to measure.

> **Important: restore the source before running `00_EJECUTAR_TODO.sql` again.** `08_simular_cambios.sql` modifies the local
> copy of WideWorldImporters. If the DW is rebuilt afterwards without restoring the `.bak`, the full load takes the already
> changed attributes as the initial version since 1900: the 50 customers become *Agent* for their whole history and the SCD2
> demonstration is lost. To start clean:
>
> ```powershell
> sqlcmd -S "localhost\SQLEXPRESS" -E -C -b -Q "ALTER DATABASE WideWorldImporters SET SINGLE_USER WITH ROLLBACK IMMEDIATE; DROP DATABASE WideWorldImporters;"
> $bak=(Resolve-Path data\raw\WideWorldImporters-Full.bak); $variable='BackupPath="'+$bak+'"'
> sqlcmd -S "localhost\SQLEXPRESS" -E -C -b -v $variable -i sql\01_restaurar_fuente.sql
> ```

**Tests.** [tests/test_dw.py](tests/test_dw.py) are integration tests: they need a local SQL Server Express (or the
`SQL_SERVER` variable), ODBC Driver 18 and `DW_WWI` built; without a connection they are skipped. They check reconciliation
with the OLTP, that every fact points to the version valid on its date, that the SCD2 hash ignores untracked attributes and
detects tracked ones, point-in-time lookup, idempotency of the incremental load and the quality checks. They do not depend on
the simulation. The ones that run the ETL do so inside a transaction that is rolled back, so they write nothing to `audit` or
the OLTP.

The guide explains the order, idempotency, SCD2 and 10 interview questions:
[docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md) (Spanish).

## Structure

```text
data/raw/       127 MB .bak backup (ignored by Git; only .gitkeep remains)
data/fuente.json  backup metadata: URL, license, size and SHA-256
docs/           profile, model and guide
reports/        generated metrics, CSV and figures
scripts/        resumable download, connection, timing and export
sql/            restore, model, ETL, views, quality (06), queries and simulation
tests/          real integration through pyodbc
```

## Source and license

Backup from [Microsoft SQL Server Samples — Wide World Importers](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/wide-world-importers),
published under the MIT license. The downloaded file is 127,111,168 bytes and its SHA-256 is
`e842bad6ce02f74f166947e559dab1b476edd7eaae3da2ab9e3f522f1dd87124` (also in `data/fuente.json`).

**Licenses:** the **code** in this repository is [MIT](LICENSE) (copyright Erick Guarnizo). The **data** (the
WideWorldImporters backup) belong to Microsoft and keep their own license, also MIT; they are not redistributed here but
downloaded with `scripts/descargar_datos.py`.

## Limitations

- SQL Server Express does not include SQL Agent; external scheduling is documented but not configured.
- The historical inventory snapshot starts when the project runs and reflects the backup's stock as of 2016-05-31.
- The dimension watermark uses `ValidFrom` from the temporal tables, which records the start of the transaction. A long OLTP
  transaction that starts before the cutoff and commits after it would be missed; in production an overlap margin or Change
  Tracking would be advisable.
- The simulation only modifies the restored local copy and is undone by restoring the clean backup again (command above).
