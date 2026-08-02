# Diario de Diseño (Palette) 🎨

Este diario registra las decisiones de UX, accesibilidad y diseño visual de VictorBot.

## 2025-05-22 - Inicialización del Diario
**Aprendizaje:** Mantener un registro de UX ayuda a mantener la consistencia en el desarrollo.
**Acción:** Crear este archivo y definir los principios de diseño.

## 2026-07-27 - Accesibilidad en Barras de Progreso SVG y Navegación
**Learning:** Las barras de progreso SVG embebidas en Markdown se benefician enormemente al incluir un atributo `aria-label` descriptivo, un `role="img"`, y una etiqueta `<title>` interna para ofrecer la mejor compatibilidad con lectores de pantalla. Adicionalmente, el uso de migas de pan con la página actual deshabilitada y destacada en negrita optimiza el Developer Experience (Dev-UX).
**Action:** Utilizar el formato estandarizado y responsivo de 200x20px con `role="img"`, `aria-label`, y `<title>` anidado en el SVG de progreso, y mantener enlaces limpios en la navegación.
