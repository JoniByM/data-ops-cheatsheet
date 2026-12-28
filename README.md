# 📊 Data & Operations Analytics Cheatsheet (EN / ES)

> **EN:** A practical, bilingual quick-reference guide tailored for **Industrial Engineering, Data Analytics, and Continuous Improvement (Lean Six Sigma / DMAIC)** projects. Designed to streamline data cleaning, KPI tracking, dashboarding, statistical validation, machine learning, object-oriented modeling, and version control.
>
> **ES:** Guía de referencia rápida, práctica y bilingüe diseñada para proyectos de **Ingeniería Industrial, Analítica de Datos y Mejora Continua (Lean Six Sigma / DMAIC)**. Pensada para agilizar la limpieza de datos, el cálculo de KPIs, la visualización en Power BI, la validación estadística, el aprendizaje automático, el modelado orientado a objetos y el control de versiones.

## 📑 Table of Contents / Tabla de Contenido

 1. [Python + `pandas` (Data Cleaning & KPIs / Limpieza y KPIs)](#1-python--pandas-data-cleaning--kpis--limpieza-y-kpis)

 2. [SQL / SQLite (Queries & Window Functions / Consultas y Ventanas)](#2-sql--sqlite-queries--window-functions--consultas-y-ventanas)

 3. [Power BI (Essential DAX / Medidas DAX Esenciales)](#3-power-bi-essential-dax--medidas-dax-esenciales)

 4. [Continuous Improvement & Ops Formulas / Fórmulas de Mejora Continua](#4-continuous-improvement--ops-formulas--fórmulas-de-mejora-continua)

 5. [Git & GitHub Daily Workflow / Flujo Diario](#5-git--github-daily-workflow--flujo-diario)

 6. [Machine Learning (`scikit-learn`) — Business Scenarios](#6-machine-learning-scikit-learn--business-scenarios)

 7. [Inferential Statistics & Optimization (`scipy`) — Business Decisions](#7-inferential-statistics--optimization-scipy--business-decisions)

 8. [Object-Oriented Programming (POO / OOP) — Operational Modeling](#8-object-oriented-programming-poo--oop--operational-modeling)

 9. [Quick Tool-Selection Matrix / Guía Rápida de Herramientas](#9-quick-tool-selection-matrix--guía-rápida-de-herramientas)

10. [SQL — Table Creation & Relational Schema (DDL)](#10-sql--creación-de-tablas-y-esquema-relacional-ddl)

11. [Quick Guide to Uploading Projects to GitHub (From Scratch)](#11-guía-rápida-para-subir-proyectos-a-github-desde-cero)

## 1. Python + `pandas` (Data Cleaning & KPIs / Limpieza y KPIs)

```
import pandas as pd

# --- LOAD & QUICK EXPLORATION / CARGA Y EXPLORACIÓN RÁPIDA ---
df = pd.read_csv("datos.csv")           # or / o pd.read_excel("datos.xlsx")
df.info()                               # data types & nulls / tipos de datos y nulos
df.describe()                           # numerical summary / resumen estadístico numérico
df.isna().sum()                         # null count per column / conteo de nulos por columna

# --- DATA CLEANING / LIMPIEZA ---
df = df.drop_duplicates()
df["fecha"] = pd.to_datetime(df["fecha"], errors="coerce")
df["valor"] = df["valor"].fillna(0)     # or / o df.dropna(subset=["id"])
df["categoria"] = df["categoria"].str.strip().str.upper()

# --- FILTERING & FEATURE ENGINEERING / FILTROS Y NUEVAS COLUMNAS ---
df_filtrado = df[(df["estado"] == "ENTREGADO") & (df["retraso_dias"] > 0)]
df["es_tardio"] = (df["retraso_dias"] > 0).astype(int)

# --- GROUPING & KPIS / AGRUPACIONES (KPIs) ---
resumen = (
    df.groupby("region", as_index=False)
      .agg(
          total_ordenes=("id_orden", "count"),
          costo_total=("costo", "sum"),
          tiempo_promedio=("tiempo_ciclo", "mean"),
          tasa_retraso=("es_tardio", "mean")
      )
      .sort_values("tasa_retraso", ascending=False)
)

# --- MERGING TABLES / CRUCE DE TABLAS ---
df_final = df.merge(df_clientes, on="id_cliente", how="left")

# --- EXPORT TO EXCEL / EXPORTAR A EXCEL (CON OPENPYXL) ---
with pd.ExcelWriter("reporte_kpis.xlsx", engine="openpyxl") as writer:
    resumen.to_excel(writer, sheet_name="Resumen_KPIs", index=False)
    df_filtrado.to_excel(writer, sheet_name="Detalle_Retrasos", index=False)


```

## 2. SQL / SQLite (Queries & Window Functions / Consultas y Ventanas)

> **EN:** SQL is typically the #1 technical filter in remote Data & Operations Analyst interviews.
> **ES:** SQL suele ser el filtro técnico #1 en entrevistas remotas de Analista de Datos y Operaciones.

```
-- 1. CTE (WITH) + CONDITIONAL AGGREGATION / AGREGACIÓN CONDICIONAL (OTIF KPI)
WITH base_ordenes AS (
    SELECT
        region,
        fecha_entrega,
        cantidad_pedida,
        cantidad_entregada,
        CASE WHEN retraso_dias <= 0 AND cantidad_entregada = cantidad_pedida
             THEN 1 ELSE 0 END AS es_otif
    FROM ordenes
)
SELECT
    region,
    COUNT(*) AS total_ordenes,
    ROUND(AVG(es_otif) * 100.0, 2) AS pct_otif
FROM base_ordenes
GROUP BY region
ORDER BY pct_otif ASC;

-- 2. WINDOW FUNCTIONS / FUNCIONES DE VENTANA (Ranking by category / Ranking por categoría)
SELECT
    producto,
    categoria,
    ventas,
    ROW_NUMBER() OVER (PARTITION BY categoria ORDER BY ventas DESC) AS rank_en_categoria
FROM ventas_mensuales;

-- 3. MONTH-OVER-MONTH CHANGE / VARIACIÓN VS. MES ANTERIOR (LAG)
SELECT
    mes,
    ventas_mes,
    LAG(ventas_mes) OVER (ORDER BY mes) AS ventas_mes_anterior,
    ROUND((ventas_mes - LAG(ventas_mes) OVER (ORDER BY mes)) * 100.0
          / LAG(ventas_mes) OVER (ORDER BY mes), 2) AS var_pct_mom
FROM resumen_mensual;

-- 4. INNER JOIN: Join orders with customer data (matches only)
--    Cruzar órdenes con datos de clientes (solo coincidencias)
SELECT
    o.id_orden,
    c.nombre AS cliente,
    c.region,
    o.cantidad_pedida,
    o.retraso_dias
FROM ordenes o
INNER JOIN clientes c
    ON o.id_cliente = c.id_cliente
WHERE o.retraso_dias > 0;

-- 5. LEFT JOIN: All customers and their orders (includes customers WITHOUT orders)
--    Todos los clientes y sus órdenes (incluye clientes SIN pedidos)
SELECT
    c.id_cliente,
    c.nombre AS cliente,
    COUNT(o.id_orden) AS total_ordenes,
    COALESCE(SUM(o.costo), 0) AS costo_total
FROM clientes c
LEFT JOIN ordenes o
    ON c.id_cliente = o.id_cliente
GROUP BY c.id_cliente, c.nombre
ORDER BY total_ordenes DESC;
```

* **`INNER JOIN`:** **EN:** Returns only rows that exist in **both** tables. / **ES:** Devuelve únicamente las filas que existen en **ambas** tablas.
* **`LEFT JOIN`:** **EN:** Keeps **all** rows from the left table (`clientes`), even if there are no matching records in the right table (`ordenes`). Using `COALESCE(..., 0)` prevents `NULL` values in KPIs. / **ES:** Mantiene **todas** las filas de la tabla izquierda (`clientes`), aunque no tengan registros en la tabla derecha (`ordenes`). Usar `COALESCE(..., 0)` evita que queden valores `NULL` en los KPIs.

## 3. Power BI (Essential DAX / Medidas DAX Esenciales)

```
-- Base metric / Métrica base
Total Ordenes = COUNTROWS(ordenes)

-- On-Time In-Full Rate / Tasa de entrega a tiempo y completa (OTIF %)
OTIF % =
DIVIDE(
    CALCULATE(COUNTROWS(ordenes), ordenes[es_otif] = 1),
    [Total Ordenes],
    0
)

-- Year-over-Year Comparison / Comparación año anterior (requires Calendar table / requiere tabla Calendario)
Ventas YoY % =
VAR VentasActual = SUM(ventas[monto])
VAR VentasAnt = CALCULATE(SUM(ventas[monto]), SAMEPERIODLASTYEAR(Calendario[Fecha]))
RETURN
    DIVIDE(VentasActual - VentasAnt, VentasAnt, 0)


```

## 4. Continuous Improvement & Ops Formulas / Fórmulas de Mejora Continua

| Metric / Métrica | Formula / Fórmula | Business Goal / Objetivo de Negocio | 
| ----- | ----- | ----- | 
| **OTIF** (*On-Time In-Full*) | $\frac{\text{Órdenes a tiempo y completas}}{\text{Total de órdenes}} \times 100$ | Delivery reliability / Confiabilidad logística | 
| **Cycle Time** (*Tiempo de Ciclo*) | $\text{Fecha/Hora Fin} - \text{Fecha/Hora Inicio}$ | Measure process speed / Medir velocidad del proceso | 
| **Process Capability (**$C_p$**)** | $C_p = \frac{\text{LSE} - \text{LIE}}{6\sigma}$ | Potential spread vs. tolerance / Variación potencial | 
| **Process Capability (**$C_{pk}$**)** | $C_{pk} = \min\left(\frac{\text{LSE} - \mu}{3\sigma},\ \frac{\mu - \text{LIE}}{3\sigma}\right)$ | Actual centering + spread (target $\ge 1.33$) / Variación real y centrado | 
| **Pareto Principle (80/20)** | Sort descending + cumulative % / Orden descendente + % acumulado | Prioritize top \~20% causes driving \~80% defects/delays | 

## 5. Git & GitHub Daily Workflow / Flujo Diario

```
git status                         # check modified files / ver archivos modificados
git add .                          # stage all changes / preparar todos los cambios
git commit -m "feat: add kpi sql"  # save checkpoint / guardar punto de control
git push origin main               # upload to GitHub / subir a GitHub


```

> **Tip (`.gitignore`):** Always exclude heavy or auto-generated files such as `data/*.db`, `data/*.xlsx`, `__pycache__/`, and `.venv/`.

## 6. Machine Learning (`scikit-learn`) — Business Scenarios

* **What it does / ¿Qué hace?:** Moves from describing past events to predicting future outcomes (e.g., customer churn, late deliveries, defective batches).

* **When to apply / ¿Cuándo aplicarlo?:** When you have historical labeled data (e.g., `es_tardio = 1` or `0`) and need to prioritize resources, trigger risk alerts, or segment operations.

* **How it works / ¿Cómo funciona?:** Splits data into *train* and *test* sets so the model learns patterns without "cheating" (preventing *overfitting* / *data leakage*), then evaluates generalization on unseen data.

```
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report, roc_auc_score

# --- 1. DATA PREP (e.g. Late Delivery Risk / Riesgo de entrega tardía) ---
X = df[["distancia_km", "peso_kg", "costo_envio", "dias_procesamiento"]]
y = df["es_tardio"]  # 1 = Late / Tardío, 0 = On-time / A tiempo

# 80/20 split (stratify preserves class balance / mantiene proporción de clases)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# --- 2. SCALING (Required for Logistic Regression, KNN, SVM) ---
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)  # transform only on test to avoid data leakage

# --- 3. TRAINING & PREDICTION / ENTRENAMIENTO Y PREDICCIÓN ---
modelo = RandomForestClassifier(n_estimators=100, random_state=42)
modelo.fit(X_train, y_train)

y_pred = modelo.predict(X_test)
y_prob = modelo.predict_proba(X_test)[:, 1]  # Risk probability (0 to 1)

# --- 4. EVALUATION (Real business metrics / Métricas reales de negocio) ---
print(classification_report(y_test, y_pred))
print("ROC-AUC Score:", round(roc_auc_score(y_test, y_prob), 4))

# --- 5. CROSS-VALIDATION (5-Fold stability check) ---
cv_scores = cross_val_score(modelo, X, y, cv=5, scoring="roc_auc")
print("CV ROC-AUC Mean:", round(cv_scores.mean(), 4))


```

> **Portfolio Tip:** On imbalanced datasets (e.g., only 5% of shipments fail), *Accuracy* is misleading. Prioritize **Recall** (catching risky orders), **Precision** (avoiding costly false alarms), and **ROC-AUC**.

## 7. Inferential Statistics & Optimization (`scipy`) — Business Decisions

* **What it does / ¿Qué hace?:** Replaces guesswork with statistical certainty and solves constrained resource-allocation problems.

* **When to apply / ¿Cuándo aplicarlo?:**

  * **t-test:** Verify if a new supplier, route, or DMAIC improvement *truly* reduced cycle time vs. random chance.

  * **Chi-square (**$\chi^2$**):** Check if defect rates depend on a specific shift, machine, or region.

  * **Linear Optimization (`linprog`):** Minimize transport costs or maximize profit subject to capacity/demand constraints.

```
from scipy import stats
from scipy.optimize import linprog

# --- 1. TWO-SAMPLE T-TEST (Did Process B improve over Process A?) ---
tiempo_A = [12.4, 13.1, 12.8, 13.5, 12.9]  # Current process / Proceso actual
tiempo_B = [11.2, 11.8, 11.5, 12.0, 11.4]  # Post-DMAIC / Después de mejora DMAIC

t_stat, p_value = stats.ttest_ind(tiempo_A, tiempo_B, equal_var=False)
print(f"p-value: {p_value:.4f}")
# Decision rule: p_value < 0.05 => statistically significant improvement

# --- 2. CHI-SQUARE TEST (Do defect rates depend on shift?) ---
# Matrix: [[Pass_Shift1, Defect_Shift1], [Pass_Shift2, Defect_Shift2]]
tabla_contingencia = [[180, 20], [150, 50]]
chi2, p_val_chi, dof, expected = stats.chi2_contingency(tabla_contingencia)
print(f"Chi2 p-value: {p_val_chi:.4f}")

# --- 3. LINEAR OPTIMIZATION (Minimize transport cost / Minimizar costo) ---
c = [10, 15]               # Unit costs per route / Costos unitarios
A_ub = [[1, 1]]            # Fleet capacity constraint / Capacidad máxima
b_ub = [100]
bounds = [(40, None), (30, None)]  # Minimum demand per route / Demanda mínima

res = linprog(c, A_ub=A_ub, b_ub=b_ub, bounds=bounds, method="highs")
print("Optimal allocation [route1, route2]:", res.x, "| Min cost:", res.fun)


```

## 8. Object-Oriented Programming (POO / OOP) — Operational Modeling

* **What it does / ¿Qué hace?:** Models real-world business entities (customers, orders, trucks, inventory lots) as **objects** holding their own data (*attributes*) and rules (*methods*).

* **When to apply / ¿Cuándo aplicarlo?:** When sequential scripts filled with `if/else` become hard to maintain; ideal for **operations simulators, FEFO/FIFO dispatch engines, inventory control, and scalable pipelines**.

* **How it works / ¿Cómo funciona?:** Define a **Class** (blueprint) and create **Instances** (real objects) that interact while automatically enforcing business constraints.

```
from datetime import date

class LoteInventario:
    """Physical warehouse lot with FEFO expiration control."""
    def __init__(self, sku: str, cantidad: int, fecha_vencimiento: date):
        self.sku = sku
        self.cantidad = cantidad
        self.fecha_vencimiento = fecha_vencimiento

    def despachar(self, unidades: int) -> int:
        """Dispatches units safely without allowing negative stock."""
        if unidades <= 0:
            raise ValueError("Dispatch quantity must be greater than 0.")
        despachadas = min(self.cantidad, unidades)
        self.cantidad -= despachadas
        return despachadas

    def dias_para_vencer(self, hoy: date) -> int:
        return (self.fecha_vencimiento - hoy).days


class Furgon:
    """Tracks truck capacity and load assignment."""
    def __init__(self, id_furgon: str, capacidad_max_kg: float):
        self.id_furgon = id_furgon
        self.capacidad_max_kg = capacidad_max_kg
        self.carga_actual_kg = 0.0

    def cargar(self, peso_kg: float) -> bool:
        """Returns True if order fits and loads it; False otherwise."""
        if self.carga_actual_kg + peso_kg <= self.capacidad_max_kg:
            self.carga_actual_kg += peso_kg
            return True
        return False

# --- REAL-WORLD USAGE / EJEMPLO DE USO ---
lote = LoteInventario(sku="ARROZ-5KG", cantidad=100, fecha_vencimiento=date(2027, 2, 15))
enviado = lote.despachar(40)      # Returns 40; 60 remaining in lot

camion = Furgon(id_furgon="FURG-01", capacidad_max_kg=500.0)
aceptado = camion.cargar(200.0)   # True (40 * 5 kg)


```

## 9. Quick Tool-Selection Matrix / Guía Rápida de Herramientas

| Business Scenario / Situación del Negocio | Recommended Tool / Herramienta | 
| ----- | ----- | 
| "Clean messy data and build a monthly report" | `pandas` + `openpyxl` + `Power BI` | 
| "What is our OTIF or Top 5 products by region?" | `SQL` (CTEs, `JOIN`, `ROW_NUMBER`) | 
| "Did this process change truly work or was it random?" | `scipy.stats` (`ttest_ind`, `chi2_contingency`) | 
| "What is the cheapest route respecting capacity?" | `scipy.optimize.linprog` | 
| "Which customers or orders are at risk next month?" | `scikit-learn` (Classification + ROC-AUC) | 
| "Simulate daily inventory and fleet dispatch rules" | **OOP / POO** (Classes encapsulating business rules) | 

## 10. SQL — Creación de Tablas y Esquema Relacional (DDL)

**¿Qué hace?** Define la estructura de tu base de datos antes de insertar datos: tipos de columna, llaves primarias (*Primary Keys*), llaves foráneas (*Foreign Keys*) y reglas para evitar datos inválidos (`NOT NULL`, `CHECK`).

* **Cuándo aplicarlo:** Al iniciar cualquier proyecto con SQLite o PostgreSQL (como tu `schema.sql` en `banco-alimentos-dispatch`) para asegurar integridad referencial entre tus entidades de negocio.

```
-- 1. Crear tabla de Clientes / Sedes (Entidad padre)
CREATE TABLE IF NOT EXISTS clientes (
    id_cliente INTEGER PRIMARY KEY AUTOINCREMENT,
    nombre TEXT NOT NULL,
    region TEXT NOT NULL,
    prioridad INTEGER DEFAULT 1 CHECK (prioridad BETWEEN 1 AND 5)
);

-- 2. Crear tabla de Órdenes (Entidad hija con Foreign Key)
CREATE TABLE IF NOT EXISTS ordenes (
    id_orden INTEGER PRIMARY KEY AUTOINCREMENT,
    id_cliente INTEGER NOT NULL,
    fecha_pedido DATE NOT NULL,
    fecha_entrega DATE,
    cantidad_pedida INTEGER NOT NULL CHECK (cantidad_pedida > 0),
    cantidad_entregada INTEGER DEFAULT 0,
    retraso_dias INTEGER DEFAULT 0,
    costo REAL CHECK (costo >= 0),
    FOREIGN KEY (id_cliente) REFERENCES clientes (id_cliente)
);

-- 3. Insertar registros de prueba
INSERT INTO clientes (nombre, region, prioridad)
VALUES ('Sede Norte', 'Cundinamarca', 1),
       ('Sede Centro', 'Bogota', 2);

-- 4. Actualizar un registro existente (SIEMPRE usa WHERE)
UPDATE ordenes
SET cantidad_entregada = 50, retraso_dias = 0
WHERE id_orden = 1;

-- 5. Agregar una nueva columna sin borrar datos
ALTER TABLE ordenes ADD COLUMN estado TEXT DEFAULT 'PENDIENTE';

```

> **Regla de oro:** Antes de ejecutar un `UPDATE` o `DELETE`, haz primero un `SELECT` con el mismo `WHERE` para confirmar exactamente qué filas vas a tocar.

## 11. Guía Rápida para Subir Proyectos a GitHub (Desde Cero)

**¿Qué hace?** Convierte una carpeta local de tu PC (en VS Code) en un repositorio profesional visible en tu portafolio de GitHub.

### Paso 1: Crear el repositorio en la web

1. Entra a **github.com** → botón verde **New**.

2. Ponle un nombre claro en minúsculas y con guiones (ej. `supply-chain-otif-analysis`).

3. Déjalo en **Public** y **NO** marques ninguna casilla extra si ya tienes archivos en tu PC.

4. Dale a **Create repository** y copia la URL (ej. `https://github.com/tu-usuario/supply-chain-otif-analysis.git`).

### Paso 2: Subir tu carpeta local desde la terminal de VS Code

Abre la terminal en la raíz de tu proyecto (`Ctrl + Ñ`) y ejecuta:

```
# 1. Inicializar Git en tu carpeta (solo la primera vez)
git init

# 2. Preparar todos los archivos (respeta tu .gitignore)
git add .

# 3. Guardar el primer punto de control (commit)
git commit -m "feat: initial project structure and analysis"

# 4. Asegurar que la rama principal se llame 'main'
git branch -M main

# 5. Conectar tu carpeta local con tu repo en GitHub
git remote add origin https://github.com/tu-usuario/nombre-de-tu-repo.git

# 6. Subir los archivos a GitHub
git push -u origin main

```

### Paso 3: Actualizaciones futuras (tu flujo diario)

Cada vez que agregues código, un gráfico o actualices el `README.md`, solo necesitas estos 3 comandos:

```
git add .
git commit -m "feat: add power bi dashboard preview"
git push

```

### Checklist rápido antes del `git push`

* **`.gitignore` listo:** Que ignore `__pycache__/`, `.venv/`, `data/*.db` y `data/*.xlsx` si son archivos pesados o generados.

* **`requirements.txt` actualizado:** `pip freeze > requirements.txt` (o lista solo las librerías que usas: `pandas`, `openpyxl`, `scikit-learn`, `scipy`).

* **Capturas en `assets/`:** Enlaza imágenes dentro de tu `README.md` así: `![Dashboard Preview](assets/dashboard_preview.png)`.