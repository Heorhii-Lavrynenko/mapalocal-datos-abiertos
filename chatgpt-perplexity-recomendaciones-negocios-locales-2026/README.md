---
license: cc-by-4.0
language:
- es
- en
pretty_name: "Which local businesses ChatGPT and Perplexity recommend in 12 Spanish cities (2026)"
size_categories:
- n<1K
tags:
- spain
- españa
- chatgpt
- perplexity
- generative-engine-optimization
- geo
- ai-search
- local-business
- google-maps
- open-data
configs:
- config_name: default
  data_files: chatgpt-perplexity-recomendaciones-negocios-locales-2026.csv
---

# Which local businesses ChatGPT and Perplexity recommend in 12 Spanish cities (2026)

**Qué negocios locales recomiendan ChatGPT y Perplexity en 12 ciudades de España (2026)**

48 questions («Which is the best dentist / plumber / lawyer in [city]?» and «Which are the best restaurants in [city]?») asked to ChatGPT and Perplexity in 12 Spanish cities on 2 December 2026: how many businesses each assistant recommends, how many match the Google map for the equivalent search, and which websites they consult or cite. Business names are not included. Compiled by MapaLocal.

48 preguntas («¿Cuál es el mejor dentista / fontanero / abogado en [ciudad]?» y «¿Cuáles son los mejores restaurantes en [ciudad]?») hechas a ChatGPT y a Perplexity en 12 ciudades españolas el 2 de diciembre de 2026: cuántos negocios recomienda cada asistente, cuántos coinciden con el mapa de Google para la búsqueda equivalente y qué webs consultan o citan. No incluye los nombres de los negocios. Elaboración de MapaLocal.

- DOI (all versions): [10.5281/zenodo.25383095](https://doi.org/10.5281/zenodo.25383095)
- Rows: 48
- Study (Spanish, with charts and analysis): https://mapalocal.es/investigaciones/chatgpt-perplexity-recomiendan-negocios-locales/
- Author: Heorhii Lavrynenko (ORCID [0009-0006-5449-9494](https://orcid.org/0009-0006-5449-9494)), MapaLocal
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: «Fuente: MapaLocal (mapalocal.es) · Heorhii Lavrynenko», with a link to the study where possible.

## Sources

- ChatGPT (OpenAI, gpt-4o-mini con búsqueda web) y Perplexity (sonar), respuestas obtenidas por API el 2 de diciembre de 2026
- Google España, resultados de búsqueda en móvil con mapa de negocios, 25 y 26 de noviembre de 2026, del estudio de MapaLocal sobre la IA de Google en búsquedas locales

## Method

- Cities: Madrid, Barcelona, Valencia, Seville, Zaragoza, Málaga, Murcia, Bilbao, Alicante, Elche, Benidorm and Torrevieja; four questions per city and assistant.
- Business names highlighted by each assistant and the websites it consulted or cited were extracted; Google Maps links that ChatGPT adds to each business are not counted.
- Names were matched against the businesses in the Google map for the «mejor… en…» search (or «mejores restaurantes en…») collected on 25–26 November 2026; matching is approximate, by words of the name.
- Names of recommended businesses are not published: the aim is to understand how AI recommends, not to promote anyone.

### Metodología

- Ciudades: Madrid, Barcelona, Valencia, Sevilla, Zaragoza, Málaga, Murcia, Bilbao, Alicante, Elche, Benidorm y Torrevieja; cuatro preguntas por ciudad y asistente.
- Se extrajeron los nombres de negocios que cada asistente destaca y las webs que consulta o cita; no se cuentan los enlaces a Google Maps que ChatGPT añade a cada negocio.
- Los nombres se compararon con los negocios del mapa de Google para la búsqueda «mejor… en…» (o «mejores restaurantes en…»), recogida el 25 y 26 de noviembre de 2026; la coincidencia es aproximada, por palabras del nombre.
- No se publican los nombres de los negocios recomendados: el objetivo es entender cómo recomienda la IA, no promocionar a nadie.

## Columns

| Column | Type | Description | Descripción |
|---|---|---|---|
| `ciudad` | string | City | Ciudad |
| `sector` | string | Business type (dentists, plumbers, lawyers, restaurants) | Tipo de negocio (dentistas, fontaneros, abogados, restaurantes) |
| `pregunta` | string | Exact question asked to the assistants | Pregunta exacta hecha a los asistentes |
| `negocios_chatgpt` | integer | Businesses highlighted by ChatGPT in its answer | Negocios destacados por ChatGPT en su respuesta |
| `negocios_perplexity` | integer | Businesses highlighted by Perplexity | Negocios destacados por Perplexity |
| `negocios_en_ambos` | integer | Businesses appearing in both answers | Negocios que aparecen en las dos respuestas |
| `negocios_mapa_google` | integer | Businesses in the Google map for the equivalent search | Negocios del mapa de Google para la búsqueda equivalente |
| `del_mapa_en_chatgpt` | integer | Google map businesses also recommended by ChatGPT | Negocios del mapa de Google que también recomienda ChatGPT |
| `del_mapa_en_perplexity` | integer | Google map businesses also recommended by Perplexity | Negocios del mapa de Google que también recomienda Perplexity |
| `webs_consultadas_chatgpt` | string | Domains ChatGPT consulted or cited, separated by « | » | Dominios que ChatGPT consultó o citó, separados por « | » |
| `webs_consultadas_perplexity` | string | Domains Perplexity consulted or cited, separated by « | » | Dominios que Perplexity consultó o citó, separados por « | » |
| `fuente` | string | Source of each row | Fuente de cada fila |

## Limitations

AI answers change with each question, model and app version: those in the app each person uses may differ from the API answers. It is a one-day snapshot, not a stable ranking.

Las respuestas de la IA cambian con cada pregunta, con el modelo y con la versión de la aplicación: las de la app que usa cada persona pueden ser distintas de las obtenidas por API. Es una foto de un día, no una clasificación estable.

## How to cite

Lavrynenko, H. (2026). Qué negocios locales recomiendan ChatGPT y Perplexity en 12 ciudades de España (2026) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25383095
