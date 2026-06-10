# Palette Journal (UX & Accesibilidad)

Este diario registra aprendizajes críticos de UX y accesibilidad, patrones de comportamiento sorprendentes y mejoras de micro-UX.

## Directrices de Accesibilidad
- **Iconos:** Todos los botones que solo contienen iconos deben tener etiquetas ARIA (`aria-label`).
- **Navegación:** Asegurar que todos los elementos interactivos sean accesibles mediante el teclado (estados de foco, orden de tabulación).
- **Estados:** Proporcionar texto alternativo descriptivo para imágenes relacionadas con el estado (ej. barras de progreso).

## Mejoras de Micro-UX
- [x] Implementar anclas HTML explícitas para una navegación robusta en la hoja de ruta.

## Aprendizajes Críticos
## 2025-05-14 - Navegación Robusta en Documentación
**Learning:** El uso de anclas HTML explícitas (`<a id="..."></a>`) en archivos Markdown extensos proporciona una navegación interna mucho más fiable que depender de la generación automática de IDs de los encabezados, la cual varía entre renderizadores y es frágil ante cambios estéticos en los títulos.
**Action:** Implementar siempre anclas explícitas en secciones clave de documentos técnicos y hojas de ruta.
