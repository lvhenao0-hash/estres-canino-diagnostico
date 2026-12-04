# Bitácora de prompts – EV09

> Estructura armada con los campos que pide la guía de la EV09 (11 apartados + sección 12). Si la plantilla `prompts.md` publicada en Classroom tiene otro formato, se copian estos registros en ella.

## Ficha del proyecto

| Campo | Valor |
|---|---|
| Proyecto | Estrés canino en guarderías |
| Aprendiz | Laura Vanessa Henao López |
| Ficha | 3169901 |
| Evidencia | GA1-220501094-01-AA1-EV09 – Informe analítico con apoyo de IA |
| Repositorio | https://github.com/lvhenao0-hash/estres-canino-diagnostico |
| Pregunta analítica | ¿Existe relación entre el número de perros por espacio y los días de estadía con el nivel de estrés observado en perros alojados en una guardería canina? |
| Asistentes de IA | Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai |
| Datos compartidos con la IA | Solo datos **simulados** del proyecto (sin datos personales). Ver la declaración en 12.4 |

## Catálogo de técnicas de prompting

| Técnica | En qué consiste | Cuándo conviene |
|---|---|---|
| Zero-shot | Pedir la tarea sin ejemplos ni contexto adicional | Tareas simples y conocidas |
| Rol | Asignar al asistente un papel («actúa como analista de datos…») | Para fijar el nivel técnico y el tono |
| Contexto estructurado | Dar al asistente la información organizada: columnas, tipos, objetivo, restricciones | Siempre que la respuesta dependa de mis datos |
| Formato de salida | Indicar cómo debe ser la respuesta (tabla, celda de código, Markdown) | Cuando la salida se pega en el notebook o el informe |
| Restricciones | Límites explícitos: librerías permitidas, extensión, qué no hacer | Para evitar respuestas genéricas o fuera de alcance |
| Few-shot | Dar uno o más ejemplos de la salida esperada | Para imitar un formato o un estilo |
| Paso a paso | Pedir que razone o resuelva por etapas | Cálculos, depuración, decisiones con varios criterios |
| Encadenamiento de prompts | Usar la salida de un prompt como entrada del siguiente | Tareas largas divididas en partes |
| Refinamiento iterativo | Corregir o mejorar una respuesta anterior con nuevas indicaciones | Cuando la primera versión no es suficiente |
| Autoverificación | Pedir al asistente que revise su propia respuesta contra criterios o datos | Antes de usar cifras, código o referencias |

## Cómo leer esta bitácora

Hay dos tipos de registro:

- **Registro real (R):** prompt que sí se envió, copiado de forma literal, con la evidencia que produjo y las verificaciones que se hicieron durante la generación.
- **Prompt de verificación (V):** prompt escrito para revisar y mejorar el trabajo. Los marcados **(ejecutado)** se enviaron el 04/12/2026 a Claude (Claude Opus 5.5): V1b, V2, V3, V5, V6, V8 y V10 se enviaron juntos en un mismo mensaje, dentro de las tablas de esta bitácora. En V2, V3, V8 y V10 los corchetes `[pegar …]` se enviaron sin llenar, así que el asistente usó el contenido del informe y del notebook. Los marcados **(pendiente)** todavía no se han enviado.
- En cada registro V, las casillas ☐ de la fila «Verificación» se marcan solo cuando la aprendiz hizo esa comprobación.

Los prompts reales de este proyecto se enviaron en una misma conversación con Claude, adjuntando la guía completa de cada actividad:

