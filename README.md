# 🏗️ Proyecto 3 — Arquitectura Medallion: Stack Overflow Dataset

Implementación completa de la arquitectura **Bronze → Silver → Gold** sobre datos de Stack Overflow usando **Databricks** y **Unity Catalog**.

## 📊 Dataset

| Tabla | Fuente | Período | Registros |
|-------|--------|---------|-----------|
| `posts` | Stack Overflow (ClickHouse S3) | Enero-Febrero 2021 | 630,020 |
| `users` | Stack Overflow (ClickHouse S3) | Enero-Febrero 2021 | 375,129 |

## 🗂️ Estructura del Proyecto

```
proyecto3-medallion/
├── README.md
├── notebooks/
│   ├── 01_bronze_ingest.ipynb       # Capa Bronze — ingesta de datos crudos
│   └── 02_silver_transform.ipynb    # Capa Silver — limpieza y transformación
└── docs/
    └── arquitectura.md              # Documentación de arquitectura
```

## 🥉 Capa Bronze — Ingesta

**Notebook:** `01_bronze_ingest.ipynb`

| Aspecto | Detalle |
|---------|---------|
| **Fuente** | ClickHouse S3 (parquet público) |
| **Catálogo** | `bronzefede.default` |
| **Storage** | Azure Blob Storage (`abfss://bronze@...`) |
| **Formato** | Parquet |
| **Modo** | Overwrite |

### Estrategia de ingesta

- **Posts (630K filas):** `requests` → PyArrow en memoria → filtro año/mes → `to_pylist()` → Spark → Parquet en Unity Catalog
- **Users (375K filas):** `requests` streaming a disco temporal → PyArrow → filtro → `to_pylist()` → Spark → Parquet en Unity Catalog

### Funciones

| Función | Descripción |
|---------|-------------|
| `download_parquet_to_arrow()` | Descarga parquet por HTTP y retorna PyArrow Table |
| `filter_by_year_month()` | Filtra tabla PyArrow por año y meses usando `pyarrow.compute` |
| `write_bronze_parquet()` | Escribe Spark DataFrame como Parquet en Unity Catalog con reporte de nulls |

## 🥈 Capa Silver — Transformación

**Notebook:** `02_silver_transform.ipynb`

| Aspecto | Detalle |
|---------|---------|
| **Fuente** | `bronzefede.default` (Bronze) |
| **Destino** | `silversamuel.default` (Silver) |
| **Storage** | Azure Blob Storage (`abfss://silver@...`) |
| **Formato** | Delta Lake |
| **Modo** | MERGE (upsert) |

### Transformaciones aplicadas

| Transformación | Posts | Users |
|----------------|-------|-------|
| Decodificación base64 → texto | Body, Title, Tags, OwnerDisplayName, LastEditorDisplayName, ContentLicense | DisplayName, AboutMe, WebsiteUrl, Location |
| Decodificación base64 → numérico | ParentId (LongType) | Reputation (LongType) |
| Columna de auditoría | `fecha_cargue = current_timestamp()` | `fecha_cargue = current_timestamp()` |
| Deduplicación | `dropDuplicates(["Id"])` | `dropDuplicates(["Id"])` |

### Escritura con Delta MERGE

```
Si la tabla NO existe → CREATE (primera carga)
Si la tabla YA existe → MERGE (upsert):
  - Id existe → UPDATE
  - Id nuevo → INSERT
```

### Funciones

| Función | Descripción |
|---------|-------------|
| `decode_col()` | Decodifica base64 → String (para columnas de texto) |
| `decode_col_long()` | Decodifica base64 → LongType (para columnas numéricas como Reputation, ParentId) |
| `merge_into_silver()` | Escribe DataFrame en Silver con Delta MERGE, mostrando conteo de inserts vs updates |

## 🥇 Capa Gold — Pendiente

La capa Gold (agregaciones de negocio, KPIs, dashboards) queda como siguiente paso de la arquitectura Medallion.

## 🔧 Requisitos

- **Databricks Runtime** con PySpark y Delta Lake
- **Unity Catalog** habilitado
- **Azure Blob Storage** configurado (`stuaprod001cus`)
- Permisos para crear catálogos: `bronzefede`, `silversamuel`

## ⚡ Ejecución

```
1. Ejecutar 01_bronze_ingest.ipynb → Crea tablas Bronze
2. Ejecutar 02_silver_transform.ipynb → Lee Bronze, transforma y escribe Silver
3. (Pendiente) Ejecutar 03_gold_analytics.ipynb → Agregaciones de negocio
```

## 🔍 Correcciones Aplicadas

Se revisaron y corrigieron los siguientes problemas respecto a las versiones originales:

| Problema | Original | Corrección |
|----------|----------|------------|
| Puente PyArrow→Spark | `.to_pandas()` (pierde tipos) | `.to_pylist()` (preserva tipos) |
| Reputation/ParentId | `decode_col()` → String | `decode_col_long()` → LongType |
| `fecha_cargue` | `lit(datetime.now())` (hora driver) | `current_timestamp()` (distribuido) |
| Deduplicación | Sin verificación | `dropDuplicates(["Id"])` antes del MERGE |
| Validación decodificación | Sin verificación | `show(3)` de muestra post-decodificación |
| Reporte calidad Bronze | Sin reporte | Null counts por columna |

## 👥 Autores

- **Bronze:** Fede — Ingesta de datos crudos
- **Silver:** Samuel — Transformación y limpieza
- **Correcciones:** Cesar — Review y fixes

---

*Proyecto 3 — Arquitectura Medallion | Ing. Datos e IA — UAO 2026-1S*