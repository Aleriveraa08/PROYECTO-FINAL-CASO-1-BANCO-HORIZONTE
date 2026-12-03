# Proyecto Final · Caso 1: Banco Horizonte — Morosidad y Rentabilidad de la Cartera de Crédito

**Universidad Latina de Panamá** | Facultad de Ingeniería y Tecnologías de la Información  
**Maestría en Big Data y Ciencias de Datos**  
**Asignatura:** Fundamentos de Ciencias de Datos | **Profesor Titular:** Miguel Villarreal  
**Autora:** Alexandra Rivera Fossatti (C.I.P.: 8-987-940) | **Modalidad:** Individual  
**Fecha de Exposición:** Miércoles, 9 de diciembre de 2026  

---

## 1. Introducción y Contexto del Problema

**Banco Horizonte** opera en tres sucursales estratégicas (**Panamá, David y Colón**) gestionando información de colocaciones en archivos CSV independientes por sucursal, lo que dificulta la visibilidad consolidada del desempeño comercial y del riesgo crediticio. Frente a un incremento observado en la morosidad y la presión por cumplir las metas de colocación, la alta dirección requiere identificar qué productos, sucursales y perfiles de clientes generan mayor rentabilidad y mayor riesgo de impago, con el fin de definir decisiones de **colocación, cobranza y provisiones** para el próximo trimestre.

Este repositorio documenta la solución integral desarrollada bajo las cinco etapas de **«El Camino del Dato»**:

1. **Obtener (SQL / CSV):** Carga de tres archivos CSV independientes por sucursal (`ventas_panama.csv`, `ventas_david.csv`, `ventas_colon.csv`), tabla de cartera (`cartera_clientes.csv`) y consultas SQL en SQLite (`banco_horizonte.db`).
2. **Preparar (Python · Pandas y NumPy):** Consolidación mediante `pd.concat()`, depuración de 3 valores nulos y 3 registros duplicados (`dropna().drop_duplicates()`), exportación de `ventas_centralizadas.csv` (108 registros limpios) y cálculo de indicadores por sucursal y producto con `groupby()`.
3. **Visualizar (Matplotlib / Seaborn / Excel):** Gráficos ejecutivos de cumplimiento de metas, morosidad (>30 y >90 días), margen financiero neto (ingresos por intereses menos provisiones), importancia de variables y proyección trimestral, además de un tablero dinámico en Excel (`banco_horizonte_tablero_ejecutivo_v2.xlsx`).
4. **Modelar (Scikit-learn):** Comparación de **Regresión Logística** (`Accuracy = 85,3 %`, `ROC-AUC = 0,754`) y **Árbol de Decisión** (`Accuracy = 83,3 %`, `ROC-AUC = 0,689`) para predecir la probabilidad de mora (>30 días), junto con una **Regresión Lineal** para proyectar las colocaciones del próximo trimestre.
5. **Compartir y Documentar (Jupyter / Git / GitHub):** Cuaderno reproducible ejecutado (`proyecto_final_banco_horizonte.ipynb`), resumen ejecutivo de 1 página (`banco_horizonte_resumen_ejecutivo.docx`) y presentación ejecutiva de 9 diapositivas (`banco_horizonte_presentacion_directivos.pptx` / `.pdf`).

---

## 2. Documentación de Datos Simulados (Fuente, Fecha y Supuestos)

De acuerdo con los lineamientos del proyecto para datos simulados:

* **Fuente:** Simulación sintética controlada con semilla reproducible (`np.random.seed(42)`), elaborada con fines académicos tomando como referencia los rangos de cartera, tasas y morosidad bancaria de la **Superintendencia de Bancos de Panamá (SBP)** y la estructura del Caso 1 de la guía *«Herramientas y tecnologías adecuadas para la ciencia de datos»*.
* **Fecha de generación / descarga de los datos:** **3 de diciembre de 2026** (`2026-12-03`).
* **Archivos de datos incluidos en el repositorio:**
  * `ventas_panama.csv`, `ventas_david.csv`, `ventas_colon.csv`: 38 registros brutos por sucursal (36 registros válidos de 12 meses × 3 productos + 1 registro duplicado + 1 valor nulo por archivo para validar la limpieza).
  * `ventas_centralizadas.csv`: Base consolidada y depurada con **108 registros válidos** (dic 2025 – nov 2026) en 3 productos (*Préstamo personal, Tarjeta de crédito, Cuenta de ahorro*).
  * `cartera_clientes.csv`: Base de **600 créditos activos** distribuidos en Panamá (257), David (195) y Colón (148), entre *Préstamo personal* (356) y *Tarjeta de crédito* (244).
