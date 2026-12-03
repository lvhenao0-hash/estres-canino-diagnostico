# Estrés canino en guarderías: calidad y preparación de datos

**Aprendiz:** Laura Vanessa Henao · **Ficha:** 3169901

| Actividad | Entregable |
|---|---|
| GA1-220501094-01-AA1-EV05 – Diagnóstico de calidad de datos | `notebooks/data_quality.ipynb`, `reports/data_quality.md` |
| GA1-220501094-01-AA1-EV07 – Preparación, limpieza y estructuración de datos con Pandas | `notebooks/data_preparation.ipynb`, `data/processed/` |

## Descripción
Proyecto de ciencia de datos sobre el bienestar de los perros durante su estadía en guarderías. El repositorio contiene el diagnóstico de calidad de los datasets y su preparación (limpieza, análisis y estructuración) con Python y Pandas, para dejar un dataset confiable con el cual continuar el proyecto.

## Pregunta analítica
¿Existe relación entre el número de perros por espacio y los días de estadía con el nivel de estrés observado en perros alojados en una guardería canina?

## Fuentes de datos
| Archivo | Contenido | Granularidad |
|---|---|---|
| `data/raw/perros_ingreso.csv` | Ficha de ingreso: edad, sexo, primera vez en guardería, fecha de ingreso, días de estadía | 1 fila por perro |
| `data/raw/observaciones_estres.csv` | Observaciones diarias: perros en el espacio, señales de estrés y nivel de estrés (0 a 3) | 1 fila por perro y día |

> Los archivos son **datos de ejemplo simulados**, creados con `scripts/generar_datos_ejemplo.py`, con problemas de calidad incluidos a propósito. Para el proyecto real se reemplazan por las observaciones recolectadas, con los mismos nombres y columnas, y los notebooks se ejecutan igual. Los archivos de `data/raw/` no se modifican: toda la limpieza se hace sobre copias.

## Estructura
```
estres-canino-diagnostico/
├── README.md
├── .gitignore
├── requirements.txt
├── data/
│   ├── raw/                         # datasets originales (sin modificar)
│   │   ├── perros_ingreso.csv
│   │   └── observaciones_estres.csv
│   └── processed/                   # datasets limpios y estructurados (EV07)
│       ├── dogs_clean.csv
│       ├── observations_clean.csv
│       ├── stress_observations_merged.csv
│       ├── dog_summary.csv
│       └── cleaning_log.csv
├── notebooks/
│   ├── data_quality.ipynb           # diagnóstico de calidad (EV05)
│   └── data_preparation.ipynb       # limpieza, análisis y estructuración (EV07)
├── reports/
│   └── data_quality.md              # informe del diagnóstico (EV05)
└── scripts/
    └── generar_datos_ejemplo.py
```

## Transformaciones realizadas (EV07)

### Limpieza y estandarización
Funciones reutilizables encadenadas con `pipe()`; cada cambio queda registrado en `data/processed/cleaning_log.csv` y se valida con `assert`.

| Dataset | Problema | Tratamiento |
|---|---|---|
| perros | 1 fila duplicada | `drop_duplicates()` |
| perros | `sexo` con 4 escrituras | `strip()` + `capitalize()` → Macho / Hembra |
| perros | `primera_vez_guarderia`: «Si» sin tilde y 4 faltantes | «Sí» / «No»; faltantes como categoría «Sin dato» |
| perros | `fecha_ingreso` como texto | `pd.to_datetime(format="%d/%m/%Y")` |
| perros | 2 edades imposibles y 5 faltantes | Imposibles → NaN; imputación con la mediana y bandera `edad_anios_imputada` |
| obs | 2 filas duplicadas | `drop_duplicates()` |
| obs | `perros_en_espacio` con texto («12 perros», «ocho») | Conversión a número y tipo `Int64` |
| obs | `perros_en_espacio` = 120 (atípico) | NaN (fuera del rango 1-30) |
| obs | `nivel_estres` fuera de 0-3 | NaN |
| obs | `perro_id` P999 sin ficha | Recuperado como P056 (las observaciones anterior y siguiente son de ese perro) |
| obs | `dia_estadia` = 0 | Corregido según la secuencia de días del perro |
| obs | Faltantes en `perros_en_espacio`, `nivel_estres` y `jadeo` | Se conservan como NaN: son la variable explicativa y la de resultado, imputarlas inventaría la relación que se estudia |

### Filtrado, agrupación e indicadores
- Filtros con condiciones booleanas, `isin()`, `between()` y `query()`; ordenamiento con `sort_values()`.
- Categorías: densidad (Baja ≤ 8, Media 9-14, Alta ≥ 15 perros), etapa de la estadía (días 1-2, 3-5, 6+) y estrés alto (nivel ≥ 2).
- Indicadores con `groupby()` + `agg()` y tablas dinámicas: estrés promedio y % de estrés alto por densidad y por etapa, correlación de Spearman y señales de estrés promedio.

### Combinación y estructuración
- `merge()` muchos a uno entre observaciones y ficha (`validate="many_to_one"`, `indicator=True`), con validación de claves y conteo de filas.
- Dataset consolidado con fecha de cada observación, variables de control y la bandera `apta_analisis`.
- Resumen por perro (`groupby()` + `merge()` uno a uno).

### Datasets procesados
| Archivo | Descripción |
|---|---|
| `dogs_clean.csv` | Ficha de ingreso limpia (60 perros) |
| `observations_clean.csv` | Observaciones limpias (360) |
| `stress_observations_merged.csv` | **Dataset principal para continuar el proyecto**: observaciones + ficha + variables derivadas (360 filas; 339 aptas para el análisis) |
| `dog_summary.csv` | Una fila por perro con sus indicadores de estrés |
| `cleaning_log.csv` | Registro de cada transformación aplicada |

### Resultados principales
| Indicador | Valor |
|---|---|
| Estrés promedio con densidad alta vs. baja | 1.37 vs. 0.51 |
| % de observaciones con estrés alto (densidad alta vs. baja) | 42.7 % vs. 5.5 % |
| Estrés promedio días 1-2 vs. día 6+ | 0.97 vs. 0.80 |
| Spearman perros en el espacio – estrés | 0.499 (moderada) |
| Spearman día de estadía – estrés | −0.071 (muy débil) |

La densidad del espacio es el factor que más se asocia al estrés; los días de estadía muestran solo una leve disminución desde el día 6. Al ser datos observacionales de una sola guardería, se habla de relación y no de causa.

## Cómo ejecutar
```bash
git clone https://github.com/lvhenao0-hash/estres-canino-diagnostico.git
cd estres-canino-diagnostico
git checkout develop
python -m venv .venv
.venv\Scripts\activate          # en Windows  (en Linux/Mac: source .venv/bin/activate)
pip install -r requirements.txt
jupyter lab
```
1. `notebooks/data_quality.ipynb` – diagnóstico de calidad (*Run All*).
2. `notebooks/data_preparation.ipynb` – limpieza, análisis y estructuración (*Run All*). Regenera los archivos de `data/processed/`.

Para regenerar los datos de ejemplo: `python scripts/generar_datos_ejemplo.py`.

## Flujo de trabajo en Git
- `main`: versión entregada de EV05.
- `develop`: rama de integración.
- `feature/project-data-preparation`: desarrollo de EV07, fusionada en `develop`.
