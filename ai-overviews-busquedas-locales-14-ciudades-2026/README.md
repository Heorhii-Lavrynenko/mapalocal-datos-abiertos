---
license: cc-by-4.0
language:
- es
- en
pretty_name: "Google AI Overviews in local searches in 14 Spanish cities (2026)"
size_categories:
- n<1K
tags:
- spain
- españa
- google-ai-overviews
- generative-engine-optimization
- geo
- local-search
- local-seo
- google-maps
- serp
- open-data
configs:
- config_name: default
  data_files: ai-overviews-busquedas-locales-14-ciudades-2026.csv
---

# Google AI Overviews in local searches in 14 Spanish cities (2026)

**Resúmenes de IA de Google en búsquedas locales en 14 ciudades de España (2026)**

336 mobile Google searches for 12 types of local business (dentist, plumber, lawyer, restaurant, etc.) in 14 Spanish cities, in simple and comparative form: whether Google's AI Overview appeared, whether it was the first element, whether a business map (local pack) was shown, and what kind of sources it cited (Google Maps profiles, directories, social networks, media, websites). Collected and classified by MapaLocal.

336 búsquedas en Google desde móvil para 12 tipos de negocio local (dentista, fontanero, abogado, restaurante, etc.) en 14 ciudades españolas, en forma simple y comparativa: si apareció el resumen de IA de Google (AI Overview), si fue el primer elemento, si hubo mapa de negocios y qué tipo de fuentes citó (fichas de Google Maps, directorios, redes sociales, medios, webs). Elaboración y clasificación de MapaLocal.

- DOI (all versions): [10.5281/zenodo.25349564](https://doi.org/10.5281/zenodo.25349564)
- Rows: 336
- Study (Spanish, with charts and analysis): https://mapalocal.es/investigaciones/ai-overviews-busquedas-locales/
- Author: Heorhii Lavrynenko (ORCID [0009-0006-5449-9494](https://orcid.org/0009-0006-5449-9494)), MapaLocal
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: «Fuente: MapaLocal (mapalocal.es) · Heorhii Lavrynenko», with a link to the study where possible.

## Sources

- Google Search España, resultados en móvil (Android, ubicación en cada ciudad, primera página), capturados el 25 y 26 de noviembre de 2026 (12 ciudades) y el 12 de diciembre de 2026 (Granada y Vigo)
- Elaboración y clasificación de fuentes: MapaLocal

## Method

- 12 business types × 14 cities × 2 query forms: simple («dentista Valencia») and comparative («mejor dentista en Valencia»); for restaurants, «restaurantes» and «mejores restaurantes en».
- Each query was captured once: Google in Spanish, Android mobile, location set to each city, first page. Twelve cities on 25–26 November 2026; Granada and Vigo on 12 December 2026.
- A «Google Maps profile» is any AI Overview reference that opens a business profile on Google. Other references were classified by name and domain; «webs y otros» includes some small directories, so directory counts are a minimum.
- In the published study Granada and Vigo are a separate update and are not part of the totals; the CSV includes their 48 rows.

### Metodología

- 12 tipos de negocio × 14 ciudades × 2 formas de búsqueda: simple («dentista Valencia») y comparativa («mejor dentista en Valencia»); para restaurantes, «restaurantes» y «mejores restaurantes en».
- Cada búsqueda se capturó una vez: Google en español, móvil Android, ubicación en cada ciudad, primera página. Madrid, Barcelona, Valencia, Sevilla, Zaragoza, Málaga, Murcia, Bilbao, Alicante, Elche, Benidorm y Torrevieja el 25 y 26 de noviembre de 2026; Granada y Vigo el 12 de diciembre de 2026.
- «Ficha de Google Maps» es toda referencia del resumen que abre el perfil de un negocio en Google. Las demás referencias se clasificaron por nombre y dominio; «webs y otros» incluye algunos directorios pequeños, por lo que las cifras de directorios son un mínimo.
- En el estudio publicado, Granada y Vigo son una actualización aparte y no cuentan en los totales; el CSV incluye sus 48 filas.

## Columns

| Column | Type | Description | Descripción |
|---|---|---|---|
| `ciudad` | string | City of the search | Ciudad de la búsqueda |
| `sector` | string | Business type (12 sectors) | Tipo de negocio (12 sectores) |
| `consulta` | string | Exact Google query (simple or comparative «mejor…») | Búsqueda exacta en Google (simple o comparativa «mejor…») |
| `fecha` | string | Capture date (YYYY-MM-DD); empty in 9 rows | Fecha de captura (AAAA-MM-DD); vacía en 9 filas |
| `ai_overview` | integer | 1 if Google's AI Overview appeared, 0 otherwise | 1 si apareció el resumen de IA de Google (AI Overview), 0 si no |
| `ai_overview_primero` | integer | 1 if the AI Overview was the first element on the page | 1 si el resumen de IA fue el primer elemento de la página |
| `fuentes_citadas` | integer | Number of references cited in the AI Overview | Número de referencias citadas en el resumen de IA |
| `fichas_google_maps` | integer | References that open a business profile on Google Maps | Referencias que abren el perfil de un negocio en Google Maps |
| `directorios` | integer | References to directories and platforms | Referencias a directorios y plataformas |
| `redes_sociales` | integer | References to social networks | Referencias a redes sociales |
| `medios` | integer | References to media and guides | Referencias a medios y guías |
| `webs_y_otros` | integer | References to business websites and others (includes some small directories) | Referencias a webs de empresas y otras (incluye algunos directorios pequeños) |
| `local_pack` | integer | 1 if the page showed the business map (local pack) | 1 si la página mostró el mapa de negocios (local pack) |

## Limitations

AI Overview presence and sources change over time and between users. The sample does not represent all local searches in Spain; it describes how Google answered common customer searches in large and mid-sized cities on those dates.

La presencia del resumen de IA y sus fuentes cambian con el tiempo y entre usuarios. La muestra no representa todas las búsquedas locales de España; describe cómo responde Google a búsquedas habituales de clientes en ciudades grandes y medianas en esas fechas.

## How to cite

Lavrynenko, H. (2026). Resúmenes de IA de Google en búsquedas locales en 14 ciudades de España (2026) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25349564