| Id | Prompt literal | Resultado |
|---|---|---|
| R-EV07 | `[Adjunto: guía GA1-220501094-01-AA1-EV07 – Preparación, limpieza y estructuración de datos del proyecto individual con Pandas] [Adjunto: estres-canino-diagnostico.zip] Hacerlo sobre el proyecto estres canino` | `notebooks/data_preparation.ipynb`, `data/processed/` (commits `60037bb` a `6a2d51b`) |
| R-EV08 | `[Adjunto: guías GA1-220501094-01-AA1-EV08 y la EV09 anterior sobre tipos de variables y gráficas]` (sin texto adicional) | Documentos de clasificación de variables y gráficas |
| R-EV09 | `[Adjunto: guía GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial]` (sin texto adicional) | Esta evidencia (commits `366aee9` a `de3db4a`) |

Técnicas presentes en los prompts reales R: **contexto estructurado** (la guía completa y el repositorio como contexto), **formato de salida** y **restricciones** (la guía fija la estructura, los nombres de archivos y los mensajes de commit) y **encadenamiento de prompts** (cada actividad usó la salida de la anterior en la misma conversación).

Las correcciones que aparecen en los registros R (interpretaciones, figuras, dependencias) las hizo el asistente al revisar su propia salida durante la tarea; **no fueron pedidas con un prompt específico de la aprendiz**. Por eso no se cuentan como técnicas de los prompts R.

## Registros

### Apartado 1. Planteamiento

**R1 – Registro real**

| Campo | Contenido |
|---|---|
| Herramienta y modelo | Claude · Claude Opus 5.5 |
| Técnicas aplicadas | Contexto estructurado, formato de salida, encadenamiento de prompts |
| Objetivo del prompt | Retomar la pregunta analítica (EV02) y dividirla en subpreguntas respondibles con los datos |
| Prompt completo y literal | R-EV09 (ver tabla anterior) |
| Evidencia | Celda «Momento 2» de `notebooks/analytical_report.ipynb`; sección 2 del informe; commit `ce5a576` |
| Verificación y ajustes | Se comprobó que la pregunta es idéntica a la de `README.md` y `reports/data_quality.md`, y que cada subpregunta tiene una tabla y una figura que la responden (subpreguntas 1-5 → figuras 2, 5-7, 8, 9 y tabla de señales). **Aprendiz:** ☐ confirmar que el tipo de análisis (descriptivo y diagnóstico) coincide con lo definido en la EV02 |

**V1a – Práctica del Momento 1: zero-shot (pendiente)**

| Campo | Contenido |
|---|---|
| Técnicas aplicadas | Zero-shot |
| Objetivo | Comparar una respuesta sin contexto con una mejorada |
| Prompt | `Dame el código para calcular la media de una columna.` |
| Evidencia | *Pegar aquí la respuesta* |
| Verificación | *Anotar qué le faltó (no conoce el nombre de la columna, ni los nulos, ni el tipo de dato)* |

**V1b – Práctica del Momento 1: prompt mejorado (ejecutado)**

| Campo | Contenido |
|---|---|
| Técnicas aplicadas | Rol, contexto estructurado, restricciones, formato de salida |
| Prompt | `Actúa como analista de datos que enseña Pandas a un aprendiz del SENA. Tengo un DataFrame llamado df con estas columnas: perros_en_espacio (Int64, puede tener nulos), nivel_estres (Int64, escala ordinal 0 a 3, puede tener nulos), sexo (category). Necesito la media de perros_en_espacio ignorando los nulos. Restricciones: usa solo pandas, no modifiques df, redondea a 2 decimales. Formato: una sola celda de código comentada y, debajo, una línea explicando por qué no conviene calcular la media de nivel_estres.` |
| Herramienta y modelo | Claude · Claude Opus 5.5 · 04/12/2026 |
| Evidencia | Respuesta: una celda comentada `media_perros = round(df["perros_en_espacio"].mean(skipna=True), 2)` y la explicación de que `nivel_estres` es ordinal, por lo que conviene la mediana o el porcentaje por nivel. El asistente advirtió que la tabla 2 usa `aptas` (339 filas) y no `df` (360), así que el resultado puede variar según cuál se use |
| Verificación | El código se agregó al notebook en la celda «Verificación del prompt V1b» (Momento 4, después de la tabla de variables cuantitativas), con un `assert` que lo compara con la tabla: con `aptas` da **11.53** (coincide con la tabla 2) y con `df` da **11.54**, porque incluye filas sin nivel de estrés. Commit `54b8fad`. ☐ Lo ejecuté en mi equipo y obtuve el mismo resultado. Diferencia con V1a: *completar cuando se ejecute V1a* |

