# Esquema de Base de Datos (Fase 0) 🗄️

Este documento define la estructura de datos para Ayni, optimizada para **Supabase (PostgreSQL)**.

## 📊 Diagrama de Relaciones (ERD)

```mermaid
erDiagram
    TIENDAS ||--o{ PRODUCTOS : "contiene"
    TIENDAS ||--o{ TRANSACCIONES : "procesa"
    TRANSACCIONES ||--|{ ITEMS_TRANSACCION : "incluye"
    PRODUCTOS ||--o{ ITEMS_TRANSACCION : "es parte de"

    TIENDAS {
        uuid id PK
        string nombre
        uuid owner_id FK "auth.users"
        timestamp created_at
    }

    PRODUCTOS {
        uuid id PK
        uuid tienda_id FK
        string codigo_barras "Único por tienda"
        string nombre
        string categoria
        decimal precio
        int stock
        timestamp last_update
    }

    TRANSACCIONES {
        uuid id PK
        uuid tienda_id FK
        decimal monto_total
        timestamp created_at
    }

    ITEMS_TRANSACCION {
        uuid id PK
        uuid transaccion_id FK
        uuid producto_id FK
        int cantidad
        decimal precio_unitario
    }
```

## 📝 Reglas de Negocio (Base de Datos)

1. **Aislamiento**: Todas las consultas deben filtrar por `tienda_id` usando **Row Level Security (RLS)** de Supabase. El dueño de una tienda no puede ver productos de otra.
2. **Códigos de Barras**: El campo `codigo_barras` debe ser único dentro de la misma tienda, pero permitir que el mismo producto exista en tiendas diferentes con el mismo código.
3. **Integridad**: Si se elimina un producto, debemos decidir si se eliminan sus ventas históricas (Cascade) o si se mantienen para reportes (Set Null/Restricted). *Recomendación industrial: Nunca eliminar registros de ventas.*

---
*Estándar de la industria: Definir el esquema antes de tocar el código previene deudas técnicas masivas.*
