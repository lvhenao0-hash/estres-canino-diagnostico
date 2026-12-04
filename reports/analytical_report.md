---
title: "Informe analítico: estrés canino en guarderías"
---

<div class="portada">

# Informe analítico: estrés canino en guarderías

**Relación entre el número de perros por espacio, los días de estadía y el nivel de estrés en una guardería canina**

Laura Vanessa Henao López

Servicio Nacional de Aprendizaje (SENA) · Ficha 3169901

Evidencia GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial

2 de diciembre de 2026

</div>

## 1. Resumen ejecutivo

**Pregunta.** ¿Existe relación entre el número de perros por espacio y los días de estadía con el nivel de estrés observado en perros alojados en una guardería canina?

**Respuesta.** Sí con el número de perros por espacio; con los días de estadía la relación es muy débil. Se analizaron 339 observaciones diarias de 60 perros, agrupadas en densidad **baja** (8 perros o menos en el espacio), **media** (9 a 14) y **alta** (15 o más). El porcentaje de observaciones con estrés alto pasa de 5.5 % con densidad baja a 15.0 % con media y 42.7 % con alta. Es una relación moderada (correlación de Spearman ρ = 0.50, en una escala de 0 a 1) que no se explica por el azar (prueba chi-cuadrado, p < 0.001). Con los días de estadía solo hay una leve baja desde el día 6, que podría deberse al azar (ρ = -0.071, p = 0.19).

**Hallazgos principales.** (1) El estrés aumenta de forma escalonada con la densidad y casi se triplica al pasar de densidad media a alta. (2) Los perros que van por primera vez a una guardería tienen más estrés (1.18 frente a 0.76) y llegan a 66 % de estrés alto con densidad alta. (3) Las señales observables (jadeo, temblor, ladrido, rechazo de alimento) aumentan con el nivel registrado, lo que respalda la medición.

**Recomendaciones.** Fijar un aforo máximo de 14 perros por espacio, ubicar a los perros primerizos en espacios de baja densidad durante sus primeros días y aplicar una lista de chequeo diaria de señales de estrés. Los datos son simulados y deben confirmarse con las observaciones reales.

## 2. Contexto y pregunta analítica

**Problema.** Las guarderías caninas agrupan perros de distinta edad, temperamento y experiencia en espacios compartidos. Las malas condiciones de alojamiento y los ambientes sociales incontrolables o impredecibles son situaciones que la literatura asocia con un menor bienestar en perros (Beerda et al., 1997). La guardería necesita saber qué condiciones de manejo se asocian al estrés para tomar decisiones sobre aforo y asignación de espacios.

**Propósito.** Identificar, con datos de observación diaria, si la ocupación del espacio y la duración de la estadía se relacionan con el nivel de estrés, y proponer acciones para reducirlo.

**Subpreguntas.**

1. ¿Cómo se distribuye el nivel de estrés en las observaciones?
2. ¿Cómo varía el estrés según el número de perros que comparten el espacio?
3. ¿Cómo cambia el estrés a lo largo de los días de estadía?
4. ¿La relación entre densidad y estrés se mantiene en los perros que van por primera vez a una guardería y en los que no?
5. ¿Las señales observables concuerdan con el nivel de estrés registrado?

**Tipo de análisis.** Descriptivo y diagnóstico: describe el comportamiento del estrés y examina qué factores se asocian a él. No es predictivo ni demuestra causalidad.

## 3. Datos

### 3.1 Fuentes y confiabilidad

El proyecto usa dos fuentes primarias de la guardería: la **ficha de ingreso** de cada perro (`perros_ingreso.csv`) y el **registro de observación diaria** (`observaciones_estres.csv`), con el número de perros en el espacio, cuatro señales de estrés y un nivel de estrés de 0 a 3 asignado por un observador. Mientras se recolectan las observaciones reales, los archivos son **datos simulados** generados con `scripts/generar_datos_ejemplo.py` (Henao López, 2026), con la misma estructura y con problemas de calidad incluidos a propósito. Son confiables para practicar el procedimiento, no para sacar conclusiones sobre una guardería real. El periodo cubierto va del 01/09/2026 al 19/10/2026.