### Apartado 2. Diccionario de datos

**R2 – Registro real**

| Campo | Contenido |
|---|---|
| Herramienta y modelo | Claude · Claude Opus 5.5 |
| Técnicas aplicadas | Contexto estructurado, formato de salida, encadenamiento de prompts |
| Objetivo del prompt | Elaborar el diccionario con variable, descripción, tipo en Pandas, tipo estadístico y unidad |
| Prompt completo y literal | R-EV09, usando la clasificación de variables producida con R-EV08 |
| Evidencia | Celda «Diccionario de datos» del notebook; tabla 1 del informe; commit `ce5a576` |
| Verificación y ajustes | El tipo en Pandas no se escribió a mano: se toma de `df.dtypes` del DataFrame cargado. Un `assert` comprueba que las 21 variables del diccionario coinciden en nombre y orden con las columnas. **Aprendiz:** ☐ revisar que cada tipo estadístico coincide con la tabla de la EV08 (en especial `nivel_estres` = ordinal) |

**V2 – Autoverificación del diccionario (ejecutado)**

| Campo | Contenido |
|---|---|
| Técnicas aplicadas | Rol, few-shot, autoverificación |
| Prompt | `Eres docente de estadística. Revisa mi clasificación de variables y señala solo las filas que consideres incorrectas, con una razón de máximo 20 palabras. Ejemplo del formato que espero: "edad_anios – Continua – correcta: la edad se mide aunque se registre en años enteros". Mis filas: [pegar la tabla 1 del informe, columnas variable, tipo_estadistico, descripcion]. Al final, revisa tu propia respuesta y confirma que no marcaste como error una variable codificada 0/1 solo por ser numérica.` |
| Herramienta y modelo | Claude · Claude Opus 5.5 · 04/12/2026 (corchete sin llenar: el asistente usó la tabla 1 del informe) |
| Evidencia | Respuesta: ninguna fila incorrecta. Dos discutibles: `fecha_observacion` / `fecha_ingreso` (con registro diario se comportan como discretas, pero el tiempo es de intervalo; mantener es válido) y `estres_alto` (dicotómica derivada de una ordinal; también podría llamarse ordinal binaria). Autoverificación: no marcó como error las señales 0/1 y confirmó `nivel_estres` como ordinal |
| Verificación | ☐ Comparé con la tabla de la EV08 y Stevens (1946). Decisión sobre las filas discutibles: ______ porque ______ |

### Apartado 3. Carga y validación

**R3 – Registro real**

| Campo | Contenido |
|---|---|
| Herramienta y modelo | Claude · Claude Opus 5.5 |
| Técnicas aplicadas | Contexto estructurado, restricciones, encadenamiento de prompts |
| Objetivo del prompt | Cargar `stress_observations_merged.csv` con rutas relativas y validar con `shape`, `dtypes` e `info()` |
| Prompt completo y literal | R-EV09 |
| Evidencia | Celdas del Momento 3 del notebook; commit `ce5a576` |
| Verificación y ajustes | Se ejecutó el notebook completo: `shape` = (360, 21). Se verificaron con `assert` las 10 acciones de limpieza propuestas en la EV05 (todas cumplen). Ajuste: al leer el CSV, las categorías ordenadas (`densidad`, `etapa_estadia`) se pierden, por lo que se reconstruyen con `pd.Categorical(..., ordered=True)`. **Aprendiz:** ☐ reiniciar el kernel y ejecutar todo en su equipo |

