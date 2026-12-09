# Gestión Integral de Flota Vehicular y Eficiencia Operativa

Proyecto Final Integrador (nivel avanzado) · Autora: Florencia Perotti

## Pregunta central
¿Por qué los costos operativos aumentan más rápidamente que la actividad y qué factores podrían estar afectando la eficiencia y el desempeño de la flota?

**Período analizado:** enero de 2023 a junio de 2026 (corte de información: 30/06/2026). Las comparaciones entre años se hacen siempre enero-junio contra enero-junio, porque 2026 solo tiene seis meses.

## Entregables
- **Dashboard ejecutivo (Looker Studio):** https://datastudio.google.com/reporting/0fbeae88-d544-43d4-ad59-8870314f6974
- **Informe técnico:** [`04_Entregables/Informe_Tecnico.md`](04_Entregables/Informe_Tecnico.md)
- **Notebook de análisis:** [`03_Notebook_Python/01_Analisis_Exploratorio.ipynb`](03_Notebook_Python/01_Analisis_Exploratorio.ipynb)
- **Video ejecutivo:** https://drive.google.com/drive/folders/114LEik7wh9c_OgVBeOwekGw-fqUg654e?usp=sharing

## Estructura del proyecto
```
01_Datos_Originales/    21 archivos fuente (CSV y JSON), sin modificar
02_Datos_Procesados/    tablas limpias, bitácora de tratamientos y tablas para el tablero (para_looker/)
03_Notebook_Python/     notebook de análisis
04_Entregables/         informe técnico y gráficos de apoyo
```

## Cómo reproducir el análisis
1. Instalar Python 3 con `pandas`, `numpy` y `matplotlib`, y abrir el notebook en Jupyter o Visual Studio Code.
2. Ejecutar `03_Notebook_Python/01_Analisis_Exploratorio.ipynb` de punta a punta (*Restart and Run All*). Las rutas son relativas a la carpeta del proyecto.
3. El notebook regenera las tablas de `02_Datos_Procesados/` y los dos archivos que alimentan el tablero: `looker_agregado_mensual.csv` y `looker_unidades.csv`.

## Criterios principales
- Los kilómetros se calculan a nivel viaje para evitar duplicaciones al unir servicios y viajes.
- Los costos provienen de `gastos_operativos`, actualizados a pesos comparables con un factor interno (no es un índice oficial).
- Solo se completan faltantes con reglas verificadas al 100 %; cada tratamiento queda registrado en la bitácora.
- Se separan datos, hallazgos, hipótesis, conclusiones y recomendaciones. Las relaciones observadas son asociaciones y no prueban causas.

## Herramientas
Python (pandas, numpy, matplotlib), Jupyter en Visual Studio Code, Looker Studio, Markdown, GitHub y Zoom. Se usó Claude (Anthropic) como asistente, según se detalla en la sección 6 del informe técnico.
