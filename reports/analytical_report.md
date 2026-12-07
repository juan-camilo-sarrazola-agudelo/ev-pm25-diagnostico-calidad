# Vehículos eléctricos y calidad del aire: ¿el aumento de carros eléctricos ayuda a reducir el PM2.5?

**Informe analítico**

| | |
|---|---|
| **Aprendiz** | Juan Camilo Sarrazola Agudelo |
| **Ficha** | 3169901 |
| **Centro** | SENA, Centro de Tecnología de la Manufactura Avanzada (CTMA) |
| **Instructor** | Carlos Navia |
| **Evidencia** | GA1-220501094-01-AA1-EV09 |
| **Fecha** | 3 de diciembre de 2026 |

<div style="page-break-after: always;"></div>

## 1. Resumen ejecutivo

Este informe analiza si el aumento de los vehículos eléctricos (EV) se asocia con una reducción del material particulado fino PM2.5, con datos de 60 países (2010-2023), del estado de Washington (2017-2025) y de sus 39 condados.

**Respuesta:** con estos datos no se puede afirmar que el aumento de los EV reduzca el PM2.5. Entre 2012 y 2023, en 32 países, las ventas de EV se multiplicaron por 113,5 y el PM2.5 promedio bajó un 13,2 %; en 2023, los países con más EV acumulados tienden a tener menos PM2.5 (Spearman −0,442). Sin embargo, de un año a otro no hay asociación (Spearman 0,085), y los países con más EV son también los de mayor ingreso, que tienen menos PM2.5 (mediana de 10,08 frente a 32,77 µg/m³ en ingreso medio bajo).

**Recomendaciones:** comparar países del mismo grupo de ingreso al evaluar políticas de EV, hacer el seguimiento con la adopción acumulada y en periodos de varios años, y medir el PM2.5 a nivel local donde la adopción es mayor.

## 2. Contexto y pregunta analítica

**Problema.** Los vehículos eléctricos se promueven como una alternativa para mejorar la calidad del aire, porque no emiten gases por el tubo de escape. Sin embargo, el PM2.5 tiene muchas fuentes, y no es evidente que un mayor número de EV se refleje en menos contaminación.

**Propósito.** Describir, con datos públicos, si el crecimiento de los vehículos eléctricos se asocia con menores niveles de PM2.5, para orientar a quienes evalúan políticas de movilidad y calidad del aire.

**Pregunta analítica:** ¿El aumento de carros eléctricos ayuda a reducir el PM2.5?

**Tipo de análisis:** diagnóstico. Busca explicar por qué varía el PM2.5 entre países y en el tiempo, explorando su asociación con la adopción de vehículos eléctricos y con otros factores, como el nivel de ingreso, sin establecer causalidad.

**Subpreguntas:**

| # | Subpregunta | Dataset | Columnas | Operación de Pandas | Gráfico |
|---|---|---|---|---|---|
| 1 | ¿Cómo han evolucionado en el tiempo las ventas de EV y el nivel promedio de PM2.5 a nivel mundial? | country_year_ev_pm25.csv | year, ev_sales, pm25 | groupby("year").agg() | Líneas con dos ejes Y |
| 2 | ¿Existe asociación entre el crecimiento de las ventas de EV y el cambio anual del PM2.5 en los países? | country_year_ev_pm25.csv | ev_sales_growth_pct, pm25_change | corr(method="spearman") | Dispersión |
| 3 | ¿Cómo varían el PM2.5 y la adopción acumulada de EV según el grupo de ingreso? | country_year_ev_pm25.csv | income_group, ev_sales_cum, pm25 | groupby("income_group").agg() | Boxplot |
| 4 | En Washington, ¿la participación de EV aumentó al mismo tiempo que disminuyó el PM2.5 de EE. UU.? | wa_year_ev_us_pm25.csv | year, wa_pct_ev, us_pm25 | corr() | Líneas con dos ejes Y |
| 5 | ¿Qué condados de Washington concentran la mayor proporción de EV? | wa_county_ev_profile.csv | county, history_pct_ev, registered_evs, bev_share_pct | sort_values().head(10) | Barras horizontales |

## 3. Datos

### 3.1 Fuentes y confiabilidad