**V3 – Explicación del código (ejecutado)**

| Campo | Contenido |
|---|---|
| Técnicas aplicadas | Rol, paso a paso |
| Prompt | `Actúa como tutor de Python. Explícame paso a paso, línea por línea, qué hace esta celda y por qué se usan los argumentos parse_dates y dtype en read_csv: [pegar la celda de carga]. Termina con dos preguntas que un instructor podría hacerme sobre esta celda.` |
| Herramienta y modelo | Claude · Claude Opus 5.5 · 04/12/2026 (corchete sin llenar: el asistente usó la celda de carga del Momento 3) |
| Evidencia | Respuesta: explicación en 6 pasos (importaciones, rutas relativas con `Path`, constantes de orden, `read_csv` con `parse_dates` y `dtype`, reconstrucción de categorías ordenadas, `shape` e `info()`). Diferencia entre `int64` e `Int64` (este admite nulos). Preguntas propuestas: «¿Qué diferencia hay entre `int64` e `Int64`?» y «¿Qué pasaría con las gráficas si no reconstruyeras el orden de `densidad`?» |
| Verificación | ☐ Busqué `parse_dates` y `dtype` en la documentación oficial de `pandas.read_csv`. ☐ Puedo responder las dos preguntas propuestas |

### Apartado 4. Análisis univariado

**R4 – Registro real**

| Campo | Contenido |
|---|---|
| Herramienta y modelo | Claude · Claude Opus 5.5 |
| Técnicas aplicadas | Contexto estructurado, formato de salida, encadenamiento de prompts |
| Objetivo del prompt | Medidas de tendencia central y dispersión, frecuencias y una gráfica por variable según su tipo |
| Prompt completo y literal | R-EV09 |
| Evidencia | Momento 4 del notebook; tablas 2 y figuras 1 a 4 del informe; commit `ff97200` |
| Verificación y ajustes | Se comparó `describe()` con la función propia `resumen_cuantitativo` (mismos valores: media 11.53, mediana 12). Las variables del perro (edad, sexo, experiencia) se calculan con una fila por perro para no contar 6 veces al mismo perro. Ajuste: el porcentaje acumulado sumaba 100.1 por redondeo; se calcula ahora sin redondear antes de acumular |

### Apartado 5. Análisis bivariado

**R5 – Registro real**

| Campo | Contenido |
|---|---|
| Herramienta y modelo | Claude · Claude Opus 5.5 |
| Técnicas aplicadas | Contexto estructurado, restricciones, encadenamiento de prompts |
| Objetivo del prompt | Responder las subpreguntas con `groupby()`, `agg()` y `pivot_table()`; correlación, atípicos y prueba de hipótesis |
| Prompt completo y literal | R-EV09 |
| Evidencia | Momento 5 del notebook; tablas 3 y sección 5.2 del informe; commit `ebcdf37` |
| Verificación y ajustes | Spearman calculado con SciPy (ρ = 0.499) coincide con el de la EV07 (0.499). Se usó Spearman y no Pearson porque `nivel_estres` es ordinal. Se comprobó con `assert` que las frecuencias esperadas del chi-cuadrado son ≥ 5. Como cada perro aporta varias observaciones, se agregó una verificación a nivel de perro (ρ = 0.28) |

**V5 – Autoverificación de la interpretación estadística (ejecutado)**

