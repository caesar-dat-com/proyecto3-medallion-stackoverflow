# Arquitectura Medallion — Documentación Técnica

## ¿Qué es la Arquitectura Medallion?

La arquitectura Medallion (también llamada **Multi-Hop Architecture**) es un patrón de diseño para organizar datos en un data lake en tres capas progresivas:

```
[Bronze] → [Silver] → [Gold]
 Crudos      Limpios     Negocio
```

Cada capa agrega valor y calidad sobre la anterior.

## Capas

### 🥉 Bronze — Datos Crudos (Raw)

- **Propósito:** Ingesta fiel de la fuente, sin transformaciones
- **Formato:** Parquet (append-only o overwrite)
- **Esquema:** El que venga de la fuente (schema-on-read)
- **Retención:** Completa — nunca se borran datos originales
- **Gobernanza:** Unity Catalog (`bronzefede.default`)
- **Características:**
  - Datos exactamente como llegan de la fuente
  - Puede tener duplicados, nulls, tipos inconsistentes
  - Sirve como respaldo y auditoría
  - Overwrite en cada ejecución (reemplaza con última verdad)

### 🥈 Silver — Datos Limpios (Cleansed)

- **Propósito:** Limpiar, normalizar y enriquecer los datos
- **Formato:** Delta Lake (ACID transactions, time travel, MERGE)
- **Esquema:** Tipos correctos, columnas decodificadas
- **Gobernanza:** Unity Catalog (`silversamuel.default`)
- **Transformaciones aplicadas:**
  - Decodificación base64 → texto legible
  - Decodificación base64 → numéricos (LongType)
  - Columna de auditoría `fecha_cargue`
  - Deduplicación por `Id`
- **Escritura:** MERGE (upsert) — inserta nuevos, actualiza existentes
- **Características:**
  - Datos limpios y confiables
  - Tipos correctos (no strings donde debería ser número)
  - Sin duplicados
  - Time travel disponible (historial de cambios)

### 🥇 Gold — Datos de Negocio (Curated) — Pendiente

- **Propósito:** Agregaciones, KPIs, métricas de negocio
- **Formato:** Delta Lake
- **Ejemplos de tablas Gold para Stack Overflow:**
  - `top_users_by_reputation` — Ranking de usuarios
  - `posts_by_tag_monthly` — Posts por etiqueta por mes
  - `user_engagement_metrics` — Métricas de engagement
  - `tag_trends` — Tendencias de tags en el tiempo

## Flujo de Datos

```
                    Stack Overflow Dataset (ClickHouse S3)
                                    │
                                    ▼
                    ┌─────────────────────────────┐
                    │     BRONZE (bronzefede)      │
                    │                              │
                    │  posts: 630,020 filas        │
                    │  users: 375,129 filas        │
                    │                              │
                    │  Formato: Parquet             │
                    │  Escritura: Overwrite         │
                    └──────────────┬───────────────┘
                                   │
                          Transformaciones:
                          • Decodificar base64
                          • Tipos correctos
                          • Deduplicación
                          • fecha_cargue
                                   │
                                   ▼
                    ┌─────────────────────────────┐
                    │    SILVER (silversamuel)     │
                    │                              │
                    │  posts: 630,020 filas        │
                    │  users: 375,129 filas        │
                    │                              │
                    │  Formato: Delta               │
                    │  Escritura: MERGE (upsert)   │
                    └──────────────┬───────────────┘
                                   │
                          Agregaciones:
                          • KPIs de negocio
                          • Rankings
                          • Métricas temporales
                                   │
                                   ▼
                    ┌─────────────────────────────┐
                    │     GOLD (pendiente)          │
                    │                              │
                    │  top_users_by_reputation      │
                    │  posts_by_tag_monthly         │
                    │  user_engagement_metrics      │
                    │                              │
                    │  Formato: Delta               │
                    │  Escritura: CREATE OR REPLACE │
                    └─────────────────────────────┘
```

## Comparación de Capas

| Característica | Bronze | Silver | Gold |
|----------------|--------|--------|------|
| **Datos** | Crudos | Limpios | Agregados |
| **Formato** | Parquet | Delta | Delta |
| **Escritura** | Overwrite | MERGE | CREATE OR REPLACE |
| **Duplicados** | Posibles | Eliminados | N/A (agregaciones) |
| **Tipos** | Los de la fuente | Correctos | Optimizados para consulta |
| **Gobernanza** | Unity Catalog | Unity Catalog | Unity Catalog |
| **Auditoría** | No | `fecha_cargue` | `fecha_cargue` |
| **Time Travel** | No | Sí (Delta) | Sí (Delta) |

## Tecnologías

| Tecnología | Uso |
|-----------|-----|
| **Databricks** | Plataforma de ejecución |
| **PySpark** | Procesamiento distribuido |
| **PyArrow** | Lectura y filtro de Parquet en memoria |
| **Delta Lake** | Formato Silver/Gold (ACID, MERGE, time travel) |
| **Unity Catalog** | Gobernanza y registro de tablas |
| **Azure Blob Storage** | Almacenamiento (ABFS) |
| **requests** | Descarga HTTP de archivos Parquet |