| Dataset | Fuente | Confiabilidad |
|---|---|---|
| Registro de vehículos eléctricos de Washington | Washington State Department of Licensing (2026a), publicado en Data.gov | Fuente oficial del gobierno estatal, actualizada en 2026 |
| Historial de vehículos por condado | Washington State Department of Licensing (2026b), publicado en Data.gov | Fuente oficial del gobierno estatal, con historial mensual |
| Ventas de autos eléctricos por país | International Energy Agency [IEA] (2025), procesado por Our World in Data | Organismo internacional de energía; datos con licencia CC BY |
| PM2.5 medio anual por país | Banco Mundial (2026), World Development Indicators | Base estadística oficial del Banco Mundial, actualizada el 8 de octubre de 2026, con licencia CC BY 4.0 |

### 3.2 Preparación y limpieza

Los datos crudos (`data/raw/`) se diagnosticaron en la evidencia EV05 (`reports/data_quality.md`) y se prepararon en la actividad anterior (`notebooks/data_preparation.ipynb`). El resultado son los datasets procesados de `data/processed/`:

- `country_year_ev_pm25.csv`: une las ventas de EV y el PM2.5 por país y año (60 países, 2010-2023, 641 filas).
- `wa_year_ev_us_pm25.csv`: totales anuales de Washington con el PM2.5 promedio de EE. UU. (2017-2025, 9 filas).
- `wa_county_ev_profile.csv`: perfil de los 39 condados, que combina el registro agregado con el último mes del historial (39 de 39 condados emparejados, con una diferencia total del 2,7 % entre fuentes).

Los tres datasets no tienen filas duplicadas. Los únicos nulos son estructurales: el primer año de cada país en las variables de cambio anual, y los años 2024 y 2025 en el PM2.5 de EE. UU. No se imputaron.

### 3.3 Diccionario de datos

#### 1. country_year_ev_pm25.csv (641 filas × 10 columnas)

| Variable | Descripción | Tipo en Pandas | Tipo de variable estadística | Unidad |
|---|---|---|---|---|
| country | Nombre del país | str | nominal | — |
| iso3 | Código ISO de 3 letras del país | str | nominal | — |
| region | Región geográfica a la que pertenece el país | str | nominal | — |
| income_group | Grupo de ingreso del país (bajo, medio bajo, medio alto, alto) | str | ordinal | — |
| year | Año de la observación | int64 | discreta | año |
| ev_sales | Vehículos eléctricos vendidos en el año | int64 | discreta | vehículos |
| ev_sales_cum | Ventas acumuladas de vehículos eléctricos hasta ese año | int64 | discreta | vehículos |
| ev_sales_growth_pct | Variación porcentual de las ventas de EV frente al año anterior | float64 | continua | % |
| pm25 | Concentración media anual de material particulado fino PM2.5 | float64 | continua | µg/m³ |
| pm25_change | Diferencia del PM2.5 frente al año anterior | float64 | continua | µg/m³ |

#### 2. wa_year_ev_us_pm25.csv (9 filas × 8 columnas)

| Variable | Descripción | Tipo en Pandas | Tipo de variable estadística | Unidad |
|---|---|---|---|---|
| year | Año de la observación | int64 | discreta | año |
| bev | Vehículos eléctricos de batería registrados en Washington | int64 | discreta | vehículos |
| phev | Vehículos híbridos enchufables registrados en Washington | int64 | discreta | vehículos |
| wa_ev_total | Total de vehículos eléctricos en Washington (bev + phev) | int64 | discreta | vehículos |
| wa_total_vehicles | Total de vehículos registrados en Washington | int64 | discreta | vehículos |
| wa_pct_ev | Porcentaje de vehículos eléctricos sobre el total del parque | float64 | continua | % |
| pct_bev_of_ev | Porcentaje de vehículos de batería dentro del total de eléctricos | float64 | continua | % |
| us_pm25 | Concentración media anual de PM2.5 en Estados Unidos (promedio nacional) | float64 | continua | µg/m³ |

#### 3. wa_county_ev_profile.csv (39 filas × 10 columnas)

| Variable | Descripción | Tipo en Pandas | Tipo de variable estadística | Unidad |
|---|---|---|---|---|
| county | Condado de Washington | str | nominal | — |
| registered_evs | Vehículos eléctricos registrados en el condado (registro actual) | int64 | discreta | vehículos |
| bev_share_pct | Porcentaje de vehículos de batería entre los eléctricos del condado | float64 | continua | % |
| avg_range_miles | Autonomía eléctrica promedio de los vehículos del condado | float64 | continua | millas |
| avg_model_year | Año de modelo promedio de los vehículos eléctricos del condado | float64 | continua | año |
| cities | Número de ciudades del condado con vehículos eléctricos registrados | int64 | discreta | ciudades |
| history_ev_total | Vehículos eléctricos del condado según el historial mensual | int64 | discreta | vehículos |
| history_total_vehicles | Total de vehículos del condado según el historial mensual | int64 | discreta | vehículos |
| history_pct_ev | Porcentaje de vehículos eléctricos sobre el total del condado (historial) | float64 | continua | % |
| diff_vs_history_pct | Diferencia porcentual entre registered_evs y history_ev_total | float64 | continua | % |

