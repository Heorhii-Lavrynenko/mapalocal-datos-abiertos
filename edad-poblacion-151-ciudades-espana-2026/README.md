---
license: cc-by-4.0
language:
- es
- en
pretty_name: "Population age in 151 Spanish cities (2021–2026)"
size_categories:
- n<1K
tags:
- spain
- españa
- cities
- population-age
- ageing
- census
- ine
- demography
- comunitat-valenciana
- open-data
configs:
- config_name: default
  data_files: edad-poblacion-151-ciudades-espana-2026.csv
---

# Population age in 151 Spanish cities (2021–2026)

**Edad de la población en 151 ciudades de España (2021–2026)**

Median and mean age, share of people under 15, aged 20–39, 65 and over and 80 and over, ageing index and share of foreign nationals in the 151 provincial capitals and main cities of Spain on 1 January 2026, with the change in median age since 2021. Computed by MapaLocal from the INE annual population census.

Edad mediana y media, peso de menores de 15 años, de 20 a 39, de 65 y más y de 80 y más, índice de envejecimiento y porcentaje de población extranjera en las 151 capitales de provincia y principales ciudades de España a 1 de enero de 2026, con la variación de la edad mediana desde 2021. Calculado por MapaLocal con el Censo anual de población del INE.

- DOI (all versions): [10.5281/zenodo.25335938](https://doi.org/10.5281/zenodo.25335938)
- Rows: 151
- Study (Spanish, with charts and analysis): https://mapalocal.es/investigaciones/edad-poblacion-ciudades-espana/
- Author: Heorhii Lavrynenko (ORCID [0009-0006-5449-9494](https://orcid.org/0009-0006-5449-9494)), MapaLocal
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: «Fuente: MapaLocal (mapalocal.es) · Heorhii Lavrynenko», with a link to the study where possible.

## Sources

- INE, Censo anual de población: población por sexo, edad (año a año) y nacionalidad (española/extranjera), capitales de provincia y principales ciudades (tabla 68543), a 1 de enero de 2021 a 2026. Consultado el 2 de diciembre de 2026

## Method

- Scope: the 151 provincial capitals and main cities in INE table 68543, both sexes combined.
- Median age is computed from single-year age counts, spreading people of each age uniformly within the year; the last group is «100 years and over».
- Mean age uses the midpoint of each age (age + 0.5).
- cambio_anos = median age 2026 − median age 2021.
- Ageing index = people aged 65 and over per 100 people under 15.
- Share of foreign nationals = population with foreign nationality in the census over total population.

### Metodología

- Ámbito: las 151 capitales de provincia y principales ciudades de la tabla 68543 del INE, total de ambos sexos.
- La edad mediana se calcula a partir de la población de cada edad, repartiendo a los vecinos de cada edad de forma uniforme dentro del año; el último grupo es «100 años y más».
- La edad media usa el punto medio de cada edad (edad + 0,5).
- cambio_anos = edad mediana 2026 − edad mediana 2021.
- Índice de envejecimiento = personas de 65 y más años por cada 100 menores de 15.
- Porcentaje de extranjeros = población con nacionalidad extranjera según el censo sobre la población total.

## Columns

| Column | Type | Description | Descripción |
|---|---|---|---|
| `ciudad` | string | Municipality | Municipio |
| `poblacion` | integer | Population on 1 January 2026 (annual census) | Población a 1 de enero de 2026 (Censo anual) |
| `edad_mediana_2026` | number | Median age, 2026 (years) | Edad mediana, 2026 (años) |
| `edad_mediana_2021` | number | Median age, 2021 (years) | Edad mediana, 2021 (años) |
| `cambio_anos` | number | Change in median age 2021–2026 (years) | Variación de la edad mediana 2021–2026 (años) |
| `edad_media` | number | Mean age, 2026 (years) | Edad media, 2026 (años) |
| `pct_menores_15` | number | % of population under 15 | % de población menor de 15 años |
| `pct_20_39` | number | % of population aged 20–39 | % de población de 20 a 39 años |
| `pct_65_y_mas` | number | % of population aged 65 and over | % de población de 65 años y más |
| `pct_80_y_mas` | number | % of population aged 80 and over | % de población de 80 años y más |
| `mayores_65_por_100_menores_15` | number | Ageing index: people 65+ per 100 under 15 | Índice de envejecimiento: mayores de 65 por cada 100 menores de 15 |
| `pct_extranjeros` | number | % of population with foreign nationality | % de población con nacionalidad extranjera |
| `fuente` | string | Source of each row | Fuente de cada fila |

## Limitations

Figures cover registered and census population, not people who live in the city part of the year such as tourists or seasonal residents; in tourist cities the actual seasonal population may differ.

Son datos de población empadronada y censada, no de quien vive en la ciudad parte del año, como turistas o residentes de temporada; en las ciudades turísticas la población real en temporada puede ser distinta.

## How to cite

Lavrynenko, H. (2026). Edad de la población en 151 ciudades de España (2021–2026) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25335938
