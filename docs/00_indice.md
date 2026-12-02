# Índice de las 5 historias de datos

Este archivo lista las 5 historias de datos (data stories) del proyecto, una por arquetipo narrativo, y enlaza a cada notebook de Jupyter.

| # | Arquetipo | Título tentativo | Notebook | Estado |
|---|-----------|------------------|----------|--------|
| 1 | Transformación | [TBD — pendiente de definir] | `1_transformacion_*/analisis.ipynb` | Pendiente de revisión |
| 2 | Contraste (tiempo) | [TBD — pendiente de definir] | `2_contraste_*/analisis.ipynb` | Pendiente de revisión |
| 3 | Advertencia | [TBD — pendiente de definir] | `3_advertencia_*/analisis.ipynb` | Pendiente de revisión |
| 4 | Caso Atípico | [TBD — pendiente de definir] | `4_caso_atipico_*/analisis.ipynb` | Pendiente de revisión |
| 5 | Promesa vs. Realidad | [TBD — pendiente de definir] | `5_promesa_realidad_*/analisis.ipynb` | Pendiente de revisión |

## Notas de la crítica de arquetipos (Parte 1)

- Los arquetipos más sólidos y recomendados son: **Transformación**, **Contraste (tiempo)** y **Advertencia**.
- **Caso Atípico** y **Promesa vs. Realidad** presentan mayor riesgo narrativo y de datos.
- Si se debe descartar uno, el candidato es **Promesa vs. Realidad** (ver nota en README.md).

## Cómo usar este índice

Cada notebook contiene:
1. Celdas de Markdown con la narrativa de la historia.
2. Celdas de Python con `pandas`, `matplotlib` y `seaborn` para cargar, procesar y visualizar los datos.
3. Los archivos de datos están en la subcarpeta `datos/` de cada historia.

Ejecutar con:
```bash
jupyter notebook
```
y abrir el `analisis.ipynb` de la historia deseada.