### 3.2 Preparación y limpieza (EV05 a EV07)

El diagnóstico de calidad (EV05) encontró duplicados, textos en columnas numéricas («12 perros», «ocho»), valores imposibles (niveles de estrés de −1 y 5, edades de −3 y 45 años, un día de estadía 0), un atípico de 120 perros, categorías de `sexo` escritas de cuatro formas y un perro sin ficha. En la EV07 se corrigieron con un pipeline de funciones encadenadas con `pipe()`, validado con `assert`. Las dos tablas se unieron con `merge()` en el dataset `stress_observations_merged.csv` (360 filas, 21 columnas). Los faltantes de `perros_en_espacio` y `nivel_estres` no se imputaron porque son la variable explicativa y la de resultado; por eso el análisis usa las **339 observaciones completas** (94.2%). En el notebook de esta evidencia se volvieron a verificar las 10 acciones de limpieza propuestas en la EV05 y todas se cumplen.

### 3.3 Diccionario de datos

**Tabla 1**

*Diccionario de datos del dataset `stress_observations_merged.csv`*

| Variable | Descripción | Tipo en Pandas | Tipo estadístico | Unidad |
|---|---|---|---|---|
| `obs_id` | Identificador de la observación | `int64` | Nominal (identificador) | — |
| `perro_id` | Código del perro | `string` | Nominal (identificador) | — |
| `fecha_observacion` | Fecha de la observación | `datetime64[us]` | Continua (temporal) | fecha |
| `dia_estadia` | Día de la estadía en que se observó | `int64` | Discreta | días |
| `dias_estadia_total` | Duración total de la estadía del perro | `int64` | Discreta | días |
| `etapa_estadia` | Etapa de la estadía: días 1-2, 3-5, 6+ | `category` | Ordinal | — |
| `edad_anios` | Edad del perro | `float64` | Continua | años |
| `edad_anios_imputada` | La edad se completó con la mediana | `bool` | Nominal (dicotómica) | — |
| `sexo` | Sexo del perro | `category` | Nominal (dicotómica) | — |
| `primera_vez_guarderia` | Primera vez en una guardería (Sí/No/Sin dato) | `category` | Nominal | — |
| `fecha_ingreso` | Fecha de ingreso a la guardería | `datetime64[us]` | Continua (temporal) | fecha |
| `perros_en_espacio` | Perros que compartían el espacio ese día | `Int64` | Discreta | perros |
| `densidad` | Ocupación: Baja ≤8, Media 9-14, Alta ≥15 | `category` | Ordinal | — |
| `jadeo` | Presencia de jadeo (0/1) | `Int64` | Nominal (dicotómica) | — |
| `temblor` | Presencia de temblor (0/1) | `Int64` | Nominal (dicotómica) | — |
| `ladrido_excesivo` | Presencia de ladrido excesivo (0/1) | `Int64` | Nominal (dicotómica) | — |
| `rechazo_alimento` | Rechazo del alimento (0/1) | `Int64` | Nominal (dicotómica) | — |
| `senales_estres` | Número de señales presentes (0 a 4) | `Int64` | Discreta | señales |
| `nivel_estres` | Nivel de estrés: 0 sin, 1 leve, 2 moderado, 3 alto | `Int64` | Ordinal | nivel (0-3) |
| `estres_alto` | Nivel de estrés 2 o 3 | `boolean` | Nominal (dicotómica) | — |
| `apta_analisis` | Tiene perros_en_espacio y nivel_estres completos | `bool` | Nominal (dicotómica) | — |

## 4. Metodología

