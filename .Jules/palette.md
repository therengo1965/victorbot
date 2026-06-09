# Palette Journal (UX & Accesibilidad)

Este diario registra aprendizajes críticos de UX y accesibilidad, patrones de comportamiento sorprendentes y mejoras de micro-UX.

## Directrices de Accesibilidad
- **Iconos:** Todos los botones que solo contienen iconos deben tener etiquetas ARIA (`aria-label`).
- **Navegación:** Asegurar que todos los elementos interactivos sean accesibles mediante el teclado (estados de foco, orden de tabulación).
- **Estados:** Proporcionar texto alternativo descriptivo para imágenes relacionadas con el estado (ej. barras de progreso).

## Mejoras de Micro-UX
- [ ] Implementar una mejora de micro-UX por tarea (máximo 50 líneas).

## Aprendizajes Críticos
- **Navegación en Documentación Extensa:** El uso de anclas HTML (`<a name="..."></a>`) explícitas mejora la fiabilidad de los enlaces internos en entornos como GitHub/GitLab, especialmente con caracteres especiales o emojis en los encabezados.
