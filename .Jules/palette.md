# Diario de Diseño (Palette) 🎨

Este diario registra las decisiones de UX, accesibilidad y diseño visual de VictorBot.

## 2026-07-27 - Accesibilidad en Barras de Progreso SVG
**Learning:** Las barras de progreso SVG embebidas en Markdown se benefician enormemente al incluir tanto un atributo 'aria-label' como una etiqueta '<title>' interna para ofrecer la mejor compatibilidad con lectores de pantalla.
**Action:** Utilizar el formato estandarizado y responsivo de 200x20px con 'role="img"', 'aria-label', y '<title>' anidado en el SVG.
