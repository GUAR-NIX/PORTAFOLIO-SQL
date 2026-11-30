🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# 🎬 The film network in SQL Server: graphs, text search and window functions on IMDb

An analysis of the **IMDb** catalog (6 TSV files, **205 M rows**, 102 M in `title.principals` alone) written entirely in
**T-SQL on SQL Server 2025 Express**. The TSV files are loaded and filtered on the fly with `BULK INSERT` /
`OPENROWSET(BULK)` and row-by-row auditing. On top of that load there is a clean relational model and a **graph with SQL
Graph** (`NODE`/`EDGE`, `MATCH`, `SHORTEST_PATH`) of **203,547 people and 4.8 M edges**. It adds a title search in any
language and window-function analyses, and compares graph performance against JOINs, a recursive CTE and BFS.

![SQL Server](https://img.shields.io/badge/SQL%20Server-2025%20Express-CC2927?logo=microsoftsqlserver&logoColor=white)
![SQL Graph](https://img.shields.io/badge/SQL%20Graph-MATCH%20%7C%20SHORTEST__PATH-blue)
![T-SQL](https://img.shields.io/badge/T--SQL-windows%20%7C%20OPENROWSET%20%7C%20STRING__SPLIT-blue)
![Rows](https://img.shields.io/badge/rows%20read-205%20M-success)
![Checks](https://img.shields.io/badge/quality%20checks-29%2F29%20OK-brightgreen)
![Tests](https://img.shields.io/badge/pytest-22%20passing-brightgreen)

---

## 📌 Problem

A streaming platform wants to understand **the collaboration network between actors and directors**: who works with whom, how
many degrees of separation lie between two stars, which talent clusters always work together and which directors reuse their
cast. It also wants to know **which genres and eras are rated best**, to decide what to license and how to build collections.
And users must be able to find a film by typing its title in their own language ("El padrino", "Amelie").

## ✅ Results first (real figures)

| Metric | Value |
|---|---|
| Rows read from the 6 TSV files | **205,515,409** (audit: Python counts the TSV rows and the engine reads exactly the same; **0 rejected**) |
| Filter applied | `titleType = movie`, non-adult, **≥ 1,000 votes** → **49,320 films** |
| Graph | **203,547** `Persona` nodes · **49,320** `Pelicula` nodes · **460,758** `ActuoEn` · **55,073** `Dirigio` · **4,796,004** `TrabajoCon` (2.4 M pairs × 2 directions) |
| Kevin Bacon | connected to **96.8%** of the network; **65.5%** are **3 degrees or fewer** away; average **3.22** degrees |
| Degrees of separation (`SHORTEST_PATH`) | Bacon → Tom Hanks **1** (*Apollo 13*) · Bacon → Shah Rukh Khan **3** · Ricardo Darín → Toshirō Mifune **3** |
| Graph vs. recursive CTE (Bacon → Shah Rukh Khan) | `SHORTEST_PATH` **2.1 s** · iterative BFS **1.2 s** · recursive CTE **62 s** (12.6 M intermediate rows) |
| `MATCH` vs. `JOIN` (2-hop network, 27,946 people) | **107 ms** vs. **22 ms**; the recursive CTE, **437 ms** |
| Title search vs. `LIKE '%...%'` | **2–10 ms** vs. **~870 ms**; `LIKE '%war%'` returns 1,573 films, the word search 420 (the rest are *Warrior*, *Edward*, *Stewart*…) |
| Quality checks | **29 of 29 OK** (zero orphan edges, symmetry, Σ weights = Σ k·(k−1)…) |
| Automated tests | **22 pass** (pytest), including a negative test and a recomputation of the filter in pandas |

### Six degrees of separation (real examples from `mart.ejemplo_separacion`, with IMDb's original titles)

| From → to | Degrees | Path (film linking each hop) |
|---|---:|---|
| Kevin Bacon → Tom Hanks | 1 | *Apollo 13* (1995) |
| Kevin Bacon → Shah Rukh Khan | 3 | Ray Romano (*The Best You Can*, 2025) → Anupam Kher (*The Big Sick*, 2017) → Shah Rukh Khan (*Dilwale Dulhania Le Jayenge*, 1995) |
| Ricardo Darín → Toshirō Mifune | 3 | Christian Slater (*The Summit*, 2017) → James Coburn (*Young Guns II*, 1990) → Toshirō Mifune (*Midway*, 1976) |
| Penélope Cruz → Bruce Lee | 3 | Johnny Depp (*Pirates of the Caribbean: On Stranger Tides*, 2011) → John Saxon (*A Nightmare on Elm Street*, 1984) → Bruce Lee (*Enter the Dragon*, 1973) |
| Charles Chaplin → Zendaya | 3 | Tippi Hedren (*A Countess from Hong Kong*, 1967) → Michael Keaton (*Pacific Heights*, 1990) → Zendaya (*Spider-Man: Homecoming*, 2017) |
| Cantinflas → Keanu Reeves | 3 | Robert Morley (*Around the World in 80 Days*, 1956) → Rosemary Harris (*Beau Brummell*, 1954) → Keanu Reeves (*The Gift*, 2000) |

![Bacon number](reports/figures/04_numero_bacon.png)

## 📊 Findings

**1. The film world is small, but not as small as the myth says.** A single `SHORTEST_PATH` from Kevin Bacon traverses the
whole network in **35 s**. Bacon has **497 direct collaborators**, 27,449 people are 2 degrees away and 105,444 are 3 away (the
largest group: 51.8%). The maximum is **8 degrees** (18 people). **6,445 people (3.2%) have no path** to Bacon: they are casts
from isolated film industries with little presence on IMDb.

**2. The "connectors" are not the biggest stars: they are the actors who work the most.** By number of distinct collaborators
(node degree with `MATCH`) the top are Nicolas Cage (969), Michael Caine (951), Samuel L. Jackson (919) and **Nassar** (894), a
Tamil cinema actor. Anupam Kher (831) is the natural bridge between Hollywood and Bollywood: he is on the path from Bacon to
Shah Rukh Khan.

**3. Directors with a loyal cast.** There are **6,575 director–actor pairs with 3 or more films together**. The records are
Kartal Tibet with Kemal Sunal (**26 films**, Turkish comedy), Gerald Thomas's *Carry On* series (Joan Sims and Kenneth
Williams, **25**), Yasujirō Ozu with Chishū Ryū (**20**) and Akira Kurosawa with Takashi Shimura (**19**) and Toshirō Mifune
(**16**). By number of loyal actors, Michael Curtiz leads (**38**), then Priyadarshan (34), Ingmar Bergman, Ishirō Honda and
John Ford (31 each). For a platform, these pairs are ready-made collections.

**4. Talent clusters.** Looking only at strong ties (3+ films together), the network splits into **935 clusters** (connected
components computed with label propagation in 22 rounds). The largest brings together **5,433 people** from Hollywood and
Europe (Samuel L. Jackson, Michael Caine, Nicolas Cage, Gérard Depardieu); the second, **1,435**, Indian cinema (Nassar,
Prakash Raj, Anupam Kher, Amitabh Bachchan); then anime and current Japanese cinema (412), Kemal Sunal's Turkish comedy (203)
and the classic Japan of Kurosawa and Mifune (198). They help spot markets with their own talent network.

![Kevin Bacon subnetwork](reports/figures/05_subred_kevin_bacon.png)

**5. Documentary, biography and film noir are the best-rated genres; horror and science fiction, the worst.** Average rating
(genres with ≥ 100 films): Documentary **7.19** · Biography 6.90 · Film-Noir 6.85 · History 6.82, against Sci-Fi **5.44** and
Horror **5.25** (catalog average: 6.23). Horror and sci-fi have many low-budget films that reach 1,000 votes, which pulls down
their average even though their best titles top their decade's ranking (*Alien*, *Aliens* and *Inception* in sci-fi; *Alien*
and *The Shining* in horror). Every line declines over time: that is the survivorship bias in point 6.

![Rating by genre](reports/figures/02_calificacion_por_genero.png)
![Rating over time by genre](reports/figures/03_evolucion_calificacion_genero.png)

**6. Production takes off from the 2000s.** The 2010s (**14,548** films) and 2020s (**10,036** up to Oct 2026) account for half
of the filtered catalog. Older decades have a higher average rating: survivorship bias, because from 1950s cinema only the
classics reach 1,000 votes.

![Films per decade](reports/figures/01_peliculas_por_decada.png)

**7. Popularity is highly concentrated.** The **10%** most-voted films gather **78%** of all votes (`NTILE(10)`). The median is
**3,326** votes, the 90th percentile **46,282** and the 99th **429,020**; the maximum, *The Shawshank Redemption*, has
3,255,291. The most-voted films are also rated somewhat higher (6.78 vs. 5.95 in the lowest decile).

![Vote deciles](reports/figures/07_deciles_votos.png)

**8. Best films by decade and genre** (`ROW_NUMBER` over IMDb's Bayesian weighted rating). Examples: Drama — *The Godfather*
(70s), *The Shawshank Redemption* (90s); Sci-Fi — *2001* (60s), *The Matrix* (90s), *Inception* (2010s); Horror — *Psycho*
(60s), *The Shining* (80s), *The Silence of the Lambs* (90s). The full table is in `reports/tablas/mejor_decada_genero.csv`.

## ⚡ Graph vs. relational: when each one pays off

Median of 5 runs with a warm cache (`qa.sp_medir_rendimiento`). `dw.colaboracion` holds **exactly the same edges** as
`grafo.TrabajoCon`, as a regular table, so the comparison is fair.

| Test | Variant | ms | Result |
|---|---|---:|---:|
| Bacon's direct collaborators | `JOIN` on `dw.colaboracion` | < 1 | 497 |
| | `MATCH` on `TrabajoCon` | < 1 | 497 |
| | Bipartite `MATCH` Person→Film←Person (acting only) | 1 | 451 |
| | `JOIN` on `dw.participacion` (acting only) | 2 | 451 |
| 2-hop network | Double `JOIN` on `dw.colaboracion` | 22 | 27,946 |
| | `MATCH(p1-(t1)->p2-(t2)->p3)` | 107 | 27,946 |
| | Recursive CTE (depth 2) | 437 | 27,946 |
| Degrees Bacon → Shah Rukh Khan | Iterative BFS (`WHILE` + visited set) | 1,179 | 3 |
| | `SHORTEST_PATH` `{1,6}` | 2,143 | 3 |
| | Recursive CTE (no visited set, cap 3) | 62,424 | 3 |

497 vs. 451: `TrabajoCon` includes the directors Bacon worked with; the bipartite pattern uses only `ActuoEn`.

![Performance](reports/figures/06_rendimiento_grafo_vs_relacional.png)

**Conclusion.**
- **Fixed hops (1–2): relational is as fast or faster.** `MATCH` is translated into joins, but each hop goes through the node
  table to resolve `$node_id`, while `dw.colaboracion` joins integers directly: at 2 hops, 107 ms vs. 22 ms. At 1 hop the
  difference is not noticeable. The graph is chosen here for readability: `MATCH(d-(dg)->m<-(ae)-a)` reads like the question
  "director who directed a film in which a acted".
- **Variable depth: graph.** The recursive CTE does not remember which nodes it has visited: it re-explores the same paths and
  generates 12.6 M rows to reach 3 degrees (**29× slower**). `SHORTEST_PATH` does a proper breadth-first search, in one query.
- **The hand-written BFS wins by ~1 s** because it stops when it finds the target, while `SHORTEST_PATH` computes paths to
  everyone and filters afterwards. It is the option if one specific pair is queried a lot, at the cost of maintaining a custom
  algorithm.
- **Massive aggregations (genres, decades, percentiles): relational.** This is where SQL Server is strong; the graph adds
  nothing there.

## 🔎 Title search (Full-Text and its alternative)

`FULLTEXTSERVICEPROPERTY('IsFullTextInstalled')` returns **0**: this Express installation does not include *Full-Text and
Semantic Extractions for Search*. The code that creates the `cat_titulos` catalog and the full-text index is in
`07_busqueda_texto.sql` and only runs if the component exists (how to install it: see the guide). **It could not be run or
measured here.** The measured alternative is an **inverted index in T-SQL**:

- `busqueda.titulo`: **680,894** distinct texts (title, original title and 1.3 M alternative titles from `title.akas`).
- `busqueda.palabra`: **360,706** words with their document frequency. `busqueda.indice`: **2,002,680** word→title pairs.
- `busqueda.sp_buscar @modo = 'todas'` mimics `CONTAINS(texto, '"señor" AND "anill*"')`; `@modo = 'libre'` mimics
  `FREETEXT` (one word is enough, ranked by TF-IDF).

| Query | Inverted index | `LIKE '%…%'` | Comment |
|---|---|---|---|
| `padrino` | **13** films in 3 ms; the 1st is *The Godfather* (through its Spanish title) | 17 in 880 ms | `LIKE` also returns words that contain "padrino" (plurals, compounds); the index, with no stemming, does not |
| `war` | **420** in 10 ms | **1,573** in 863 ms | 1,153 extra films from `LIKE` due to substrings: *Warrior*, *Edward*, *Stewart*… |
| `señor anill*` | **5** in 2 ms (the 4 *Lord of the Rings* films + the 1978 animated one) | 5 in 890 ms | `*` prefix and AND |
| `amelie` | **3**: *Amélie* and two derived titles | 7 | `LIKE` returns false positives such as *Trzy kamelie* (Polish title of *Now, Voyager*); `CI_AI` makes "amelie" match "Amélie" |
| `ciudad de dios` (free mode) | *City of God* first by TF-IDF | 2 | Simulated `FREETEXT`: one word is enough and the score ranks |

Timings: median of 5 runs in `reports/tablas/rendimiento.csv`. A performance lesson: an `OR` in the `JOIN` (equality **or** a
prefix `LIKE`) forces a scan of all 360 thousand words (~360 ms). `sp_buscar` splits it into two branches with `UNION ALL`, and
each one does an index seek.

## 🏗️ Architecture

```mermaid
flowchart LR
    A[IMDb datasets<br/>6 TSV · 11 GB · 205 M rows] -->|descargar_datos.py<br/>resumable + row count| B[data/raw + cifras_control.json]
    B -->|BULK INSERT: basics, ratings, crew<br/>OPENROWSET BULK + on-the-fly filter:<br/>principals, akas, name| C[(stg + qa.auditoria_carga<br/>read vs. loaded)]
    C -->|sp_cargar_modelo| D[(dw<br/>relational model)]
    D -->|sp_cargar_grafo| E[(grafo<br/>NODE / EDGE)]
    D -->|sp_cargar_busqueda| F[(busqueda<br/>inverted index)]
    D & E -->|windows · SHORTEST_PATH ·<br/>MATCH · labels| G[(mart)]
    D & E & G --> H[rpt: 19 views] --> I[Power BI]
    D & E & F & G --> J[qa.sp_validar_calidad<br/>29 checks]
    H --> K[exportar_resultados.py<br/>generar_graficos.py]
```

### Relational model (`dw`) and graph model (`grafo`)

```mermaid
erDiagram
    pelicula ||--|| calificacion : has
    pelicula ||--o{ pelicula_genero : classifies
    genero ||--o{ pelicula_genero : groups
    pelicula ||--o{ participacion : includes
    persona ||--o{ participacion : takes_part
    rol ||--o{ participacion : "role (actor, director...)"
    pelicula ||--o{ titulo_alternativo : "also known as"
    pelicula {
        int pelicula_id PK
        varchar titulo
        smallint anio
        smallint decada
    }
    persona {
        int persona_id PK
        varchar nombre
    }
    participacion {
        int pelicula_id PK
        int persona_id PK
        tinyint rol_id PK
        varchar personaje
    }
```

```mermaid
flowchart LR
    P1((Persona<br/>NODE)) -- "ActuoEn (order, character)" --> M((Pelicula<br/>NODE))
    P2((Persona<br/>NODE)) -- Dirigio --> M
    P1 <-- "TrabajoCon (films_in_common)<br/>stored in both directions" --> P2
```

| Table | Type | Rows |
|---|---|---:|
| `dw.pelicula` · `dw.calificacion` | table | 49,320 |
| `dw.persona` | table | 332,341 |
| `dw.participacion` (principals 968,043 + crew 12,613) | table | 980,656 |
| `dw.pelicula_genero` ("Drama,Romance" list normalized) | table | 114,616 |
| `dw.titulo_alternativo` | table | 1,301,680 |
| `grafo.Persona` (acting or directing) | NODE | 203,547 |
| `grafo.Pelicula` | NODE | 49,320 |
| `grafo.ActuoEn` · `grafo.Dirigio` | EDGE | 460,758 · 55,073 |
| `grafo.TrabajoCon` | EDGE | 4,796,004 |

### Load and audit (`qa.auditoria_carga`)

| File | Method | Rows in the TSV | Read by the engine | In staging | s |
|---|---|---:|---:|---:|---:|
| title.basics | `BULK INSERT` | 12,881,680 | 12,881,680 | 12,881,680 | 24 |
| title.ratings | `BULK INSERT` | 1,723,302 | 1,723,302 | 1,723,302 | 2 |
| title.principals | `OPENROWSET(BULK)` + filter | 102,413,745 | 102,413,745 | 981,137 | 312 |
| title.akas | `OPENROWSET(BULK)` + filter | 59,862,879 | 59,862,879 | 1,301,680 | 198 |
| name.basics | `OPENROWSET(BULK)` + filter | 15,751,276 | 15,751,276 | 332,341 | 68 |
| title.crew | `BULK INSERT` into a pass-through table + filter | 12,882,527 | 12,882,527 | 49,320 | 39 |

**The audit found a real problem.** Reading `title.crew` with `OPENROWSET` left **4 rows short**: TV series (*Television
Theater*, *Morgenmagazin*…) with writer lists longer than 8,000 bytes, the limit of a format file. They were not films in the
study, but instead of accepting it the method was changed: crew (0.4 GB) is loaded whole with `BULK INSERT` into a
`VARCHAR(MAX)` pass-through table and filtered afterwards. Result: **0 rejected rows** across the 6 files. Separately, 16
people cited in the films do not exist in `name.basics` and their participations are not loaded (check 12).

## 🧠 Technical decisions

| Decision | Why |
|---|---|
| **Filter on read** with `OPENROWSET(BULK, FORMATFILE) … WHERE EXISTS` | Loading all 102 M principals into staging needed ~6 GB. SQL Server 2025 Express allows up to **50 GB** per database (the 10 GB limit was from earlier Express versions), so it would fit, but it would have made the load and the backups much heavier. With the filter the data take ~2.5 GB (1.35 GB is the full `title.basics`) and the audit still counts all 102 M rows read |
| Database with **`Latin1_General_100_CI_AI_SC_UTF8`** collation | `VARCHAR` with real Unicode (titles in Japanese, Russian, Hindi) at 1 byte per Latin character, and searches that ignore case and accents |
| `OPENROWSET` with **`CODEPAGE = 'RAW'` + `CAST(… AS VARBINARY)`** | `OPENROWSET` returns text in the server code page (1252) and was corrupting non-Latin titles. It was detected by comparing bytes with the TSV |
| **INT** keys taken from the identifier (`tt0111161` → 111161) | 4 bytes instead of ~10 and faster joins; `tconst`/`nconst` are kept to link back to IMDb |
| `TrabajoCon` **precomputed with a weight** and in **both directions** | SQL Graph edges are directed; storing both directions makes `MATCH` and `SHORTEST_PATH` correct. The weight (films in common) lets strong ties be filtered |
| Network = **acting + directing** (no writers or producers) | That is the collaboration network the platform cares about; with the whole crew the edges would multiply ×4 |
| **`CONNECTION` constraints** on the edges | The engine prevents edges between the wrong node types and deleting a node that has edges: there can be no orphans |
| **Bayesian weighted** rating for the rankings | Stops a 9.5 film with 1,200 votes from beating *The Godfather* |
| **Custom inverted index** since there is no Full-Text | The server property was checked first; the Full-Text code is ready for when it gets installed |
| Filter parameters as **data** (`etl.parametro`) and a **resumable** load | Changing the threshold does not touch code; if the PC shuts down, `@reanudar = 1` does not repeat completed files |
| `qa.sp_validar_calidad` raises **`THROW`** on alerts | The pipeline and the tests fail visibly |

### Limitations (honest)

- **The filter biases the network** toward films that are popular on IMDb: with every title the degrees of separation would
  differ. The people with no path to Bacon (3.2%) mostly come from film industries with few votes.
- `title.principals` only has the **principal credits** (~20 per film), not the full cast: some real collaborations are
  missing.
- `SHORTEST_PATH` **does not use weights**: it counts hops, not the strength of the relationship.
- **Full-Text could not be tested** on this PC; the inverted index has no stemming (war ≠ wars), synonyms or thesaurus.
- Timings come from a desktop PC (Ryzen 5 4600G) with Express, which in practice uses **1 core**; on editions with
  parallelism the ratios may change.
- IMDb data are updated daily: the figures correspond to the download of **2026-10-21**.

## 📈 Power BI views (`rpt`)

| View | Use |
|---|---|
| `rpt.pelicula`, `rpt.pelicula_genero`, `rpt.participacion`, `rpt.persona` | Base model. `rpt.persona` already carries the Bacon number and the talent cluster |
| `rpt.peliculas_por_decada`, `rpt.genero_resumen`, `rpt.genero_decada`, `rpt.mejor_decada_genero` | Eras and genres |
| `rpt.percentil_votos`, `rpt.decil_votos`, `rpt.actor_prolifico_decada` | Popularity and talent by decade |
| `rpt.colaboracion_frecuente`, `rpt.top_colaboradores`, `rpt.elenco_fiel`, `rpt.nucleo_talento_resumen`, `rpt.numero_bacon_distribucion`, `rpt.ejemplo_separacion` | The network |
| `rpt.auditoria_carga`, `rpt.medicion` | Load quality and performance |

## 🚀 How to reproduce

Requirements: SQL Server 2025 Express (`localhost\SQLEXPRESS`), Python 3.14, ~15 GB free for the TSV files. Detailed guide:
[`docs/GUIA_PASO_A_PASO.md`](docs/GUIA_PASO_A_PASO.md) (Spanish).

```powershell
cd imdb-grafos-sqlserver
py -3.14 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python scripts\descargar_datos.py                       # ~2 min, resumable
New-Item -ItemType Directory -Force data\errores | Out-Null
icacls data /grant 'NT Service\MSSQL$SQLEXPRESS:(OI)(CI)RX' /T
icacls data\errores /grant 'NT Service\MSSQL$SQLEXPRESS:(OI)(CI)M'
icacls sql /grant 'NT Service\MSSQL$SQLEXPRESS:(OI)(CI)RX' /T
.\ejecutar.ps1                                                         # ~25 min (load ~11 min)
.venv\Scripts\python scripts\exportar_resultados.py
.venv\Scripts\python scripts\generar_graficos.py
.venv\Scripts\python -m pytest
```

`ejecutar.ps1` resolves the folder path and passes it to `sqlcmd` as the `Proyecto` variable; the SQL hard-codes no path.
Without the launcher, the `cmd` equivalent is (quotes required, path without spaces):

```bat
sqlcmd -S "localhost\SQLEXPRESS" -E -C -I -b -f 65001 -v Proyecto="%CD%" -i sql\00_EJECUTAR_TODO.sql
```

```
imdb-grafos-sqlserver/
├── ejecutar.ps1        launcher: resolves the path and runs the full pipeline
├── LICENSE             MIT (code)
├── scripts/            descargar_datos.py · conexion.py · exportar_resultados.py · generar_graficos.py
├── sql/                00_EJECUTAR_TODO.sql + 01…11 (database, staging, load, model, graph, queries,
│   └── formatos/       search, windows, performance, views, quality) · OPENROWSET format files
├── tests/              test_descarga.py (no internet) · test_pipeline_sql.py
├── reports/            metricas.json · tablas/*.csv · figures/*.png
├── data/               cifras_control.json (in Git) · raw/ (TSV, ignored)
└── docs/               GUIA_PASO_A_PASO.md (includes 12 interview questions)
```

No data sample is stored in Git: the IMDb license does not allow redistribution. The download script's tests use synthetic
files.

## 📚 Data source and license

- **IMDb Non-Commercial Datasets**: https://datasets.imdbws.com/ · documentation: https://developer.imdb.com/non-commercial-datasets/
- Files: `title.basics`, `title.ratings`, `title.principals`, `title.crew`, `name.basics`, `title.akas` (version published on
  Oct 20 and 21, 2026, downloaded on **2026-10-21**).
- **License:** "Information courtesy of IMDb (https://www.imdb.com). Used with permission." The data are for **personal and
  non-commercial use**; this project is a non-profit educational portfolio and does not redistribute the data (they are
  downloaded with the script).
- **Code and data:** the **code** in this repository is [MIT](LICENSE); the IMDb **data** keep their own non-commercial
  license (above) and are not included.
- **Derived tables (`reports/tablas/`):** they are summaries and extracts computed from IMDb data (counts, rankings, path
  examples, frequent collaborations), not a copy of the dataset or anything it could be rebuilt from. They are published for
  educational, non-commercial purposes, with the attribution *Information courtesy of IMDb (https://www.imdb.com). Used with
  permission.* Anyone reusing them must respect the IMDb license (personal and non-commercial use) and can regenerate them
  with `scripts/exportar_resultados.py` from their own download.
