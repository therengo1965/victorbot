# Palette Journal (UX & Accesibilidad)

Este diario registra aprendizajes críticos de UX y accesibilidad, patrones de comportamiento sorprendentes y mejoras de micro-UX.

## Directrices de Accesibilidad
- **Iconos:** Todos los botones que solo contienen iconos deben tener etiquetas ARIA (`aria-label`).
- **Navegación:** Asegurar que todos los elementos interactivos sean accesibles mediante el teclado (estados de foco, orden de tabulación).
- **Estados:** Proporcionar texto alternativo descriptivo para imágenes relacionadas con el estado (ej. barras de progreso).

## Mejoras de Micro-UX
- [ ] Implementar una mejora de micro-UX por tarea (máximo 50 líneas).

## Aprendizajes Críticos
## 2026-06-12 - Inlining de SVGs para UX y Accesibilidad
**Aprendizaje:** Incrustar SVGs directamente en el Markdown (Inlining) no solo elimina latencia de red, sino que permite usar atributos como `role="img"` y `aria-label` de forma más nativa y robusta que un tag `<img>` estándar.
**Acción:** Preferir el inlining para assets pequeños (< 2KB) que transmiten información de estado crítica (como barras de progreso).