#### Valores nulos y decisión

| Dataset | Columna | Nulos | Causa | Decisión |
|---|---|---|---|---|
| country_year_ev_pm25 | ev_sales_growth_pct, pm25_change | 60 | Primer año de cada uno de los 60 países (panel 2010–2023): no hay año anterior para comparar | No imputar; excluir con dropna() en los cálculos |
| wa_year_ev_us_pm25 | us_pm25 | 2 | Años 2024 y 2025 sin dato publicado de PM2.5 | No imputar; correlación con los 7 años completos (limitación) |
| wa_county_ev_profile | — | 0 | — | — |

Duplicados: 0 en los tres datasets.

## 4. Metodología

**Herramientas:** Python 3.14.3 con pandas 3.1.0 (McKinney, 2010), Matplotlib 3.11.2 (Hunter, 2007) y seaborn 0.13.2 (Waskom, 2021), en Jupyter Notebook (`notebooks/analytical_report.ipynb`), con rutas relativas y un entorno virtual reproducible (`requirements.txt`).

**Técnicas:**

- **Análisis univariado:** media, mediana, desviación estándar, rango y cuartiles para las variables cuantitativas, y frecuencias absolutas y relativas (`value_counts`) para las cualitativas. Para comparar países se usó el año más reciente (2023), de modo que cada país cuenta una sola vez.
- **Análisis bivariado:** `groupby`, `agg` y `pivot_table` por año y grupo de ingreso; correlaciones de Spearman (robusta ante sesgo y atípicos) y de Pearson; detección de atípicos con el método IQR (1,5 veces el rango intercuartílico).
- **Subpanel balanceado:** para la evolución temporal se usaron solo los 32 países con dato en todos los años 2012-2023, para que la tendencia no cambiara por la entrada de países nuevos al panel.

**Uso de inteligencia artificial:** se usó el asistente Claude, modelo Opus 5.5 (Anthropic, 2026), en todos los apartados del proyecto: formular las subpreguntas, construir el diccionario, generar el código de carga, análisis y gráficas, redactar las interpretaciones, los hallazgos y este informe. Se aplicaron 12 técnicas de prompting (rol, contexto estructurado, delimitadores, restricciones, formato de salida, few-shot, cadena de pensamiento, encadenamiento de prompts, refinamiento iterativo, autoverificación, generación de alternativas y zero-shot en la práctica inicial). Cada respuesta se verificó ejecutando el código, contrastando cada cifra con las salidas del notebook y comprobando que las fuentes existen. El registro completo está en la bitácora `prompts.md`.

## 5. Resultados

### 5.1 Análisis univariado

**Tabla 1**

*Medidas de tendencia central y dispersión de las variables clave*

| Variable (alcance) | Unidad | n | Media | Mediana | Desv. est. | Mín. | Q1 | Q3 | Máx. |
|---|---|---|---|---|---|---|---|---|---|
| pm25 (países, 2023) | µg/m³ | 60 | 16,57 | 13,72 | 11,48 | 4,57 | 8,55 | 21,11 | 57,19 |
| ev_sales (países, 2023) | vehículos | 60 | 227.786,37 | 17.080 | 1.067.547,29 | 100 | 5.290 | 91.250 | 8.200.000 |
| wa_pct_ev (Washington, 2017-2025) | % | 9 | 2,35 | 1,75 | 1,69 | 0,60 | 1,09 | 3,37 | 5,38 |
| us_pm25 (EE. UU., 2017-2023) | µg/m³ | 7 | 7,58 | 7,69 | 0,41 | 6,97 | 7,35 | 7,75 | 8,23 |
| history_pct_ev (39 condados) | % | 39 | 2,59 | 2,05 | 1,87 | 0,36 | 1,29 | 3,32 | 9,16 |

