🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# 🛒 Online retail customers: RFM, cohorts and retention in T-SQL

Customer analysis for a UK online store (gifts and homeware, many wholesale customers) with **1,067,371 invoice lines from Dec
2009 to Dec 2011**. The whole pipeline is written in **T-SQL on SQL Server**: loading with `BULK INSERT`, cleaning documented
line by line, a star schema, **RFM segmentation with `NTILE`**, **monthly cohorts** with a retention matrix, returns, **basket
analysis** and views ready for Power BI. Each stage is reconciled against the control totals of the original file.

![SQL Server](https://img.shields.io/badge/SQL%20Server-2025%20Express-CC2927?logo=microsoftsqlserver&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-NTILE%20%7C%20PIVOT%20%7C%20windows-blue)
![Lines](https://img.shields.io/badge/lines-1%2C067%2C371-success)
![Checks](https://img.shields.io/badge/quality%20checks-27%2F27%20OK-brightgreen)
![Tests](https://img.shields.io/badge/pytest-27%20passing-brightgreen)

---

## 📌 Problem

The sales team wants to know **who its best customers are, how many come back, what a new customer is worth and which
products should be sold together**. The data come as a 45 MB Excel file with two sheets and cannot be analyzed as they are:

- **Returns** are mixed with sales: invoices starting with `C` and negative quantities.
- **23% of the lines have no customer**.
- There are **duplicates**: the two sheets overlap from December 1 to 9, 2010.
- There are codes that are not products: shipping, Amazon fees, manual adjustments and bad-debt adjustments.

Summed without cleaning, the results are inflated and the segments are wrong.

## 🏗️ Architecture

```mermaid
flowchart LR
    A[UCI Online Retail II<br/>Excel, 2 sheets] -->|descargar_datos.py<br/>CSV + control totals| B[(stg<br/>text)]
    B -->|sp_limpiar<br/>typing + 6 rules| C[(limpio<br/>1 row = 1 line of the file<br/>with exclusion reason)]
    C -->|sp_cargar_modelo| D[(dw<br/>star: 4 dimensions<br/>+ columnstore fact)]
    D --> E[(mart<br/>RFM · cohorts ·<br/>returns · basket)]
    D & E --> F[rpt<br/>13 views] --> G[Power BI]
    D & E --> H[qa.sp_validar_calidad<br/>27 checks]
    F --> I[generar_graficos.py<br/>README figures]
```

| Layer | Contents |
|---|---|
| `stg` | The CSV as is (all text), with source sheet and row for lineage |
| `limpio` | The 1,067,371 typed lines. **None is deleted**: each carries `motivo_exclusion` (NULL if it enters the model) |
| `dw` | `fact_linea` (grain: invoice line; returns as negatives) + `dim_fecha`, `dim_cliente`, `dim_producto`, `dim_pais` |
| `mart` | `cliente_rfm`, `regla_segmento`, `cohorte_mes`, `devolucion_linea`, `canasta_par` |
| `rpt` | Spanish-named views for Power BI: the only thing the report reads |
| `qa` | Source control totals, load log and check results |

## 🧹 Cleaning: real data problems and how they were solved

| Problem found during profiling | Lines | Decision |
|---|---:|---|
| **The two sheets overlap** from Dec 1 to 9, 2010 (22,523 identical lines in both) | 22,523 | Duplicate: the line from the older sheet is kept |
| Exact duplicates within the same sheet (all 8 columns equal) | 11,812 | Duplicate: the first is kept |
| Codes that are not products: `POST`, `DOT`, `M`, `AMAZONFEE`, `BANK CHARGES`, `CRUK`, `gift_*` vouchers... | 5,812 | Out of the model (not product sales); kept in `limpio.codigo_especial` |
| Negative quantity **without** a `C` invoice and price 0 ("damaged", "lost", "check"...) | 3,393 | Warehouse movements, not customer returns |
| Price 0 on normal invoices | 2,571 | Out: they generate no revenue and do not represent a purchase |
| `A` invoices "Adjust bad debt" (−£147,614) | 6 | Accounting adjustment, out |
| `C` invoices (cancellations/returns) | 17,914 valid | **In**, with negative quantity and amount (`es_devolucion = 1`) |
| Lines without `Customer ID` | 227,089 valid | **In** (they are £2.57 M of real revenue, 13.6%) with customer `-1`; excluded from RFM and cohorts |
| 599 product codes with several descriptions | — | `dim_producto` uses the most frequent description |

![Cleaning reconciliation](reports/figures/07_reconciliacion_limpieza.png)

## ✅ Run results (real figures)

| Metric | Value |
|---|---|
| Lines in the file (2 sheets) | **1,067,371** (525,461 + 541,910) |
| Lines in the star schema | **1,021,254** (95.68%) |
| Reconciliation source = model + excluded | rows, units and amount (**£19,287,250.57**): difference **0** |
| Quality checks | **27 of 27 OK** |
| Automated tests (pytest) | **27 pass**, including a negative test that alters an amount and checks that the control catches it |
| `BULK INSERT` of the 116 MB CSV | **~4 s** |
| Full pipeline from scratch (`00_EJECUTAR_TODO.sql`) | **~5 min** |
| Sales invoices · customers · products · countries | 39,516 · 5,875 · 4,738 · 43 |

![Quality checks](reports/figures/08_controles_calidad.png)

## 📊 Findings

| Metric | Value |
|---|---|
| Gross product sales | **£19.64 M** |
| Returns | **£716 thousand** (3.65% of sales) |
| Net sales | **£18.93 M** |
| Average ticket per invoice | **£497** |
| Revenue from unidentified customers | **13.6%** |

![Monthly sales](reports/figures/01_ventas_mensuales.png)

**1. Extreme Pareto.** 20% of customers generate **76.8%** of net revenue (0.7677 in `pareto_clientes.csv`), and just 58
customers (1%) generate **31.1%**. Ireland brings 3.2% of sales with only **3 customers**: they are wholesalers
(`mercados_top.csv`).

**2. RFM: two segments carry the business.** *Champions* and *Loyal* are 34% of customers and make **81%** of revenue.
*Hibernating* is the largest segment (26% of customers) and brings only 3.2%.

![RFM segments](reports/figures/02_segmentos_rfm.png)

| Segment | Customers | % revenue | Average recency | Average invoices | Suggested action |
|---|---:|---:|---:|---:|---|
| Champions | 838 | 52.6% | 9 days | 19.0 | Reward, early access |
| Loyal | 1,150 | 28.4% | 66 days | 9.8 | Cross-sell, loyalty |
| At risk | 741 | 6.2% | 369 days | 3.9 | Win-back campaign |
| **Can't lose them** | **74** | **3.1%** | **331 days** | **16.1** | **Direct contact** |
| Hibernating | 1,527 | 3.2% | 457 days | 1.3 | Cheap reactivation or let go |

> **74 "Can't lose them" customers** bought 16 times on average (£6,868 each) and have not come back for almost a year. They
> add up to **£508 thousand**: the call list with the best return for the sales team.

**3. Retention: 1 in 5 comes back the next month.** Excluding the censored cohort, average retention is **20.7% in month 1**,
**17.3% in month 6** and **17.9% in month 12**. **27.6%** of customers bought only once. The Dec 2009 cohort shows 35–50%
because the file starts that month and mixes in customers who were already old. That is censoring bias, not a better
acquisition month, so it is flagged and excluded from the averages (figures in `retencion_promedio.csv`).

![Retention by cohort](reports/figures/03_retencion_cohortes.png)

**4. Seasonality inside the matrix.** Autumn 2011 appears as a darker diagonal. The September, October and November 2010
cohorts were at 8–15% retention and jump to **23%, 19% and 25%** exactly in their month 12: the Christmas season reactivates
dormant customers.

**5. Not all new customers are worth the same.** At 12 months, a customer acquired in January 2010 accumulates **£2,136** net,
and one acquired in November 2010 only **£1,035**: half. Customers who arrive in the Christmas season buy once and leave.
Acquisition cost should be measured per cohort, not just on average.

![Cumulative revenue by cohort](reports/figures/04_ingreso_acumulado_cohortes.png)

**6. Two typing errors explain a third of the returns.** An order of **80,995 units** of "Paper Craft, Little Birdie"
(£168,470) was cancelled **12 minutes later**, and another of **74,215** ceramic jars (£77,184) was cancelled 16 minutes later.
Together they are **34%** of all returned value. Without them the return rate drops from 3.65% to ~2.4%. Also, **64%** of the
returned value comes back within the first 7 days (median: 10 days; `devoluciones_plazo.csv`), and Spain has the highest rate
among the relevant markets (**13.3%**; `devoluciones_por_pais.csv`).

![Returns](reports/figures/05_devoluciones.png)

**7. Basket: people buy collections, not single products.** The most frequent pair (Jumbo Bag Pink Polkadot + Jumbo Bag Red
Retrospot) appears in **1,428 invoices**, with lift 6.3. The highest lifts are variants of the same line: *Skull* cups and
plates (**lift 77**, confidence 81%), pink and green *Regency* plates (lift 74), *Poppy's Playhouse* rooms. The recommendation
is to sell by collection (packs and "complete the set") rather than recommend single products.

![Product pairs](reports/figures/06_canasta_pares.png)

The figures for findings 1, 3 and 6 that do not come from a chart are in `reports/tablas/` (`pareto_clientes.csv`,
`mercados_top.csv`, `retencion_promedio.csv`, `devoluciones_por_pais.csv`, `devoluciones_plazo.csv`), generated by
`scripts/exportar_hallazgos.py` from the `rpt` views and the marts.

## 🧠 Technical decisions

| Decision | Why |
|---|---|
| **Delete nothing during cleaning**: each line carries a `motivo_exclusion` | It allows reconciling source = model + excluded by rows, units and amount. Any exclusion can be audited and reverted |
| **Control totals computed outside SQL** (Python reads the Excel file) and read with `OPENROWSET … SINGLE_CLOB` + `OPENJSON` | The control is independent of the engine being controlled |
| Returns **inside** the fact, as negatives | `SUM(importe)` gives net sales with no extra logic in Power BI; `es_devolucion` separates gross and returned |
| Null customers **inside** the fact with key `-1` | They are 13.6% of revenue: excluding them would underestimate sales. They are only excluded from per-customer analyses |
| `NTILE(5)` with an **explicit tiebreaker** (F is broken by amount, everything ends with `cliente_id`) | 27.6% of customers have frequency 1 and `NTILE` splits ties arbitrarily. The tiebreaker makes the result deterministic and meaningful to the business. A check verifies that quintiles differ by at most 1 customer |
| Segment rules as **data** (`mart.regla_segmento`) | The business can change the R×F map without touching code. A check guarantees that all 25 combinations have exactly one segment |
| Cohort matrix in **long format** + dynamic `PIVOT` | Long format is what Power BI needs (matrix with conditional formatting). The `PIVOT` is only for reading it in SSMS |
| Full cohort × month grid (`LEFT JOIN`) | Months with no activity stay at 0% instead of disappearing, so average retention is not inflated |
| Basket with a **bounded self-join** (products in ≥ 200 invoices, pairs with ≥ 100) on indexed temp tables | The self-join grows with the square of products per invoice. Bounded, it takes under 1 min and produces 28,635 pairs |
| Days until return with `MAX() OVER (… ROWS UNBOUNDED PRECEDING)` | A single pass over the fact instead of 18 thousand `OUTER APPLY` calls |
| Fact with a **clustered columnstore** + nonclustered PK | Fast aggregations without giving up the uniqueness of `linea_id` (lineage back to the Excel row) |
| `qa.sp_validar_calidad` raises `THROW` on alerts | The pipeline and the tests fail visibly: nothing passes silently |

## ⚠️ Limitations

- **One retailer, from another country and another era.** It is a UK wholesale and retail store between 2009 and 2011; the
  retention, seasonality and basket patterns cannot be extrapolated to another business without review.
- **The Dec 2009 cohort is censored and Dec 2011 is incomplete** (9 days). They are flagged and excluded from the retention
  averages, but that leaves few cohorts in the distant months (11 cohorts at month 12).
- **13.6% of revenue has no customer.** It counts in sales, but not in RFM, cohorts or retention, which measure identified
  customers only.
- **Retention = buying again in that exact month.** It does not distinguish someone who comes back two months later; a
  wholesale customer who buys every quarter shows months at 0%.
- **RFM with quintile cuts** (`NTILE`): the cuts depend on this file's distribution and the segment map
  (`mart.regla_segmento`) is my own criterion, not a standard.
- **Cleaning exclusions are documented decisions, not truths.** Price 0, special codes and warehouse movements are set aside
  by criterion; each keeps its `motivo_exclusion` so it can be reverted.
- **Returns are not linked to their original invoice.** The file does not allow it: days until return are computed against
  the customer's last earlier purchase of the same product, and 1,858 lines have no earlier purchase in the file (bought before
  Dec 2009).
- **Association only, not causation.** Basket lift shows what is bought together, not what would sell more if recommended.

## 📈 Power BI views (`rpt`)

| View | Use |
|---|---|
| `rpt.fact_ventas` + `rpt.dim_fecha`, `rpt.dim_cliente`, `rpt.dim_producto`, `rpt.dim_pais` | Star schema. `dim_cliente` already carries the RFM segment to filter any visual |
| `rpt.kpi_mensual` | Gross/net sales, returns, invoices, active customers, ticket, return rate |
| `rpt.rfm_cliente`, `rpt.rfm_segmentos` | Per-customer detail and per-segment summary with suggested action |
| `rpt.cohorte_retencion` | Matrix (cohort × month) with censoring and incomplete-month flags |
| `rpt.devoluciones_producto`, `rpt.devoluciones_pais`, `rpt.devoluciones_tiempo` | Return rates and days until return |
| `rpt.canasta_pares` | Pairs with support, confidence and lift |

## 🚀 How to reproduce

Full guide, with interview questions: **[docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md)** (Spanish).

```powershell
# 1. Environment and data (~3 min: downloads 45 MB and converts the Excel file to CSV)
py -3.14 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python scripts\descargar_datos.py

# 2. Read permission on data\ for the SQL Server service account
icacls data /grant 'NT Service\MSSQL$SQLEXPRESS:(OI)(CI)RX' /T

# 3. Full T-SQL pipeline (~5 min)
#    The launcher resolves the folder path and passes it to sqlcmd as the "Proyecto" variable
.\ejecutar.ps1

# 4. Figures, findings tables and tests
.venv\Scripts\python scripts\generar_graficos.py
.venv\Scripts\python scripts\exportar_hallazgos.py
.venv\Scripts\python -m pytest
```

Without the launcher, step 3 is equivalent to this `cmd` command (the folder path is a parameter; the quotes around the value
are required and the path cannot contain spaces):

```bat
sqlcmd -S "localhost\SQLEXPRESS" -E -C -I -b -f 65001 -v Proyecto="%CD%" -i sql\00_EJECUTAR_TODO.sql
```

Figures to verify your run: **[docs/cifras_control.md](docs/cifras_control.md)**

## 📁 Structure

```
├── ejecutar.ps1                 launcher: resolves the path and runs the full pipeline
├── LICENSE                      MIT (code)
├── data/
│   ├── raw/                     Excel, zip and CSV (not in Git)
│   └── cifras_control.json      rows, units and amount per sheet, computed from the Excel file
├── docs/                        step-by-step guide and control totals
├── reports/
│   ├── figures/                 8 figures generated from the rpt views
│   └── tablas/                  results as CSV (retention matrix, segments, pairs...)
├── scripts/
│   ├── descargar_datos.py       download, Excel → CSV, control totals
│   ├── generar_graficos.py      figures from SQL Server
│   ├── exportar_hallazgos.py    CSV with the README figures that do not come from a chart
│   └── conexion.py
├── sql/
│   ├── 00_EJECUTAR_TODO.sql     full pipeline (SQLCMD mode)
│   ├── 01–03                    database, staging, BULK INSERT + control totals
│   ├── 04                       documented cleaning (6 rules)
│   ├── 05                       star schema
│   ├── 06–09                    RFM, cohorts, returns, basket
│   ├── 10                       Power BI views
│   ├── 11                       27 quality checks
│   └── 12                       queries behind each finding
└── tests/                       pytest: checks, negative test, RFM, cohorts, basket, views
```

## 📚 Data source and license

**Online Retail II**: Chen, D. (2012). UCI Machine Learning Repository.
[https://doi.org/10.24432/C5CG6D](https://doi.org/10.24432/C5CG6D) ·
[download](https://archive.ics.uci.edu/static/public/502/online+retail+ii.zip).
License **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. Amounts in pounds sterling (GBP). `Customer ID` values
are anonymous identifiers.

**Licenses:** the **code** in this repository is [MIT](LICENSE); the Online Retail II **data** keep their own license (CC BY
4.0, with attribution to Chen, D., 2012) and are not redistributed here: they are downloaded with
`scripts/descargar_datos.py`.

## 👤 Author

**Erick Guarnizo** · Systems Engineer · [LinkedIn](https://www.linkedin.com/in/erick-g-571a7b3b4)
