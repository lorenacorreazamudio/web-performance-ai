# Web Performance AI

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lorenacorreazamudio/web-performance-ai/blob/main/Web_Performance_AI.ipynb)

Proyecto final de Aprendizaje de Máquina I, Maestría en Inteligencia Artificial, Universidad de La Sabana. Wendy Lorena Correa y Jorge Andrés Jiménez.

**Pregunta:** ¿es posible anticipar el rendimiento web (LCP de la siguiente ronda de medición) y su deterioro con modelos de aprendizaje automático entrenados solo con mediciones públicas de Lighthouse?

Todo el código, los resultados y su interpretación están en [`Web_Performance_AI.ipynb`](Web_Performance_AI.ipynb), que se entrega ya ejecutado. Para volver a ejecutarlo basta con abrirlo en Colab y elegir *Ejecutar todas*: no necesita API key ni archivos locales.

## Diseño de la recolección

- **Muestra:** 13 comercios electrónicos × 12 URLs (home, ofertas, 4 PLP, 4 PDP, SRP y contenido) × 2 dispositivos (mobile y desktop) = 312 mediciones por ronda.
- **Ciclo:** un día completo con una ronda cada 2 horas: 16 rondas entre el 12 de diciembre (14 h) y el 13 de diciembre de 2026 (20 h), hora de Colombia. Así cada tienda, tipo de página y dispositivo tiene varias mediciones repartidas en todas las franjas del día, de las que se obtiene un valor típico y las series temporales para el pronóstico.
- **Fuente:** API pública de PageSpeed Insights v5 (Lighthouse 13.7.0), consumida desde GitHub Actions con la clave guardada como secreto cifrado del repositorio. La sección 10 del cuaderno describe el proceso y la metodología. La recolección terminó; el código del recolector ya no está en el cuaderno y se conserva en el historial del repositorio (commit `11987d8`).

## Dataset

El cuaderno lee la versión final fijada en el commit `11987d8`, de modo que los resultados son reproducibles.

| Archivo | URL directa |
| --- | --- |
| Dataset consolidado | `https://raw.githubusercontent.com/lorenacorreazamudio/web-performance-ai/11987d8e9842690aa32e6f634cfe9b441ae39e51/datos/tabular/web_performance_dataset.csv` |
| Diccionario de datos | `datos/tabular/data_dictionary.csv` |
| Inventario de URLs | `datos/inventario/urls.csv` y `datos/inventario/websites.csv` |
| JSON crudos | Release `datos-crudos`, un `crudo_AAAA-MM-DD.tar.gz` por día |

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/lorenacorreazamudio/web-performance-ai/11987d8e9842690aa32e6f634cfe9b441ae39e51/datos/tabular/web_performance_dataset.csv")
```

## Trabajar en tu computador

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab Web_Performance_AI.ipynb
```
