# Proyecto Final (3er Parcial) — Riesgos Sanitarios Recurrentes en NYC (2025)

**Institución:** Universidad La Salle Bajío  
**Materia:** Tópicos de Big Data · Semestre Ago – Dic 2026  
**Grupo:** 512  
**Docente:** María Lizette López Muñoz  
**Área:** Alimentación · **Equipo #7**  

| Integrante | Matrícula | Responsabilidad principal |
|---|---|---|
| **Chávez Valadez Víctor Alejandro** | 81492 | Notebook en Databricks (ingesta, Unity Catalog, limpieza, integración, PySpark/SQL, tablas Delta `datamart`, exportación CSV) y repositorio GitHub |
| **Gallegos Gutiérrez Juan Carlos** | 82009 | Dashboard interactivo en Tableau Public y Presentación del proyecto |

---

## 🎯 Problemática y Alcance

> **¿Qué infracciones sanitarias se repitieron con mayor frecuencia en 2025 y dónde?**

- **Periodo de análisis:** `01/01/2025` al `31/12/2025` (los catálogos históricos se emplean únicamente como referencia).
- **Acotación metodológica:** Las denuncias ciudadanas de **NYC 311** (`Food Poisoning` y `Food Establishment`) son reportes **no verificados**, mientras que **DOHMH** registra **infracciones sanitarias comprobadas** en inspección oficial. Su comparación territorial mide asociación geográfica, **no** causalidad ni equivalencia directa.

---

## 🌐 Fuentes Oficiales de Datos (NYC Open Data)

