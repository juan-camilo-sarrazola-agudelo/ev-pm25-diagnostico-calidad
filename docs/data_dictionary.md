# Diccionario de datos

Generado con apoyo de IA (Claude Opus 5.5) a partir de la salida real de `df.dtypes` y `df.isna().sum()` (Pandas 3.1). Revisado por el aprendiz.

## 1. country_year_ev_pm25.csv (641 filas × 10 columnas)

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

## 2. wa_year_ev_us_pm25.csv (9 filas × 8 columnas)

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

## 3. wa_county_ev_profile.csv (39 filas × 10 columnas)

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

## Valores nulos y decisión

| Dataset | Columna | Nulos | Causa | Decisión |
|---|---|---|---|---|
| country_year_ev_pm25 | ev_sales_growth_pct, pm25_change | 60 | Primer año de cada uno de los 60 países (panel 2010–2023): no hay año anterior para comparar | No imputar; excluir con dropna() en los cálculos |
| wa_year_ev_us_pm25 | us_pm25 | 2 | Años 2024 y 2025 sin dato publicado de PM2.5 | No imputar; correlación con los 7 años completos (limitación) |
| wa_county_ev_profile | — | 0 | — | — |

Duplicados: 0 en los tres datasets.
