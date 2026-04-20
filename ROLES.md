# Roles y Responsabilidades del Equipo 👥

Este documento define la división de trabajo para el ecosistema del proyecto Ayni.

## 🎨 Gri (Especialista Frontend / Web)
- **Foco Principal**: Dashboard Web (Next.js / Vite).
- **Responsabilidades**:
  - Desarrollar el panel de administración para dueños de tiendas.
  - Implementar visualización de datos de inventario y ventas.
  - Asegurar una UI premium y responsiva.
  - Integrar el SDK de Backend en el frontend.

## 🛠️ Jose (Ingeniero Backend)
- **Foco Principal**: Lógica de Servidor e Integraciones.
- **Responsabilidades**:
  - Implementar funciones de servidor (Edge Functions) para lógica compleja.
  - Gestionar la autenticación y políticas de seguridad (RLS).
  - Diseñar la API para clientes móviles y web.
  - Manejar integraciones con terceros (ej: generación de comprobantes).

## 👑 Manu (Líder Mobile y Arquitecto DB)
- **Foco Principal**: Aplicación Android (Kotlin) y Base de Datos (Postgres).
- **Responsabilidades**:
  - Implementar la lógica de escaneo de códigos de barras.
  - Diseñar y mantener el esquema de tablas en la base de datos.
  - Liderar la arquitectura del cliente móvil.
  - Sincronizar los requerimientos de datos entre plataformas.

---

## ⚡ Sugerencias de Stack Tecnológico (Alternativas)

Para el **Frontend y Backend Web**, aquí hay opciones de estándar industrial:

### Frontend Web
1. **Next.js (Vercel)**: La opción actual. Excelente para SEO y escalabilidad serverless.
2. **Vite + React (Cloudflare Pages)**: Ideal si buscan la máxima velocidad de carga y latencia mínima, ejecutando todo en el cliente.
3. **Astro**: Si el dashboard será principalmente de lectura de datos, Astro ofrece un rendimiento insuperable.

### Backend (Servicios de Datos)
1. **Supabase**: La opción elegida. Potente, basado en Postgres y con auth lista para usar.
2. **Appwrite**: Una alternativa *open-source* muy robusta y similar a Supabase.
3. **PocketBase**: Si necesitan prototipar extremadamente rápido (un solo archivo ejecutable con DB y Auth).

---
*Estándar de la industria: Definir roles claros evita el solapamiento de tareas y asegura la responsabilidad.*
