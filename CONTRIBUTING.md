# Guía de Contribución 🤝

¡Bienvenidos al equipo de desarrollo de Ayni! Este documento asegura que mantengamos una base de código limpia y profesional.

## 🌿 Estrategia de Ramas: GitHub Flow
1. **Rama Main**: Solo código listo para producción. Rama protegida.
2. **Rama de Funcionalidad (Feature)**: Crea una nueva rama por cada tarea.
   - Formato: `feature/descripcion-corta` o `fix/descripcion-corta`.
3. **Pull Request (PR)**: Siempre abre un PR para fusionar cambios en `main`.

## 📜 Estándares de Mensajes de Commit
Seguimos los **Conventional Commits** para mantener un historial legible:

- `feat:` -> Una nueva funcionalidad para el usuario.
- `fix:` -> Corrección de un error.
- `docs:` -> Solo cambios en la documentación.
- `chore:` -> Tareas de mantenimiento (actualizaciones, configuración).
- `refactor:` -> Cambios en el código que ni corrigen un error ni añaden una funcionalidad.

**Ejemplo**: `feat: integrar escáner de códigos de barras`

## 🏁 Proceso de Pull Request (PR)
1. Sube tu rama al repositorio.
2. Abre un PR con una descripción de lo que cambió.
3. Al menos un miembro del equipo debe revisar el código.
4. Una vez aprobado, fusiona usando "Squash and Merge" para un historial limpio.

---
*Estándar Industrial: La consistencia en el historial de Git facilita el debugging y la colaboración.*
