🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# On-time performance of US commercial flights in PostgreSQL (2024)

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17.11_(Docker)-336791?logo=postgresql&logoColor=white)](docker-compose.yml)
[![Flights](https://img.shields.io/badge/Flights_2024-7%2C079%2C061-0f4c81)](data/cifras_control.json)
[![Partitions](https://img.shields.io/badge/Partitions-13_(RANGE_by_month)-6250d6)](sql/04_modelo_estrella.sql)
[![Checks](https://img.shields.io/badge/SQL_checks-15%2F15_OK-16a34a)](sql/11_verificaciones.sql)
[![Tests](https://img.shields.io/badge/pytest-psycopg-0284c7)](tests/)

**Question:** which airlines, airports, hours and routes concentrate the delays of US flights, why are they delayed, and how far
does a delay propagate to the same aircraft's next flights? And on the technical side: how much do partitioning, BRIN and
partial indexes and a materialized view help in PostgreSQL, measured with `EXPLAIN (ANALYZE, BUFFERS)`?

**Data:** 7,079,061 flights from January to December 2024 by the 15 airlines that report to the Department of Transportation
(*Reporting Carrier On-Time Performance*, Bureau of Transportation Statistics). The 12 monthly ZIP files (354 MB) are loaded
with `COPY` into PostgreSQL 17.11 inside Docker; 7,078,250 flights pass the quality checks and 811 (0.011%) go to quarantine.

> The figures in the Spanish README are written by `scripts/generar_readme.py` from `reports/` and `data/cifras_control.json`,
> and a test checks that it matches those files; this English page is a translation of the same run. Container with 4 GB of
> memory, `shared_buffers = 1GB`, `work_mem = 64MB` and up to 2 parallel workers, on a Ryzen 5 4600G with an SSD.
> Milliseconds depend on the machine; pages read hardly do.

---

## 1. Results

| Indicator (2024) | Value |
| :--- | ---: |
| Scheduled flights (after quarantine) | 7,078,250 |
| On time (arrive less than 15 min late) | **77.92%** |
| Cancelled | 96,285 (1.36%) |
| Diverted | 17,009 (0.24%) |
| Average arrival delay (flights that arrived) | 7.09 min |
| Origin airports · days | 348 · 366 |

- **Airlines:** the most punctual is Republic Airline (YX, 84.2%) and the least punctual Frontier Airlines Inc. (F9, 69.5%): a
  14.7-point gap.
- **Worst day of the year:** on July 19 only 34.8% of flights arrived on time and 16.5% were cancelled. It matches that day's
  global IT outage (a faulty CrowdStrike update took Windows machines out of service). Delta Air Lines (DL) cancelled 5,781
  flights between July 19 and 24 and had the four worst cancellation days of any airline in the year.
- **Time of day:** delay builds up over the day: at 6 a.m. 7.6% of flights depart 15+ min late, and at 8 p.m. 31.5%.
- **Causes:** of the delay minutes on arrivals 15+ min late, 40.5% are because **the aircraft arrived late from its previous
  flight**, 34.5% are due to the airline itself and 18.9% to the national aviation system; extreme weather explains 6.0%.
- **Delay chains (recursive CTE):** of 824,295 delays that originate on a flight, **48.8%** propagate at least to the same
  aircraft's next flight; in total they drag 672,363 more flights. A delay on the 8 a.m. flight affects 1.30 later flights on
  average; one after 9 p.m., almost none.
- **Performance:** partition pruning reads 9.0% of the pages the unpartitioned table reads (2.3x); the BRIN index on the date
  takes 0.039 MB vs. 47.0 MB for the B-tree and answers the one-week query in 23.1 ms vs. 33.5 ms; the partial index on
  cancelled flights speeds up its query 46.7x while taking 0.945 MB.

![On-time performance by airline](reports/figures/01_puntualidad_aerolineas.png)

## 2. Architecture

```mermaid
flowchart LR
    subgraph BTS["Public sources"]
        Z["12 monthly BTS ZIPs<br/>On-Time Performance 2024"]
        L["BTS lookup tables<br/>airports · airlines"]
        T["IANA time zones<br/>mwgg/Airports (MIT)"]
    end
    subgraph PY["Python"]
        D["descargar_datos.py<br/>resumable (HTTP Range)<br/>cifras_control.json"]
    end
    subgraph PG["PostgreSQL 17 in Docker"]
        C["stg.vuelo_crudo (UNLOGGED)<br/>COPY FROM PROGRAM unzip -p<br/>control.carga_mes"]
        S["typed stg.vuelo<br/>control.cifras_mes"]
        Q["calidad.* · 17 rules<br/>quarantine as JSON"]
        F["dw.fact_vuelo<br/>PARTITION BY RANGE (month)<br/>BRIN + partial indexes"]
        DIM["dw.dim_aerolinea<br/>dw.dim_aeropuerto (IANA zone)<br/>dw.dim_fecha (holidays)"]
        MV["dw.mv_puntualidad_diaria<br/>materialized view"]
        TR["dw.tramo_avion<br/>WITH RECURSIVE"]
        A["analisis.*<br/>RANK · PERCENT_RANK · NTILE · LAG"]
        P["perf.medicion<br/>EXPLAIN (ANALYZE, BUFFERS) × 7"]
    end
    R["reports/<br/>CSV · plans · figures · README"]
    Z --> D --> C --> S --> Q --> F
    L --> DIM
    T --> DIM --> Q
    F --> MV --> A
    F --> TR --> A
    F --> P
    A --> R
    P --> R
```

## 3. On-time performance: airlines, airports, hours, routes and seasons

On time = arrives less than 15 minutes after the scheduled time; cancelled and diverted flights count as not on time, as in the
DOT's *Air Travel Consumer Report*. Percentages are computed over scheduled flights.

### 3.1 Airlines (`RANK` and `PERCENT_RANK`)

| Rank | Airline | Flights | Market | On time | Cancelled | Average delay (min) | PERCENT_RANK | Cancellation rank (1 = cancels least) |
| :---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | Republic Airline (YX) | 301,392 | 4.3% | **84.2%** | 1.85% | -1.8 | 1.000 | 11 |
| 2 | Hawaiian Airlines Inc. (HA) | 78,529 | 1.1% | **83.6%** | 1.05% | 4.2 | 0.929 | 3 |
| 3 | Endeavor Air Inc. (9E) | 200,093 | 2.8% | **82.1%** | 2.30% | 1.7 | 0.857 | 14 |
| 4 | Delta Air Lines Inc. (DL) | 1,009,072 | 14.3% | **81.8%** | 0.91% | 3.6 | 0.786 | 2 |
| 5 | SkyWest Airlines Inc. (OO) | 744,645 | 10.5% | **79.8%** | 1.14% | 7.3 | 0.714 | 4 |
| 6 | United Air Lines Inc. (UA) | 760,451 | 10.7% | **78.6%** | 1.64% | 5.7 | 0.643 | 8 |
| 7 | Southwest Airlines Co. (WN) | 1,418,955 | 20.1% | **78.6%** | 0.83% | 5.1 | 0.571 | 1 |
| 8 | Envoy Air (MQ) | 279,947 | 4.0% | **77.8%** | 1.42% | 6.5 | 0.500 | 5 |
| 9 | Allegiant Air (G4) | 117,198 | 1.7% | **76.8%** | 1.72% | 9.7 | 0.429 | 10 |
| 10 | PSA Airlines Inc. (OH) | 227,968 | 3.2% | **76.8%** | 1.65% | 10.0 | 0.357 | 9 |
| 11 | Alaska Airlines Inc. (AS) | 245,819 | 3.5% | **76.2%** | 1.96% | 4.5 | 0.286 | 13 |
| 12 | Spirit Air Lines (NK) | 261,048 | 3.7% | **74.5%** | 1.91% | 8.4 | 0.214 | 12 |
| 13 | JetBlue Airways (B6) | 240,282 | 3.4% | **73.1%** | 1.55% | 10.7 | 0.143 | 7 |
| 14 | American Airlines Inc. (AA) | 984,234 | 13.9% | **72.5%** | 1.55% | 15.3 | 0.071 | 6 |
| 15 | Frontier Airlines Inc. (F9) | 208,617 | 3.0% | **69.5%** | 2.32% | 15.2 | 0.000 | 15 |

Delta (DL) ranks 4th on punctuality despite the July episode. Southwest (WN), which flies the most (20.1% of the market),
cancels the least (0.83%). Three regionals that operate flights for the majors (Republic, Endeavor and SkyWest) are among the
five most punctual.

### 3.2 Origin airports

67 airports with 20,000 or more departures in the year (about 55 a day), ordered by % of on-time departures. Besides the national
rank, the quartile (`NTILE(4)`) and the rank within the state (`RANK() OVER (PARTITION BY estado ...)`) are computed.

| Rank | Airport | State | Departures | On-time departures | Average departure delay (min) | PERCENT_RANK | Quartile | Rank in state |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | :---: | :---: |
| 1 | OGG · Kahului Airport | HI | 26,543 | 87.4% | 3.9 | 1.000 | 1 | 1 of 2 |
| 2 | HNL · Daniel K Inouye International | HI | 61,548 | 85.5% | 5.8 | 0.985 | 1 | 2 of 2 |
| 3 | BOI · Boise Air Terminal | ID | 22,859 | 84.9% | 6.6 | 0.970 | 1 | 1 of 1 |
| 4 | SJC · Norman Y. Mineta San Jose International | CA | 50,386 | 83.8% | 6.5 | 0.955 | 1 | 1 of 9 |
| 5 | OKC · Okc Will Rogers International | OK | 22,789 | 83.2% | 9.1 | 0.939 | 1 | 1 of 1 |
| 63 | CLT · Charlotte Douglas International | NC | 217,539 | 72.6% | 18.4 | 0.061 | 4 | 2 of 2 |
| 64 | MIA · Miami International | FL | 109,906 | 71.7% | 19.6 | 0.045 | 4 | 6 of 7 |
| 65 | FLL · Fort Lauderdale-Hollywood International | FL | 91,879 | 71.7% | 17.2 | 0.030 | 4 | 7 of 7 |
| 66 | DFW · Dallas/Fort Worth International | TX | 313,568 | 71.2% | 18.9 | 0.015 | 4 | 6 of 6 |
| 67 | BWI · Baltimore/Washington International Thurgood Marshall | MD | 98,544 | 70.6% | 15.3 | 0.000 | 4 | 1 of 1 |

The two Hawaii airports top the list; at the bottom are BWI (Baltimore/Washington International Thurgood Marshall), DFW
(Dallas/Fort Worth International), FLL (Fort Lauderdale-Hollywood International) and MIA (Miami International).

![Airport ranking](reports/figures/09_ranking_aeropuertos.png)

### 3.3 Time of day and day of week

The share of departures 15+ min late rises almost without pause from morning to night: the first flights leave with the
aircraft already at the gate since the night before, and each later flight inherits what built up before (section 4). Tuesday
has the fewest late departures (17.5%) and Friday the most (22.7%).

![Hour and day of week](reports/figures/02_retraso_hora_dia_semana.png)

### 3.4 Delay causes

BTS splits the minutes of every arrival 15+ min late across five causes; over the year they add up to 103.7 million minutes.

| Cause | % of delay minutes |
| :--- | ---: |
| Late previous aircraft | 40.45% |
| Airline (crew, maintenance, cleaning...) | 34.51% |
| National aviation system (NAS: traffic, airport, non-extreme weather) | 18.90% |
| Extreme weather | 5.97% |
| Security | 0.17% |

"Late previous aircraft" is not an original cause but the consequence of an earlier delay of the same aircraft: that is why
section 4 follows it leg by leg.

![Causes by month](reports/figures/03_causas_retraso_mes.png)

### 3.5 Most problematic routes

1,522 routes with 1,500 or more flights in the year (about 4 a day), ordered from least to most punctual:

| Rank | Route | Flights | On time | Cancelled | Average delay (min) | 90th percentile of delay (min) |
| :---: | :--- | ---: | ---: | ---: | ---: | ---: |
| 1 | SAN → SFO | 6,364 | 59.6% | 1.54% | 21.2 | 73 |
| 2 | CLT → SFO | 1,616 | 59.6% | 0.87% | 22.3 | 79 |
| 3 | MIA → SFO | 1,530 | 59.7% | 1.70% | 22.7 | 86 |
| 4 | DFW → SFO | 4,061 | 61.5% | 1.58% | 21.4 | 75 |
| 5 | PSP → SFO | 2,294 | 62.1% | 1.09% | 19.4 | 70 |
| 6 | LAS → SFO | 5,771 | 63.4% | 1.70% | 18.1 | 66 |
| 7 | DFW → MSY | 3,023 | 64.2% | 2.02% | 19.7 | 75 |
| 8 | DFW → SAT | 4,548 | 64.4% | 2.40% | 22.3 | 87 |

6 of the 10 least punctual routes arrive at San Francisco (SFO), an airport with closely spaced parallel runways that cuts
arrivals when there is fog or low cloud.

### 3.6 Seasonality, episodes and holidays

| Month | Flights | On time | Cancelled | Average delay (min) | Change vs. previous month (pp, LAG) | Rank |
| :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| January | 547,225 | 72.9% | 3.73% | 10.3 | — | 10 |
| February | 519,209 | 83.4% | 0.58% | 0.6 | 10.54 | 4 |
| March | 591,616 | 78.3% | 0.86% | 6.5 | -5.12 | 6 |
| April | 582,172 | 80.2% | 0.69% | 5.4 | 1.89 | 5 |
| May | 609,738 | 72.3% | 1.35% | 14.1 | -7.89 | 11 |
| June | 610,994 | 73.9% | 1.29% | 11.8 | 1.55 | 9 |
| July | 634,290 | 68.1% | 2.90% | 18.1 | -5.75 | 12 |
| August | 618,960 | 74.7% | 2.05% | 10.6 | 6.60 | 8 |
| September | 582,618 | 83.9% | 0.60% | 1.0 | 9.14 | 3 |
| October | 615,483 | 85.8% | 1.02% | -1.3 | 1.95 | 1 |
| November | 575,379 | 84.8% | 0.46% | -0.3 | -0.99 | 2 |
| December | 590,566 | 78.1% | 0.70% | 7.1 | -6.74 | 7 |

The best month is October (85.8%) and the worst July (68.1%): July has the year's highest volume and the outage on the 19th. The
five worst days of the year:

| Rank | Date | Day | Flights | On time | Cancelled | Holiday |
| :---: | :--- | :--- | ---: | ---: | ---: | :--- |
| 1 | July 19 | Friday | 21,460 | 34.8% | 16.5% |  |
| 2 | January 15 | Monday | 18,617 | 42.0% | 15.9% | Martin Luther King Jr. |
| 3 | January 16 | Tuesday | 16,529 | 42.2% | 12.8% |  |
| 4 | January 9 | Tuesday | 16,771 | 49.9% | 7.6% |  |
| 5 | July 22 | Monday | 21,421 | 50.6% | 8.2% |  |

2 of the five fall in the July episode and 3 in the first half of January, which matches that week's Arctic cold wave; Martin
Luther King Day (January 15) fell in the middle of the cold wave.

**Federal holidays.** For each holiday a ±3-day window is taken (`dw.dim_fecha.ventana_feriado`) and compared with the full
year:

| Holiday | Window | Flights per day | Flights vs. average (%) | On time | Difference vs. year (pp) | Cancelled |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| New Year's Day | January 1 – January 4 | 18,207 | -5.9 | 84.8% | 6.83 | 0.17% |
| Martin Luther King Jr. | January 12 – January 18 | 17,477 | -9.6 | 57.2% | -20.70 | 8.99% |
| Presidents' Day | February 16 – February 22 | 18,253 | -5.6 | 81.7% | 3.78 | 0.27% |
| Memorial Day | May 24 – May 30 | 19,586 | 1.3 | 69.9% | -7.98 | 2.57% |
| Juneteenth | June 16 – June 22 | 20,531 | 6.2 | 77.2% | -0.74 | 0.56% |
| Independence Day | July 1 – July 7 | 19,539 | 1.0 | 78.6% | 0.70 | 0.84% |
| Labor Day | August 30 – September 5 | 18,789 | -2.8 | 82.4% | 4.46 | 0.59% |
| Columbus Day | October 11 – October 17 | 20,280 | 4.9 | 84.8% | 6.84 | 0.72% |
| Veterans Day | November 8 – November 14 | 19,160 | -0.9 | 87.0% | 9.04 | 0.79% |
| Thanksgiving | November 25 – December 1 | 19,242 | -0.5 | 83.1% | 5.16 | 0.14% |
| Christmas | December 22 – December 28 | 18,860 | -2.5 | 73.9% | -4.00 | 1.10% |

The holiday itself does not worsen punctuality: averaging the 11 holidays, on the holiday 79.6% of flights arrive on time,
above the annual average (77.9%), and the third day before is the worst in the window (74.0%). The three worst windows are
Martin Luther King (-20.7 pp, the cold wave), Memorial Day and Christmas.

![Daily series](reports/figures/04_puntualidad_diaria_feriados.png)

## 4. Delay chains: following an aircraft through the day (`WITH RECURSIVE`)

`dw.tramo_avion` numbers the 6,964,956 flights operated with a tail number by aircraft and day (6,099 aircraft, 4.04 legs per
aircraft per day on average) and computes with `LAG` the scheduled ground buffer between one leg and the next. The function
`analisis.cadenas_retraso()` holds the recursive CTE:

```sql
WITH RECURSIVE cadena AS (
    -- Root: arrives 15+ min late and the day's previous leg arrived on time
    SELECT t.matricula, t.fecha_vuelo, t.n_tramo AS tramo_raiz, 0 AS paso, t.n_tramo, ...
      FROM dw.tramo_avion t
     WHERE t.retraso_llegada >= 15 AND coalesce(t.retraso_llegada_anterior, 0) < 15
    UNION ALL
    -- Step: next leg of the same aircraft, departing from where the previous one arrived, and departing late
    SELECT s.matricula, s.fecha_vuelo, c.tramo_raiz, c.paso + 1, s.n_tramo, ...
      FROM cadena c
      JOIN dw.tramo_avion s ON s.matricula = c.matricula AND s.fecha_vuelo = c.fecha_vuelo
                           AND s.n_tramo = c.n_tramo + 1
     WHERE c.retraso_llegada >= 15 AND s.continua AND s.retraso_salida >= 15
)
SELECT * FROM cadena;
```

| Result | Value |
| :--- | ---: |
| Root delays (originate on that flight) | 824,295 |
| Propagate at least one leg | 402,019 (48.77%) |
| Legs affected by propagation | 672,363 |
| Average chain length when it propagates | 1.67 legs |
| Longest chain | 10 legs |
| Downstream departure delay minutes per root delay minute | 0.874 |

| Step | Flights | % of roots | Average departure delay (min) | Average scheduled buffer (min) | With "late aircraft" cause in BTS |
| :---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 824,295 | 100.0% | 58.9 | — | 25.7% |
| 1 | 402,019 | 48.8% | 67.6 | 68.0 | 71.5% |
| 2 | 168,017 | 20.4% | 75.4 | 60.8 | 77.1% |
| 3 | 68,058 | 8.3% | 79.7 | 58.3 | 78.8% |
| 4 | 24,697 | 3.0% | 81.1 | 53.6 | 78.7% |
| 5 | 7,654 | 0.9% | 84.1 | 53.1 | 78.2% |
| 6 | 1,578 | 0.2% | 82.9 | 47.0 | 78.3% |

- **The size of the root matters, but not linearly.** A 15–29 min delay propagates in 38.7% of cases; a 60–119 min one, in
  60.2%; one of 4 hours or more, in only 33.0%: with delays that large the airline usually swaps the aircraft or cancels the
  following legs, and the chain "breaks" in the data.
- **The hour sets how many flights are still ahead.** The peak is at 8 a.m. (1.30 affected flights per root); from 9 p.m.
  there are almost no legs left that day.
- **The business model shows.** Southwest (WN), with 5.2 legs per aircraft per day and short turns, has the highest multiplier
  (1.49 downstream minutes per root minute); United (UA), with 3.4 legs, the lowest (0.60).
- **Cross-check with BTS:** the "late aircraft" minutes BTS records on the chain legs are 67.4% of all minutes for that cause in
  the year. The rest is left out by the chain definition used (section 8).

**Example:** the longest chain of the year (tie broken by the largest root delay), aircraft N485HA of HA on May 23, local time:

| Leg | Route | Scheduled departure | Buffer (min) | Departure delay | Arrival delay | Step |
| :---: | :--- | :---: | ---: | ---: | ---: | :---: |
| 1 | HNL → LIH | 06:35 | — | 59 | 58 | root |
| 2 | LIH → HNL | 07:45 | 29 | 57 | 88 | 1 |
| 3 | HNL → LIH | 09:04 | 41 | 78 | 81 | 2 |
| 4 | LIH → HNL | 10:14 | 28 | 82 | 73 | 3 |
| 5 | HNL → OGG | 12:00 | 60 | 67 | 60 | 4 |
| 6 | OGG → LIH | 13:25 | 40 | 57 | 54 | 5 |
| 7 | LIH → HNL | 15:00 | 44 | 41 | 40 | 6 |
| 8 | HNL → OGG | 16:30 | 49 | 32 | 27 | 7 |
| 9 | OGG → ITO | 17:44 | 30 | 27 | 27 | 8 |
| 10 | ITO → HNL | 18:52 | 29 | 43 | 42 | 9 |
| 11 | HNL → LIH | 20:24 | 35 | 33 | 40 | 10 |

![Delay chains](reports/figures/05_retrasos_en_cadena.png)

## 5. Performance: `EXPLAIN (ANALYZE, BUFFERS)` before and after

Each variant runs once to warm the cache and 7 times with `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)`; the **median** is
reported (`perf.medir` in `sql/10_rendimiento.sql`). "Pages" are 8 KB blocks read from `shared_buffers` or from the operating
system. All variants of an experiment return the same rows: a check compares the `md5` of every result. The full plans are in
[`reports/planes/`](reports/planes/) and every run is in `reports/tablas/rendimiento_corridas.csv`.

| Exp. | Role | Variant | Read in the plan | Tables read | Pages | ms (median) | Range (ms) | x vs. before |
| :--- | :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: |
| P1 | Before | Unpartitioned table | `Seq Scan` | 1 | 110,864 | 211 | 194 – 245 | — |
| P1 | Intermediate | Partitioned, filter with a function | `Seq Scan` | 13 | 110,913 | 951 | 916 – 997 | 0.2x |
| P1 | After | Partitioned, range filter | `Seq Scan` | 1 | 10,014 | 91.4 | 76.3 – 104 | 2.3x |
| P2 | Before | No index | `Seq Scan` | 1 | 110,864 | 179 | 154 – 198 | — |
| P2 | Alternative | B-tree (date) | `Index Scan (lab_btree_fecha)` | 1 | 2,517 | 33.5 | 33.4 – 35.8 | 5.3x |
| P2 | After | BRIN 128 pages | `Bitmap Heap Scan ← Bitmap Index Scan (lab_brin_fecha_128)` | 1 | 2,580 | 23.1 | 22.6 – 24.5 | 7.8x |
| P2 | After | BRIN 32 pages | `Bitmap Heap Scan ← Bitmap Index Scan (lab_brin_fecha_32)` | 1 | 2,464 | 22.6 | 22.4 – 27.7 | 7.9x |
| P3 | Before | No index | `Seq Scan` | 1 | 110,864 | 300 | 287 – 325 | — |
| P3 | Intermediate | BRIN (distance) | `Bitmap Heap Scan ← Bitmap Index Scan (lab_brin_distancia_32)` | 1 | 110,880 | 434 | 417 – 444 | 0.7x |
| P3 | Intermediate | BRIN forced (enable_seqscan = off) | `Bitmap Heap Scan ← Bitmap Index Scan (lab_brin_distancia_32)` | 1 | 110,880 | 436 | 429 – 468 | 0.7x |
| P3 | After | B-tree (distance) | `Bitmap Heap Scan ← Bitmap Index Scan (lab_btree_distancia)` | 1 | 58,106 | 112 | 106 – 122 | 2.7x |
| P4 | Before | No index | `Seq Scan` | 1 | 10,112 | 36.2 | 35.9 – 38.9 | — |
| P4 | Alternative | Full B-tree | `Index Only Scan (aerolinea_fecha_vuelo_cancelado_idx)` | 1 | 23 | 0.80 | 0.78 – 0.87 | 45.1x |
| P4 | After | Partial index | `Index Only Scan (fact_vuelo_cancelados)` | 1 | 9 | 0.77 | 0.75 – 1.02 | 46.7x |
| P5 | Before | No index | `Seq Scan` | 13 | 110,915 | 415 | 383 – 451 | — |
| P5 | After | Partial index (tail number, departure) | `Index Scan (fact_vuelo_avion)` | 13 | 3,340 | 3.87 | 3.82 – 3.89 | 107x |
| P6 | Before | From the fact | `Seq Scan` | 13 | 110,815 | 902 | 855 – 958 | — |
| P6 | After | From the materialized view | `Seq Scan` | 1 | 10,192 | 53.6 | 53.4 – 53.7 | 16.8x |

- **P1 · Partition pruning.** July with a range on `fecha_vuelo` reads 1 of the 13 partitions (10,014 pages vs. 110,864). With
  `extract(month FROM fecha_vuelo) = 7` the planner cannot prune: it reads all 13 partitions and also evaluates two functions
  per row, so it is 4.5 times slower than the unpartitioned table (951 ms vs. 211 ms).
- **P2 · BRIN vs. B-tree (one week, 145,204 flights).** With BRIN the plan is a *Bitmap Heap Scan* that checks every row of the
  candidate blocks: it discards 5,642 rows on *recheck* (3.7% of what it checks). It reads almost the same pages as the B-tree
  (2,580 vs. 2,517) and is faster (23.1 ms vs. 33.5 ms) because it walks contiguous blocks instead of looking up entry by
  entry.
- **P3 · BRIN without correlation.** On `distancia_millas` (physical correlation -0.0150) the planner still picks the BRIN (its
  cost estimate is optimistic) and the query goes from 300 to 434 ms. Forced with `enable_seqscan = off`, it discards no block:
  it reads 110,880 pages, checks 2,326,776 extra rows and takes 436 ms, more than the *Seq Scan*. Here the B-tree does help.
- **P4 · Partial index.** Delta's cancellations from July 18 to 25: the `WHERE cancelado` index allows a 9-page *Index Only
  Scan*. A full B-tree on the same columns is almost as fast (0.80 ms), but takes 49.3 MB vs. 0.945 MB and has to be maintained
  on every `INSERT`.
- **P5 · One aircraft's history.** The tail number is not the partition key, so there is no pruning; the
  `(matricula, salida_prog_utc)` index does an *Index Scan* on every partition and returns the rows already sorted (no *Sort*).
  It is partial (`WHERE matricula IS NOT NULL AND NOT cancelado`), although here it leaves out only 1.4% of the rows: it takes
  210 MB.
- **P6 · Materialized view.** The annual report by airline reads 10,192 pages from the view vs. 110,815 from the fact.
  Refreshing it with `REFRESH MATERIALIZED VIEW CONCURRENTLY` takes 4.8 s.

![Performance before and after](reports/figures/06_rendimiento_antes_despues.png)

### 5.1 BRIN vs. B-tree: size and build time

Same unpartitioned table (`lab.vuelo_plano`, 866 MB, ordered by departure time); each index is built 3 times and the median is
taken.

| Index | Type | Column | pages_per_range | Size (MB) | Build (s) | Physical correlation |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: |
| `lab_btree_distancia` | B-tree | distancia_millas | — | 47.3 | 3.05 | -0.0150 |
| `lab_brin_distancia_32` | BRIN | distancia_millas | 32 | 0.102 | 0.54 | -0.0150 |
| `lab_btree_fecha` | B-tree | fecha_vuelo | — | 47.0 | 1.46 | 1.0000 |
| `lab_brin_fecha_32` | BRIN | fecha_vuelo | 32 | 0.102 | 0.37 | 1.0000 |
| `lab_brin_fecha_128` | BRIN | fecha_vuelo | 128 | 0.039 | 0.33 | 1.0000 |

The 128-page BRIN is 1,202 times smaller than the B-tree and builds in 0.33 s vs. 1.46 s. With 32 pages per range the index
grows, but each candidate range is smaller: the *recheck* discards 2,948 rows instead of 5,642.

![BRIN vs. B-tree](reports/figures/07_brin_vs_btree.png)

## 6. Data quality and reconciliation

Each flight is evaluated against 17 rules in a single pass. **Quarantine** rules describe impossible data: the whole flight
(as JSON, with its reasons) goes to `calidad.vuelo_cuarentena` and does not enter the fact. **Flags** describe valid but special
cases that enter the fact and are counted.

| Rule | Type | What it detects | Flights | % of total |
| :--- | :--- | :--- | ---: | ---: |
| `Q_ZONA_INCONSISTENTE` | quarantine | Scheduled departure + scheduled duration does not give the scheduled arrival in the destination's zone | 694 | 0.0098% |
| `Q_RETRASO_INCOHERENTE` | quarantine | The reported delay is not the difference between actual and scheduled time | 115 | 0.0016% |
| `Q_VELOCIDAD_IMPOSIBLE` | quarantine | Average airborne speed > 800 mph or < 50 mph | 5 | 0.0001% |
| `Q_CAUSAS_NO_SUMAN` | quarantine | Arrival 15+ min late whose five causes do not add up to the delay | 2 | 0.0000% |
| `Q_CAMPO_CLAVE_VACIO` | quarantine | No flight number, scheduled departure time or scheduled duration | 2 | 0.0000% |
| `Q_TIEMPO_IMPOSIBLE` | quarantine | Air time <= 0, actual duration < air time, negative taxi, distance <= 0 or origin = destination | 1 | 0.0000% |
| `Q_SIN_DATOS_LLEGADA` | quarantine | Operated, non-diverted flight with no arrival delay or no air time | 0 | 0.0000% |
| `Q_SIN_ZONA` | quarantine | Origin or destination without a valid IANA time zone | 0 | 0.0000% |
| `Q_DUPLICADO` | quarantine | Same date, airline, flight number, origin and scheduled time as another flight | 0 | 0.0000% |
| `M_CRUZA_MEDIANOCHE` | flag | The scheduled arrival falls on the next day (destination local time) | 232,438 | 3.2835% |
| `M_CANCELADO` | flag | Cancelled flight (no actual times or delays) | 96,315 | 1.3606% |
| `M_SALE_DIA_SIGUIENTE` | flag | Because of the delay, the actual departure happens after midnight | 42,366 | 0.5985% |
| `M_DESVIADO` | flag | Flight diverted to another airport (no arrival delay) | 17,499 | 0.2472% |
| `M_HORA_2400` | flag | Actual time written as 2400: it is 00:00 of the next day | 8,836 | 0.1248% |
| `M_RETRASO_EXTREMO` | flag | Departure or arrival delay over 12 hours | 7,815 | 0.1104% |
| `M_CAMBIO_HORA_EN_VUELO` | flag | The daylight-saving change happens while the aircraft is in the air | 509 | 0.0072% |
| `M_SIN_MATRICULA` | flag | Flight operated without the aircraft's tail number (unusable for the chain analysis) | 0 | 0.0000% |

- **`2400` times and midnight.** BTS writes midnight as `2400`; converting `hhmm` to minutes and adding them to the date takes
  it to 00:00 of the next day on its own. Scheduled arrivals on the next day and actual departures after midnight are flagged.
- **Time zones.** BTS times are local. Each airport gets its IANA zone (`America/Chicago`, `Pacific/Honolulu`...) and every
  time is also stored in UTC (`timestamptz`); 509 flights were in the air during a daylight-saving change. The assignment is
  validated with the data themselves: if an airport's zone were wrong, almost all its flights would fail
  `Q_ZONA_INCONSISTENTE`; the airport with the most failures has 0.59% of its flights on that rule.
- **Total quarantine:** 819 rule hits on 811 flights. Most (694) are schedules in which the scheduled arrival does not match
  the scheduled departure plus the scheduled duration.

**Reconciliation.** Three layers, all automatic: (1) `scripts/descargar_datos.py` computes in Python, reading each CSV inside
its ZIP, the rows, cancelled, diverted and sums of delays and distances per month; (2) `control.cifras_mes` computes the same in
SQL on the copied text; (3) per month, copied rows = fact + quarantine. The tests compare (1) with (2) metric by metric and
`sql/11_verificaciones.sql` runs 15 checks (15 OK).

| Month | Rows in the CSV (Python) | Rows copied (COPY) | Fact | Quarantine | Difference | COPY (s) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| January | 547,271 | 547,271 | 547,225 | 46 | 0 | 3.8 |
| February | 519,221 | 519,221 | 519,209 | 12 | 0 | 3.3 |
| March | 591,767 | 591,767 | 591,616 | 151 | 0 | 3.7 |
| April | 582,185 | 582,185 | 582,172 | 13 | 0 | 3.6 |
| May | 609,743 | 609,743 | 609,738 | 5 | 0 | 3.8 |
| June | 611,132 | 611,132 | 610,994 | 138 | 0 | 4.1 |
| July | 634,613 | 634,613 | 634,290 | 323 | 0 | 4.0 |
| August | 619,025 | 619,025 | 618,960 | 65 | 0 | 3.9 |
| September | 582,622 | 582,622 | 582,618 | 4 | 0 | 3.6 |
| October | 615,497 | 615,497 | 615,483 | 14 | 0 | 3.8 |
| November | 575,404 | 575,404 | 575,379 | 25 | 0 | 3.5 |
| December | 590,581 | 590,581 | 590,566 | 15 | 0 | 3.8 |

`COPY ... FROM PROGRAM 'unzip -p ...'` loads all 7,079,061 flights in 45 s in total, without unzipping the CSV files to disk.

![Quality rules](reports/figures/08_calidad_reglas.png)

## 7. Technical decisions

- **Why PostgreSQL?** It is free, runs the same in Docker on any operating system and has the pieces this project wanted to
  practice: declarative partitioning, BRIN, partial indexes, materialized views, recursive CTEs and
  `EXPLAIN (ANALYZE, BUFFERS)`. A columnar engine like DuckDB would aggregate the 7 M rows faster, but it has no BRIN or
  partial indexes and is not a transactional engine; the version is pinned (`postgres:17.11-bookworm`) so plans are
  reproducible.
- **Why BRIN on the date?** Flights are loaded in chronological order, so the physical correlation of the date is 1.0000. In
  that case a BRIN takes kilobytes instead of tens of megabytes, builds in a fraction of the time, barely adds cost to `INSERT`
  and, for ranges of days or weeks, answers as well as or better than a B-tree (P2). It would not be used to look up a single
  flight or on columns with no physical order (P3).
- **Monthly partitioning.** Analyses and loads are monthly: pruning reads only the months requested and loading or deleting a
  month touches a single partition (`DETACH PARTITION` instead of `DELETE`). The `DEFAULT` partition exists so an out-of-range
  date does not break the load, and a check requires it to stay empty.
- **`UNLOGGED` staging and a per-month load with `COMMIT`.** Staging can be rebuilt from the ZIP, so it needs no WAL. The
  `control.cargar_rango` procedure commits each month: if the PC shuts down, the next run skips the months in `OK` state.
- **UTC for the chain, local time for the passenger.** Local time groups by "hour of the day"; subtractions between airports
  (buffer, leg order) are done in `timestamptz`.
- **Quarantine as JSON, not `DELETE`.** `to_jsonb(fila)` stores the whole flight with its reasons: it can be audited or
  reprocessed without going back to the ZIP.
- **Materialized view for the report.** The report recomputes in milliseconds from an 80 MB summary; the cost is refreshing it
  after each load.
- **Container configuration.** 4 GB of memory, `shared_buffers` ~25% of the total, moderate `work_mem` because every sort or
  hash node of every worker can use it, `random_page_cost = 1.1` for SSD and `jit = off` so timings do not depend on JIT
  compilation.

## 8. Limitations

- Timings are measured **warm** (after a warm-up run); the operating system cache is not emptied between runs, so "pages
  read" may include reads from the system cache rather than the disk.
- The delay chain only follows an aircraft **within the same day** (the flight's local date): a delay carried over from the
  previous night shows up as a root. It is also cut if a leg is cancelled, diverted or has no tail number.
- Propagation is measured with actual times (it departs late because it arrived late), not with a causal model: a leg may depart
  late for another reason even if the previous one arrived late.
- It only includes airlines required to report to the DOT (the ones with the highest revenue) and flights within the US and its
  territories. Time zones come from an external table (mwgg/Airports) and are validated with the schedules, but an error of a
  few minutes in a scheduled time sends the flight to quarantine even if it is real.
- The references to the July 19 IT outage and the January cold wave are external context; the data only show the effect.

## 9. How to reproduce

```bash
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt     # Linux/macOS: .venv/bin/python
.venv/Scripts/python scripts/ejecutar_todo.py               # Docker running; ~12 min + 10 for the download
.venv/Scripts/python -m pytest -p no:cacheprovider          # with the container running
docker compose down                                         # keeps the volume; -v deletes it
```

`ejecutar_todo.py --meses 1-6` loads only the first half of the year and `--desde 07` resumes from a SQL script. Step-by-step
detail, concepts and interview questions in [docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md) (Spanish).

```
├── docker-compose.yml          PostgreSQL 17.11, 4 GB, memory settings
├── docker/Dockerfile           official image + unzip (for COPY FROM PROGRAM)
├── sql/01 … 11                 schemas → load → model → quality → indexes → analysis → chains → lab → performance → checks
├── scripts/                    download, full run, export, figures and README
├── tests/                      pytest + psycopg
├── data/cifras_control.json    control totals computed on the CSV files
└── reports/                    CSV tables, EXPLAIN plans, figures and resultados.json
```

## 10. Source and license

- **Flights:** Bureau of Transportation Statistics (U.S. Department of Transportation), *Reporting Carrier On-Time Performance
  (1987–present)*, 2024 monthly files at [transtats.bts.gov/PREZIP](https://transtats.bts.gov/PREZIP/). Lookup tables
  `L_AIRPORT_ID` and `L_UNIQUE_CARRIERS` from [TranStats](https://www.transtats.bts.gov/). A US government work, in the
  **public domain**.
- **Airport time zones:** [mwgg/Airports](https://github.com/mwgg/Airports), MIT license.
- **Code:** MIT license (see [LICENSE](LICENSE)). The data keep their source's license.