- **Herramientas:** Python 3, Pandas para la carga, agrupaciones (`groupby()`, `agg()`, `pivot_table()`, `crosstab()`) y medidas descriptivas; Matplotlib para las figuras (McKinney, 2010; Hunter, 2007); SciPy para correlaciones y pruebas de hipótesis (Virtanen et al., 2020); Git y GitHub para el versionamiento.
- **Medidas:** media, mediana, desviación estándar, rango y cuartiles para las variables cuantitativas; frecuencias absolutas y relativas para las cualitativas. Como el nivel de estrés es **ordinal** (Stevens, 1946), su relación con otras variables se midió con la correlación de **Spearman**, la prueba **chi-cuadrado** de independencia y la prueba **U de Mann-Whitney** (α = 0.05). Las gráficas se eligieron según el tipo de variable (Wilke, 2019).
- **Unidad de análisis:** la observación diaria de un perro. Las variables propias del perro (edad, sexo, experiencia previa) se resumieron con una fila por perro. Como un mismo perro aporta varias observaciones, la relación principal se verificó también con un promedio por perro.
- **Uso de inteligencia artificial:** se usó Claude (Anthropic, 2026) como asistente para generar el código del notebook, las figuras y el borrador de este informe a partir de las guías de las actividades y de los resultados reales del notebook. Cada cifra del informe sale de una celda ejecutada; las verificaciones (asserts, revisión visual de las figuras, comprobación de referencias) y los errores detectados se registran en la bitácora [`prompts.md`](../prompts.md).

## 5. Resultados

### 5.1 Análisis univariado

**Tabla 2**

*Medidas descriptivas de las variables cuantitativas*

| Variable | n | Media | Mediana | Desv. estándar | Mín.–máx. | Q1–Q3 |
|---|---|---|---|---|---|---|
| perros_en_espacio (perros) | 339 | 11.53 | 12.00 | 5.06 | 3–20 | 7–16 |
| dia_estadia (días) | 339 | 4.13 | 4.00 | 2.58 | 1–10 | 2–6 |
| senales_estres (señales) | 339 | 0.83 | 1.00 | 0.90 | 0–4 | 0–1 |
| edad_anios (años, por perro) | 60 | 6.82 | 7.00 | 3.13 | 1–12 | 5–9.25 |
| dias_estadia_total (días, por perro) | 60 | 6.00 | 6.00 | 2.77 | 2–10 | 4–8.25 |

*Nota.* Las tres primeras variables se calculan sobre las 339 observaciones aptas; edad y duración de la estadía, sobre los 60 perros.

**Figura 1**

*Distribución del número de perros en el espacio*

![Figura 1](figures/dogs_in_space_histogram.png)

El perro comparte el espacio con 11.5 perros en promedio (mediana 12); la mitad de las observaciones está entre 7 y 16 perros. La ocupación varía lo suficiente (de 3 a 20 perros) para compararla con el estrés.

**Figura 2**

*Distribución del nivel de estrés observado*

![Figura 2](figures/stress_level_distribution.png)

El nivel más frecuente es el leve (47.8 %), seguido de sin estrés (30.7 %). El **21.5 %** de las observaciones tiene estrés moderado o alto (nivel 2 o 3); el nivel 3 es raro (1.2 %). La mediana es 1.

**Figura 3**

*Perros según si es su primera vez en una guardería*

![Figura 3](figures/first_time_daycare_pie.png)

De los 60 perros, 22 (36.7 %) van por primera vez a una guardería, 34 ya conocían una y de 4 no hay dato. Hay 31 hembras y 29 machos.

**Figura 4**

*Frecuencia de cada señal de estrés*

![Figura 4](figures/stress_signals_frequency.png)

El jadeo es la señal más frecuente (27.4 % de las observaciones) y el temblor la menos frecuente (14.7 %). En promedio un perro muestra 0.83 señales por día.

### 5.2 Análisis bivariado y por segmentos

**Tabla 3**

*Indicadores de estrés según la densidad del espacio*

| Densidad | Observaciones | Perros | Estrés promedio (0-3) | Estrés alto | Señales promedio |
|---|---|---|---|---|---|
| Baja (≤8) | 109 | 51 | 0.51 | 5.5 % | 0.71 |
| Media (9-14) | 113 | 49 | 0.85 | 15.0 % | 0.86 |
| Alta (≥15) | 117 | 50 | 1.37 | 42.7 % | 0.91 |

**Figura 5**

*Distribución del nivel de estrés según la densidad del espacio*

![Figura 5](figures/stress_distribution_by_density.png)