*Nota.* En 2023 los 60 países tienen un PM2.5 medio de 16,57 µg/m³ y una mediana de 13,72 µg/m³, mientras que las ventas de vehículos eléctricos tienen una media de 227.786 vehículos frente a una mediana de solo 17.080. En las dos variables la media supera a la mediana, lo que indica distribuciones sesgadas hacia valores altos, mucho más marcadas en las ventas (desviación estándar de 1.067.547 vehículos). Esto importa para la pregunta porque, con sesgos tan fuertes, la mediana describe mejor al país típico y las correlaciones deberán calcularse con un método robusto como Spearman.

**Figura 1**

*Distribución del PM2.5 medio anual entre países (2023)*

![Figura 1. Distribución del PM2.5 entre países](figures/pm25_distribution_latest_year.png)

*Nota.* El PM2.5 de 2023 va de 4,57 a 57,19 µg/m³ (rango de 52,62 µg/m³) y la mitad central de los países está entre 8,55 y 21,11 µg/m³. Como la media (16,57) es mayor que la mediana (13,72), la distribución se alarga a la derecha: hay pocos países con contaminación muy alta. Esto importa para la pregunta porque las diferencias de PM2.5 entre países son grandes, y habrá que comprobar si esas diferencias se asocian con la adopción de vehículos eléctricos o con otros factores, como la región. Datos de Banco Mundial (2026).

**Figura 2**

*Distribución de las ventas anuales de vehículos eléctricos entre países (2023, escala logarítmica)*

![Figura 2. Distribución de las ventas de EV](figures/ev_sales_distribution_latest_year.png)

*Nota.* Las ventas de 2023 van de 100 a 8.200.000 vehículos, y la media (227.786) es más de 13 veces la mediana (17.080). Por eso se usó la escala logarítmica, que deja ver la forma de la distribución; ningún país tuvo ventas iguales a cero. Esto importa para la pregunta porque unos pocos mercados concentran la mayor parte de las ventas, y esos países pueden dominar cualquier comparación con el PM2.5 si no se usan medidas robustas. Datos de IEA (2025).

**Figura 3**

*Participación de vehículos eléctricos en el parque automotor de Washington (2017-2025)*

![Figura 3. Participación de EV en Washington](figures/wa_ev_share_by_year.png)

*Nota.* Entre 2017 y 2025 la participación de los vehículos eléctricos en el parque automotor de Washington osciló entre un mínimo de 0,60 % y un máximo de 5,38 %, con una media de 2,35 % y una mediana de 1,75 %. Aunque sigue siendo una fracción pequeña del total de vehículos, su variación en el periodo es amplia (rango de 4,77 puntos porcentuales). Esto importa para la pregunta porque permite comparar en la subpregunta 4 la evolución de la adopción con la del PM2.5. Datos de Washington State Department of Licensing (2026b).

**Figura 4**

*PM2.5 medio anual en Estados Unidos (2017-2023)*

![Figura 4. PM2.5 de EE. UU.](figures/us_pm25_by_year.png)

*Nota.* Entre 2017 y 2023 el PM2.5 promedio de EE. UU. se mantuvo estable, con una media de 7,58 µg/m³ y un rango de solo 1,26 µg/m³ (mínimo 6,97 y máximo 8,23). Esto importa para la pregunta porque, si el PM2.5 casi no cambia mientras los vehículos eléctricos crecen, cualquier asociación será débil y habrá que interpretarla con cuidado. Datos de Banco Mundial (2026).

**Figura 5**

*Proporción de vehículos eléctricos en los 39 condados de Washington*

![Figura 5. Proporción de EV por condado](figures/wa_county_ev_share_boxplot.png)

*Nota.* En los 39 condados de Washington la proporción de vehículos eléctricos tiene una mediana de 2,05 % y la mitad central está entre 1,29 % y 3,32 %. El máximo, 9,16 %, queda muy por encima del tercer cuartil, lo que señala al menos un condado atípico con una adopción muy superior al resto. Esto importa para la pregunta porque la adopción no es uniforme dentro del mismo estado, y los promedios estatales pueden ocultar estas diferencias. Datos de Washington State Department of Licensing (2026a, 2026b).

**Tabla 2**

*Países del panel por región y por grupo de ingreso*

| Región | Países | % |
|---|---|---|
| Europe & Central Asia | 33 | 55,0 |
| East Asia & Pacific | 13 | 21,7 |
| Latin America & Caribbean | 5 | 8,3 |
| Middle East & North Africa | 3 | 5,0 |
| North America | 2 | 3,3 |
| South Asia | 2 | 3,3 |
| Sub-Saharan Africa | 2 | 3,3 |

| Grupo de ingreso | Países | % |
|---|---|---|
| Lower middle income | 5 | 8,3 |
| Upper middle income | 12 | 20,0 |
| High income | 43 | 71,7 |