| Fuente | Enlace oficial | Endpoint SODA (CSV) | Alcance 2025 |
|---|---|---|---|
| **DOHMH Restaurant Inspection Results** | [data.cityofnewyork.us/d/43nn-pn8j](https://data.cityofnewyork.us/d/43nn-pn8j) | `https://data.cityofnewyork.us/resource/43nn-pn8j.csv` | Inspecciones y violaciones fechadas en 2025 (`inspection_date`) |
| **NYC 311 Service Requests** | [data.cityofnewyork.us/d/erm2-nwe9](https://data.cityofnewyork.us/d/erm2-nwe9) | `https://data.cityofnewyork.us/resource/erm2-nwe9.csv` | Quejas `Food Establishment` y `Food Poisoning` creadas en 2025 (`created_date`) |

---

## 🏗️ Arquitectura de la Solución Big Data (Lakehouse en Databricks)

Procesamiento **Batch** en **Databricks Free Edition** con **Unity Catalog**, **PySpark**, **Spark SQL** y **Delta Lake** organizado en tres capas Medallion bajo el catálogo `nyc_riesgos_sanitarios`:

```text
NYC Open Data (API SODA CSV paginada)
   │
   ▼  [1. Ingesta Batch HTTPS]
nyc_riesgos_sanitarios.stage
   ├── Volume: archivos_origen/       (CSVs crudos 2025 en la nube, nunca en laptop)
   ├── Delta:  dohmh_raw
   └── Delta:  quejas_311_raw
   │
   ▼  [2. Diagnóstico, Limpieza, Transformación e Integración (PySpark + SQL)]
nyc_riesgos_sanitarios.clean
   ├── Delta:  dohmh_infracciones
   ├── Delta:  quejas_311_alimentos
   ├── Delta:  integracion_distrito_mes      (FULL OUTER JOIN distrito × mes)
   └── Delta:  integracion_territorial_zip   (FULL OUTER JOIN por código postal)
   │
   ▼  [3. Agregaciones Analíticas y Exportación]
nyc_riesgos_sanitarios.datamart
   ├── Delta:  viz1_top_infracciones
   ├── Delta:  viz2_evolucion_mensual
   ├── Delta:  viz3_infracciones_por_distrito
   ├── Delta:  viz4_comparacion_territorial_quejas
   └── Volume: exports_tableau/       (4 archivos CSV agregados listos para Tableau)
   │
   ▼  [4. Consumo BI]
Tableau Public (Dashboard interactivo con las 4 visualizaciones)
```

---

## 📁 Estructura de la Carpeta del Proyecto

```text
Proyecto_Final_Riesgos_Sanitarios_2025/
├── README.md                                          # Documentación del proyecto y guía de ejecución
└── Proyecto_Final_Riesgos_Sanitarios_NYC_2025.ipynb   # Notebook completo ejecutable en Databricks
```

*(Los archivos crudos y CSVs descargados no se suben a GitHub conforme a `.gitignore`; toda la ingesta y almacenamiento se realiza directamente en Unity Catalog dentro de Databricks).*

---

## 🚀 Cómo Ejecutar en Databricks Free Edition

1. Abre tu carpeta de **Git Folders (Repos)** vinculada a `https://github.com/PIPIOLOVIC/BIG_DATA` en Databricks y haz **Pull** de la rama `main`.
2. Abre `Proyecto_Final_Riesgos_Sanitarios_2025/Proyecto_Final_Riesgos_Sanitarios_NYC_2025.ipynb`.
3. Conecta cómputo (Serverless) y presiona **Run All**.
4. Verifica que todas las celdas finalicen sin error y que queden visibles los resultados de ejecución (tablas de diagnóstico, auditoría `clean`, análisis PySpark/SQL y vistas previas `datamart`).
5. Descarga los **4 archivos CSV agregados** para Tableau Public desde cualquiera de estas dos vías:
   - **Catálogo → `nyc_riesgos_sanitarios` → `datamart` → `Volumes` → `exports_tableau`** (descarga directa de los 4 `.csv`), o
   - Botón **Download CSV** sobre cada tabla `display(...)` de la **Sección 10.2**.
6. Guarda los resultados ejecutados del notebook haciendo **Commit & Push** desde Databricks Repos hacia `main`.

---

## 📊 Insumos Exportados desde Databricks para Tableau Public

Los 4 archivos generados en `/Volumes/nyc_riesgos_sanitarios/datamart/exports_tableau/` están listos para que se construya el dashboard interactivo con **filtro global por `distrito`** (columna estandarizada presente en las 4 tablas):

| Archivo CSV | Filas | Visualización asignada | Campos principales sugeridos |
|---|---:|---|---|
| `01_viz1_top_infracciones.csv` | 440 | **(1) Top infracciones** | `descripcion_corta` (o `codigo_infraccion`), `SUM(total_infracciones)`, Color por `nivel_criticidad` (`Critical` vs `Not Critical`), filtro Top 10/15, filtro por `distrito` y `categoria_riesgo` |
| `02_viz2_evolucion_mensual.csv` | 60 | **(2) Evolución mensual** | `fecha_mes` (fecha continua), `SUM(total_infracciones)` (y opcionalmente `SUM(total_quejas_311)` en eje doble), filtro por `distrito` |
| `03_viz3_infracciones_por_distrito.csv` | 5 | **(3) Infracciones por distrito** | `distrito`, `SUM(total_infracciones)`, etiquetas/tooltips con `pct_total_infracciones`, `infracciones_por_restaurante`, `pct_criticas`, `puntaje_mediano_p50` y `eventos_cierre_dohmh` |
| `04_viz4_comparacion_territorial_quejas.csv` | 222 | **(4) Comparación territorial con quejas** | Mapa (`latitud`/`longitud` o `codigo_postal`) o Dispersión (`total_infracciones` vs `total_quejas_311`), Color por `distrito`, Tamaño por `restaurantes_con_infraccion`, tooltips con `quejas_food_establishment`, `quejas_food_poisoning` y `quejas_por_100_infracciones` |

### Cifras verificadas del procesamiento (2025)
- **DOHMH (`stage` → `clean`):** `84,871` registros crudos → **`83,881` infracciones válidas** (`98.83%`, 7 duplicados exactos removidos, 59 registros con `boro = '0'` excluidos, 925 filas sin `violation_code` separadas).
- **NYC 311 (`stage` → `clean`):** `15,951` quejas crudas → **`15,784` quejas válidas** (`98.95%`, 167 registros con `borough = 'Unspecified'` excluidos).
- **Integración territorial:** `195` códigos postales presentes en ambas fuentes (cubriendo `99.1%` de las infracciones y `99.6%` de las quejas), con correlación espacial de Pearson **$r = 0.8345$** (total 311) y **$r = 0.9018$** (`Food Poisoning`).

### Enlace al Dashboard en Tableau Public
- **Dashboard interactivo publicado:** [Riesgos Sanitarios Recurrentes en NYC (2025) — Equipo #7](https://public.tableau.com/app/profile/victor.alejandro.chavez.valadez/viz/RiesgosSanitariosRecurrentesNYC2025-Equipo7/Dashboard1)
  - URL directa: `https://public.tableau.com/app/profile/victor.alejandro.chavez.valadez/viz/RiesgosSanitariosRecurrentesNYC2025-Equipo7/Dashboard1`