| Campo | Contenido |
|---|---|
| Técnicas aplicadas | Rol, contexto estructurado, paso a paso, autoverificación |
| Prompt | `Actúa como estadístico. Estos son mis resultados reales: chi-cuadrado densidad × estrés alto: χ²(2) = 50.52, p < 0.001, V de Cramér = 0.39; Spearman perros_en_espacio–nivel_estres ρ = 0.50 (n = 339); Spearman día de estadía–nivel ρ = -0.071, p = 0.19; a nivel de perro ρ = 0.28, p = 0.029 (n = 60). Las observaciones son repetidas por perro. Razona paso a paso qué puedo concluir y qué no. No agregues cifras que no estén aquí. Al final, revisa tu respuesta y marca cualquier afirmación causal.` |
| Herramienta y modelo | Claude · Claude Opus 5.5 · 04/12/2026 |
| Evidencia | Respuesta en 4 pasos: (1) el χ² rechaza proporciones iguales, asociación moderada; (2) ρ = 0.50, relación positiva moderada; (3) ρ = -0.071 no significativo: no se puede afirmar relación con los días, ni descartarla; (4) las observaciones repetidas hacen que los valores p por observación sean optimistas, pero la relación se mantiene a nivel de perro (ρ = 0.28). Conclusión: asociación, no causa. Autoverificación: no hizo afirmaciones causales ni agregó cifras |
| Verificación | Todas las cifras del prompt coinciden con la celda 5.6 del notebook. El aporte nuevo (los valores p por observación son optimistas por la repetición) se agregó a las limitaciones del notebook (commit `54b8fad`) y del informe, sección 8 (commit `528e2b2`). ☐ Revisé la comparación de cifras en mi equipo |

### Apartado 6. Visualización

**R6 – Registro real**

| Campo | Contenido |
|---|---|
| Herramienta y modelo | Claude · Claude Opus 5.5 |
| Técnicas aplicadas | Contexto estructurado, restricciones |
| Objetivo del prompt | Mínimo 5 figuras de 3 tipos, con título, ejes con unidad, leyenda e interpretación, guardadas en `reports/figures/` |
| Prompt completo y literal | R-EV09 |
| Evidencia | 9 figuras de 6 tipos (histograma, barras, pastel, barras apiladas, boxplot, dispersión, líneas) en `reports/figures/`; commit `3a064e4` |
| Verificación y ajustes | El asistente revisó las figuras renderizadas y corrigió: (1) numeración fuera de orden (la figura 2 aparecía antes que la 1); (2) el título del pastel se superponía con la etiqueta «Sin dato»; (3) el texto de Spearman tapaba puntos en la figura 7; (4) las marcas del histograma no coincidían con los intervalos. El tipo de cada gráfica se eligió con la tabla de la EV08 |

**V6 – Revisión crítica de una figura (ejecutado; falta el segundo mensaje de refinamiento)**

| Campo | Contenido |
|---|---|
| Técnicas aplicadas | Rol, restricciones, refinamiento iterativo |
| Prompt | `Eres especialista en visualización de datos. Te adjunto la figura 5 (barras apiladas al 100 % del nivel de estrés por densidad). Evalúa solo: ¿el tipo de gráfica es adecuado para una variable ordinal por grupo?, ¿se entiende sin leer el texto?, ¿qué cambiarías? Máximo 5 viñetas. Luego, con base en tu respuesta, dame el cambio de código de matplotlib para la mejora más importante.` |
| Herramienta y modelo | Claude · Claude Opus 5.5 · 04/12/2026 (la figura no se adjuntó; el asistente la evaluó a partir del código y de la figura del informe) |
| Evidencia | Respuesta: el tipo es adecuado (barras apiladas al 100 % con rampa de un color para una ordinal); se entiende en parte, porque el % de estrés alto no aparece y hay que sumar los segmentos 2 y 3; el nivel 3 no tiene etiqueta; la leyenda queda lejos. Mejora principal: escribir el % de estrés alto al final de cada barra, con el código `pct_alto_barra = dist_nivel_densidad[[2, 3]].sum(axis=1)` y un `ax.text(...)` por barra |
| Verificación | Se aplicó el cambio en la celda de la figura 5, se volvió a ejecutar y aparecen 5.5 %, 15.0 % y 42.7 %, iguales a la tabla 3. Figura antes y después en `docs/ai_conversations/v6_figure5_before.png` y `v6_figure5_after.png`; commit `54b8fad`. ☐ Revisé las dos figuras. **Pendiente:** enviar un segundo prompt pidiendo un ajuste a esta respuesta (refinamiento iterativo) |

