# Guía de Desarrollo y Hoja de Ruta 🚀

Este documento define el proceso de ingeniería de alto estándar para el proyecto Android Ayni.

## 🛠 Stack Tecnológico y Estándares
- **Lenguaje**: Kotlin 1.9+
- **Arquitectura**: Clean Architecture (Por capas)
- **UI**: Jetpack Compose
- **DI**: Hilt (Estándar de la industria)
- **Base de Datos**: Supabase + Room (Enfoque offline-first)
- **Pruebas**: JUnit5 + MockK (Objetivo: 70% de cobertura en la capa de Dominio)

## 📅 Fases del Ciclo de Vida del Software (SDLC)

### Fase 0: Descubrimiento y Requerimientos 🔍
- [ ] Definir Persona del Usuario (Dueño de tienda, Empleado).
- [ ] Documentar Requerimientos Funcionales (RF) y No Funcionales (RNF). Ver [REQUIREMENTS.md](file:///d:/ayni/REQUIREMENTS.md).
- [ ] Crear Wireframes de UI/UX (Figma, stitch).
- [x] Diseñar el diagrama de Entidad-Relación de la base de datos. Ver [DATABASE_SCHEMA.md](file:///d:/ayni/DATABASE_SCHEMA.md).

### Fase 1: Cimientos Enterprise 🧱 (Fase Actual)
- [ ] **Configuración de Arquitectura**: Implementación de capas (Data, Domain, Presentation).
- [ ] **DI Framework**: Configuración de módulos Hilt.
- [ ] **Linting**: Configurar `ktlint` y `detekt` para forzar la calidad del código.
- [ ] **Integración Supabase**: Configurar Auth y patrones Repository para datos remotos.

### Fase 2: Escaneo e Inventario 🔎
- [ ] Implementación de ML Kit para escaneo de códigos de barras.
- [ ] Caso de uso: `GetProductByBarcode`.
- [ ] Caso de uso: `AddProductToInventory`.
- [ ] Integración de Room para cacheo local.

### Fase 3: Ventas y Facturación 🧾
- [ ] Caso de uso: `CalculateTransactionTotal`.
- [ ] Lógica de generación de PDFs para recibos.
- [ ] Lógica de sincronización Nube-Local.

## 🏁 Puertas de Calidad (Quality Gates)

### Definición de "Listo" (DoR - Definition of Ready)
Una tarea está lista para desarrollarse solo si:
- [ ] Tiene un objetivo claro y criterios de aceptación definidos.
- [ ] Los diseños de UI están finalizados (si aplica).
- [ ] Las dependencias técnicas están despejadas.

### Definición de "Hecho" (DoD - Definition of Done)
Una tarea se considera completa solo si:
- [ ] El código sigue los principios de Clean Architecture.
- [ ] **70%+ de cobertura de pruebas unitarias** en la lógica de negocio.
- [ ] El código pasa los chequeos de linting (`ktlint`).
- [ ] El Pull Request (PR) es revisado y aprobado por al menos un compañero.

---
*Estándar de la industria: "Mide dos veces, corta una."*
