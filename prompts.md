# Bitácora de prompts – Proyecto final de ciencia de datos

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

> **Instrucciones para el aprendiz**
>
> En este proyecto final debes usar asistentes de inteligencia artificial (ChatGPT, Claude, Gemini, Copilot u otros) para apoyar **cada apartado** del desarrollo. Esta bitácora es la evidencia de ese uso. Guárdala como `prompts.md` en la raíz de tu repositorio y actualízala mientras avanzas, no al final.
>
> 1. Registra **mínimo 1 y máximo 3 prompts por apartado**. Elige los más relevantes: los que generaron la versión inicial y los que corrigieron o mejoraron el resultado.
> 2. Copia cada prompt **completo y literal**, tal como lo escribiste. No lo resumas ni lo reescribas después.
> 3. Indica la o las **técnicas de prompting** que aplicaste. Usa los nombres del catálogo de la sección 0.
> 4. Enlaza la **evidencia del resultado**: el commit, la celda del notebook, la figura o la sección del informe donde quedó lo que generó la IA.
> 5. Explica cómo **verificaste y ajustaste** la respuesta. La IA se equivoca: inventa columnas, funciones, cifras y referencias. Tú eres responsable de todo lo que entregas, y en la sustentación tendrás que explicar cualquier línea de código o cifra del informe.
> 6. Si quieres, adjunta la conversación completa como enlace compartido o archivo en la carpeta `docs/ai_conversations/`.
>
> **Uso responsable:** no pegues datos personales, sensibles o con restricciones de distribución en un asistente de IA. Si tu dataset los tiene, comparte con la IA solo la estructura (nombres de columnas, tipos y unas filas de ejemplo anonimizadas o inventadas).

---

## Ficha del proyecto

| Campo | Registro |
|---|---|
| Aprendiz | Juan Camilo Sarrazola Agudelo |
| Ficha | 3169902 |
| Nombre del proyecto | Vehículos eléctricos y calidad del aire: ¿el aumento de carros eléctricos ayuda a reducir el PM2.5? |
| Pregunta analítica | ¿El aumento de carros eléctricos ayuda a reducir el PM2.5? |
| URL del repositorio | https://github.com/juan-camilo-sarrazola-agudelo/ev-pm25-diagnostico-calidad |
| Asistentes de IA usados (nombre y versión o modelo) | Claude (Anthropic), modelo Claude Opus 5.5 |

---

## Índice