### Apartado 7. Hallazgos

**R7 – Registro real**

| Campo | Contenido |
|---|---|
| Herramienta y modelo | Claude · Claude Opus 5.5 |
| Técnicas aplicadas | Contexto estructurado, encadenamiento de prompts |
| Objetivo del prompt | Responder las subpreguntas y la pregunta principal, redactar hallazgos, recomendaciones y limitaciones a partir de resultados reales |
| Prompt completo y literal | R-EV09 |
| Evidencia | Momento 6 del notebook; secciones 6 a 8 del informe; commit `3a064e4` |
| Verificación y ajustes | Los textos de interpretación se generan con f-strings que leen las cifras de las tablas del notebook, así que no se escriben números a mano. Corrección hecha por el asistente en la EV07 al contrastar su texto con las salidas: la primera versión exageraba el efecto de los días de estadía; se reescribió para decir que la relación es muy débil (ρ = -0.071, p = 0.19) |

### Apartado 8. Informe analítico

**R8 – Registro real**

| Campo | Contenido |
|---|---|
| Herramienta y modelo | Claude · Claude Opus 5.5 |
| Técnicas aplicadas | Contexto estructurado, formato de salida, restricciones |
| Objetivo del prompt | Redactar `reports/analytical_report.md` con los 10 apartados y exportarlo a PDF |
| Prompt completo y literal | R-EV09 |
| Evidencia | `reports/analytical_report.md` y `reports/analytical_report.pdf`; commit `de3db4a` |
| Verificación y ajustes | Las cifras del informe se generaron con el mismo código del notebook. Las referencias se comprobaron en línea: Beerda et al. (1997) existe en *Applied Animal Behaviour Science, 52*, 307-319; el formato de cita de IA sigue el blog oficial de APA. **Aprendiz:** ☐ abrir cada DOI de la lista de referencias; ☐ leer el informe completo y ajustar la redacción a su voz |

**V8 – Revisión del resumen ejecutivo (ejecutado)**

| Campo | Contenido |
|---|---|
| Técnicas aplicadas | Rol, restricciones, autoverificación |
| Prompt | `Actúa como gerente de una guardería canina que no sabe estadística. Lee este resumen ejecutivo: [pegar sección 1 del informe]. Dime en 3 viñetas qué no entendiste y qué decisión tomarías. No inventes datos nuevos. Después revisa si alguna de tus viñetas contradice las cifras del texto.` |
| Herramienta y modelo | Claude · Claude Opus 5.5 · 04/12/2026 (corchete sin llenar: el asistente usó la sección 1 del informe) |
| Evidencia | Respuesta como gerente: (1) no entendió «Spearman ρ = 0.50», «χ², p < 0.001» ni «ρ = -0.071, p = 0.19»; (2) no entendió qué es densidad media o alta; (3) entendió que con 15 perros o más casi la mitad de los registros muestra estrés alto. Decisión: no pasar de 14 perros por espacio y poner a los perros nuevos en grupos pequeños. Autoverificación: «casi la mitad» aproxima el 42.7 %, no es un dato nuevo |
| Verificación | Con base en la respuesta, el resumen ejecutivo del informe define las tres densidades (baja ≤ 8, media 9 a 14, alta ≥ 15 perros), agrega el dato de densidad media y explica en palabras simples la correlación («relación moderada, en una escala de 0 a 1») y el valor p («no se explica por el azar»). Commit `528e2b2`. ☐ Leí el resumen nuevo y lo entiendo sin conocimientos de estadística |

### Apartado 9. Versionamiento y documentación

**R9 – Registro real**

