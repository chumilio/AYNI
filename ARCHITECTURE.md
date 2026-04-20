# Estándares de Arquitectura Clean 🏗️

Ayni sigue los principios de **Clean Architecture** para asegurar que la aplicación móvil sea independiente de librerías, fácil de probar y altamente escalable.

## 📐 La Regla de Dependencia
Las dependencias solo apuntan **hacia adentro**. La capa de Dominio no sabe nada de la UI o de la Base de Datos.

```mermaid
graph RL
    Presentation[Capa de Presentación / UI] --> Domain[Capa de Dominio / Lógica]
    Data[Capa de Datos / Infraestructura] --> Domain
```

## 📦 Desglose de Capas

### 1. Capa de Dominio (El Núcleo)
*Kotlin Puro - Sin dependencias de Android.*
- **Entidades**: Modelos de negocio (ej: `Product`, `Transaction`).
- **Casos de Uso (Interactors)**: Bloques de lógica de propósito único (ej: `FetchProductByBarcode`).
- **Interfaces de Repositorio**: Definiciones de cómo se deben manejar los datos (implementadas por la capa de Datos).

### 2. Capa de Datos (La Implementación)
*Maneja las fuentes de datos.*
- **Repositorios**: Implementan las interfaces de Dominio.
- **Servicio Supabase**: Interacción con la API remota.
- **Base de Datos Room**: Cache local para soporte offline-first.
- **Mappers**: Convierten modelos de datos (JSON/Entity) a modelos de Dominio.

### 3. Capa de Presentación (La UI)
*Interacción con el usuario.*
- **Jetpack Compose**: Componentes de interfaz declarativos.
- **ViewModels**: Manejan el estado de la UI e interactúan con los Casos de Uso.
- **UI State**: Estados inmutables que representan los datos de la pantalla.

## 💉 Inyección de Dependencias (Hilt)
Usamos **Hilt** para gestionar las dependencias.
- **SingletonComponent**: Para clientes de Supabase y Bases de Datos.
- **ViewModelComponent**: Para la inyección de Repositorios y Casos de Uso en los ViewModels.

## 🧪 Estrategia de Pruebas
- **Pruebas Unitarias**: Obligatorias para la **Capa de Dominio** (Casos de Uso). Objetivo: **70% de Cobertura**.
- **Pruebas de Integración**: Verificación del comportamiento de Repositorios con APIs de Supabase mockeadas.
- **Pruebas de UI**: Verificación de flujos críticos usando la librería de pruebas de Compose.

---
*El código limpio es un hábito, no una meta.*