*Nota.* El panel está concentrado en Europa y Asia Central (33 países, 55,0 %) y en Asia Oriental y el Pacífico (13 países, 21,7 %), mientras que África Subsahariana, Asia Meridional y Norteamérica tienen solo 2 países cada una (3,3 %). Por ingreso, 43 países (71,7 %) son de ingreso alto y no hay ningún país de ingreso bajo. Esto importa para la pregunta porque las conclusiones describen sobre todo a países ricos y europeos, y no se pueden generalizar a todo el mundo.

**Figura 6**

*Países del panel por región*

![Figura 6. Países por región](figures/countries_by_region.png)

*Nota.* La gráfica confirma que Europa y Asia Central aportan más de la mitad de los países del panel (33 de 60), seguida de Asia Oriental y el Pacífico (13). Las otras cinco regiones suman solo 14 países, con entre 2 y 5 cada una. Esto importa para la pregunta porque cualquier patrón mundial entre vehículos eléctricos y PM2.5 estará fuertemente influido por los países europeos.

**Figura 7**

*Países del panel por grupo de ingreso*

![Figura 7. Países por grupo de ingreso](figures/countries_by_income_group.png)

*Nota.* La distribución por ingreso está muy desbalanceada: 43 países de ingreso alto (71,7 %), 12 de ingreso medio alto (20,0 %), 5 de ingreso medio bajo (8,3 %) y ninguno de ingreso bajo. Esto importa para la pregunta porque la comparación por grupo de ingreso de la subpregunta 3 tendrá grupos de tamaño muy distinto, y el grupo de ingreso medio bajo, con solo 5 países, debe interpretarse con precaución.

### 5.2 Análisis bivariado y por segmentos

**Figura 8**

*Ventas de vehículos eléctricos y PM2.5 promedio en 32 países (2012-2023)*

![Figura 8. Ventas de EV y PM2.5 en el tiempo](figures/ev_sales_pm25_trend.png)

*Nota.* En los 32 países con datos completos entre 2012 y 2023, las ventas anuales de vehículos eléctricos pasaron de 117.887 a 13.385.980 vehículos, unas 113,5 veces más (13.385.980 / 117.887), mientras que el PM2.5 promedio bajó de 17,71 a 15,37 µg/m³, una reducción de 2,34 µg/m³ o 13,2 % (2,34 / 17,71). Ambas tendencias van en la dirección que plantea la pregunta, pero con ritmos muy distintos: entre 2020 y 2023 las ventas se multiplicaron por 4,6 (13.385.980 / 2.911.670) y el PM2.5 subió ligeramente, de 15,05 a 15,37 µg/m³. Esto importa porque coincidir en el tiempo no demuestra una relación: el PM2.5 depende de muchas otras fuentes de emisión. Cada línea se lee en su propio eje: las ventas a la izquierda y el PM2.5 a la derecha. Datos de IEA (2025) y Banco Mundial (2026).

**Asociación entre el crecimiento de las ventas y el cambio del PM2.5.** En 581 observaciones país-año, la correlación de Spearman entre el crecimiento de las ventas de EV y el cambio anual del PM2.5 es prácticamente nula (0,085), y baja aún más, a 0,041, al quitar los 92 valores atípicos (15,8 %). Los atípicos, como Singapur en 2017 con un crecimiento de 33.900 %, corresponden a mercados que empiezan desde ventas muy pequeñas, por eso sus porcentajes son enormes. Esto importa para la pregunta porque, de un año a otro, un mayor crecimiento de las ventas de EV no se asocia con una mayor reducción del PM2.5 en el mismo país.

**Figura 9**

*Crecimiento anual de las ventas de EV frente al cambio anual del PM2.5 (país-año)*

![Figura 9. Crecimiento de ventas vs. cambio del PM2.5](figures/ev_growth_vs_pm25_change_scatter.png)

*Nota.* El diagrama de dispersión confirma visualmente la correlación casi nula de la 5.2: los puntos no forman ninguna tendencia y la mayoría de los cambios de PM2.5 se concentran cerca de cero (entre −3,28 y 2,84 µg/m³), tanto en los países con crecimiento bajo como en los de crecimiento alto. Los atípicos en rojo están en los extremos del eje X, pero no cambian ese patrón. Esto importa porque muestra que el efecto, si existe, no se ve en el corto plazo de un año.

**Tabla 3**