* **Supuestos utilizados en la simulación y modelado:**
  1. **Ventana temporal:** 12 meses históricos de colocaciones (diciembre 2025 – noviembre 2026) y proyección lineal a 3 meses (diciembre 2026 – febrero 2027) asumiendo continuidad de tendencia sin choques macroeconómicos externos.
  2. **Definición de incumplimiento (mora):** Se clasifica como evento de mora (`incumplimiento = 1`) todo crédito con `dias_atraso > 30` (91 clientes, 15,2 % global); adicionalmente se monitorea la mora severa `dias_atraso > 90` (7,2 % global).
  3. **Rentabilidad financiera neta:** Calculada como `ingreso_intereses_usd − provision_usd` por sucursal y por producto, reflejando el costo de riesgo absorbido por las reservas actuales (`USD 353,176.50` totales).
  4. **Validación del modelo predictivo:** División estratificada entrenamiento/prueba sobre los 600 créditos activos, comparando Regresión Logística (con variables estandarizadas) y Árbol de Decisión (`max_depth = 4`).

---

## 3. Resumen de Resultados Clave

### Desempeño por Sucursal (12 meses y cartera activa)
| Sucursal | Colocación 12m | Cumplimiento Meta | Saldo Cartera | Mora >30d | Mora >90d | Ingresos Intereses | Provisiones | Margen Neto |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Panamá** | USD 3,046,135 | 98,7 % | USD 1,951,349 | 9,7 % | 4,3 % | USD 259,127 | USD 81,923 | **USD 177,204** |
| **David** | USD 1,702,867 | 97,4 % | USD 1,505,311 | 14,9 % | 7,7 % | USD 199,934 | USD 112,757 | **USD 87,177** |
| **Colón** | USD 1,395,887 | 95,2 % | USD 1,257,288 | **25,0 %** | **11,5 %** | USD 159,770 | **USD 158,497** | **USD 1,273** |
| **TOTAL** | **USD 6,144,889** | **97,5 %** | **USD 4,713,948** | **15,2 %** | **7,2 %** | **USD 618,830** | **USD 353,177** | **USD 265,654** |

### Desempeño por Producto de Crédito
| Producto | Clientes | Saldo Cartera | Mora >30d | Mora >90d | Ingresos Intereses | Provisiones | Margen Neto |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Préstamo personal** | 356 | USD 3,914,326 | 12,9 % | 5,6 % | USD 449,258 | USD 276,953 | **USD 172,305** |
| **Tarjeta de crédito** | 244 | USD 799,622 | **18,4 %** | **9,4 %** | USD 169,573 | USD 76,223 | **USD 93,349** |

* **Proyección Trimestral (Dic 2026 – Feb 2027):** **USD 1,781,698** (`USD 582,989` en dic 2026; `USD 593,899` en ene 2027; `USD 604,809` en feb 2027).

---

## 4. Respuestas a las Preguntas de Decisión del Caso

### Pregunta central: ¿Qué productos, sucursales y perfiles de clientes están generando mayor rentabilidad y mayor riesgo de impago, y qué decisiones de colocación, cobranza y provisiones debe tomar la gerencia el próximo trimestre?

* **Mayor rentabilidad:**
  * **Sucursal:** **Panamá** genera el mayor margen financiero neto (**USD 177,204**, equivalente al 66,7 % del margen neto total del banco) con el menor riesgo (mora >30d de **9,7 %** y cumplimiento de meta de **98,7 %**). **David** aporta un margen neto moderado de **USD 87,177** (mora >30d de 14,9 %).
  * **Producto:** **Préstamo personal** concentra el mayor volumen y rentabilidad neta (**USD 172,305** sobre un saldo de USD 3,914,326) con menor morosidad relativa (**12,9 %** >30d).