| Campo | Contenido |
|---|---|
| Herramienta y modelo | Claude · Claude Opus 5.5 |
| Técnicas aplicadas | Contexto estructurado, restricciones (mensajes de commit exigidos) |
| Objetivo del prompt | Rama `feature/analytical-report`, 8 commits indicados, fusión con `develop` y `main`, etiqueta `v1.0.0`, README actualizado |
| Prompt completo y literal | R-EV09 |
| Evidencia | `git log --oneline --graph`; `README.md` |
| Verificación y ajustes | Se comprobó que cada mensaje de commit coincide con la tabla de la guía. **Aprendiz:** ☐ ejecutar `git push origin develop main feature/analytical-report --tags` y confirmar en GitHub que la etiqueta `v1.0.0` aparece |

### Apartado 10. Sustentación

**V10 – Simulación de preguntas del instructor (ejecutado, en curso)**

| Campo | Contenido |
|---|---|
| Herramienta y modelo | Claude · Claude Opus 5.5 · 04/12/2026 (corchete sin llenar: el asistente usó el informe y el notebook) |
| Técnicas aplicadas | Rol, contexto estructurado, few-shot; en el seguimiento, paso a paso y refinamiento iterativo |
| Prompt | `Actúa como instructor del SENA que evalúa mi proyecto de ciencia de datos. Te paso mi resumen ejecutivo y mi celda de prueba de hipótesis: [pegar]. Hazme 5 preguntas, una a la vez, sobre el código y las cifras, como esta: "¿Por qué usaste Spearman y no Pearson?". Espera mi respuesta antes de la siguiente y califícala de 1 a 5 con una corrección breve.` |
| Evidencia | Pregunta 1 del asistente: «¿Cómo se calcula el 21.5 % de estrés alto y por qué se usan 339 observaciones y no 360?». No supe responderla; envié un segundo prompt, **«paso a paso y en qué carpeta lo encuentro»**, y el asistente explicó: filtro `aptas = df[df["apta_analisis"]]` (Momento 3), columna `estres_alto` = nivel ≥ 2 (EV07) y `pct_alto = aptas["estres_alto"].mean() * 100` (Momento 4, sección 4.2), en `notebooks/analytical_report.ipynb`. Luego envié una captura de la celda de `aptas` y el asistente la explicó línea por línea |
| Verificación | ☑ Ubiqué y revisé la celda de `aptas` en el notebook (captura enviada). ☐ Revisé la celda de `pct_alto` y comprobé que niveles 2 + 3 suman 21.5 % en `freq_nivel`. Preguntas 2 a 5: *pendientes* |

### Apartado 11. Depuración

**R11 – Registro real**

| Campo | Contenido |
|---|---|
| Herramienta y modelo | Claude · Claude Opus 5.5 |
| Técnicas aplicadas | — (no hubo un prompt específico: las correcciones las hizo el asistente durante la tarea) |
| Objetivo del prompt | Resolver errores que aparecieron al ejecutar el notebook |
| Prompt completo y literal | R-EV09 (los errores se resolvieron dentro de la misma tarea) |
| Evidencia | Commits `ce5a576` a `3a064e4` |
| Verificación y ajustes | (1) En la EV07, `corrwith(method="spearman")` dependía de SciPy, que no estaba en `requirements.txt`; se reemplazó por la correlación de Pearson sobre rangos, que da el mismo resultado (ρ = 0.499). (2) En esta evidencia, las figuras exportadas tenían problemas de numeración y superposición (ver apartado 6). Cada corrección se validó volviendo a ejecutar todo el notebook sin errores. **Aprendiz:** ☐ registrar aquí cualquier error que aparezca al ejecutar el notebook en su equipo y cómo lo resolvió |

## 12. Cierre

### 12.1 Matriz de técnicas por apartado

R = usada en un prompt real de las actividades · E = en un prompt de verificación ya ejecutado (04/12/2026) · P = en un prompt pendiente de ejecutar.

