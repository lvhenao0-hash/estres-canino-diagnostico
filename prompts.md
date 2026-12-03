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

## Registros

Plantilla de cada registro:

| Campo | Contenido |
|---|---|
| Herramienta y modelo | |
| Técnicas aplicadas | |
| Objetivo del prompt | |
| Prompt completo y literal | |
| Evidencia | commit, celda del notebook, figura o sección del informe |
| Verificación y ajustes | |

### Apartado 1. Planteamiento
### Apartado 2. Diccionario de datos
### Apartado 3. Carga y validación
### Apartado 4. Análisis univariado
### Apartado 5. Análisis bivariado
### Apartado 6. Visualización
### Apartado 7. Hallazgos
### Apartado 8. Informe analítico
### Apartado 9. Versionamiento y documentación
### Apartado 10. Sustentación
### Apartado 11. Depuración

## 12. Cierre
### 12.1 Matriz de técnicas por apartado
### 12.2 Errores de la IA detectados
### 12.3 Reflexión final
### 12.4 Declaración de uso responsable
