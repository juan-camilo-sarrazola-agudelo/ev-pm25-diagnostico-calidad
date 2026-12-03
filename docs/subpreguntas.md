# Subpreguntas del proyecto

**Pregunta analítica:** ¿El aumento de carros eléctricos ayuda a reducir el PM2.5?
**Tipo de análisis:** descriptivo-diagnóstico

| # | Subpregunta | Dataset | Columnas | Operación de Pandas | Gráfico |
|---|---|---|---|---|---|
| 1 | ¿Cómo han evolucionado en el tiempo las ventas de EV y el nivel promedio de PM2.5 a nivel mundial? | country_year_ev_pm25.csv | year, ev_sales, pm25 | groupby("year").agg() | Líneas con dos ejes Y |
| 2 | ¿Existe asociación entre el crecimiento de las ventas de EV y el cambio anual del PM2.5 en los países? | country_year_ev_pm25.csv | ev_sales_growth_pct, pm25_change | corr(method="spearman") | Dispersión |
| 3 | ¿Cómo varían el PM2.5 y la adopción acumulada de EV según el grupo de ingreso? | country_year_ev_pm25.csv | income_group, ev_sales_cum, pm25 | groupby("income_group").agg() | Boxplot |
| 4 | En Washington, ¿la participación de EV aumentó al mismo tiempo que disminuyó el PM2.5 de EE. UU.? | wa_year_ev_us_pm25.csv | year, wa_pct_ev, us_pm25 | corr() | Líneas con dos ejes Y |
| 5 | ¿Qué condados de Washington concentran la mayor proporción de EV? | wa_county_ev_profile.csv | county, history_pct_ev, registered_evs, bev_share_pct | sort_values().head(10) | Barras horizontales |

**Limitaciones a tener en cuenta:**
- `us_pm25` es el promedio nacional de EE. UU., no el de Washington.
- Con estos datos solo se puede hablar de asociación, no de causalidad.
