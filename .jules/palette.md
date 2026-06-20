# Palette Journal (UX & Accesibilidad)

Este diario registra aprendizajes críticos de UX y accesibilidad, patrones de comportamiento sorprendentes y mejoras de micro-UX.

## Directrices de Accesibilidad
- **Iconos:** Todos los botones que solo contienen iconos deben tener etiquetas ARIA (`aria-label`).
- **Navegación:** Asegurar que todos los elementos interactivos sean accesibles mediante el teclado (estados de foco, orden de tabulación).
- **Estados:** Proporcionar texto alternativo descriptivo para imágenes relacionadas con el estado (ej. barras de progreso).

## Mejoras de Micro-UX
- [ ] Implementar una mejora de micro-UX por tarea (máximo 50 líneas).

## Aprendizajes Críticos
## 2026-06-07 - Uso de Anclas HTML en Documentación
**Learning:** Los enlaces internos de Markdown generados automáticamente pueden ser inestables cuando los encabezados contienen emojis o caracteres especiales en español. El uso de anclas HTML explícitas (`<a id="..."></a>`) garantiza una navegación robusta y persistente.
**Action:** Implementar siempre anclas HTML explícitas en documentos extensos con índices de contenido para asegurar que la experiencia de navegación del desarrollador (Dev-UX) sea fluida.