0. [Catálogo de técnicas de prompting](#0-catálogo-de-técnicas-de-prompting)
1. [Planteamiento: pregunta analítica y subpreguntas](#1-planteamiento-pregunta-analítica-y-subpreguntas)
2. [Diccionario de datos y verificación del dataset](#2-diccionario-de-datos-y-verificación-del-dataset)
3. [Carga y validación de los datos](#3-carga-y-validación-de-los-datos)
4. [Análisis univariado](#4-análisis-univariado)
5. [Análisis bivariado y por segmentos](#5-análisis-bivariado-y-por-segmentos)
6. [Visualización de datos](#6-visualización-de-datos)
7. [Hallazgos, respuesta a la pregunta y recomendaciones](#7-hallazgos-respuesta-a-la-pregunta-y-recomendaciones)
8. [Informe analítico](#8-informe-analítico)
9. [Versionamiento y documentación del repositorio](#9-versionamiento-y-documentación-del-repositorio)
10. [Sustentación](#10-sustentación)
11. [Depuración y corrección de errores](#11-depuración-y-corrección-de-errores)
12. [Resumen y reflexión sobre el uso de la IA](#12-resumen-y-reflexión-sobre-el-uso-de-la-ia)

---

## 0. Catálogo de técnicas de prompting

Usa estos nombres en el campo «Técnica(s) de prompting». Un mismo prompt puede combinar varias.

| Técnica | En qué consiste | Ejemplo breve |
|---|---|---|
| **Zero-shot** | Pedir la tarea directamente, sin ejemplos. | «Explica qué mide la desviación estándar.» |
| **Few-shot** | Dar uno o varios ejemplos del resultado esperado para que la IA siga el patrón. | «Así redacté un hallazgo: […]. Redacta los demás con el mismo formato.» |
| **Rol o persona** | Asignar a la IA un rol experto. | «Actúa como analista de datos senior…» |
| **Contexto estructurado** | Dar la información necesaria: proyecto, pregunta, columnas, tipos de datos, objetivo. | «Mi dataset tiene estas columnas y tipos: […].» |
| **Formato de salida** | Indicar cómo debe ser la respuesta: tabla, lista, código comentado, Markdown, extensión. | «Responde con una tabla de 4 columnas.» |
| **Delimitadores** | Separar con marcas claras las instrucciones de los datos o el código. | «Revisa el código entre ```: […]» |
| **Restricciones** | Poner límites explícitos: librerías permitidas, longitud, lo que no debe hacer. | «Usa solo Pandas y Matplotlib; no uses bucles for.» |
| **Cadena de pensamiento (paso a paso)** | Pedir que razone o explique por etapas antes de concluir. | «Explica paso a paso por qué elegirías ese gráfico.» |
| **Descomposición o encadenamiento de prompts** | Dividir una tarea grande en varios prompts sucesivos, cada uno sobre la salida del anterior. | Prompt 1: subpreguntas → Prompt 2: análisis de cada una. |
| **Refinamiento iterativo** | Corregir o mejorar la respuesta anterior con instrucciones nuevas. | «Bien, pero agrega etiquetas a los ejes y la unidad.» |
| **Autoverificación o crítica** | Pedir que la IA revise su propia respuesta o la tuya y señale errores. | «Revisa si esta interpretación se sostiene con estos resultados.» |
| **Generación de alternativas** | Pedir varias opciones para comparar y elegir. | «Propón 3 formas de visualizar esta relación y sus ventajas.» |

---

## Cómo registrar cada prompt

Copia este bloque para cada prompt. En los apartados de abajo ya está preparado.

| Campo | Registro |
|---|---|
| Herramienta y versión | Nombre del asistente y modelo |
| Técnica(s) de prompting | Nombres del catálogo |
| Objetivo del prompt | Qué querías obtener |
| Evidencia del resultado | Enlace al commit, celda, archivo o sección |

```text
Pega aquí el prompt completo, tal como lo escribiste.
```

**Verificación y ajustes:** qué revisaste (ejecutaste el código, comparaste con la documentación, contrastaste cifras con el notebook), qué corregiste y qué descartaste de la respuesta.

---

## 1. Planteamiento: pregunta analítica y subpreguntas

*Usa la IA para revisar la pregunta analítica de la EV02 y dividirla en 3 a 5 subpreguntas que se puedan responder con tu dataset.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, contexto estructurado, delimitadores, restricciones, formato de salida |
| Objetivo del prompt | Dividir la pregunta analítica en 3 a 5 subpreguntas que se puedan responder con las columnas de mis datasets procesados |
| Evidencia del resultado | `docs/subpreguntas.md`; sección 3 de `reports/analytical_report.md` (pendiente) |

```text
<rol>
Actúa como analista de datos senior que asesora a un aprendiz del SENA.
</rol>

<contexto>
Proyecto: Vehículos eléctricos y calidad del aire.
Pregunta analítica: ¿El aumento de carros eléctricos ayuda a reducir el PM2.5?
Tipo de análisis: [descriptivo o diagnóstico, el que definiste en la EV02]

Mis datasets procesados y sus columnas:
1. country_year_ev_pm25.csv: country, iso3, region, income_group, year, ev_sales, ev_sales_cum, ev_sales_growth_pct, pm25, pm25_change
2. wa_year_ev_us_pm25.csv: year, bev, phev, wa_ev_total, wa_total_vehicles, wa_pct_ev, pct_bev_of_ev, us_pm25
3. wa_county_ev_profile.csv: county, registered_evs, bev_share_pct, avg_range_miles, avg_model_year, cities, history_ev_total, history_total_vehicles, history_pct_ev, diff_vs_history_pct
4. ev_history_wa_clean.csv: date, county, state, primary_use, bev, phev, ev_total, non_ev_total, total_vehicles, pct_ev, year, month
</contexto>

<instruccion>
Propón entre 3 y 5 subpreguntas que ayuden a responder la pregunta analítica.
</instruccion>

<restricciones>
- Usa SOLO las columnas listadas; no inventes variables.
- No plantees subpreguntas que afirmen causalidad: con estos datos solo puedo hablar de asociación.
- Cada subpregunta debe poder responderse con Pandas y Matplotlib o Seaborn.
</restricciones>

<formato>
Tabla con 5 columnas: subpregunta, dataset, columnas que usa, operación de Pandas sugerida, tipo de gráfico.
Debajo, en 2 líneas, explica por qué ese conjunto de subpreguntas cubre la pregunta principal.
</formato>
```

**Verificación y ajustes:** comparé cada columna propuesta con los encabezados reales de mis CSV (`head -3` en Git Bash) y todas existen. Olvidé llenar el tipo de análisis en el prompt; mi análisis es descriptivo-diagnóstico, según la EV02. Acepté las 5 subpreguntas, con estos ajustes: en la subpregunta 4 anoté como limitación que `us_pm25` es el promedio de todo EE. UU. y no solo de Washington; en la subpregunta 2 mantuve la correlación de Spearman porque `ev_sales_growth_pct` puede tener valores extremos; la subpregunta 5 la dejé como contexto de adopción, porque no usa PM2.5.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 2. Diccionario de datos y verificación del dataset

*Usa la IA para construir el diccionario de datos (variable, descripción, tipo en Pandas, tipo de variable estadística y unidad) y para revisar si quedaron problemas de calidad pendientes de la EV05.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, contexto estructurado, delimitadores, restricciones, formato de salida, autoverificación o crítica |
| Objetivo del prompt | Construir el diccionario de datos de los 3 datasets procesados y revisar el significado de los valores nulos |
| Evidencia del resultado | `docs/data_dictionary.md`; sección 4 de `reports/analytical_report.md` (pendiente) |

```text
<rol>
Actúa como analista de datos senior que documenta datasets para un informe técnico.
</rol>

<contexto>
Proyecto: Vehículos eléctricos y calidad del aire. Pregunta: ¿El aumento de carros eléctricos ayuda a reducir el PM2.5?
Uso Pandas 3.1, por eso las columnas de texto aparecen como "str" y no como "object".
Esta es la salida real de df.shape, df.dtypes y df.isna().sum() de mis 3 datasets procesados:
</contexto>

<salida_pandas>
==== country_year_ev_pm25.csv | filas, columnas: (641, 10)
country str | iso3 str | region str | income_group str | year int64 | ev_sales int64 | ev_sales_cum int64 | ev_sales_growth_pct float64 (60 nulos) | pm25 float64 | pm25_change float64 (60 nulos)

==== wa_year_ev_us_pm25.csv | filas, columnas: (9, 8)
year int64 | bev int64 | phev int64 | wa_ev_total int64 | wa_total_vehicles int64 | wa_pct_ev float64 | pct_bev_of_ev float64 | us_pm25 float64 (2 nulos)

==== wa_county_ev_profile.csv | filas, columnas: (39, 10)
county str | registered_evs int64 | bev_share_pct float64 | avg_range_miles float64 | avg_model_year float64 | cities int64 | history_ev_total int64 | history_total_vehicles int64 | history_pct_ev float64 | diff_vs_history_pct float64
</salida_pandas>

<instruccion>
Construye el diccionario de datos de los 3 datasets.
</instruccion>

<restricciones>
- Copia el tipo en Pandas exactamente como aparece en la salida; no lo cambies.
- El tipo de variable estadística debe ser solo uno de estos: nominal, ordinal, discreta o continua.
- Si no puedes confirmar la unidad de una columna solo con su nombre, escribe "por confirmar" en vez de inventarla.
- No agregues columnas que no estén en la salida.
</restricciones>

<formato>
Una tabla en Markdown por dataset, con 5 columnas: variable, descripción, tipo en Pandas, tipo de variable estadística, unidad.
</formato>

<autoverificacion>
Al final, revisa tu propia respuesta y haz una lista de: (1) las unidades que marcaste "por confirmar" o de las que no estás seguro, y (2) qué podrían significar los nulos de cada dataset y si conviene imputarlos o no.
</autoverificacion>
```

**Verificación y ajustes:** antes del prompt ejecuté `df.dtypes`, `df.isna().sum()` y `df.duplicated().sum()` en Git Bash para que la IA trabajara con los tipos reales. Comparé cada tipo de la respuesta con esa salida y todos coinciden. Comprobé con filas de ejemplo que `pm25_change` es una diferencia absoluta (55,89 − 64,14 = −8,25) y que `ev_sales_growth_pct` es un porcentaje. Confirmé con Pandas que los 60 nulos de `country_year_ev_pm25` son el primer año de cada uno de los 60 países (panel 2010–2023), y que los 2 nulos de `us_pm25` son los años 2024 y 2025; ninguno se imputa. Quité las notas "por confirmar" del diccionario final porque µg/m³ es la unidad del indicador de PM2.5 de mi fuente (EV03).

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 3. Carga y validación de los datos

*Usa la IA para generar o revisar el código que carga el dataset procesado con rutas relativas y valida `shape`, `dtypes` e `info()` frente al diccionario de datos.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, contexto estructurado, delimitadores, restricciones, formato de salida, cadena de pensamiento (paso a paso) |
| Objetivo del prompt | Generar las celdas que cargan los 3 datasets con rutas relativas y validan shape, dtypes e info() frente al diccionario de datos |
| Evidencia del resultado | `notebooks/analytical_report.ipynb`, sección "Momento 3" (celdas 3.1 a 3.5) |

```text
<rol>
Actúa como analista de datos senior que revisa notebooks de aprendices del SENA.
</rol>

<contexto>
Estoy creando notebooks/analytical_report.ipynb para mi proyecto "Vehículos eléctricos y calidad del aire".
Estructura del repositorio: el notebook está en notebooks/ y los datos en data/processed/.
Uso Python 3.14, Pandas 3.1, Matplotlib 3.11 y Seaborn 0.13.
Voy a cargar 3 archivos:
- country_year_ev_pm25.csv: 641 filas, 10 columnas
- wa_year_ev_us_pm25.csv: 9 filas, 8 columnas
- wa_county_ev_profile.csv: 39 filas, 10 columnas
Mi diccionario de datos está en docs/data_dictionary.md.
</contexto>

<instruccion>
Genera el código de las primeras celdas del notebook, paso a paso:
1. Importar librerías.
2. Definir rutas relativas a la carpeta del proyecto.
3. Cargar los 3 CSV.
4. Validar la carga mostrando shape, dtypes e info() de cada uno.
5. Comprobar automáticamente que el número de filas y columnas coincide con mi diccionario.
</instruccion>

<restricciones>
- Usa solo pandas, matplotlib, seaborn y pathlib.
- No uses rutas absolutas de mi computador.
- No modifiques ni limpies los datos; solo cargarlos y validarlos.
- Si la validación falla, que el código muestre un mensaje claro en español.
</restricciones>

<formato>
Una celda de código por paso, con comentarios en español.
Antes de cada celda, indica el encabezado Markdown que debo poner encima.
Al final, explica en 3 líneas por qué conviene usar rutas relativas.
</formato>
```

**Verificación y ajustes:** ejecuté el notebook completo con `jupyter nbconvert --execute` dentro del entorno `.venv`, sin errores. La celda 3.5 confirmó que los 3 datasets coinciden con el diccionario de datos en filas, columnas y nombres de columnas: (641, 10), (9, 8) y (39, 10). Comprobé que las rutas son relativas: la salida muestra `data\processed` y no la ruta completa de mi computador. Al pegar las celdas a mano en VS Code quedaron en desorden (una celda de código quedó como Markdown y la portada quedó al final), así que generé el notebook con un script de `nbformat` para dejar las celdas en el orden correcto. Agregué los encabezados de los Momentos 4, 5 y 6 para la estructura que pide la guía.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 4. Análisis univariado

*Usa la IA para generar el código de medidas de tendencia central, dispersión y frecuencias, y para apoyar la interpretación de cada resultado.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, contexto estructurado, delimitadores, restricciones, formato de salida, generación de alternativas |
| Objetivo del prompt | Generar el código del análisis univariado (medidas, frecuencias y una gráfica por variable) y elegir el mejor gráfico para una variable muy sesgada |
| Evidencia del resultado | `notebooks/analytical_report.ipynb`, secciones 4.1 a 4.10; 7 figuras en `reports/figures/` |

```text
<rol>
Actúa como analista de datos senior especializado en estadística descriptiva.
</rol>

<contexto>
Proyecto: Vehículos eléctricos y calidad del aire. En mi notebook ya tengo cargados estos DataFrames:
- country_year: panel de 60 países entre 2010 y 2023 (641 filas). Columnas: country, iso3, region, income_group (str); year, ev_sales, ev_sales_cum (int64); ev_sales_growth_pct, pm25, pm25_change (float64, los dos con nulos en el primer año de cada país).
- wa_year: Washington 2017-2025 (9 filas). Columnas: year, bev, phev, wa_ev_total, wa_total_vehicles (int64); wa_pct_ev, pct_bev_of_ev, us_pm25 (float64, us_pm25 con nulos en 2024 y 2025).
- wa_county: 39 condados de Washington. Columnas: county (str); registered_evs, cities, history_ev_total, history_total_vehicles (int64); bev_share_pct, avg_range_miles, avg_model_year, history_pct_ev, diff_vs_history_pct (float64).
También tengo definida la variable FIGURES con la ruta reports/figures/.
</contexto>

<instruccion>
Genera el código del análisis univariado:
1. Medidas de tendencia central y dispersión (media, mediana, desviación estándar, rango y cuartiles) de las variables numéricas clave: pm25, ev_sales, wa_pct_ev, us_pm25 e history_pct_ev.
2. Frecuencias absolutas y relativas de region e income_group.
3. Una gráfica por variable, según su tipo, guardada con plt.savefig() en FIGURES con nombre en inglés.
Para la distribución de ev_sales, que probablemente tiene sesgo fuerte, propón 2 alternativas de gráfico, explica la ventaja de cada una y usa la mejor.
</instruccion>

<restricciones>
- Usa solo pandas, matplotlib y seaborn.
- Cada gráfica debe tener título, ejes con etiqueta y unidad, y leyenda cuando aplique.
- Como country_year es un panel, aclara si cada medida usa todos los años o solo el año más reciente, y justifica la elección.
- No escribas interpretaciones con cifras; deja una celda Markdown con el texto "Interpretación: pendiente" después de cada resultado.
- No modifiques los DataFrames originales.
</restricciones>

<formato>
Una celda de código por resultado, con comentarios en español y el encabezado Markdown que va encima (4.1, 4.2, ...).
Al final, una tabla con: figura, archivo .png, tipo de gráfico y por qué ese gráfico corresponde al tipo de variable.
</formato>
```

**Verificación y ajustes:** ejecuté el notebook completo con `jupyter nbconvert --execute` dentro del `.venv`, sin errores, y se generaron las 7 figuras en `reports/figures/` con nombres en inglés. Revisé que cada gráfica tuviera título, ejes con unidad y leyenda. Acepté usar solo el año más reciente (2023, con los 60 de 60 países) para que cada país cuente una vez. De las 2 alternativas para `ev_sales` acepté el histograma en escala logarítmica, porque el boxplot quedaba aplastado; comprobé que ningún país tenía ventas iguales a 0, así que no se excluyó ninguno. Al abrir el notebook en VS Code apareció `ModuleNotFoundError: matplotlib` porque estaba usando el Python de Windows y no el `.venv`; lo resolví cambiando el kernel (registrado en el apartado 11).

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), Claude Opus 5.5 |
| Técnica(s) de prompting | Refinamiento iterativo, few-shot, contexto estructurado, delimitadores, restricciones, formato de salida |
| Objetivo del prompt | Reemplazar las celdas "Interpretación: pendiente" por interpretaciones escritas con mis resultados reales |
| Evidencia del resultado | `notebooks/analytical_report.ipynb`, celdas "Interpretación" de las secciones 4.2 a 4.10 |

```text
<contexto>
Ya ejecuté el código del análisis univariado que me diste. Ahora necesito reemplazar las celdas "Interpretación: pendiente" con interpretaciones basadas en mis resultados reales.
</contexto>

<resultados_reales>
Año de referencia del panel: 2023 (60 de 60 países con dato).

Medidas:
- pm25 (países, 2023) [µg/m³]: n=60, media=16.57, mediana=13.72, desv=11.48, min=4.57, q1=8.55, q3=21.11, max=57.19, rango=52.62
- ev_sales (países, 2023) [vehículos]: n=60, media=227786.37, mediana=17080, desv=1067547.29, min=100, q1=5290, q3=91250, max=8200000, rango=8199900
- wa_pct_ev (Washington, 2017-2025) [%]: n=9, media=2.35, mediana=1.75, desv=1.69, min=0.60, q1=1.09, q3=3.37, max=5.38, rango=4.77
- us_pm25 (EE. UU., 2017-2023) [µg/m³]: n=7, media=7.58, mediana=7.69, desv=0.41, min=6.97, q1=7.35, q3=7.75, max=8.23, rango=1.26
- history_pct_ev (39 condados) [%]: n=39, media=2.59, mediana=2.05, desv=1.87, min=0.36, q1=1.29, q3=3.32, max=9.16, rango=8.79
- Países con ventas = 0 excluidos del histograma logarítmico: 0

Frecuencias (una fila por país):
- region: Europe & Central Asia 33 (55.0%), East Asia & Pacific 13 (21.7%), Latin America & Caribbean 5 (8.3%), Middle East & North Africa 3 (5.0%), North America 2 (3.3%), South Asia 2 (3.3%), Sub-Saharan Africa 2 (3.3%)
- income_group: Lower middle income 5 (8.3%), Upper middle income 12 (20.0%), High income 43 (71.7%). No hay países de ingreso bajo.
</resultados_reales>

<ejemplo>
Así quiero cada interpretación (este es el ejemplo para la sección 4.6):
"**Interpretación:** entre 2017 y 2023 el PM2.5 promedio de EE. UU. se mantuvo estable, con una media de 7,58 µg/m³ y un rango de solo 1,26 µg/m³ (mínimo 6,97 y máximo 8,23). Esto importa para la pregunta porque, si el PM2.5 casi no cambia mientras los vehículos eléctricos crecen, cualquier asociación será débil y habrá que interpretarla con cuidado."
</ejemplo>

<instruccion>
Redacta las interpretaciones de las secciones 4.2, 4.3, 4.4, 4.5, 4.7, 4.8, 4.9 y 4.10 siguiendo el mismo formato del ejemplo, y usa el ejemplo tal cual para la 4.6.
</instruccion>

<restricciones>
- Usa SOLO las cifras de <resultados_reales>; no inventes ni calcules cifras nuevas que no puedas justificar.
- Cada interpretación: máximo 3 oraciones, con (1) qué muestra el dato y (2) por qué importa para la pregunta analítica.
- Usa coma decimal y las unidades del diccionario.
- No afirmes causalidad.
</restricciones>

<formato>
Una lista con el número de la sección y el texto listo para pegar.
</formato>
```

**Verificación y ajustes:** comparé cada cifra de las 9 interpretaciones con la salida real del notebook y todas coinciden. La única cifra que la IA calculó fue "la media es más de 13 veces la mediana" en la 4.4; la comprobé: 227.786 / 17.080 = 13,3. En la 4.5 la IA usó una frase neutral ("osciló entre") porque no le di los valores año por año; la revisé contra la gráfica de barras. Confirmé que ninguna interpretación afirma causalidad. Las inserté en el notebook con un script de `nbformat` que reemplaza solo las 9 celdas pendientes, en orden.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 5. Análisis bivariado y por segmentos

*Usa la IA para responder las subpreguntas con `groupby()`, `agg()`, `pivot_table()` y correlaciones, y para analizar valores atípicos o, si aplica, una prueba de hipótesis.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, contexto estructurado, delimitadores, restricciones, formato de salida, descomposición o encadenamiento de prompts |
| Objetivo del prompt | Responder las 5 subpreguntas con groupby, agg, pivot_table y correlaciones, y analizar valores atípicos |
| Evidencia del resultado | `notebooks/analytical_report.ipynb`, secciones 5.1 a 5.9; 6 figuras nuevas en `reports/figures/` |

```text
<rol>
Actúa como analista de datos senior que responde preguntas de negocio con análisis bivariado.
</rol>

<contexto>
Proyecto: Vehículos eléctricos y calidad del aire. Pregunta: ¿El aumento de carros eléctricos ayuda a reducir el PM2.5?
En mi notebook ya tengo cargados country_year, wa_year y wa_county, además de FIGURES, ANIO_RECIENTE = 2023 y cy_reciente (country_year filtrado en 2023).
En el análisis univariado encontré: ev_sales tiene sesgo muy fuerte (media 13 veces la mediana); us_pm25 solo tiene 7 años (2017-2023); el panel tiene 43 de 60 países de ingreso alto y ninguno de ingreso bajo.
Estas son las subpreguntas que definimos en un prompt anterior:
1. ¿Cómo han evolucionado en el tiempo las ventas de EV y el nivel promedio de PM2.5 a nivel mundial? (country_year: year, ev_sales, pm25)
2. ¿Existe asociación entre el crecimiento de las ventas de EV y el cambio anual del PM2.5 en los países? (country_year: ev_sales_growth_pct, pm25_change)
3. ¿Cómo varían el PM2.5 y la adopción acumulada de EV según el grupo de ingreso? (country_year: income_group, ev_sales_cum, pm25)
4. En Washington, ¿la participación de EV aumentó al mismo tiempo que disminuyó el PM2.5 de EE. UU.? (wa_year: year, wa_pct_ev, us_pm25)
5. ¿Qué condados de Washington concentran la mayor proporción de EV? (wa_county: county, history_pct_ev, registered_evs, bev_share_pct)
</contexto>

<instruccion>
Genera el código que responde cada subpregunta:
- Subpregunta 1: groupby por año y gráfico de líneas con dos ejes Y. Ten en cuenta que no todos los países tienen dato en todos los años; explica cómo lo manejas.
- Subpregunta 2: correlación de Spearman, diagrama de dispersión y detección de valores atípicos con el método IQR; muestra cómo cambia la correlación con y sin atípicos.
- Subpregunta 3: agg por income_group, boxplot de pm25 por income_group (2023) y una pivot_table de la mediana de pm25 por income_group en 2015, 2019 y 2023.
- Subpregunta 4: gráfico de líneas con dos ejes Y y correlaciones de Pearson y Spearman con los 7 años completos.
- Subpregunta 5: los 10 condados con mayor history_pct_ev en barras horizontales.
Además, un diagrama de dispersión entre países en 2023 de ev_sales_cum (eje X en escala logarítmica) contra pm25, con su correlación de Spearman.
</instruccion>

<restricciones>
- Usa solo pandas, matplotlib y seaborn. scipy NO está instalado: calcula Spearman con DataFrame.corr(method="spearman"), nunca con Series.corr(method="spearman").
- Cada gráfica con título, ejes con etiqueta y unidad, leyenda cuando aplique, y guardada en FIGURES con nombre en inglés.
- No modifiques los DataFrames originales.
- No escribas interpretaciones con cifras: después de cada resultado deja una celda Markdown con "Interpretación: pendiente".
- No afirmes causalidad en comentarios ni títulos.
</restricciones>

<formato>
Una celda de código por resultado, con comentarios en español y su encabezado Markdown (5.1, 5.2, ...).
Al final, una tabla con: subpregunta, sección del notebook, técnica usada (groupby, agg, pivot_table, corr) y figura .png.
</formato>
```

**Verificación y ajustes:** ejecuté el notebook completo con `jupyter nbconvert --execute` en el `.venv`, sin errores, y se generaron 6 figuras nuevas. Revisé en la documentación de pandas que `DataFrame.corr(method="spearman")` no necesita scipy; por eso lo puse como restricción, ya que en la EV07 tuve ese error con `Series.corr`. Acepté el subpanel balanceado de la subpregunta 1 (32 países con datos en todos los años 2012-2023), porque el panel completo pasa de 19 países en 2010 a 60 en 2023 y la suma de ventas habría subido solo por la entrada de países nuevos. En la `pivot_table` de la 5.6 detecté que el grupo de ingreso medio bajo tiene 1 solo país en 2015 y 2019, así que su variación no es comparable; lo dejé documentado en la interpretación.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), Claude Opus 5.5 |
| Técnica(s) de prompting | Refinamiento iterativo, autoverificación o crítica, contexto estructurado, delimitadores, restricciones, formato de salida |
| Objetivo del prompt | Redactar las interpretaciones del análisis bivariado con mis resultados reales e identificar sus puntos débiles (tamaño de muestra, variables de confusión, frases que suenen a causalidad) |
| Evidencia del resultado | `notebooks/analytical_report.ipynb`, celdas "Interpretación" de las secciones 5.1 a 5.9 |

```text
<contexto>
Ya ejecuté el código del análisis bivariado. Necesito reemplazar las 9 celdas "Interpretación: pendiente" (secciones 5.1 a 5.9) con interpretaciones basadas en mis resultados reales, con el mismo formato que usamos en el análisis univariado: máximo 3 oraciones, qué muestra el dato y por qué importa para la pregunta.
</contexto>

<resultados_reales>
5.1 Países con dato por año en el panel completo: 19 en 2010 hasta 60 en 2023. Subpanel balanceado: 32 países con dato en todos los años 2012-2023. Ventas de EV (suma): 117.887 en 2012; 2.911.670 en 2020; 13.385.980 en 2023. PM2.5 promedio: 17,71 µg/m³ en 2012; 15,05 en 2020; 15,37 en 2023.
5.2 Observaciones país-año: 581. Atípicos IQR: 92 (15,8 %). Límites IQR del crecimiento de ventas: -176,44 % a 348,83 %. Límites IQR del cambio de PM2.5: -3,28 a 2,84 µg/m³. Spearman con todos los datos: 0,085; sin atípicos: 0,041. Crecimiento más extremo: Singapur 2017 (33.900 %).
5.3 Diagrama de dispersión de la 5.2 con los atípicos en rojo y el eje X en escala symlog.
5.4 En 2023: ingreso medio bajo (5 países) PM2.5 mediana 32,77 µg/m³ y mediana de EV acumulados 9.960; ingreso medio alto (12 países) 22,85 µg/m³ y 37.353; ingreso alto (43 países) 10,08 µg/m³ y 88.570.
5.5 Boxplot del PM2.5 por grupo de ingreso en 2023.
5.6 Mediana del PM2.5 en 2015 / 2019 / 2023: ingreso medio bajo 51,44 / 53,60 / 32,77 (con 1 / 1 / 5 países); ingreso medio alto 24,40 / 23,96 / 22,85 (8 / 11 / 12 países); ingreso alto 12,31 / 11,05 / 10,08 (38 / 43 / 43 países).
5.7 Washington 2017-2023 (n = 7): Pearson -0,523; Spearman -0,357 entre wa_pct_ev y us_pm25.
5.8 Top 3 condados por proporción de EV: King 9,16 % (143.976 EV), San Juan 6,94 % (1.387 EV), Snohomish 5,72 % (37.803 EV). El décimo es Pierce con 3,78 %. Mediana de los 39 condados: 2,05 %. En el top 10, el porcentaje de eléctricos de batería va de 74,61 % a 84,35 %.
5.9 Spearman entre ev_sales_cum y pm25 entre los 60 países en 2023: -0,442.
</resultados_reales>

<instruccion>
Redacta las 9 interpretaciones (5.1 a 5.9).
</instruccion>

<restricciones>
- Usa SOLO las cifras de <resultados_reales>; si calculas una cifra nueva (por ejemplo, cuántas veces crecieron las ventas), muestra la operación entre paréntesis.
- No afirmes causalidad: habla de asociación.
- Coma decimal y unidades del diccionario.
- Si un resultado tiene pocos datos o puede estar afectado por la composición de los grupos, dilo.
</restricciones>

<autoverificacion>
Después de las 9 interpretaciones, revisa tus propias conclusiones y lista: (1) qué resultados son débiles por tamaño de muestra, (2) si alguna asociación podría explicarse por una tercera variable presente en mis datos, y (3) qué frase de tus interpretaciones podría malinterpretarse como causalidad.
</autoverificacion>

<formato>
Lista numerada 5.1 a 5.9 con el texto listo para pegar, empezando cada uno con "**Interpretación:**". Luego la autoverificación en una lista corta.
</formato>
```

**Verificación y ajustes:** comparé cada cifra de las 9 interpretaciones con la salida del notebook y todas coinciden. Comprobé las operaciones que hizo la IA: 13.385.980 / 117.887 = 113,5; 2,34 / 17,71 = 13,2 %; 13.385.980 / 2.911.670 = 4,6; 88.570 / 9.960 = 8,9; 9,16 / 2,05 = 4,5. La autoverificación señaló que el grupo de ingreso puede explicar parte de la correlación de −0,442 de la 5.9, porque los países de ingreso alto tienen a la vez más EV y menos PM2.5; esa variable de confusión la llevo a las limitaciones del informe. También señaló que la 5.7 (n = 7) y el grupo de ingreso medio bajo son resultados débiles por tamaño de muestra.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 6. Visualización de datos

*Usa la IA para elegir el gráfico adecuado a cada tipo de variable, generar el código con Matplotlib o Seaborn (título, ejes, unidades, leyenda) y exportar las figuras a `reports/figures/`.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, contexto estructurado, delimitadores, generación de alternativas, autoverificación o crítica, restricciones, formato de salida |
| Objetivo del prompt | Obtener una lista de chequeo para revisar mis 13 figuras contra los requisitos de la guía y elegir las 3 figuras clave para la sustentación |
| Evidencia del resultado | 13 figuras en `reports/figures/`; figuras clave: `ev_sales_pm25_trend.png`, `ev_cum_vs_pm25_2023_scatter.png` y `pm25_by_income_group_boxplot.png` |

```text
<rol>
Actúa como especialista en visualización de datos que revisa figuras para un informe analítico.
</rol>

<contexto>
Proyecto: Vehículos eléctricos y calidad del aire. Pregunta: ¿El aumento de carros eléctricos ayuda a reducir el PM2.5?
La guía exige: mínimo 5 figuras de al menos 3 tipos distintos; cada una con título, ejes con etiqueta y unidad, leyenda cuando aplique e interpretación escrita; guardadas en reports/figures/ con nombre en inglés.
En la sustentación debo mostrar 2 o 3 visualizaciones clave.
Mis 13 figuras:
1. pm25_distribution_latest_year.png: histograma del PM2.5 entre 60 países en 2023, con líneas de media y mediana
2. ev_sales_distribution_latest_year.png: histograma de ventas de EV en 2023, eje X logarítmico
3. wa_ev_share_by_year.png: barras del % de EV en Washington 2017-2025
4. us_pm25_by_year.png: líneas del PM2.5 de EE. UU. 2017-2023
5. wa_county_ev_share_boxplot.png: boxplot del % de EV en 39 condados
6. countries_by_region.png: barras horizontales de países por región
7. countries_by_income_group.png: barras de países por grupo de ingreso
8. ev_sales_pm25_trend.png: líneas con dos ejes, ventas de EV y PM2.5 promedio, 32 países 2012-2023
9. ev_growth_vs_pm25_change_scatter.png: dispersión del crecimiento de ventas vs. cambio del PM2.5, Spearman 0,085
10. pm25_by_income_group_boxplot.png: boxplot del PM2.5 por grupo de ingreso en 2023
11. wa_ev_share_vs_us_pm25.png: líneas con dos ejes, % de EV en Washington vs. PM2.5 de EE. UU., Pearson -0,523
12. top10_counties_ev_share.png: barras horizontales de los 10 condados con mayor % de EV
13. ev_cum_vs_pm25_2023_scatter.png: dispersión de ventas acumuladas (log) vs. PM2.5 en 2023 por grupo de ingreso, Spearman -0,442
</contexto>

<instruccion>
1. Dame una lista de chequeo para que YO revise visualmente cada figura contra los requisitos de la guía.
2. Propón 2 alternativas de selección de 3 figuras clave para la sustentación, explica qué historia cuenta cada selección y recomienda una.
3. Señala qué figura de las de dos ejes Y podría confundir a la audiencia y cómo explicarla.
</instruccion>

<restricciones>
- No inventes características de las figuras que no estén en la lista.
- Respuesta breve: tablas cuando sea posible.
</restricciones>
```

**Verificación y ajustes:** abrí las 13 figuras en VS Code y las revisé una por una con la lista de chequeo: todas tienen título, ejes con etiqueta y unidad, leyenda cuando aplica y su interpretación en el notebook. Confirmé que hay 13 figuras de 6 tipos distintos, más del mínimo de 5 figuras y 3 tipos. De las 2 alternativas elegí la A (figuras 8, 13 y 10), porque usa 3 tipos de gráfico y lleva a la conclusión de que el ingreso confunde la relación; descarté la B porque la figura 11 solo tiene 7 años. Preparé la explicación de los dos ejes Y de la figura 8 para la sustentación.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 7. Hallazgos, respuesta a la pregunta y recomendaciones

*Usa la IA para redactar hallazgos (qué se encontró, con qué evidencia y qué implica), responder la pregunta analítica, proponer recomendaciones y reconocer limitaciones. Dale tus resultados reales: no le pidas que invente cifras.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, contexto estructurado, delimitadores, few-shot, cadena de pensamiento (paso a paso), restricciones, formato de salida |
| Objetivo del prompt | Responder las subpreguntas y la pregunta analítica con mis resultados reales, y redactar hallazgos, recomendaciones y limitaciones |
| Evidencia del resultado | `notebooks/analytical_report.ipynb`, secciones 6.1 a 6.5; secciones 7, 8 y 9 de `reports/analytical_report.md` |

```text
<rol>
Actúa como analista de datos senior que redacta conclusiones para tomadores de decisiones de política ambiental y de movilidad.
</rol>

<contexto>
Proyecto: Vehículos eléctricos y calidad del aire. Pregunta: ¿El aumento de carros eléctricos ayuda a reducir el PM2.5? Tipo de análisis: descriptivo-diagnóstico.
Datos: panel de 60 países 2010-2023 (43 de ingreso alto, ninguno de ingreso bajo, 33 de Europa y Asia Central), Washington 2017-2025 y 39 condados de Washington.
</contexto>

<resultados_reales>
Subpregunta 1 (32 países balanceados 2012-2023): ventas de EV de 117.887 a 13.385.980 (113,5 veces); PM2.5 promedio de 17,71 a 15,37 µg/m³ (-13,2 %); entre 2020 y 2023 las ventas se multiplicaron por 4,6 y el PM2.5 pasó de 15,05 a 15,37.
Subpregunta 2 (581 observaciones país-año): Spearman entre crecimiento de ventas y cambio del PM2.5 = 0,085; sin los 92 atípicos (15,8 %) = 0,041.
Subpregunta 3 (2023): mediana del PM2.5 por ingreso: medio bajo 32,77 µg/m³ (5 países), medio alto 22,85 (12), alto 10,08 (43); mediana de EV acumulados: 9.960, 37.353 y 88.570. En ingreso alto la mediana del PM2.5 bajó de 12,31 (2015) a 10,08 (2023).
Subpregunta 4 (Washington 2017-2023, n = 7): Pearson -0,523, Spearman -0,357 entre % de EV y PM2.5 promedio de EE. UU. (dato nacional).
Subpregunta 5: King 9,16 % de EV (4,5 veces la mediana de 2,05 % de los 39 condados), San Juan 6,94 %, Snohomish 5,72 %.
Complemento (60 países, 2023): Spearman entre ventas acumuladas de EV y PM2.5 = -0,442; los países con más EV son también de ingreso alto.
</resultados_reales>

<ejemplo>
Formato de un hallazgo:
"**Hallazgo 1. [Título corto].** Qué se encontró: ... Evidencia: [cifras y sección del notebook]. Implicación: ..."
</ejemplo>

<instruccion>
Razona paso a paso y entrega, en este orden:
1. Respuesta breve a cada una de las 5 subpreguntas (1 o 2 oraciones cada una).
2. Respuesta a la pregunta analítica principal en un párrafo, citando cifras.
3. Entre 3 y 5 hallazgos clave con el formato del ejemplo.
4. Al menos 3 recomendaciones accionables, indicando de qué hallazgo sale cada una.
5. Limitaciones (cobertura, período, calidad de datos, sesgos, variables faltantes) y próximos pasos.
</instruccion>

<restricciones>
- Usa SOLO las cifras de <resultados_reales>; no inventes datos ni fuentes.
- No afirmes causalidad: con un análisis descriptivo-diagnóstico solo hay asociación.
- Las recomendaciones deben salir de los hallazgos, no de conocimiento general.
- Coma decimal y unidades del diccionario.
</restricciones>

<formato>
Markdown con encabezados numerados 6.1 a 6.5, listo para pegar en el notebook y en el informe.
</formato>
```

**Verificación y ajustes:** comparé cada cifra de las secciones 6.1 a 6.5 con las salidas del notebook (secciones 5.1 a 5.9) y todas coinciden. Comprobé que cada una de las 4 recomendaciones indica de qué hallazgo sale y que ninguna frase afirma causalidad. La respuesta a la pregunta es "no se puede afirmar", y estoy de acuerdo con ella porque la asociación entre países (−0,442) se confunde con el nivel de ingreso. Las limitaciones incluyen los sesgos que yo había detectado: el grupo de ingreso medio bajo con 1 solo país en 2015 y 2019, y el PM2.5 nacional en Washington.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 8. Informe analítico

*Usa la IA para estructurar el informe, redactar o mejorar el resumen ejecutivo, la metodología y las limitaciones, y revisar el formato APA 7.ª. Comprueba que cada referencia existe: la IA suele inventar fuentes.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, contexto estructurado, delimitadores, descomposición o encadenamiento de prompts, restricciones, autoverificación o crítica |
| Objetivo del prompt | Estructurar el informe analítico con los 10 apartados de la guía en formato APA 7.ª, reutilizando mis textos ya verificados |
| Evidencia del resultado | `reports/analytical_report.md` y `reports/analytical_report.pdf` |

```text
<rol>
Actúa como editor técnico que estructura informes analíticos en formato APA 7.ª edición.
</rol>

<contexto>
Debo entregar reports/analytical_report.md (y exportarlo a PDF con pandoc) con esta estructura obligatoria:
1. Portada: nombre del proyecto, aprendiz, ficha, código de la evidencia y fecha.
2. Resumen ejecutivo (máximo media página): la pregunta, la respuesta, los hallazgos principales y las recomendaciones.
3. Contexto y pregunta analítica: problema, propósito, subpreguntas y tipo de análisis.
4. Datos: fuentes y su confiabilidad, diccionario de datos y resumen de la preparación y limpieza.
5. Metodología: técnicas y herramientas (Pandas, Matplotlib, Seaborn, medidas estadísticas) y cómo usé la IA.
6. Resultados: análisis univariado y bivariado, con figuras numeradas, tituladas e interpretadas.
7. Respuesta a la pregunta analítica y hallazgos clave.
8. Recomendaciones.
9. Limitaciones y próximos pasos.
10. Referencias en APA 7.ª.

Datos de portada: Juan Camilo Sarrazola Agudelo, ficha 3169902, SENA CTMA, instructor Carlos Navia, evidencia GA1-220501094-01-AA1-EV09, fecha 3 de diciembre de 2026.
Ya tengo redactados y verificados: subpreguntas (docs/subpreguntas.md), diccionario de datos (docs/data_dictionary.md), las interpretaciones de las secciones 4.2 a 5.9 del notebook y las secciones 6.1 a 6.5 (respuesta, hallazgos, recomendaciones y limitaciones).
Figuras en reports/figures/ (el informe está en reports/, así que la ruta relativa es figures/<archivo>.png).
Fuentes de datos verificadas: Washington State Department of Licensing, Electric Vehicle Population Data y Electric Vehicle Population Size History By County (Data.gov, actualizados en 2026); International Energy Agency, Global EV Outlook 2025, procesado por Our World in Data; Banco Mundial, PM2.5 air pollution, mean annual exposure (micrograms per cubic meter), World Development Indicators, actualizado el 8 de octubre de 2026.
</contexto>

<instruccion>
Arma el informe completo en Markdown reutilizando mis textos ya verificados. Numera las figuras en el orden en que aparecen (Figura 1, Figura 2...) con título en cursiva y una nota de interpretación debajo. Para la sustentación las figuras clave son ev_sales_pm25_trend, ev_cum_vs_pm25_2023_scatter y pm25_by_income_group_boxplot.
</instruccion>

<restricciones>
- No inventes cifras ni referencias: usa solo mis resultados y las fuentes listadas, más las referencias de pandas (McKinney, 2010), Matplotlib (Hunter, 2007), seaborn (Waskom, 2021) y del asistente de IA.
- El resumen ejecutivo no debe pasar de media página.
- No afirmes causalidad.
</restricciones>

<autoverificacion>
Al final, haz una lista de chequeo de los 10 apartados obligatorios y de los elementos APA (citas en el texto, lista de referencias en orden alfabético, sangría francesa, cita del asistente de IA).
</autoverificacion>
```

**Verificación y ajustes:** antes del prompt verifiqué que las 4 fuentes de datos existen: busqué las URL en mi README, comprobé los nombres en las páginas de Data.gov, del Banco Mundial y de Our World in Data, y saqué la fecha de actualización del Banco Mundial (8 de octubre de 2026) del encabezado del CSV descargado. La página del Banco Mundial confirmó que la unidad del PM2.5 es µg/m³. En Our World in Data los metadatos citaban el Global EV Outlook en dos ediciones (2025 en las columnas y 2026 en el gráfico); elegí la 2025 porque es la que aparece en las columnas de datos. Las referencias de pandas, Matplotlib y seaborn tienen DOI. Para que las cifras del informe fueran idénticas a las del notebook, lo armé con un script que copia las interpretaciones directamente del notebook en lugar de reescribirlas. El script confirmó 13 figuras, 4 tablas y un resumen ejecutivo de 169 palabras. Exporté a PDF con pandoc y Edge, y revisé en el PDF la portada, las figuras, las tablas y la sangría francesa de las referencias.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 9. Versionamiento y documentación del repositorio

*Usa la IA para redactar el README (descripción, resultados, estructura e instrucciones de ejecución), revisar `requirements.txt` y `.gitignore`, o resolver dudas de Git (ramas, fusiones, etiqueta `v1.0.0`).*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 10. Sustentación

*Usa la IA para estructurar la presentación de 8 a 10 minutos, escoger las visualizaciones clave o practicar con preguntas que podría hacerte el instructor.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 11. Depuración y corrección de errores

*Registra aquí los prompts con los que resolviste errores de ejecución o resultados incorrectos. Incluye el mensaje de error y el código afectado dentro del prompt.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 12. Resumen y reflexión sobre el uso de la IA

### 12.1 Técnicas usadas por apartado

Marca con una X las técnicas que aplicaste en cada apartado.

| Apartado | Zero-shot | Few-shot | Rol | Contexto | Formato | Delimitadores | Restricciones | Paso a paso | Encadenamiento | Iterativo | Autoverificación | Alternativas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. Planteamiento | | | | | | | | | | | | |
| 2. Diccionario de datos | | | | | | | | | | | | |
| 3. Carga y validación | | | | | | | | | | | | |
| 4. Análisis univariado | | | | | | | | | | | | |
| 5. Análisis bivariado | | | | | | | | | | | | |
| 6. Visualización | | | | | | | | | | | | |
| 7. Hallazgos | | | | | | | | | | | | |
| 8. Informe | | | | | | | | | | | | |
| 9. Repositorio | | | | | | | | | | | | |
| 10. Sustentación | | | | | | | | | | | | |
| 11. Depuración | | | | | | | | | | | | |

### 12.2 Errores de la IA que detectaste

| Apartado | Qué respondió mal la IA | Cómo lo detectaste | Cómo lo corregiste |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

### 12.3 Reflexión final

Responde en un párrafo cada pregunta:

1. ¿En qué apartados te ayudó más la IA y por qué?
2. ¿Qué técnica de prompting te dio mejores resultados? Da un ejemplo de cómo cambió la respuesta al aplicarla.
3. ¿Qué decisiones del proyecto tomaste tú y no la IA?
4. ¿Qué aprendiste sobre la forma de pedirle cosas a un asistente de IA?

### 12.4 Conversaciones completas (opcional)

| Apartado | Enlace o archivo |
|---|---|
| | |

### 12.5 Declaración de uso responsable

Declaro que los prompts registrados en esta bitácora son los que usé realmente. Verifiqué el código, las cifras y las referencias generadas con IA, y puedo explicar cada parte del proyecto durante la sustentación.

**Nombre del aprendiz:** ______________________ **Fecha:** ______________

> En la lista de referencias del informe, cita el asistente de IA en formato APA 7.ª. Por ejemplo:
> OpenAI. (2025). *ChatGPT* (versión del 15 de octubre) [Modelo de lenguaje de gran tamaño]. https://chat.openai.com