*PM2.5 y adopción acumulada de vehículos eléctricos por grupo de ingreso (2023)*

| Grupo de ingreso | Países | PM2.5 media (µg/m³) | PM2.5 mediana (µg/m³) | EV acumulados, mediana (vehículos) |
|---|---|---|---|---|
| Lower middle income | 5 | 37,09 | 32,77 | 9.960 |
| Upper middle income | 12 | 22,86 | 22,85 | 37.353 |
| High income | 43 | 12,43 | 10,08 | 88.570 |

*Nota.* En 2023 existe un gradiente claro por ingreso: los países de ingreso alto tienen la menor mediana de PM2.5 (10,08 µg/m³) y la mayor mediana de EV acumulados (88.570), unas 8,9 veces la del grupo de ingreso medio bajo (88.570 / 9.960), que tiene 32,77 µg/m³. El ingreso medio alto queda en el medio en las dos variables (22,85 µg/m³ y 37.353 EV). Esto importa para la pregunta porque el ingreso se asocia a la vez con más adopción de EV y con menos PM2.5, y por eso puede explicar parte de la relación entre ambas.

**Figura 10**

*PM2.5 medio anual por grupo de ingreso (2023)*

![Figura 10. PM2.5 por grupo de ingreso](figures/pm25_by_income_group_boxplot.png)

*Nota.* El boxplot muestra que la distribución del PM2.5 se desplaza hacia valores menores a medida que aumenta el ingreso, con medianas de 32,77, 22,85 y 10,08 µg/m³. El grupo de ingreso medio bajo tiene solo 5 países, así que su caja es poco representativa. Esto importa porque confirma que las diferencias de PM2.5 entre países siguen el nivel de ingreso, un factor que debe controlarse antes de atribuir algo a los vehículos eléctricos.

**Tabla 4**

*Mediana del PM2.5 (µg/m³) por grupo de ingreso en 2015, 2019 y 2023 (número de países entre paréntesis)*

| Grupo de ingreso | 2015 | 2019 | 2023 |
|---|---|---|---|
| Lower middle income | 51,44 (1) | 53,60 (1) | 32,77 (5) |
| Upper middle income | 24,40 (8) | 23,96 (11) | 22,85 (12) |
| High income | 12,31 (38) | 11,05 (43) | 10,08 (43) |

*Nota.* En los grupos de ingreso alto y medio alto la mediana del PM2.5 bajó de forma gradual entre 2015 y 2023 (de 12,31 a 10,08 µg/m³ y de 24,40 a 22,85 µg/m³), con una cantidad de países bastante estable. En cambio, la caída del grupo de ingreso medio bajo (de 53,60 en 2019 a 32,77 µg/m³ en 2023) no es comparable, porque en 2015 y 2019 ese grupo tiene un solo país y en 2023 tiene cinco: el cambio se debe a la composición del grupo. Esto importa porque evita sacar una conclusión falsa a partir de grupos que cambian de tamaño.

**Figura 11**

*Participación de EV en Washington y PM2.5 promedio de EE. UU. (2017-2023)*

![Figura 11. EV en Washington vs. PM2.5 de EE. UU.](figures/wa_ev_share_vs_us_pm25.png)

*Nota.* En Washington, entre 2017 y 2023, la participación de los EV y el PM2.5 promedio de EE. UU. muestran una asociación negativa moderada según Pearson (−0,523) y más débil según Spearman (−0,357). Con solo 7 años de datos, estas correlaciones son muy inestables, y además el PM2.5 es el promedio nacional, no el de Washington. Esto importa porque el resultado va en la dirección esperada, pero no es evidencia sólida para responder la pregunta.

**Figura 12**

*Los 10 condados de Washington con mayor proporción de vehículos eléctricos*

![Figura 12. Top 10 de condados](figures/top10_counties_ev_share.png)

*Nota.* King es el condado con mayor proporción de vehículos eléctricos (9,16 %, con 143.976 EV), unas 4,5 veces la mediana de los 39 condados (9,16 / 2,05), seguido de San Juan (6,94 %) y Snohomish (5,72 %). En los 10 primeros, entre el 74,61 % y el 84,35 % de los EV son de batería. Esto importa porque la adopción se concentra en pocos condados, y cualquier análisis de calidad del aire a nivel local debería mirar esos condados por separado.

**Figura 13**

*Ventas acumuladas de vehículos eléctricos frente al PM2.5 entre países (2023)*

![Figura 13. EV acumulados vs. PM2.5](figures/ev_cum_vs_pm25_2023_scatter.png)

