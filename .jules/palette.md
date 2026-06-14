# Palette Journal (UX & Accesibilidad)

Este diario registra aprendizajes críticos de UX y accesibilidad, patrones de comportamiento sorprendentes y mejoras de micro-UX.

## Directrices de Accesibilidad
- **Iconos:** Todos los botones que solo contienen iconos deben tener etiquetas ARIA (`aria-label`).
- **Navegación:** Asegurar que todos los elementos interactivos sean accesibles mediante el teclado (estados de foco, orden de tabulación).
- **Estados:** Proporcionar texto alternativo descriptivo para imágenes relacionadas con el estado (ej. barras de progreso).

## Mejoras de Micro-UX
- [ ] Implementar una mejora de micro-UX por tarea (máximo 50 líneas).

## Aprendizajes Críticos
## 2026-06-14 - Navegación Robusta en Documentación
**Learning:** El uso de anclas HTML explícitas (`<a id="..."></a>`) para encabezados en archivos Markdown largos garantiza una vinculación interna fiable, especialmente cuando los encabezados contienen emojis o caracteres especiales que pueden variar en su generación de slugs según la plataforma (GitHub/GitLab).
**Action:** Implementar siempre anclas explícitas y enlaces de "Volver al inicio" en documentos extensos para mejorar la navegabilidad y la accesibilidad (Dev-UX).
