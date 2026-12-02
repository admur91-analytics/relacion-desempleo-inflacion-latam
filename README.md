# Desempleo e inflación en las mayores economías de Latinoamérica

Análisis exploratorio de la relación entre desempleo e inflación en las 6 mayores economías de Latam, 2000-2025, con Excel y Power BI.

## Pregunta que responde
¿Existe una relación entre la tasa de desempleo y la inflación en cada una de las 6 mayores economías de Latinoamérica entre 2000 y 2025?

Es un análisis exploratorio: describe lo que muestran los datos y no pretende demostrar causalidad.

## Plan de análisis
Definido antes de ver los resultados:

1. Calcular, para cada país, el coeficiente de correlación (r) y el coeficiente de determinación (R²) entre desempleo e inflación, usando todos los años con dato en ambas series.
2. Mostrar el número de años usados (n) junto a cada resultado.
3. Repetir el cálculo excluyendo 2008-2009 y excluyendo 2020, como comprobación de sensibilidad.
4. Mostrar a Argentina solo de forma descriptiva, por tener muy pocos años con dato de inflación.

### Cambios respecto al plan
- **No se realizaron las comprobaciones de sensibilidad** (punto 3). Por lo tanto, no se sabe cuánto influyen en los resultados la crisis de 2008-2009 ni la pandemia de 2020.
- Se calculó también el coeficiente de Argentina (punto 4), pero se presenta solo como referencia y marcado como no concluyente.
- Después de ver los resultados se añadió una referencia con valores críticos aproximados (ver Resultados). No formaba parte del plan original.

## Datos
- **Países:** Brasil, México, Argentina, Colombia, Chile y Perú, las 6 mayores economías de Latam por PIB nominal en 2025 según el Banco Mundial (ver el [primer proyecto](https://github.com/admur91-analytics/inflacion-mayores-economias-latam.git)). El ranking de 2025 se aplica a todo el período.
- **Desempleo:** Unemployment, total (% of total labor force) (national estimate), Banco Mundial (World Development Indicators). Consulta: [30/11/2026].
- **Inflación:** Inflation, consumer prices (annual %), Banco Mundial (World Development Indicators). Consulta: [30/11/2026].
- **Período:** 2000-2025.

### Datos faltantes
- **Desempleo:** Argentina (2015 y 2016), Brasil (2000 y 2010) y Colombia (2006). Chile, México y Perú tienen la serie completa.
- **Inflación:** Argentina solo tiene datos de 2018 a 2024 en esta serie. Los otros cinco países tienen la serie completa.
- Los vacíos no se rellenaron ni se estimaron. Total de observaciones con dato en ambas series: 134.

### Archivos en la carpeta `datos`
- `desempleo_nacional_2000_2025_original.xlsx`: descarga original, sin modificar.
- `inflacion_ipc_2000_2025_original.xlsx`: descarga original, sin modificar.
- `desempleo_inflacion_2000_2025_trabajo.xlsx`: archivo de trabajo con las dos series unidas por país y año, y los cálculos de correlación.

## Estructura del repositorio
- `datos/`: archivos de datos.
- `dashboard/desempleo_inflacion_latam.pbix`: archivo de Power BI con el gráfico de dispersión y la segmentación por país.
- `capturas/`: imágenes de los gráficos y de la tabla de resultados.

## Resultados
Los coeficientes se calcularon en Excel con todos los años que tienen dato en ambas series.

| País | Correlación (r) | R² | Años analizados | Observaciones |
|---|---|---|---|---|
| Argentina | -0,639 | 0,408 | 7 | Solo 7 años con dato de inflación (2018-2024): no concluyente |
| Brasil | 0,046 | 0,002 | 24 | Sin datos de desempleo en 2000 y 2010 |
| Colombia | 0,236 | 0,056 | 25 | Sin datos de desempleo en 2006 |
| Chile | -0,108 | 0,012 | 26 | |
| Perú | -0,137 | 0,019 | 26 | |
| México | -0,455 | 0,207 | 26 | |

![Desempleo vs. inflación, 6 países](capturas/dispersion_general.png)
![Desempleo vs. inflación, México](capturas/dispersion_Mexico.png)
![Desempleo vs. inflación, Brasil](capturas/dispersion_Brasil.png)
![Tabla de resultados](capturas/tabla_resultados.png)

### Lo que muestran los datos
- En **Brasil, Chile y Perú** la correlación es cercana a cero, y el R² indica que la relación lineal explica muy poco.
- **Colombia** tiene una correlación positiva débil y **México** una negativa moderada. Los signos no coinciden, por lo que estos datos no muestran un patrón común entre los países.
- **Argentina** tiene el coeficiente más alto de la tabla, pero con solo 7 años no es concluyente.
- Como referencia (añadida después del plan), con un 5 % de significancia una correlación necesitaría superar aproximadamente 0,39 en valor absoluto con n = 26, 0,40 con n = 24 o 25 y 0,75 con n = 7. México es el único de los cinco países con n grande que la supera, pero al revisar varios países a la vez, que alguno la supere puede ocurrir por azar.
- En el gráfico de los 6 países juntos, la inflación de Argentina (34 % a 220 %) estira el eje y comprime a los demás. Por eso conviene mirar cada país por separado con la segmentación.

## Limitaciones
- **Sin comprobaciones de sensibilidad:** no se evaluó el efecto de 2008-2009 ni de 2020 sobre los resultados.
- **Pocos datos:** con 24 a 26 años por país (7 en Argentina), los resultados son frágiles.
- **Series en el tiempo:** dos series que cambian con los años pueden parecer relacionadas sin estarlo, y 26 años no bastan para separar ese efecto.
- **Solo relación lineal:** la correlación mide asociación lineal y no detecta otras formas de relación.
- **Comparabilidad del desempleo:** los criterios para medirlo (qué cuenta como buscar trabajo, cómo se trata a quien busca su primer empleo) varían entre países, y la serie no incluye a quienes quieren trabajar pero no buscan empleo activamente. Las comparaciones de nivel entre países deben leerse con cautela.
- **Qué mide la tasa de desempleo:** no mide bienestar económico ni distingue entre desempleo cíclico y estructural.
- **Medida de inflación:** es la variación anual del índice de precios al consumidor del Banco Mundial.
- **Ranking de países:** se definió con el PIB de 2025 y se aplica a todo el período.
- **Correlación no es causalidad:** nada de lo anterior permite afirmar que una variable dependa de la otra.

## Cómo reproducirlo
1. Descarga `desempleo_inflacion_2000_2025_trabajo.xlsx` de la carpeta `datos`.
2. Abre `dashboard/desempleo_inflacion_latam.pbix` en Power BI Desktop.
3. Si Power BI no encuentra el Excel, actualiza la ruta en Transformar datos > Configuración de origen de datos, apuntando a tu copia del archivo.
4. Usa la segmentación de países para ver un país a la vez.
5. Los coeficientes de correlación y R² se calcularon en Excel (`COEF.DE.CORREL` y `COEFICIENTE.R2`) y no en Power BI.