*Nota.* Entre los 60 países en 2023, la correlación de Spearman entre las ventas acumuladas de EV y el PM2.5 es negativa y moderada (−0,442): los países con más EV acumulados tienden a tener menos PM2.5. Sin embargo, como se vio en la 5.4, esos países suelen ser también de ingreso alto, y el ingreso se asocia por sí solo con menos PM2.5. Esto importa porque la asociación existe, pero no permite separar el aporte de los EV del nivel de desarrollo del país.

## 6. Respuesta a la pregunta analítica y hallazgos clave

### 6.1 Respuesta a las subpreguntas

1. **Evolución en el tiempo:** en los 32 países con datos completos, las ventas de EV pasaron de 117.887 a 13.385.980 (113,5 veces más) y el PM2.5 promedio bajó de 17,71 a 15,37 µg/m³ (−13,2 %). Las tendencias coinciden en dirección, pero entre 2020 y 2023 las ventas se multiplicaron por 4,6 y el PM2.5 no bajó (pasó de 15,05 a 15,37 µg/m³).
2. **Crecimiento de ventas vs. cambio del PM2.5:** no hay asociación. La correlación de Spearman es de 0,085 con todos los datos y de 0,041 sin los 92 atípicos.
3. **Grupo de ingreso:** hay un gradiente claro. A mayor ingreso, menor mediana de PM2.5 (32,77, 22,85 y 10,08 µg/m³) y mayor mediana de EV acumulados (9.960, 37.353 y 88.570).
4. **Washington:** hay una asociación negativa moderada (Pearson −0,523; Spearman −0,357), pero con solo 7 años y un PM2.5 nacional es evidencia débil.
5. **Condados:** la adopción se concentra en King (9,16 %, 4,5 veces la mediana de 2,05 %), San Juan (6,94 %) y Snohomish (5,72 %).

### 6.2 Respuesta a la pregunta analítica

Con estos datos **no se puede afirmar que el aumento de los vehículos eléctricos reduzca el PM2.5**, aunque sí hay señales de asociación. Entre 2012 y 2023, en 32 países, las ventas de EV se multiplicaron por 113,5 mientras el PM2.5 promedio bajó un 13,2 % (de 17,71 a 15,37 µg/m³), y en 2023 los países con más EV acumulados tienden a tener menos PM2.5 (Spearman −0,442). Sin embargo, de un año a otro el crecimiento de las ventas no se asocia con el cambio del PM2.5 (Spearman 0,085), y los países con más EV son también los de mayor ingreso, que tienen menos PM2.5 (mediana de 10,08 µg/m³ frente a 32,77 en ingreso medio bajo). Por eso, la asociación observada no puede separarse del nivel de desarrollo de los países: los datos muestran una relación débil a moderada, no un efecto demostrado.

### 6.3 Hallazgos clave

**Hallazgo 1. Las tendencias coinciden, pero a ritmos muy distintos.** Qué se encontró: las ventas de EV crecieron mucho más rápido de lo que bajó el PM2.5, y desde 2020 el PM2.5 dejó de bajar. Evidencia: ventas 113,5 veces más y PM2.5 −13,2 % entre 2012 y 2023; entre 2020 y 2023 las ventas se multiplicaron por 4,6 y el PM2.5 pasó de 15,05 a 15,37 µg/m³ (sección 5.1). Implicación: el crecimiento de los EV no basta, por sí solo, para explicar la evolución del PM2.5.

**Hallazgo 2. No hay asociación de corto plazo.** Qué se encontró: los países donde más crecieron las ventas de EV en un año no redujeron más su PM2.5 ese mismo año. Evidencia: Spearman 0,085 en 581 observaciones país-año, y 0,041 sin los 92 atípicos (secciones 5.2 y 5.3). Implicación: si los EV influyen en el PM2.5, su efecto no se observa en el plazo de un año.

**Hallazgo 3. El ingreso se asocia con ambas variables.** Qué se encontró: los países de ingreso alto tienen más EV acumulados y menos PM2.5. Evidencia: mediana de EV acumulados de 88.570 en ingreso alto frente a 9.960 en ingreso medio bajo, y medianas de PM2.5 de 10,08 frente a 32,77 µg/m³ (secciones 5.4 y 5.5); Spearman de −0,442 entre EV acumulados y PM2.5 (sección 5.9). Implicación: el ingreso es una posible variable de confusión, y la asociación entre EV y PM2.5 no puede atribuirse solo a los vehículos.

