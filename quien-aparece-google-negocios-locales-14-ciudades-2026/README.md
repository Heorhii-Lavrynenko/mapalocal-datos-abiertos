---
license: cc-by-4.0
language:
- es
- en
pretty_name: "Who appears on Google when searching for a local business: result types in 14 Spanish cities (2026)"
size_categories:
- n<1K
tags:
- spain
- españa
- local-seo
- google
- serp
- directories
- local-business
- local-search
- geo
- open-data
configs:
- config_name: default
  data_files: quien-aparece-google-negocios-locales-14-ciudades-2026.csv
---

# Who appears on Google when searching for a local business: result types in 14 Spanish cities (2026)

**Quién aparece en Google al buscar un negocio local: tipos de resultados en 14 ciudades de España (2026)**

Website types among the top 10 organic Google Spain results (mobile, Spanish) for 288 searches for 12 types of local business in 12 cities on 25–26 November 2026: business websites, directories and platforms, «best of» lists, social networks, media and job portals, by city, sector and query form, plus presence of the main platforms. Granada and Vigo (12 December 2026) are included outside the totals. Compiled by MapaLocal.

Tipos de webs entre los 10 primeros resultados orgánicos de Google España (móvil, español) en 288 búsquedas de 12 tipos de negocio local en 12 ciudades, 25 y 26 de noviembre de 2026: webs de negocios, directorios y plataformas, listas de «los mejores», redes sociales, medios y portales de empleo, por ciudad, sector y forma de búsqueda, y presencia de las principales plataformas. Incluye Granada y Vigo (12 de diciembre de 2026) fuera de los totales. Elaboración de MapaLocal.

- DOI (all versions): [10.5281/zenodo.25384411](https://doi.org/10.5281/zenodo.25384411)
- Rows: 47
- Study (Spanish, with charts and analysis): https://mapalocal.es/investigaciones/quien-aparece-google-buscar-negocio-local/
- Author: Heorhii Lavrynenko (ORCID [0009-0006-5449-9494](https://orcid.org/0009-0006-5449-9494)), MapaLocal
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: «Fuente: MapaLocal (mapalocal.es) · Heorhii Lavrynenko», with a link to the study where possible.

## Sources

- Google España, resultados orgánicos en móvil en español, 25 y 26 de noviembre de 2026; Granada y Vigo, 12 de diciembre de 2026
- Clasificación de dominios y cálculos: elaboración propia de MapaLocal

## Method

- 12 business types × 12 cities × 2 query forms («[business] [city]» and «mejor [business] en [city]»), located in each city. Of 288 searches, 279 had organic results.
- The top 10 organic results were classified by domain, once per search. Classification of rare domains is approximate: some small directories may count as business websites.
- Ads are not counted; for the business map only its presence is recorded.
- Granada and Vigo were run on 12 December 2026 and are not part of the totals.

### Metodología

- 12 tipos de negocio (dentista, fontanero, abogado, restaurantes, peluquería, fisioterapeuta, taller mecánico, inmobiliaria, veterinario, gimnasio, academia de inglés y gestoría) × 12 ciudades × 2 formas: «[negocio] [ciudad]» y «mejor [negocio] en [ciudad]», con la ubicación de cada ciudad. De 288 búsquedas, 279 tenían resultados orgánicos.
- Se clasificaron los 10 primeros resultados orgánicos por dominio, una vez por búsqueda. La clasificación de dominios poco frecuentes es aproximada: algún directorio pequeño puede contar como web de negocio.
- No se cuentan los anuncios; del mapa con fichas de negocios solo se registra si aparece.
- Granada y Vigo se repitieron el 12 de diciembre de 2026 y no entran en los totales.

## Columns

| Column | Type | Description | Descripción |
|---|---|---|---|
| `grupo` | string | Row type: total, query form, sector, city or platform | Tipo de fila: total, forma de búsqueda, sector, ciudad o plataforma |
| `nombre` | string | Group name (e.g. «Dentistas», «Alicante», «Facebook») | Nombre del grupo (por ejemplo, «Dentistas», «Alicante», «Facebook») |
| `busquedas` | integer | Searches with organic results in the group | Búsquedas con resultados orgánicos en el grupo |
| `pct_webs_negocios` | number | % of the top-10 organic results that are business or chain websites | % de los 10 primeros resultados orgánicos que son webs de negocios o cadenas |
| `pct_directorios_plataformas` | number | % that are directories and platforms (guides, reviews, bookings, quotes) | % que son directorios y plataformas (guías, reseñas, reservas, presupuestos) |
| `pct_webs_rankings` | number | % that are «the best» list websites | % que son webs de listas «los mejores» |
| `pct_redes_sociales` | number | % that are social networks | % que son redes sociales |
| `pct_medios` | number | % that are media | % que son medios |
| `pct_empleo_anuncios` | number | % that are job and classified-ad portals | % que son portales de empleo y anuncios |
| `pct_primer_resultado_negocio` | number | % of searches where the first organic result is a business website | % de búsquedas en las que el primer resultado orgánico es una web de negocio |
| `pct_primer_resultado_directorio` | number | % of searches where the first organic result is a directory or platform | % de búsquedas en las que el primer resultado orgánico es un directorio o plataforma |
| `pct_busquedas_con_mapa` | number | % of searches with a business map (local pack); empty in some rows | % de búsquedas con mapa de negocios (local pack); vacío en algunas filas |
| `fuente` | string | Source or note; in «plataforma» rows it holds the % of searches with that platform in the top 10; Granada and Vigo are outside the totals | Fuente o nota de la fila; en las filas «plataforma» contiene el % de búsquedas con esa plataforma en el top 10; Granada y Vigo están fuera de los totales |

## Limitations

Google results change with the day, exact location and each person's history; figures describe one specific week.

Los resultados de Google cambian con el día, la ubicación exacta y el historial de cada persona; las cifras describen una semana concreta.

## How to cite

Lavrynenko, H. (2026). Quién aparece en Google al buscar un negocio local: tipos de resultados en 14 ciudades de España (2026) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25384411
