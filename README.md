# Web Performance AI

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lorenacorreazamudio/web-performance-ai/blob/main/Web_Performance_AI.ipynb)

Proyecto final de Aprendizaje de Máquina I, Maestría en Inteligencia Artificial, Universidad de La Sabana.

**Pregunta:** ¿es posible anticipar el deterioro del rendimiento web (LCP del día siguiente) con modelos de aprendizaje automático entrenados solo con mediciones públicas de Lighthouse?

Todo el código está en [`Web_Performance_AI.ipynb`](Web_Performance_AI.ipynb). GitHub Actions solo ejecuta ese cuaderno cada día en modo `recolectar`.

## Cómo funciona

1. Cada día a las 6:17 a. m. (hora de Colombia), el flujo [`recolector_diario.yml`](.github/workflows/recolector_diario.yml) llama a la PageSpeed Insights API para cada URL de `datos/inventario/urls.csv`, en mobile y desktop.
2. Guarda en el repositorio el dataset consolidado, la tabla del día, la bitácora de intentos y los reportes de calidad.
3. Publica los JSON originales del día, comprimidos, en el release `datos-crudos`.
4. El cuaderno, en modo `analizar`, lee el dataset por URL. No necesita la API ni archivos locales.

## Dataset

| Archivo | URL directa |
| --- | --- |
| Dataset consolidado | `https://raw.githubusercontent.com/lorenacorreazamudio/web-performance-ai/main/datos/tabular/web_performance_dataset.csv` |
| Inventario de URLs | `https://raw.githubusercontent.com/lorenacorreazamudio/web-performance-ai/main/datos/inventario/urls.csv` |
| JSON crudos | Release `datos-crudos`, un `crudo_AAAA-MM-DD.tar.gz` por día |

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/lorenacorreazamudio/web-performance-ai/main/datos/tabular/web_performance_dataset.csv")
```

## Configuración del recolector (una sola vez)

1. **Settings → Secrets and variables → Actions → New repository secret**: nombre `PSI_API_KEY`, valor: tu clave de PageSpeed Insights.
2. Pestaña **Variables** (opcional):
   - `WPAI_SOLO_PILOTO`: `1` durante el piloto (por defecto), `0` para la muestra completa.
   - `WPAI_CORRIDAS_DIARIAS`: `1` (por defecto) o `3`, según la repetibilidad medida en el piloto.
   - `WPAI_TRABAJADORES`: solicitudes simultáneas (por defecto 6).
3. **Actions → Recolector diario PSI → Run workflow**. El primer día del piloto elige el modo `piloto_repetibilidad`.

## Trabajar en tu computador

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab Web_Performance_AI.ipynb
```

En modo `analizar` (por defecto) el cuaderno lee el dataset desde GitHub: no necesita la API key ni archivos locales. La recolección la hace solo GitHub Actions.

## Limitaciones del programador

GitHub puede retrasar los flujos programados en horas de alta demanda, y desactiva los programados en repositorios sin actividad durante 60 días. Revisa la pestaña Actions cada mañana; si una ronda falla, ejecútala a mano: solo pide lo que falta.
