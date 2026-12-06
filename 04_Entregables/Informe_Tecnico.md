# Informe técnico
## Proyecto Final Integrador: Gestión Integral de Flota Vehicular y Eficiencia Operativa

**Autora:** Florencia Perotti
**Nivel:** Avanzado
**Período analizado:** enero de 2023 a junio de 2026 (corte de información: 30/06/2026)
**Pregunta central:** ¿Por qué los costos operativos aumentan más rápidamente que la actividad y qué factores podrían estar afectando la eficiencia y el desempeño de la flota?

**Recursos del proyecto**
- Notebook de trabajo: `03_Notebook_Python/01_Analisis_Exploratorio.ipynb`
- Datos preparados: `02_Datos_Procesados/`
- Dashboard ejecutivo (Looker Studio): https://datastudio.google.com/reporting/0fbeae88-d544-43d4-ad59-8870314f6974
- Repositorio: (https://github.com/florperottifp-code/proyecto-final-flota-vehicular)

Este informe documenta cómo se desarrolló el trabajo. Los resultados y las recomendaciones para la Gerencia se presentan en el video ejecutivo, por lo que aquí solo se incluye un resumen de indicadores para poder verificar el procedimiento.

---

## 1. Herramientas utilizadas

| Herramienta | Función en el proyecto |
|---|---|
| Python 3 (entorno virtual `.venv`) con `pandas`, `numpy` y `matplotlib` | Carga, control de calidad, limpieza, integración de las 21 fuentes, cálculo de indicadores y gráficos de apoyo. |
| Jupyter Notebook en Visual Studio Code | Documentación del proceso completo: cada paso queda con su código, su salida y su conclusión. |
| Archivos CSV | Entrada (`01_Datos_Originales`), tablas preparadas (`02_Datos_Procesados`) y tablas de salida para el tablero (`para_looker`). |
| Looker Studio | Dashboard ejecutivo de seis páginas, alimentado con los CSV generados desde Python. |
| Markdown | Este informe y las conclusiones del notebook. |
| GitHub | Publicación del proyecto (datos originales y procesados, notebook, informe y gráficos) en un repositorio público, con un README que explica la estructura de carpetas. La carga se hizo desde la interfaz web. |

También se evaluó Power BI: se prepararon las medidas DAX equivalentes, pero se eligió Looker Studio por capacidad del equipo de trabajo y por la facilidad de compartir el tablero en un navegador.

**Estructura del proyecto**

```
01_Datos_Originales/    21 archivos fuente, sin modificar
02_Datos_Procesados/    tablas limpias, bitácora de tratamientos y tablas para el tablero
03_Notebook_Python/     notebook de análisis
04_Entregables/         gráficos, informe y recursos de entrega
```

Las rutas son relativas, de modo que el notebook se reproduce ejecutándolo de punta a punta (*Restart and Run All*).

---

## 2. Preparación e integración de los datos

El trabajo comenzó con la lectura del Manual de Procedimientos y del Diccionario de Datos. Los datos se cargaron como texto (`dtype=str`) para evitar conversiones automáticas y se convirtieron a su tipo definitivo en un paso posterior y controlado.

**2.1 Control de calidad inicial**
- Los 21 archivos coinciden con el diccionario en cantidad de filas y columnas.
- No hay claves primarias duplicadas ni filas totalmente duplicadas.
- Hay faltantes de baja incidencia (menos del 1 %) en numerosas columnas. Tres columnas con muchos nulos responden a reglas del negocio y no se imputan: `odometro_objetivo_km` (100 %), `id_orden` en el historial de estados (96,4 %) e `id_programacion` en órdenes de trabajo (28,1 %).

**2.2 Normalización y tipificación** (sobre una copia, `limpio`, que preserva los datos cargados)
- Categorías: se quitaron espacios sobrantes, se pasó a mayúsculas y se reemplazaron espacios internos por guion bajo.
- Identificadores `id_*`: pasados a mayúsculas.
- Localidades de origen y destino: unificadas a una forma canónica.
- Fechas: venían en dos formatos (ISO y DD/MM/AAAA); se interpretaron ambos y se verificó la conversión contrastando la salida prevista con la salida real de los viajes.
- Columnas numéricas: convertidas sin pérdidas ni valores negativos.

**2.3 Integridad referencial**
- Se controlaron 31 relaciones entre tablas. Antes de normalizar los identificadores había 798 registros con vínculos rotos por diferencias de mayúsculas y minúsculas; después, ninguna clave huérfana.
- La referencia polimórfica de costos (`tipo_origen` + `id_origen`) se resuelve al 100 % hacia viajes, cargas de combustible y detalle de órdenes.
- `servicios_viajes` coincide exactamente con los pares servicio-viaje de `entregas`.

**2.4 Tratamiento de faltantes**
- Criterio: solo se completan datos con reglas verificadas en el 100 % de los registros informados (por ejemplo, `en_plazo` a partir de las fechas; la base del vehículo para completar la base de un viaje o gasto; el tipo de orden para clasificar gastos de taller).
- Lo que no tiene regla de recuperación queda como `SIN_DATO` o vacío. No se imputaron valores.
- Cada tratamiento queda registrado en la bitácora `bitacora_tratamientos.csv` (tabla, columna, regla y cantidad de registros).
- Se recuperaron 410 estados faltantes del historial de flota, base de la medición de disponibilidad.

**2.5 Conciliación de costos**
- De 26.414 gastos con documento monetario de origen (combustible y taller), 26.221 coinciden con el importe del documento, 49 con importe faltante se recuperaron desde su origen y 93 presentan diferencias (en total $1.451.518, el 0,035 % del importe nominal).
- Se conservó el importe del gasto, que es el nivel de consolidación definido por el diccionario, y las diferencias quedaron marcadas.
- 102 gastos de viaje (peajes, lavado y otros) quedan sin importe, porque no existe documento de origen con monto (0,11 % del total).

**2.6 Tablas para el tablero**
Desde el notebook se exportan dos tablas: `looker_agregado_mensual.csv` (880 filas × 47 columnas, una fila por mes, base y categoría) y `looker_unidades.csv` (180 filas, una por vehículo). Las cifras del tablero se contrastaron con las del notebook.

---

## 3. Metodología de análisis

**3.1 Criterios generales**
- **Comparación entre períodos:** 2026 tiene solo seis meses, por lo que todas las comparaciones interanuales se hacen enero-junio contra enero-junio.
- **Costos:** solo se usa `gastos_operativos` (la tabla `referencias_costos` se usa únicamente para conciliar y recuperar importes).
- **Comparabilidad en pesos:** los importes se actualizan con el factor `factor_a_base_2026_06` de la tabla de índices, que es un factor interno de comparabilidad y no un índice oficial.
- **Granularidad:** los kilómetros se calculan siempre a nivel viaje. Sumarlos después de unir con `servicios_viajes` los sobrestimaría un 23,3 %, porque un servicio se ejecuta en 1 o 2 viajes y un viaje atiende entre 1 y 4 servicios.
- **Afirmaciones:** se separan datos, hallazgos, hipótesis, conclusiones y recomendaciones. No se afirman relaciones causales.

**3.2 Indicadores principales**

| Indicador | Cálculo |
|---|---|
| Km sin carga (%) | km de viajes sin carga / km totales |
| Ocupación de la capacidad (%) | kg transportados en viajes cargados / capacidad de carga de esos viajes |
| Disponibilidad (%) | 1 − horas inmovilizadas / horas programadas. Las horas inmovilizadas suman fuera de servicio, mantenimiento programado y reparación correctiva dentro de la jornada planificada (lunes a viernes de 7 a 19, sábados de 7 a 13, sin domingos). Los intervalos se recortan al corte. |
| Costo por km, por servicio | costo comparable / km, costo comparable / servicios |
| Precio real del litro | importe comparable de las cargas con litros e importe / litros |
| Consumo (litros cada 100 km) | Método 1: litros cargados / km. Método 2: intervalos entre cargas completas con odómetro, filtrando intervalos de 200 a 2.000 km (12.606 intervalos válidos; 302 lecturas atípicas descartadas). |
| Preventivos y correctivos cada 100 mil km | órdenes de cada tipo / km × 100.000 |
| Entregas fuera de plazo (%) | entregas fuera de plazo / entregas |
| Fuera de plazo comparable (%) | entregas con demora de hasta 30 días / entregas evaluables a 30 días (no depende del corte) |

**3.3 Descomposición del aumento de costos (Python)**
El costo total se descompone como `servicios × km por servicio × costo por km`. Para repartir el aumento entre los tres factores se usan participaciones logarítmicas, que suman exactamente el 100 %: servicios 37,8 %, km por servicio 41,4 % y costo por km 20,8 %.

**3.4 Relaciones entre variables (Python)**
- Correlación de Spearman, calculada dentro de cada categoría de vehículo, entre el costo por km y el consumo, los correctivos, la disponibilidad, los km sin carga y la puntualidad.
- Para relacionar disponibilidad y cumplimiento entre bases, se trabajó con un panel base-mes quitando el efecto común de cada mes (sin tendencia). Con esa corrección la correlación es 0,08.

**3.5 Unidades para revisar (Python)**
Para cada categoría de vehículo se marcan como alerta los valores dentro del 10 % más desfavorable: costo por km alto, consumo alto, correctivos por km altos, disponibilidad baja e incumplimiento de plazos alto. Cada unidad acumula de 0 a 5 alertas. Resultado: 113 unidades con 0 alertas, 47 con 1, 12 con 2, 6 con 3 y 2 con 4.

**3.6 Dashboard**
Seis páginas (resumen ejecutivo, actividad y utilización, costos y combustible, mantenimiento y disponibilidad, cumplimiento comercial y unidades para revisar). Un filtro fijo `semestre = Ene-Jun` asegura que cada año cuente seis meses. Las tarjetas muestran 2026 contra el mismo período de 2025. Los indicadores se calcularon como campos calculados sobre sumas (por ejemplo, `SUM(km_sin_carga) / SUM(km)`), para que los porcentajes sean correctos al agregar.

**3.7 Resumen de indicadores clave (Ene-Jun)**

| Indicador | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|
| Servicios | 14.378 | 15.583 | 17.576 | 18.469 |
| Costo comparable (millones de $) | 773,3 | 959,9 | 1.222,8 | 1.499,6 |
| Costo por km ($) | 725 | 767 | 801 | 833 |
| Km sin carga (%) | 15,9 | 18,0 | 19,4 | 22,4 |
| Ocupación (%) | 73,7 | 71,6 | 68,7 | 67,1 |
| Disponibilidad (%) | 94,6 | 93,1 | 90,2 | 89,1 |
| Preventivos cada 100 mil km | 37,1 | 34,0 | 26,9 | 22,5 |
| Fuera de plazo comparable (%) | 6,5 | 8,2 | 11,3 | 13,2 |

---

## 4. Dificultades encontradas

1. **Identificadores con distintas grafías.** Mayúsculas y minúsculas distintas dejaban 798 registros sin vínculo al integrar tablas.
2. **Doble formato de fechas** (ISO y DD/MM/AAAA), que puede invertir días y meses sin avisar.
3. **Granularidad de los kilómetros.** La relación muchos a muchos entre servicios y viajes duplica kilómetros al unir tablas (+23,3 %).
4. **Referencia polimórfica de costos.** El origen de cada gasto está en tablas distintas según `tipo_origen`, lo que complica la conciliación.
5. **Faltantes con distinto significado.** Algunos nulos son errores de registro y otros responden a reglas del negocio; imputar todos habría distorsionado los datos.
6. **Período incompleto.** 2026 solo tiene seis meses, y comparar año completo contra semestre exageraría el crecimiento.
7. **Comparabilidad de los importes** a lo largo de cuatro años con inflación, usando un factor interno y no un índice oficial.
8. **Dependencia del corte en la puntualidad.** Las entregas recientes aún no pueden evaluarse, por lo que la tasa de fuera de plazo de los últimos meses queda subestimada.
9. **Definición de disponibilidad.** Había que medir las horas inmovilizadas solo dentro de la jornada planificada y recortar los intervalos al corte.
10. **Lecturas atípicas de odómetro** (302), que distorsionan el consumo por unidad.
11. **Limitaciones de las herramientas del tablero.**
    - La carga de archivos de Looker Studio solo admite archivos con las mismas columnas en un mismo conjunto, por lo que la tabla de unidades se cargó en un conjunto separado.
    - Los gráficos de porcentaje requieren campos calculados como cociente de sumas, porque promediar porcentajes mensuales da resultados incorrectos.
    - Una importación intermedia con Hojas de cálculo de Google interpretó decimales como fechas, y se descartó.
    - La capacidad del equipo de trabajo condicionó la elección entre Power BI y Looker Studio.

---

## 5. Soluciones aplicadas

| Dificultad | Decisión adoptada | Alternativas / limitaciones |
|---|---|---|
| Identificadores | Normalizarlos a mayúsculas antes de integrar y volver a controlar las 31 relaciones. | Sin limitaciones: quedaron 0 claves huérfanas. |
| Fechas | Interpretar los dos formatos y validar contra salida prevista y real de los viajes. | — |
| Km duplicados | Calcular siempre a nivel viaje, sin sumar después de unir con la tabla puente. | — |
| Costos polimórficos | Usar solo `gastos_operativos` para el análisis y `referencias_costos` para conciliar y recuperar importes. Se registraron las 93 diferencias. | Se conservó el importe del gasto, por ser el nivel de consolidación del diccionario. |
| Faltantes | Completar solo con reglas verificadas en el 100 % de los casos; el resto queda `SIN_DATO` o vacío. Bitácora de cada tratamiento. | Los faltantes de `km_recorridos` (34 viajes) y `carga_total_kg` (68) se excluyen de los cálculos que los requieren. |
| Período incompleto | Comparar enero-junio contra enero-junio. | Las cifras de año completo no se muestran. |
| Importes comparables | Actualizar con `factor_a_base_2026_06`. | El factor no es un índice oficial; el precio real del combustible depende de él. |
| Corte en puntualidad | Agregar una medida comparable (demoras de hasta 30 días) que no depende del corte. | Las demoras recientes siguen subestimadas en la medida simple. |
| Disponibilidad | Horas inmovilizadas dentro de la jornada planificada, recortadas al corte. | No se consideran tiempos de carga, descarga ni esperas. |
| Lecturas atípicas | Filtrar intervalos entre cargas de 200 a 2.000 km y contrastar con el método litros/km. | Se descartaron 302 lecturas. |
| Looker Studio | Dos conjuntos de datos separados; campos calculados con cocientes de sumas; filtro fijo de semestre; importación directa desde CSV. | Los controles interactivos de semestre se eliminaron porque podían dejar las tarjetas sin datos. |

**Limitaciones que no pudieron superarse**
- Los costos son gastos operativos registrados: no incluyen salarios ni amortizaciones.
- No se registra el motivo de los estados `FUERA_SERVICIO` ni de los recorridos sin carga, y no hay bitácora completa de reprogramaciones.
- El extracto solo contiene servicios ya ejecutados.
- Las relaciones observadas son asociaciones y no prueban causas.

---

## 6. Utilización de inteligencia artificial

Se utilizó **Claude (Anthropic)** como asistente durante todo el desarrollo, para:
- Planificar el orden del análisis a partir de las consignas, el manual y el diccionario de datos.
- Redactar y depurar código Python del notebook.
- Definir los campos calculados del dashboard en Looker Studio.
- Revisar capturas de pantalla del tablero y detectar errores de configuración.

**Cómo se verificaron las respuestas**
- Cada bloque de código se ejecutó en el propio entorno y se revisó su salida. El notebook se ejecuta completo, de punta a punta, sin errores.
- Se usaron controles automáticos (`assert`) para detectar duplicaciones en los cruces de tablas y verificaciones de integridad referencial.
- Las cifras del dashboard se contrastaron una por una con las del notebook, y se recalcularon de forma independiente a partir de los archivos `looker_agregado_mensual.csv` y `looker_unidades.csv`.
- Se detectaron y corrigieron inconsistencias, por ejemplo: una frase de conclusiones que atribuía "casi el 80 %" del aumento de costos a dos factores que en realidad explican el 62 %, y valores del tablero calculados sobre el período equivocado.

No se desarrolló una integración mediante API.

---

## 7. Evaluación del procedimiento

**Aciertos**
- Documentar cada tratamiento de datos con una bitácora y una regla explícita hizo el proceso verificable.
- Fijar los criterios de comparación desde el principio (enero-junio, pesos comparables, km a nivel viaje) evitó conclusiones erróneas.
- Separar datos, hipótesis y conclusiones permitió mantener la prudencia donde los datos no confirman causas.
- Contrastar el dashboard con el notebook detectó configuraciones incorrectas antes de la entrega.

**Qué mejoraría si repitiera el proyecto**
- Construir el tablero antes de cerrar el notebook, para detectar tempranamente qué indicadores conviene pre-calcular.
- Automatizar las verificaciones del tablero contra el notebook con una tabla de control, en lugar de hacerlas a mano.
- Incorporar análisis a nivel diario por base y servicio, necesario para evaluar la relación entre disponibilidad y puntualidad.
- Solicitar información que hoy falta (motivos de inmovilización y de recorridos sin carga, reprogramaciones, maestro de estaciones) para convertir las hipótesis en conclusiones.
- Usar desde el inicio control de versiones con mensajes de cambio descriptivos.