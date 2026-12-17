---
license: cc-by-4.0
language:
- es
- en
pretty_name: "Companies per 1,000 inhabitants in 69 Spanish cities (2023–2025)"
size_categories:
- n<1K
tags:
- spain
- españa
- municipalities
- business-demography
- dirce
- ine
- companies-per-capita
- local-business
- comunitat-valenciana
- open-data
configs:
- config_name: default
  data_files: empresas-por-habitante-ciudades-espana-2025.csv
---

# Companies per 1,000 inhabitants in 69 Spanish cities (2023–2025)

**Empresas por cada 1.000 habitantes en 69 ciudades de España (2023–2025)**

Active companies, population and companies per 1,000 inhabitants in the 67 Spanish municipalities with 100,000 or more inhabitants on 1 January 2025, plus Benidorm and Torrevieja. Includes the change in companies and population between 2023 and 2025 and the share of nine activity groups. Built by MapaLocal from the INE Central Business Directory (DIRCE) and the municipal population register (Padrón).

Número de empresas activas, población y empresas por cada 1.000 habitantes en los 67 municipios de España con 100.000 habitantes o más a 1 de enero de 2025, más Benidorm y Torrevieja. Incluye la variación de empresas y de población entre 2023 y 2025 y el peso de nueve grupos de actividad. Datos del Directorio Central de Empresas (DIRCE) y del Padrón municipal del INE, cruzados por MapaLocal.

- DOI (all versions): [10.5281/zenodo.25333741](https://doi.org/10.5281/zenodo.25333741)
- Rows: 69
- Study (Spanish, with charts and analysis): https://mapalocal.es/investigaciones/empresas-por-habitante-ciudades-espana/
- Author: Heorhii Lavrynenko (ORCID [0009-0006-5449-9494](https://orcid.org/0009-0006-5449-9494)), MapaLocal
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: «Fuente: MapaLocal (mapalocal.es) · Heorhii Lavrynenko», with a link to the study where possible.

## Sources

- INE, Directorio Central de Empresas (DIRCE), tabla 4721: empresas activas por municipio y actividad principal, a 1 de enero de 2023, 2024 y 2025
- INE, Cifras oficiales de población de los municipios españoles (Padrón municipal), a 1 de enero de 2023 y 2025

## Method

- Scope: municipalities with 100,000 or more inhabitants in the Padrón on 1 January 2025 (67), plus Benidorm and Torrevieja because of their weight in the Valencian Community economy.
- Companies per 1,000 inhabitants = DIRCE active companies on 1 January 2025 / Padrón population on 1 January 2025 × 1,000, rounded to one decimal.
- Changes are computed only between 2023 and 2025: INE reports a DIRCE series break on 1 January 2023, so earlier years are not comparable.
- Activity percentages are the share of each of the nine DIRCE activity groups in the municipality's total companies in 2025; they add up to 100%.
- DIRCE counts companies by the municipality of their registered seat, not establishments: a chain with many outlets counts once, where its seat is.

### Metodología

- Ámbito: municipios con 100.000 habitantes o más en el Padrón a 1 de enero de 2025 (67), más Benidorm y Torrevieja por su peso en la economía de la Comunitat Valenciana.
- Empresas por cada 1.000 habitantes = empresas activas DIRCE a 1 de enero de 2025 / población del Padrón a 1 de enero de 2025 × 1.000, redondeado a un decimal.
- Las variaciones se calculan solo entre 2023 y 2025: el INE indica una ruptura de serie del DIRCE a 1 de enero de 2023, por lo que los años anteriores no son comparables.
- Los porcentajes por actividad son la parte de cada uno de los nueve grupos de actividad del DIRCE sobre el total de empresas del municipio en 2025; su suma es el 100 %.
- El DIRCE cuenta empresas según el municipio de su sede, no establecimientos: una cadena con muchos locales cuenta una vez, en el municipio de su sede.

## Columns

| Column | Type | Description | Descripción |
|---|---|---|---|
| `posicion` | integer | Rank by companies per 1,000 inhabitants (1 = highest) | Puesto por empresas por cada 1.000 habitantes (1 = más alto) |
| `ciudad` | string | Municipality | Municipio |
| `poblacion_2025` | integer | Population on 1 January 2025 (Padrón) | Población a 1 de enero de 2025 (Padrón) |
| `empresas_2025` | integer | Active companies on 1 January 2025 (DIRCE) | Empresas activas a 1 de enero de 2025 (DIRCE) |
| `empresas_por_1000_hab_2025` | number | Companies per 1,000 inhabitants, 2025 | Empresas por cada 1.000 habitantes, 2025 |
| `empresas_2023` | integer | Active companies on 1 January 2023 (DIRCE) | Empresas activas a 1 de enero de 2023 (DIRCE) |
| `variacion_empresas_2023_2025_pct` | number | Change in companies 2023–2025, % | Variación de empresas 2023–2025, % |
| `variacion_poblacion_2023_2025_pct` | number | Change in population 2023–2025, % | Variación de población 2023–2025, % |
| `pct_industria` | number | % of companies: INE group «Industrias extractivas (excepto construcción)», the industry group in INE table 4721 | % de empresas: «Industrias extractivas (excepto construcción)», denominación del grupo de industria en la tabla 4721 del INE |
| `pct_construccion` | number | % of companies: construction | % de empresas: construcción |
| `pct_comercio` | number | % of companies: trade, transport and storage, hospitality | % de empresas: comercio, transporte y almacenamiento, hostelería |
| `pct_info` | number | % of companies: information and communication | % de empresas: información y comunicaciones |
| `pct_finanzas` | number | % of companies: finance and insurance | % de empresas: actividades financieras y de seguros |
| `pct_inmobiliarias` | number | % of companies: real estate | % de empresas: actividades inmobiliarias |
| `pct_profesionales` | number | % of companies: professional, scientific, technical, administrative and support | % de empresas: actividades profesionales, científicas, técnicas, administrativas y auxiliares |
| `pct_educ_sanidad` | number | % of companies: NACE sections P and Q (education; health and social work) | % de empresas: secciones P y Q de la CNAE (educación; actividades sanitarias y de servicios sociales) |
| `pct_ocio_otros` | number | % of companies: NACE sections R and S (arts, entertainment and recreation; other services) | % de empresas: secciones R y S de la CNAE (actividades artísticas, recreativas y de entretenimiento; otros servicios) |

## Limitations

Figures come from the INE tables available in November 2026; if INE revises them, values may change. Companies are counted as DIRCE counts them, including self-employed natural persons with business activity.

Los datos corresponden a las tablas del INE disponibles en noviembre de 2026; si el INE las revisa, los valores pueden cambiar. Las empresas se cuentan como las cuenta el DIRCE, incluidas las personas físicas con actividad empresarial.

## How to cite

Lavrynenko, H. (2026). Empresas por cada 1.000 habitantes en 69 ciudades de España (2023–2025) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25333741
