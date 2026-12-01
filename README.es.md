🇪🇸 **Español** · 🇺🇸 [English](README.md)

# SQL Server y PostgreSQL: almacenes de datos, tuning y reconciliación

[![CI](https://github.com/GUAR-NIX/PORTAFOLIO-SQL/actions/workflows/ci.yml/badge.svg)](https://github.com/GUAR-NIX/PORTAFOLIO-SQL/actions/workflows/ci.yml)

Seis proyectos sobre datos públicos de hasta 205 millones de filas: cargas incrementales, SCD tipo 2, particionado,
columnstore, grafos y tuning de consultas, reconciliados contra la fuente.

| Proyecto | Resultado medido | Código | Pruebas |
|---|---|---|---|
| [Data warehouse de taxis de NYC](dw-taxis-nyc-sqlserver/README.es.md) | **41,2 millones** de viajes; fuente = hecho + cuarentena con diferencia **0** en los 12 meses | [código](dw-taxis-nyc-sqlserver/sql) | [pruebas](dw-taxis-nyc-sqlserver/tests) |
| [Laboratorio de rendimiento en SQL Server](tuning-sqlserver-citibike/README.es.md) | **92,50–99,96 %** menos páginas leídas en nueve experimentos, con resultados idénticos | [código](tuning-sqlserver-citibike/sql) | [pruebas](tuning-sqlserver-citibike/tests) |
| [Retrasos de vuelos de EE. UU. en PostgreSQL](vuelos-eeuu-postgresql/README.es.md) | **7,08 millones** de vuelos; índice BRIN de 0,039 MB frente a 47,0 MB del B-tree | [código](vuelos-eeuu-postgresql/sql) | [pruebas](vuelos-eeuu-postgresql/tests) |
| [Almacén incremental con SCD2](dw-scd2-wide-world-importers/README.es.md) | Carga completa 2.979 ms; incremental sin cambios **26,8 ms** (medianas de 5) | [código](dw-scd2-wide-world-importers/sql) | [pruebas](dw-scd2-wide-world-importers/tests) |
| [La red del cine como grafo](imdb-grafos-sqlserver/README.es.md) | **205,5 millones** de filas leídas, 0 rechazadas; `SHORTEST_PATH` 2,1 s frente a 62 s de un CTE recursivo | [código](imdb-grafos-sqlserver/sql) | [pruebas](imdb-grafos-sqlserver/tests) |
| [RFM, cohortes y retención](retail-rfm-cohortes-sql/README.es.md) | **1,07 millones** de líneas reconciliadas con diferencia **0** en filas, unidades e importe | [código](retail-rfm-cohortes-sql/sql) | [pruebas](retail-rfm-cohortes-sql/tests) |

## Por dónde empezar

| Si buscas… | Ve a |
|---|---|
| **Tuning de consultas** | [Laboratorio de rendimiento](tuning-sqlserver-citibike/README.es.md): 260 corridas medidas, en caliente y en frío |
| **Fiabilidad del pipeline** | [Almacén de taxis de NYC](dw-taxis-nyc-sqlserver/README.es.md): carga mensual idempotente que sobrevivió a un reinicio |
| **Cómo se comprueba** | [Flujo de CI](.github/workflows/ci.yml): Ruff, enlaces de Markdown, sintaxis T-SQL con el parser de Microsoft, pruebas sin base de datos y el pipeline de PostgreSQL sobre datos sintéticos |
| **Diseño y decisiones** | El README de cada proyecto tiene la arquitectura, las decisiones, los límites y los comandos para reproducirlo, en inglés y en español |

## Cómo se midieron los resultados

- Los tiempos son medianas de corridas repetidas en un solo equipo local.
- Las cifras de control se calculan en Python desde los archivos fuente y se comparan con la base de datos.
- Las pruebas de integración de SQL Server necesitan los datos completos y corren en local; la CI comprueba la sintaxis de
  cada script T-SQL.
- El job de PostgreSQL ejecuta los scripts reales sobre siete vuelos sintéticos; no reproduce las cifras publicadas.

## Cómo usar este repositorio

```bash
git clone https://github.com/GUAR-NIX/PORTAFOLIO-SQL.git
cd PORTAFOLIO-SQL/<proyecto>
```

Cada proyecto tiene su propio README (versión completa en inglés, `README.md`, y en español, `README.es.md`), pruebas y una
guía paso a paso en `docs/GUIA_PASO_A_PASO.md`. Los datos crudos no se guardan en Git: un script los descarga desde la fuente
oficial y los compara con cifras de control registradas. Ver [CONTRIBUTING.md](CONTRIBUTING.md) para correr los controles.

## Historial del repositorio

Estos proyectos se construyeron antes de crear este repositorio y se publicaron juntos en un primer commit el
8 de noviembre de 2026, así que el historial empieza ahí y no muestra el trabajo paso a paso. La guía paso a paso de
cada proyecto (`docs/GUIA_PASO_A_PASO.md`) explica cada paso e incluye preguntas de entrevista con su respuesta. Los
cambios posteriores tienen sus propios commits.

## Autor

**Erick Guarnizo** · [LinkedIn](https://www.linkedin.com/in/erick-g-571a7b3b4) · [Perfil de GitHub](https://github.com/GUAR-NIX)

## Licencia

El código está bajo licencia [MIT](LICENSE). Los datos de cada proyecto conservan la licencia de su fuente, indicada en su
README.