Con densidad baja, el 54 % de las observaciones no muestra estrés; con densidad alta, solo el 9 %. El estrés alto pasa de 5.5 % a 15.0 % y 42.7 %: unas 8 veces más con densidad alta que con baja.

**Figura 6**

*Perros en el espacio según el nivel de estrés*

![Figura 6](figures/dogs_in_space_by_stress_boxplot.png)

La mediana de perros en el espacio crece con cada nivel de estrés: 7 perros con nivel 0, 12 con nivel 1, 16 con nivel 2 y 18 con nivel 3 (este último con solo 4 observaciones).

**Figura 7**

*Número de perros en el espacio y nivel de estrés*

![Figura 7](figures/dogs_in_space_vs_stress_scatter.png)

La relación es positiva y moderada (Spearman ρ = 0.50, p < 0.001). En promedio, cada perro adicional en el espacio se asocia con 0.074 puntos más en la escala de estrés.

**Figura 8**

*Nivel de estrés promedio según el día de estadía*

![Figura 8](figures/stress_by_stay_day_line.png)

El estrés se mantiene cerca de 1 en los primeros cinco días y baja en los días 6 a 8 (0.97 en los días 1-2 frente a 0.80 desde el día 6). Los días 9 y 10 tienen pocas observaciones (n = 15 y 11) e intervalos amplios. La correlación es muy débil y no significativa (ρ = -0.071, p = 0.19).

**Figura 9**

*Estrés alto según densidad y experiencia previa en guardería*

![Figura 9](figures/high_stress_by_density_first_time.png)

Los perros primerizos tienen más estrés en las tres densidades, pero en ambos grupos el estrés alto crece con la ocupación: de 12 % a 66 % en los primerizos y de 2 % a 33 % en los que ya conocían una guardería. La relación con la densidad no depende de la experiencia previa.

**Señales y nivel registrado.** El número de señales pasa de 0.36 en promedio con nivel 0 a 1.75 con nivel 3 (Spearman ρ = 0.36, p < 0.001); las cuatro señales son más frecuentes a mayor nivel.

**Valores atípicos.** En el dataset limpio no hay atípicos en `perros_en_espacio` (regla 1.5 × rango intercuartil). El valor de 120 perros eliminado en la EV07 habría subido la desviación estándar de 5.06 a 7.75 y bajado la correlación de Pearson de 0.50 a 0.33; la de Spearman casi no cambia porque usa rangos. Un perro (P039) tiene un estrés promedio atípicamente alto.

**Prueba de hipótesis.** Se rechaza la hipótesis de que la proporción de estrés alto es igual en las tres densidades (χ²(2) = 50.52, p < 0.001; V de Cramér = 0.39, asociación moderada). El nivel de estrés es mayor con densidad alta que con baja (U de Mann-Whitney, p < 0.001). Con un promedio por perro la relación se mantiene, aunque más débil (ρ = 0.28, p = 0.029).

## 6. Respuesta a la pregunta analítica y hallazgos clave

**Respuesta.** Existe una relación positiva y moderada entre el número de perros por espacio y el nivel de estrés: el estrés promedio sube de 0.51 a 1.37 (escala 0-3) al pasar de densidad baja a alta y la proporción de observaciones con estrés alto pasa de 5.5 % a 42.7 % (ρ = 0.50; χ², p < 0.001). La relación se mantiene en perros primerizos y experimentados. Con los días de estadía la relación es muy débil y no significativa (ρ = -0.071, p = 0.19), con una leve baja desde el día 6. La ocupación del espacio es el factor que más se asocia al estrés. Al ser datos observacionales, se trata de una asociación y no de una causa demostrada.

**Tabla 4**

*Hallazgos clave*

