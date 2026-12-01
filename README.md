# Desempleo e inflación en las mayores economías de Latinoamérica

Análisis exploratorio de la relación entre desempleo e inflación en las 6 mayores economías de Latam, 2000-2025, con Excel y Power BI.

## Pregunta que responde
¿Existe una relación entre la tasa de desempleo y la inflación en cada una de las 6 mayores economías de Latinoamérica entre 2000 y 2025?

Es un análisis exploratorio: busca describir lo que muestran los datos, no demostrar causalidad.

## Plan de análisis
Definido antes de ver los resultados, para no ajustar el método al resultado:

1. Calcular, para cada país, el coeficiente de correlación y el R² entre desempleo e inflación, usando todos los años con dato en ambas series.
2. Mostrar el número de años usados (n) junto a cada resultado.
3. Repetir el cálculo excluyendo 2008-2009 y excluyendo 2020, como comprobación de sensibilidad.
4. Argentina se muestra solo de forma descriptiva (gráfico de dispersión), porque tiene muy pocos años con dato de inflación.
5. Cualquier análisis adicional que se haga después de ver resultados se indicará como posterior al plan original.

## Datos
- **Países:** Brasil, México, Argentina, Colombia, Chile y Perú (las 6 mayores economías de Latam por PIB nominal en 2025, según el Banco Mundial; ver el [primer proyecto](https://github.com/admur91-analytics/inflacion-mayores-economias-latam.git)). El ranking de 2025 se aplica a todo el período.
- **Desempleo:** Unemployment, total (% of total labor force) (national estimate), Banco Mundial (World Development Indicators). Consulta: [fecha].
- **Inflación:** Inflation, consumer prices (annual %), Banco Mundial (World Development Indicators). Consulta: [fecha].
- **Período:** 2000-2025.

### Datos faltantes
- **Desempleo:** Argentina (2015, 2016), Brasil (2000, 2010) y Colombia (2006). Chile, México y Perú tienen la serie completa.
- **Inflación:** Argentina solo tiene datos de 2018 a 2024. Los otros cinco países tienen la serie completa.
- Los vacíos se dejaron vacíos y no se estimaron.

### Años con dato en ambas series (n)
| País | n |
|---|---|
| Argentina | 7 (2018-2024) |
| Brasil | 24 |
| Colombia | 25 |
| Chile | 26 |
| México | 26 |
| Perú | 26 |

### Archivos en la carpeta `datos`
- `desempleo_nacional_2000_2025_original.xlsx`: descarga original, sin modificar.
- `inflacion_ipc_2000_2025_original.xlsx`: descarga original, sin modificar.
- [Archivo de trabajo con país, año, desempleo e inflación: pendiente].

## Estructura del repositorio
- `datos/`: archivos de datos.
- `dashboard/`: archivo de Power BI.
- `capturas/`: imágenes de los gráficos.

## Resultados
(Pendiente. Se completa después de calcular, con la tabla por país, su n y los gráficos de dispersión.)

## Limitaciones
- Los criterios para medir el desempleo (qué cuenta como buscar trabajo, cómo se trata a quien busca su primer empleo) varían entre países, por lo que las comparaciones de nivel entre países deben leerse con cautela.
- La serie de desempleo no incluye a quienes quieren trabajar pero no buscan empleo activamente, y el empleo informal es difícil de medir.
- La tasa de desempleo no mide bienestar económico, ni distingue entre desempleo cíclico y estructural.
- Con 24 a 26 años por país, y solo 7 para Argentina, los resultados son frágiles, y dos series que cambian con el tiempo pueden parecer relacionadas sin estarlo.
- Correlación no es causalidad.
- [Agregar aquí cualquier limitación nueva que aparezca].

## Cómo reproducirlo
(Pendiente. Se completa al terminar el dashboard.)