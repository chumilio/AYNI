# Documento de Requerimientos del Producto (PRD) - Ayni 📑

Este documento captura los requerimientos funcionales y no funcionales para asegurar que el producto resuelva los problemas reales de los dueños de tiendas.

## 🎯 Objetivo del Proyecto
Empoderar a dueños de tiendas minoristas y mayoristas con un sistema de inventario móvil que utiliza el escaneo por cámara para simplificar las operaciones y la facturación.

## 📋 Requerimientos Funcionales (RF)

### RF-01: Escaneo de Códigos de Barras
- El sistema debe capturar códigos de barras de productos usando la cámara móvil.
- Formatos soportados: EAN-13, UPC-A, QR Code.

### RF-02: Gestión de Inventario
- Los usuarios pueden crear, actualizar y eliminar entradas de productos.
- Cada producto debe tener: Nombre, Categoría, Precio, Cantidad en Stock y Código de Barras.

### RF-03: Facturación y Ventas
- El usuario puede seleccionar ítems para generar una "boleta" o comprobante de pago simple.
- El sistema debe calcular totales e impuestos automáticamente.

### RF-04: Sincronización Multi-Usuario
- Los datos deben sincronizarse en tiempo real entre la aplicación Android y el dashboard web a través de Supabase.

## ⚙️ Requerimientos No Funcionales (RNF)

### RNF-01: Capacidad Offline
- La app debe permitir la búsqueda de productos y movimientos básicos sin una conexión activa a internet (usando cache local).

### RNF-02: Rendimiento
- El tiempo de respuesta del escaneo de cámara debe ser inferior a 200ms.
- La sincronización inicial de datos no debe bloquear la interfaz de usuario.

### RNF-03: Seguridad
- Los datos de la tienda deben estar aislados. Los dueños no pueden acceder a datos de otras tiendas (Supabase RLS).

### RNF-04: Fiabilidad
- **70% de Cobertura de Código** para la lógica de negocio para asegurar la seguridad de las transacciones.

## 👥 Interesados (Stakeholders)
- **Gri**: Líder de Dashboard Web.
- **Jose**: Líder de Backend e Integraciones.
- **Manu**: Product Owner y Líder de Mobile.

---
*Práctica Estándar: La documentación es el plano del éxito.*