* **Mayor riesgo de impago:**
  * **Sucursal:** **Colón** presenta la situación más crítica con **25,0 %** de mora >30d y **11,5 %** de mora >90d; sus provisiones (**USD 158,497**) consumen el **99,2 %** de sus ingresos por intereses (**USD 159,770**), dejando un margen neto de apenas **USD 1,273**.
  * **Producto:** **Tarjeta de crédito** registra la mayor tasa de morosidad (**18,4 %** >30d y **9,4 %** >90d).
  * **Perfil de cliente moroso:** Frente a los clientes al día (509), los clientes en mora >30d (91) presentan el doble de pagos atrasados en los últimos 12 meses (**1,69 vs. 0,84**), mayor ratio deuda/ingreso (**45,88 % vs. 36,71 %**), menor antigüedad (**27,95 vs. 40,83 meses**) y menor ingreso mensual promedio (**USD 1,859.70 vs. USD 1,965.69**). La Regresión Logística (`ROC-AUC = 0,754`) confirma que los **pagos atrasados previos** (coef. `+0,723`) y el **ratio deuda/ingreso** (coef. `+0,654`) son los principales impulsores del impago.
* **Decisiones para el próximo trimestre (Dic 2026 – Feb 2027, meta proyectada USD 1,781,698):**
  * **Colocación:** Redirigir el crecimiento comercial hacia **Panamá y David**, y aplicar un filtro restrictivo de originación en **Colón**.
  * **Cobranza:** Activar cobranza preventiva temprana (1–15 días de atraso) y planes de reestructuración antes del día 30.
  * **Provisiones:** Reforzar reservas preventivas en Colón y ajustar precios/tasas por riesgo en Tarjeta de Crédito.

### ¿Se debe restringir o endurecer la colocación de algún producto o sucursal?

**Sí.** Se debe endurecer la colocación tanto por **sucursal** como por **producto**:
1. **En la sucursal Colón:** Frenar la originación abierta y exigir que toda nueva solicitud supere la regla de corte del modelo **logit con probabilidad de mora `P(mora) < 0,30`** antes de aprobar el desembolso, dado que actualmente el costo de riesgo absorbe prácticamente la totalidad de los ingresos por intereses (99,2 %).
2. **En el producto Tarjeta de Crédito:** Endurecer los criterios de otorgamiento y límites de cupo para solicitantes con historial de atrasos recientes o ratio deuda/ingreso elevado, compensando su mayor tasa de mora (18,4 % >30d) mediante precios ajustados por riesgo.

### ¿Qué segmentos requieren cobranza preventiva y cuánto debe provisionarse?

* **Segmentos que requieren cobranza preventiva:**
  1. Clientes con **1 a 15 días de atraso** o con **historial de pagos atrasados previos** (`pagos_atrasados_12m ≥ 1`; media en morosos: **1,69**).
  2. Clientes con **ratio deuda/ingreso superior al 45 %** (media en morosos: **45,88 %** frente a 36,71 % en clientes al día).
  3. Clientes de **baja antigüedad** (< 28 meses con la entidad; media en morosos: **27,95 meses**).
  4. Con prioridad operativa en la **sucursal Colón** (25,0 % de mora) y en tenedores de **Tarjeta de Crédito** (18,4 % de mora).
* **Cuánto debe provisionarse:**
  * La cartera activa de 600 créditos ya mantiene registradas **provisiones totales por USD 353,176.50** (distribuidas en **USD 158,496.64** en Colón, **USD 112,756.71** en David y **USD 81,923.15** en Panamá; o por producto: **USD 276,953.04** en Préstamo personal y **USD 76,223.46** en Tarjeta de crédito).
  * Para el próximo trimestre, la gerencia debe **sostener y reforzar estas reservas preventivas especialmente en Colón** (donde representan el 99,2 % de los intereses generados) y **ajustar las provisiones esperadas de las nuevas colocaciones** (proyectadas en USD 1,781,698) en proporción a la probabilidad de incumplimiento estimada por el modelo de Regresión Logística (`P(mora)`), evitando que el crecimiento comercial vuelva a erosionar el margen financiero neto.

---

## 5. Estructura del Repositorio y Comandos Git

```text
banco-horizonte-proyecto-final/
├── README.md
├── proyecto_final_banco_horizonte.ipynb
├── ventas_panama.csv
├── ventas_david.csv
├── ventas_colon.csv
├── ventas_centralizadas.csv
├── cartera_clientes.csv
├── banco_horizonte_tablero_ejecutivo_v2.xlsx
├── banco_horizonte_resumen_ejecutivo.docx
└── banco_horizonte_presentacion_directivos.pdf
```

```bash
git init
git add .
git commit -m "Proyecto Final Caso 1: Banco Horizonte - Analisis, modelo ML y documentacion"
git branch -M main
git remote add origin https://github.com/Aleriveraa08/PROYECTO-FINAL-CASO-1-BANCO-HORIZONTE.git
git push -u origin main
```
