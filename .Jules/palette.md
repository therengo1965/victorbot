# Palette Journal (UX & Accesibilidad)

Este diario registra aprendizajes críticos de UX y accesibilidad, patrones de comportamiento sorprendentes y mejoras de micro-UX.

## Directrices de Accesibilidad
- **Iconos:** Todos los botones que solo contienen iconos deben tener etiquetas ARIA (`aria-label`).
- **Navegación:** Asegurar que todos los elementos interactivos sean accesibles mediante el teclado (estados de foco, orden de tabulación).
- **Estados:** Proporcionar texto alternativo descriptivo para imágenes relacionadas con el estado (ej. barras de progreso).

## Mejoras de Micro-UX
- [x] Implementar anclas HTML explícitas para una navegación robusta en la documentación (GUIA.md y ROADMAP.md).

## Aprendizajes Críticos
## 2026-06-11 - Navegación Robusta en Documentación Técnica
**Learning:** Las anclas HTML explícitas (`<a id="..."></a>`) garantizan enlaces internos estables independientemente de cómo el renderizador (GitHub, VS Code, etc.) genere slugs de encabezados. Esto es vital cuando los encabezados incluyen emojis o caracteres especiales, que suelen ser tratados de forma inconsistente.
**Action:** Usar identificadores únicos y cortos en anclas explícitas para secciones críticas y proporcionar siempre un camino de "regreso al índice" para mejorar el flujo de lectura.
