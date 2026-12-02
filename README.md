# Tarea_Los_5_arquetipos

Repositorio de 5 historias de datos (data stories) construidas en Jupyter Notebooks, cada una basada en uno de los 5 arquetipos narrativos: Transformación, Contraste (tiempo), Advertencia, Caso Atípico y Promesa vs. Realidad. El objetivo es practicar comunicación de ciencia de datos combinando narrativa en Markdown con visualizaciones en Python (matplotlib/seaborn), usando únicamente fuentes de datos abiertas y accesibles.

| Arquetipo | Título tentativo | Notebook | Estado |
|-----------|------------------|----------|--------|
| Transformación | [Título tentativo — pendiente de definir] | `1_transformacion_*/analisis.ipynb` | Pendiente de revisión |
| Contraste (tiempo) | [Título tentativo — pendiente de definir] | `2_contraste_*/analisis.ipynb` | Pendiente de revisión |
| Advertencia | [Título tentativo — pendiente de definir] | `3_advertencia_*/analisis.ipynb` | Pendiente de revisión |
| Caso Atípico | [Título tentativo — pendiente de definir] | `4_caso_atipico_*/analisis.ipynb` | Pendiente de revisión |
| Promesa vs. Realidad | [Título tentativo — pendiente de definir] | `5_promesa_realidad_*/analisis.ipynb` | Pendiente de revisión |

> **Nota de la crítica de arquetipos (Parte 1):** los arquetipos más sólidos para este repo son **Transformación**, **Contraste (tiempo)** y **Advertencia**. **Caso Atípico** y **Promesa vs. Realidad** presentan mayor riesgo narrativo y de datos. Si se debe descartar uno, el candidato es **Promesa vs. Realidad** por depender de una "promesa" documentada que a menudo no existe como dato numérico estructurado. Esta nota no elimina ninguna fila; se conserva para trazabilidad.

## Estructura del repositorio

```
Tarea_Los_5_arquetipos/
├── README.md                      # Este archivo: descripción, tabla de historias, estructura, requisitos, fuentes
├── .gitignore                     # Archivos y carpetas ignorados por git
├── .gitattributes                 # Normalización de finales de línea y manejo de notebooks/binarios
├── requirements.txt               # Dependencias de Python para reproducir el entorno
├── docs/
│   ├── .gitkeep                   # Mantiene la carpeta vacía versionada
│   └── 00_indice.md               # Índice de las 5 historias con enlaces a cada notebook
├── 1_transformacion_*/            # Historia 1: Transformación
│   ├── analisis.ipynb             # Notebook ejecutado con Markdown + Python
│   └── datos/                     # Datos crudos usados (CSV/JSON)
├── 2_contraste_*/                 # Historia 2: Contraste (tiempo)
│   ├── analisis.ipynb
│   └── datos/
├── 3_advertencia_*/               # Historia 3: Advertencia
│   ├── analisis.ipynb
│   └── datos/
├── 4_caso_atipico_*/              # Historia 4: Caso Atípico
│   ├── analisis.ipynb
│   └── datos/
└── 5_promesa_realidad_*/          # Historia 5: Promesa vs. Realidad
    ├── analisis.ipynb
    └── datos/
```

Cada carpeta de historia contiene su notebook `analisis.ipynb` y una subcarpeta `datos/` con los archivos CSV/JSON descargados de fuentes abiertas.

## Requisitos

- Python 3.10 o superior
- Jupyter Notebook o JupyterLab
- Librerías de Python: `pandas`, `matplotlib`, `seaborn`, `numpy`, `nbconvert`, `nbclient`

Ver `requirements.txt` para las versiones exactas.

## Cómo ejecutar los notebooks

1. Clona este repositorio o descárgalo como ZIP.
2. Crea un entorno virtual (opcional pero recomendado):
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # En Windows: .venv\Scripts\activate
   ```
3. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
4. Inicia Jupyter:
   ```bash
   jupyter notebook
   ```
5. Abre cualquiera de los carpetas numeradas (`1_transformacion_*`, `2_contraste_*`, etc.) y ejecuta `analisis.ipynb` celda por celda.

Los datos ya están descargados dentro de cada subcarpeta `datos/`; no se requiere conexión a internet para ejecutar los notebooks una vez clonados.

## Fuentes de datos

| Historia | Dataset | Institución | Enlace | Licencia |
|----------|---------|-------------|--------|----------|
| 1. Transformación | Electricity production by source | Our World in Data / Ember | https://ourworldindata.org/grapher/electricity-production-by-source.csv | CC BY (OWID) |
| 2. Contraste (tiempo) | Access to electricity (% of population) | Banco Mundial | https://api.worldbank.org/v2/country/RWA/indicator/EG.ELC.ACCS.ZS | CC BY 4.0 (Banco Mundial) |
| 3. Advertencia | CO₂ emissions per capita | Our World in Data | https://ourworldindata.org/grapher/co2-emissions-per-capita.csv | CC BY (OWID) |
| 4. Caso Atípico | Current health expenditure per capita / Life expectancy at birth | Banco Mundial | https://api.worldbank.org/v2/country/all/indicator/SH.XPD.CHEX.PC.CD | CC BY 4.0 (Banco Mundial) |
| 5. Promesa vs. Realidad | Primary energy consumption by source | Our World in Data | https://ourworldindata.org/grapher/primary-energy-consumption-by-source.csv | CC BY (OWID) |

Los archivos CSV/JSON ya están incluidos en cada subcarpeta `datos/` para reproducibilidad offline.

## Autoría y licencia

Autor: Jorge Luis Bolaño Perdomo - Estudiante de Comunicación de Ciencia de Datos (Tarea: Los 5 arquetipos)

Este repositorio se publica bajo la licencia **MIT**. Se elige MIT porque es permisiva, breve y adecuada para trabajos académicos que desean permitir reuso, modificación y distribución sin restricciones copyleft. Los datos incluidos provienen de fuentes abiertas con sus propias licencias (indicadas arriba) y no forman parte de la licencia del código de este repo.

---

*README generado como parte de la estructura profesional del repositorio de las 5 data stories.*