| Hallazgo | Evidencia | Implicación |
|---|---|---|
| H1. El estrés aumenta con la densidad del espacio | Estrés alto: 5.5 % (baja), 15.0 % (media), 42.7 % (alta); ρ = 0.50; figuras 5 a 7 | La ocupación es la variable más útil para controlar el estrés |
| H2. El salto fuerte ocurre desde 15 perros | De densidad media a alta el estrés alto casi se triplica (15.0 % → 42.7 %); figura 5 | Hay un umbral práctico de aforo alrededor de 14 perros por espacio |
| H3. Los primerizos son más vulnerables | Promedio 1.18 frente a 0.76; 66 % de estrés alto con primera vez y densidad alta; figura 9 | La asignación de espacios debe considerar la experiencia previa |
| H4. Los días de estadía influyen poco | ρ = -0.071 (p = 0.19); leve baja desde el día 6; figura 8 | No hay base para limitar la duración de la estadía |
| H5. Las señales observables respaldan el registro | 0.36 señales con nivel 0 frente a 1.75 con nivel 3; ρ = 0.36 | Una lista de chequeo de señales permite detectar el estrés a tiempo |

## 7. Recomendaciones

1. **Fijar un aforo máximo de 14 perros por espacio** y dividir el grupo cuando se supere (H1, H2). Con densidad media el estrés alto fue de 15.0 %, frente a 42.7 % con densidad alta.
2. **Protocolo de ingreso para perros primerizos:** ubicarlos en espacios de baja densidad durante sus primeros días y aumentar el grupo de forma gradual (H3).
3. **Lista de chequeo diaria de señales:** si un perro muestra dos o más señales (jadeo, temblor, ladrido excesivo, rechazo de alimento), revisarlo y trasladarlo a un espacio con menos ocupación (H5).
4. **Mejorar la recolección de datos:** registrar el área del espacio en m², la hora de la observación y quién observa, y capacitar a los observadores con criterios comunes para la escala 0-3.

## 8. Limitaciones y próximos pasos

**Limitaciones.**

- **Cobertura:** datos simulados de una sola guardería; los resultados no se generalizan y deben confirmarse con los datos reales.
- **Periodo:** septiembre y octubre de 2026, con pocas observaciones en estadías largas (días 9 y 10).
- **Calidad y sesgos:** el nivel de estrés lo asigna un observador y no se midió la concordancia entre observadores; 4 perros no tienen dato de experiencia previa.
- **Independencia:** cada perro aporta varias observaciones, así que los valores p calculados por observación son optimistas. Por eso se repitió el análisis con un promedio por perro (ρ = 0.28, p = 0.029); un modelo con efectos por perro sería más adecuado.
- **Variables faltantes:** área del espacio, raza, tamaño del perro, actividad del día y personal presente.
- **Diseño:** observacional; muestra asociación, no causalidad.

**Próximos pasos.** Reemplazar los datos simulados por las observaciones reales y volver a ejecutar los notebooks; agregar el área del espacio para medir la densidad en perros por m²; aplicar un modelo de regresión ordinal con efectos por perro que separe el efecto de la densidad, la experiencia previa y el día de estadía.

## 9. Referencias

Anthropic. (2026). *Claude* (versión Claude Opus 5.5) [Modelo de lenguaje grande]. https://claude.ai

Beerda, B., Schilder, M. B. H., van Hooff, J. A. R. A. M. y de Vries, H. W. (1997). Manifestations of chronic and acute stress in dogs. *Applied Animal Behaviour Science, 52*(3-4), 307–319. https://doi.org/10.1016/S0168-1591(96)01131-8

Henao López, L. V. (2026). *Estrés canino en guarderías* [Conjunto de datos simulado y código fuente]. GitHub. https://github.com/lvhenao0-hash/estres-canino-diagnostico

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt y J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

Stevens, S. S. (1946). On the theory of scales of measurement. *Science, 103*(2684), 677–680. https://doi.org/10.1126/science.103.2684.677

Virtanen, P., Gommers, R., Oliphant, T. E., Haberland, M., Reddy, T., Cournapeau, D., Burovski, E., Peterson, P., Weckesser, W., Bright, J., van der Walt, S. J., Brett, M., Wilson, J., Millman, K. J., Mayorov, N., Nelson, A. R. J., Jones, E., Kern, R., Larson, E., … SciPy 1.0 Contributors. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods, 17*, 261–272. https://doi.org/10.1038/s41592-019-0686-2

Wilke, C. O. (2019). *Fundamentals of data visualization: A primer on making informative and compelling figures*. O’Reilly Media. https://clauswilke.com/dataviz/
