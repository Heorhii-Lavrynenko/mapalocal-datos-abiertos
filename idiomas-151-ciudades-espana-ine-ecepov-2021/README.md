---
license: cc-by-4.0
language:
- es
- en
pretty_name: "Languages spoken in 151 Spanish cities (ECEPOV 2021)"
size_categories:
- n<1K
tags:
- spain
- españa
- languages
- multilingualism
- valencian
- catalan
- census-survey
- ine
- ecepov
- open-data
configs:
- config_name: default
  data_files: idiomas-151-ciudades-espana-ine-ecepov-2021.csv
---

# Languages spoken in 151 Spanish cities (ECEPOV 2021)

**Lenguas habladas en 151 ciudades de España (ECEPOV 2021)**

Number of people who speak each language (with difficulty or well) and speakers per 100 inhabitants in the 151 Spanish municipalities with more than 50,000 inhabitants plus provincial capitals: Spanish, co-official languages (Catalan, Valencian, Galician, Basque and others) and foreign languages (English, French, German, Arabic, Romanian, Chinese and others). Data from the INE survey of essential characteristics of population and housing (ECEPOV) 2021, divided by MapaLocal by the 2021 Padrón population.

Número de personas que hablan cada lengua (con dificultad o bien) y hablantes por cada 100 habitantes en los 151 municipios de España de más de 50.000 habitantes y capitales de provincia: castellano, lenguas cooficiales (catalán, valenciano, gallego, euskera y otras) y lenguas extranjeras (inglés, francés, alemán, árabe, rumano, chino y otras). Datos de la Encuesta de Características Esenciales de la Población y las Viviendas (ECEPOV) 2021 del INE, divididos por MapaLocal entre la población del Padrón de 2021.

