[README.md](https://github.com/user-attachments/files/35825140/README.md)
# Proyecto Final · Caso 1: Banco Horizonte — Morosidad y Rentabilidad de la Cartera de Crédito

**Universidad Latina de Panamá** | Maestría en Big Data y Ciencias de Datos  
**Asignatura:** Fundamentos de Ciencias de Datos | **Profesor Titular:** Miguel Villarreal  
**Estudiante:** Alexandra Rivera Fossatti (C.I.P.: 8-987-940) | **Modalidad:** Individual  
**Fecha de Exposición:** Miércoles, 9 de diciembre de 2026  

---

## 1. Descripción del Proyecto
Este repositorio contiene la solución integral de analítica de datos para **Banco Horizonte** (sucursales de Panamá, David y Colón), siguiendo las cinco etapas de **«El Camino del Dato»**:
1. **Obtener (SQL / CSV):** Carga de tres archivos CSV independientes por sucursal (`ventas_panama.csv`, `ventas_david.csv`, `ventas_colon.csv`) y consulta SQL sobre SQLite (`banco_horizonte.db`).
2. **Preparar (Pandas / NumPy):** Consolidación (`pd.concat`), limpieza de nulos y duplicados (`dropna().drop_duplicates()`), exportación de `ventas_centralizadas.csv` y cálculo de indicadores mediante `groupby()`.
3. **Visualizar (Matplotlib / Seaborn / Excel):** Gráficos ejecutivos de colocación vs. meta, morosidad (>30 y >90 días), rentabilidad ajustada por provisiones y tablero dinámico en Excel (`banco_horizonte_tablero_ejecutivo.xlsx`).
4. **Modelar (Scikit-learn):** Comparación de **Regresión Logística** (`ROC-AUC = 0,754`) y **Árbol de Decisión** (`ROC-AUC = 0,689`) para predecir probabilidad de mora, más **Regresión Lineal** para proyección trimestral.
5. **Compartir y Documentar (Jupyter / Git / GitHub):** Cuaderno reproducible (`proyecto_final_banco.ipynb`).

---

## 2. Estructura de Entregables
* `proyecto_final_banco_horizonte.ipynb`: Cuaderno Jupyter ejecutado con código, salidas y gráficos incrustados.
* `banco_horizonte_tablero_ejecutivo.xlsx`: Tablero dinámico en Excel con fórmulas y gráficos nativos editables (fuente compatible con Power BI).
* `ventas_panama.csv`, `ventas_david.csv`, `ventas_colon.csv`, `cartera_clientes.csv`, `ventas_centralizadas.csv`: Conjuntos de datos simulados documentados.

---

## 3. Comandos para Versionar y Subir a GitHub
Coloca todos los archivos descargados en una misma carpeta local y ejecuta en tu terminal:

```bash
git init
git add .
git commit -m "Proyecto Final Caso 1: Banco Horizonte - Analisis completo y modelos ML"
git branch -M main
git remote add origin https://github.com/<Aleriveraa08>/banco-horizonte-proyecto-final.git
git push -u origin main
```

---

## 4. Supuestos de Simulación
Los datos fueron simulados de forma realista con fines académicos tomando como referencia los rangos de cartera y morosidad bancaria de la Superintendencia de Bancos de Panamá (SBP), abarcando 12 meses de colocaciones (dic 2025 – nov 2026) y 600 créditos activos.