**Hallazgo 4. La adopción se concentra en pocos territorios.** Qué se encontró: dentro de Washington, unos pocos condados concentran la mayor proporción de EV. Evidencia: King tiene 9,16 % de EV, 4,5 veces la mediana de 2,05 % de los 39 condados, seguido de San Juan (6,94 %) y Snohomish (5,72 %) (sección 5.8). Implicación: los promedios nacionales o estatales ocultan diferencias locales donde un posible efecto sería más visible.

## 7. Recomendaciones

1. **Comparar países del mismo grupo de ingreso al evaluar políticas de EV** (sale del hallazgo 3). Antes de atribuir una mejora del PM2.5 a los vehículos eléctricos, comparar países con un nivel de ingreso similar, para no confundir el efecto de los EV con el del desarrollo económico.
2. **No usar el crecimiento anual de las ventas de EV como indicador de mejora de la calidad del aire** (sale de los hallazgos 1 y 2). Hacer el seguimiento con la participación acumulada de EV y en periodos de varios años, y acompañar la promoción de EV con acciones sobre otras fuentes de PM2.5.
3. **Medir el PM2.5 a nivel local donde la adopción es mayor** (sale del hallazgo 4). Priorizar la evaluación de la calidad del aire en condados como King, San Juan y Snohomish, para comparar con condados de baja adopción y no depender del promedio nacional.
4. **Usar el indicador de adopción acumulada y no el de crecimiento** (sale de los hallazgos 2 y 3). La asociación aparece con las ventas acumuladas (−0,442) y no con el crecimiento anual (0,085); los análisis futuros deben partir del stock de EV en circulación.

## 8. Limitaciones y próximos pasos

**Limitaciones:**
- **Cobertura:** 60 países, de los cuales 43 son de ingreso alto (71,7 %), ninguno de ingreso bajo y 33 de Europa y Asia Central (55,0 %). Las conclusiones no se pueden generalizar a todo el mundo.
- **Período:** el panel no está balanceado (de 19 países en 2010 a 60 en 2023); la evolución temporal usa solo 32 países. En Washington hay solo 7 años con PM2.5 (2017-2023).
- **Calidad de los datos:** el PM2.5 de la subpregunta 4 es el promedio nacional de EE. UU., no el de Washington, y faltan 2024 y 2025.
- **Sesgos de composición:** el grupo de ingreso medio bajo tiene 1 país en 2015 y 2019, y 5 en 2023, por lo que su evolución no es comparable.
- **Variables faltantes:** no hay datos de otras fuentes de PM2.5 (industria, generación eléctrica, quemas, clima) ni del parque automotor total por país.
- **Método:** el análisis es diagnóstico; las correlaciones muestran asociación, no causalidad.

**Próximos pasos:**
1. Agregar variables de control, como el ingreso per cápita y la fuente de generación eléctrica, y estimar un modelo de regresión.
2. Obtener PM2.5 por condado o por estación de monitoreo, para el análisis local de Washington.
3. Incluir países de ingreso bajo y de otras regiones para mejorar la cobertura.
4. Actualizar el análisis cuando se publiquen los datos de PM2.5 de 2024 y 2025.

## 9. Referencias

<div class="referencias">

Anthropic. (2026). *Claude* (versión Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai

Banco Mundial. (2026). *PM2.5 air pollution, mean annual exposure (micrograms per cubic meter)* (Indicador EN.ATM.PM25.MC.M3) [Conjunto de datos]. World Development Indicators. https://data.worldbank.org/indicator/EN.ATM.PM25.MC.M3

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90-95. https://doi.org/10.1109/MCSE.2007.55

International Energy Agency. (2025). *Global EV Outlook 2025* [Conjunto de datos: Number of new electric cars sold, procesado por Our World in Data]. Our World in Data. https://ourworldindata.org/grapher/electric-car-sales

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt y J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56-61). https://doi.org/10.25080/Majora-92bf1922-00a

Washington State Department of Licensing. (2026a). *Electric Vehicle Population Data* [Conjunto de datos]. Data.gov. https://catalog.data.gov/dataset/electric-vehicle-population-data

Washington State Department of Licensing. (2026b). *Electric Vehicle Population Size History By County* [Conjunto de datos]. Data.gov. https://catalog.data.gov/dataset/electric-vehicle-population-size-history-by-county

Waskom, M. L. (2021). seaborn: Statistical data visualization. *Journal of Open Source Software, 6*(60), 3021. https://doi.org/10.21105/joss.03021

</div>