- DOI (all versions): [10.5281/zenodo.25336725](https://doi.org/10.5281/zenodo.25336725)
- Rows: 151
- Study (Spanish, with charts and analysis): https://mapalocal.es/investigaciones/idiomas-ciudades-espana/
- Author: Heorhii Lavrynenko (ORCID [0009-0006-5449-9494](https://orcid.org/0009-0006-5449-9494)), MapaLocal
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: «Fuente: MapaLocal (mapalocal.es) · Heorhii Lavrynenko», with a link to the study where possible.

## Sources

- INE, Encuesta de Características Esenciales de la Población y las Viviendas (ECEPOV) 2021, tabla «Personas que hablan con dificultad o bien cada lengua», datos municipales (tabla 55778). Consulta: 27 de noviembre de 2026
- INE, Metodología de la ECEPOV 2021, febrero de 2023
- INE, Cifras oficiales de población de los municipios españoles (Padrón municipal), 1 de enero de 2021

## Method

- Scope: the 151 municipalities with more than 50,000 inhabitants and provincial capitals with data in the INE table.
- The survey covers people aged 2 and over living in family dwellings; fieldwork ran from 29 March 2021 to 15 February 2022.
- Spanish and each region's co-official language were asked of all residents; other languages (up to six) were named freely, so foreign languages may be somewhat under-reported.
- When fewer than 1% of the population speak a language, INE does not publish the figure: the speakers column is empty and the share column shows «<1».
- Speakers per 100 inhabitants = survey speakers / Padrón population on 1 January 2021 × 100, because the table does not publish the survey's total population.

### Metodología

- Ámbito: los 151 municipios de más de 50.000 habitantes y capitales de provincia con datos en la tabla del INE.
- La encuesta pregunta a las personas de 2 años o más que viven en viviendas familiares; los datos se recogieron entre el 29 de marzo de 2021 y el 15 de febrero de 2022.
- Por el castellano y la lengua cooficial de cada comunidad se preguntó a todos los residentes; el resto de lenguas, hasta seis, las mencionó cada persona sin lista cerrada, por lo que las lenguas extranjeras pueden estar algo por debajo de la realidad.
- Cuando una lengua la habla menos del 1 % de la población, el INE no da la cifra: en el CSV la columna de hablantes queda vacía y la de porcentaje muestra «<1».
- Hablantes por cada 100 habitantes = hablantes de la encuesta / población del Padrón a 1 de enero de 2021 × 100, porque la tabla no publica la población total de la encuesta.

## Columns

| Column | Type | Description | Descripción |
|---|---|---|---|
| `ciudad` | string | Municipality | Municipio |
| `municipio_ine` | string | Municipality name as in the INE table | Nombre del municipio en la tabla del INE |
| `poblacion_padron_2021` | integer | Padrón population on 1 January 2021 | Población del Padrón a 1 de enero de 2021 |
| `castellano_hablantes` | integer | People who speak Spanish with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan castellano con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `catalan_hablantes` | integer | People who speak Catalan with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan catalán con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `valenciano_hablantes` | integer | People who speak Valencian with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan valenciano con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `gallego_hablantes` | integer | People who speak Galician with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan gallego con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `euskera_hablantes` | integer | People who speak Basque with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan euskera con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `catalan_mallorquin_menorquin_ibicenco_o_formenterense_hablantes` | integer | People who speak Catalan (Balearic varieties) with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan catalán, mallorquín, menorquín, ibicenco o formenterense con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `asturiano_hablantes` | integer | People who speak Asturian with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan asturiano con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `tamazight_hablantes` | integer | People who speak Tamazight with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan tamazight con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `chelja_tarifit_o_rifeno_hablantes` | integer | People who speak Shilha, Tarifit or Riffian with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan chelja, tarifit o rifeño con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `ingles_hablantes` | integer | People who speak English with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan inglés con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `frances_hablantes` | integer | People who speak French with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan francés con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `aleman_hablantes` | integer | People who speak German with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan alemán con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `italiano_hablantes` | integer | People who speak Italian with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan italiano con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `portugues_hablantes` | integer | People who speak Portuguese with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan portugués con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `rumano_hablantes` | integer | People who speak Romanian with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan rumano con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `arabe_hablantes` | integer | People who speak Arabic with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan árabe con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `ruso_hablantes` | integer | People who speak Russian with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan ruso con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `chino_hablantes` | integer | People who speak Chinese with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan chino con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `ucraniano_hablantes` | integer | People who speak Ukrainian with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan ucraniano con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `bulgaro_hablantes` | integer | People who speak Bulgarian with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan búlgaro con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `neerlandes_hablantes` | integer | People who speak Dutch with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan neerlandés con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `otra_hablantes` | integer | People who speak other language with difficulty or well (ECEPOV 2021); empty if INE does not publish it | Personas que hablan otra lengua con dificultad o bien (ECEPOV 2021); vacío si el INE no publica la cifra |
| `castellano_por_100_hab` | string | Spanish speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de castellano por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `catalan_por_100_hab` | string | Catalan speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de catalán por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `valenciano_por_100_hab` | string | Valencian speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de valenciano por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `gallego_por_100_hab` | string | Galician speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de gallego por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `euskera_por_100_hab` | string | Basque speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de euskera por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `catalan_mallorquin_menorquin_ibicenco_o_formenterense_por_100_hab` | string | Catalan (Balearic varieties) speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de catalán, mallorquín, menorquín, ibicenco o formenterense por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `asturiano_por_100_hab` | string | Asturian speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de asturiano por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `tamazight_por_100_hab` | string | Tamazight speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de tamazight por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `chelja_tarifit_o_rifeno_por_100_hab` | string | Shilha, Tarifit or Riffian speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de chelja, tarifit o rifeño por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `ingles_por_100_hab` | string | English speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de inglés por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `frances_por_100_hab` | string | French speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de francés por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `aleman_por_100_hab` | string | German speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de alemán por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `italiano_por_100_hab` | string | Italian speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de italiano por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `portugues_por_100_hab` | string | Portuguese speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de portugués por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `rumano_por_100_hab` | string | Romanian speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de rumano por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `arabe_por_100_hab` | string | Arabic speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de árabe por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `ruso_por_100_hab` | string | Russian speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de ruso por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `chino_por_100_hab` | string | Chinese speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de chino por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `ucraniano_por_100_hab` | string | Ukrainian speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de ucraniano por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `bulgaro_por_100_hab` | string | Bulgarian speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de búlgaro por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `neerlandes_por_100_hab` | string | Dutch speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de neerlandés por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `otra_por_100_hab` | string | other language speakers per 100 inhabitants; «<1» when INE does not publish it (under 1%) | Hablantes de otra lengua por cada 100 habitantes; «<1» si el INE no publica la cifra (menos del 1 %) |
| `lenguas_1pct` | integer | Number of languages, excluding Spanish and «other», with a published figure (1% or more of the population) | Número de lenguas, sin contar el castellano ni «otra», con cifra publicada (1 % o más de la población) |
| `fuente` | string | Source of each row | Fuente de cada fila |

## Limitations

These are sample-survey estimates: in some tourist municipalities, such as Arona, Calvià or Granadilla de Abona, the survey estimates more Spanish speakers than registered residents. There, and generally in municipalities under 100,000 inhabitants, differences of a few points should not be read as an exact ranking.

Es una estimación por muestreo: en algunos municipios turísticos, como Arona, Calvià o Granadilla de Abona, la encuesta estima más hablantes de castellano que vecinos empadronados. En esos municipios, y en general en los de menos de 100.000 habitantes, las diferencias de pocos puntos no deben leerse como un orden exacto.

## How to cite

Lavrynenko, H. (2026). Lenguas habladas en 151 ciudades de España (ECEPOV 2021) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25336725