| Técnica | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Zero-shot | P | | | | | | | | | | |
| Rol | E | E | E | | E | E | | E | | E | |
| Contexto estructurado | R E | R | R | R | R E | R | R | R | R | E | |
| Formato de salida | R E | R | | R | | | | R | | | |
| Restricciones | E | | R | | R | R E | | R E | R | | |
| Few-shot | | E | | | | | | | | E | |
| Paso a paso | | | E | | E | | | | | E | |
| Encadenamiento de prompts | R | R | R | R | R | | R | | | | |
| Refinamiento iterativo | | | | | | P | | | | E | |
| Autoverificación | | E | | | E | | | E | | | |

Técnicas aplicadas en prompts ya enviados: **9 distintas** (contexto estructurado, formato de salida, restricciones y encadenamiento en los prompts R; rol, few-shot, paso a paso, autoverificación y refinamiento iterativo en los prompts V ejecutados). Falta zero-shot, que se cubre al enviar V1a.

### 12.2 Errores de la IA detectados

| # | Error | Cómo se detectó | Corrección |
|---|---|---|---|
| 1 | La interpretación de la EV07 decía que el estrés «disminuye con la estadía, coherente con adaptación» y que el máximo estaba en «densidad alta + primeros días» | Al contrastar el texto con las salidas: ρ = -0.071 (muy débil) y la celda máxima era «Alta · Días 3-5» | Los textos se volvieron condicionales a las cifras y se reescribió la conclusión |
| 2 | Uso de `corrwith(method="spearman")`, que requiere SciPy, sin estar en `requirements.txt` | Revisión de dependencias | Correlación sobre rangos; en la EV09 se agregó `scipy` a `requirements.txt` |
| 3 | Figuras numeradas fuera de orden, un título superpuesto y una anotación que tapaba datos | Revisión visual de las figuras exportadas | Se corrigieron las cuatro figuras afectadas |
| 4 | Porcentaje acumulado de 100.1 % | Revisión de la tabla de frecuencias | Acumular antes de redondear |
| 5 | Una frase del informe atribuía a Beerda et al. (1997) el «hacinamiento», que el artículo no menciona con esa palabra | Comparación con el resumen del artículo | Se reformuló como «malas condiciones de alojamiento y ambientes sociales incontrolables o impredecibles» |

### 12.3 Reflexión final

> **Borrador para que la aprendiz lo revise y lo escriba con sus palabras.**

La IA aceleró la escritura del código, las figuras y el borrador del informe, pero cada salida tuvo que verificarse: dos interpretaciones exageraban o atribuían algo que los datos o la fuente no decían, y varias figuras necesitaron ajustes que solo se notan al mirarlas. Lo que más sirvió fue dar contexto completo (la guía, el repositorio y los resultados reales) y hacer que las cifras del texto salieran del código en lugar de escribirlas a mano. La responsabilidad sobre las decisiones sigue siendo mía: elegir Spearman por ser el estrés una variable ordinal, no imputar la variable de resultado y reconocer que los datos son simulados.

### 12.4 Declaración de uso responsable

> **Borrador: la aprendiz debe leerlo, marcar lo que sea cierto y firmarlo.**

- [ ] Usé Claude (Anthropic, modelo Claude Opus 5.5) para generar código, figuras y borradores de texto en las evidencias EV07 a EV09. Lo declaro en la metodología del informe y lo cito en sus referencias.
- [x] No compartí datos personales ni sensibles: los datasets son simulados y no identifican a personas ni a perros reales.
- [ ] Ejecuté el notebook de principio a fin en mi equipo y comprobé que las cifras del informe coinciden con sus salidas.
- [ ] Revisé que las funciones usadas existen en la documentación oficial de Pandas, Matplotlib y SciPy.
- [ ] Abrí cada referencia y confirmé que existe.
- [ ] Puedo explicar el código y las cifras de cada sección del notebook.

Firma: ______________________ Fecha: ____________
