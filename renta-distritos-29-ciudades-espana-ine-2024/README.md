---
license: cc-by-4.0
language:
- es
- en
pretty_name: "Income by census district in 29 Spanish cities (ADRH 2024)"
size_categories:
- n<1K
tags:
- spain
- españa
- income
- inequality
- census-districts
- neighbourhoods
- ine
- adrh
- comunitat-valenciana
- open-data
configs:
- config_name: default
  data_files: renta-distritos-29-ciudades-espana-ine-2024.csv
---

# Income by census district in 29 Spanish cities (ADRH 2024)

**Renta por distritos censales en 29 ciudades de España (ADRH 2024)**

Mean net income per person in 2024 and 2019, Gini index, P80/P20 ratio, population below 60% and above 200% of the national median, population, share of Spanish nationals and mean age in 254 census districts of 29 Spanish cities. Data from the INE Household Income Distribution Atlas (ADRH), October 2026 edition; indicative area names assigned by MapaLocal.

Renta neta media por persona en 2024 y 2019, índice de Gini, distribución P80/P20, población bajo el 60 % y sobre el 200 % de la mediana nacional, población, porcentaje de españoles y edad media en 254 distritos censales de 29 ciudades de España. Datos del Atlas de distribución de renta de los hogares (ADRH) del INE, edición de octubre de 2026; nombres de zona orientativos asignados por MapaLocal.

- DOI (all versions): [10.5281/zenodo.25337066](https://doi.org/10.5281/zenodo.25337066)
- Rows: 254
- Study (Spanish, with charts and analysis): https://mapalocal.es/investigaciones/renta-distritos-ciudades-espana/
- Author: Heorhii Lavrynenko (ORCID [0009-0006-5449-9494](https://orcid.org/0009-0006-5449-9494)), MapaLocal
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: «Fuente: MapaLocal (mapalocal.es) · Heorhii Lavrynenko», with a link to the study where possible.

## Sources

- INE, Atlas de distribución de renta de los hogares (ADRH), 2024: indicadores de renta media y mediana, índice de Gini y distribución P80/P20, porcentaje de población por debajo o encima de umbrales relativos, indicadores demográficos. Consulta: 25 de noviembre de 2026
- INE, nota de prensa del ADRH 2024, 19 de octubre de 2026 (renta neta media nacional por persona: 15.948 €)
- INE, Cartografía de secciones censales, 2024; OpenStreetMap, para identificar los barrios de cada distrito censal

## Method

- Source: INE ADRH, which combines tax records from the Spanish Tax Agency and the regional (foral) treasuries with the Padrón. Main indicator: mean net income per person.
- Unit: INE census district. In Madrid, Barcelona, Valencia and Bilbao it matches the municipal districts; elsewhere it is identified with the main neighbourhoods it contains, using INE census-section maps and OpenStreetMap. Area names are indicative.
- The 2019–2024 change is in current euros, not adjusted for inflation.
- Shares relative to the median use the national median, computed this way since the 2023 edition; they are not compared with earlier years.
- The CSV on the study page uses semicolons; this copy uses commas. The data are identical.

### Metodología

- Fuente: ADRH del INE, que combina los registros fiscales de la Agencia Tributaria y de las haciendas forales con el Padrón. Indicador principal: renta neta media por persona.
- Unidad: distrito censal del INE. En Madrid, Barcelona, Valencia y Bilbao coincide con los distritos municipales; en el resto de ciudades se identifica con los barrios principales que contiene, a partir de la cartografía de secciones del INE y de OpenStreetMap. El nombre de la zona es orientativo.
- La evolución compara 2019 y 2024 en euros corrientes, sin ajustar por inflación.
- Los porcentajes sobre la mediana usan la mediana nacional, calculada así desde la edición de 2023; no se comparan con años anteriores.
- El CSV publicado en la página del estudio usa punto y coma como separador; esta copia usa coma. Los datos son los mismos.

## Columns

| Column | Type | Description | Descripción |
|---|---|---|---|
| `ciudad` | string | Municipality | Municipio |
| `distrito_censal` | string | INE census district code within the municipality | Código del distrito censal del INE dentro del municipio |
| `zona` | string | Indicative area name (municipal district or main neighbourhoods of the census district) | Nombre orientativo de la zona (distrito municipal o barrios principales del distrito censal) |
| `anio` | integer | Reference year | Año de referencia de los datos |
| `renta_neta_media_persona_eur` | number | Mean net income per person, euros, 2024 | Renta neta media por persona, euros, 2024 |
| `renta_neta_media_persona_2019_eur` | number | Mean net income per person, current euros, 2019 | Renta neta media por persona, euros corrientes, 2019 |
| `indice_gini` | number | Gini index | Índice de Gini |
| `p80_p20` | number | Income distribution P80/P20 | Distribución de la renta P80/P20 |
| `pct_bajo_60_mediana` | number | % of population with income per consumption unit below 60% of the national median | % de población con renta por unidad de consumo por debajo del 60 % de la mediana nacional |
| `pct_sobre_200_mediana` | number | % of population with income per consumption unit above 200% of the national median | % de población con renta por unidad de consumo por encima del 200 % de la mediana nacional |
| `poblacion` | integer | Population (ADRH demographic indicators) | Población (indicadores demográficos del ADRH) |
| `pct_poblacion_espanola` | number | % of population with Spanish nationality | % de población con nacionalidad española |
| `edad_media` | number | Mean age of the population | Edad media de la población |

## Limitations

ADRH only covers income recorded in Spanish tax records. In municipalities with many foreign residents, such as Torrevieja (49.4% without Spanish nationality) or Benidorm, part of the income may be missing.

El ADRH solo recoge rentas que constan en los registros fiscales españoles. En municipios con muchos residentes extranjeros, como Torrevieja (el 49,4 % no tiene nacionalidad española) o Benidorm, una parte de los ingresos puede no aparecer.

## How to cite

Lavrynenko, H. (2026). Renta por distritos censales en 29 ciudades de España (ADRH 2024) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25337066
