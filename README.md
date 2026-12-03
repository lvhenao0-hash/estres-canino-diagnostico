# Estrés canino en guarderías

**Aprendiz:** Laura Vanessa Henao López · **Ficha:** 3169901 · **Versión final:** `v1.0.0`

Proyecto de ciencia de datos sobre el bienestar de los perros durante su estadía en guarderías: desde el diagnóstico de calidad de los datos hasta un informe analítico que responde la pregunta del proyecto, con el apoyo documentado de asistentes de inteligencia artificial.

## Pregunta analítica
¿Existe relación entre el número de perros por espacio y los días de estadía con el nivel de estrés observado en perros alojados en una guardería canina?

## Resultados
**Sí con el número de perros por espacio; con los días de estadía la relación es muy débil.** En 339 observaciones de 60 perros, el porcentaje de observaciones con estrés alto (nivel 2 o 3) pasa de **5.5 %** con 8 perros o menos en el espacio a **42.7 %** con 15 o más (Spearman ρ = 0.50; chi-cuadrado, p < 0.001). Los perros que van por primera vez a una guardería son los más afectados (66 % de estrés alto con densidad alta). Los días de estadía solo muestran una leve baja desde el día 6 (ρ = -0.071, p = 0.19).

![Distribución del nivel de estrés según la densidad del espacio](reports/figures/stress_distribution_by_density.png)

![Estrés alto según densidad y experiencia previa](reports/figures/high_stress_by_density_first_time.png)

**Recomendaciones:** aforo máximo de 14 perros por espacio, protocolo de ingreso en espacios de baja densidad para perros primerizos y lista de chequeo diaria de señales de estrés.

Informe completo: [`reports/analytical_report.md`](reports/analytical_report.md) · [PDF](reports/analytical_report.pdf)
Bitácora de uso de IA: [`prompts.md`](prompts.md)

> Los datos son **simulados** (generados con `scripts/generar_datos_ejemplo.py`) con la misma estructura que tendrán las observaciones reales. Los resultados sirven para validar el procedimiento, no para sacar conclusiones sobre una guardería real.

## Evidencias
| Actividad | Entregable |
|---|---|
| EV05 – Diagnóstico de calidad de datos | `notebooks/data_quality.ipynb`, `reports/data_quality.md` |
| EV07 – Preparación, limpieza y estructuración | `notebooks/data_preparation.ipynb`, `data/processed/` |
| EV09 – Informe analítico con apoyo de IA | `notebooks/analytical_report.ipynb`, `reports/analytical_report.md/.pdf`, `reports/figures/`, `prompts.md` |

## Datos
| Archivo | Contenido |
|---|---|
| `data/raw/perros_ingreso.csv` | Ficha de ingreso: edad, sexo, primera vez, fecha de ingreso, días de estadía (1 fila por perro) |
| `data/raw/observaciones_estres.csv` | Observación diaria: perros en el espacio, señales de estrés y nivel de estrés 0-3 (1 fila por perro y día) |
| `data/processed/stress_observations_merged.csv` | **Dataset analítico**: observaciones limpias + ficha + variables derivadas (360 filas, 21 columnas) |
| `data/processed/dogs_clean.csv`, `observations_clean.csv`, `dog_summary.csv`, `cleaning_log.csv` | Tablas limpias, resumen por perro y registro de cada transformación |

El diccionario de datos está en el notebook `analytical_report.ipynb` y en la tabla 1 del informe.

## Estructura del repositorio
```
estres-canino-diagnostico/
├── README.md
├── prompts.md                       # bitácora de prompts (EV09)
├── .gitignore
├── requirements.txt
├── data/
│   ├── raw/                         # datos originales, sin modificar
│   └── processed/                   # datos limpios y consolidados (EV07)
├── notebooks/
│   ├── data_quality.ipynb           # EV05
│   ├── data_preparation.ipynb       # EV07
│   └── analytical_report.ipynb      # EV09
├── reports/
│   ├── data_quality.md
│   ├── analytical_report.md
│   ├── analytical_report.pdf
│   └── figures/                     # 9 figuras del informe
└── scripts/
    └── generar_datos_ejemplo.py
```

## Cómo reproducir el análisis
```bash
git clone https://github.com/lvhenao0-hash/estres-canino-diagnostico.git
cd estres-canino-diagnostico
python -m venv .venv
.venv\Scripts\activate          # en Windows  (en Linux/Mac: source .venv/bin/activate)
pip install -r requirements.txt
jupyter lab
```
Ejecutar en orden, con *Restart Kernel and Run All*:
1. `notebooks/data_quality.ipynb` – diagnóstico de calidad.
2. `notebooks/data_preparation.ipynb` – genera `data/processed/`.
3. `notebooks/analytical_report.ipynb` – análisis, figuras en `reports/figures/` y cifras del informe.

## Flujo de trabajo en Git
`main` (versión entregada, etiqueta `v1.0.0`) ← `develop` (integración) ← ramas `feature/project-data-preparation` (EV07) y `feature/analytical-report` (EV09).
