# Diario de Diseño (Palette) 🎨

Este diario registra las decisiones de UX, accesibilidad y diseño visual de VictorBot.

## 2026-07-05 - Accesibilidad en SVGs de Progreso
**Aprendizaje:** Los SVGs inlined que representan progreso necesitan un tag `<title>` interno además del `aria-label` para que los lectores de pantalla proporcionen una descripción clara en todos los navegadores.
**Acción:** Siempre incluir `<title>` dentro del `<svg>` para indicadores de estado visuales.
