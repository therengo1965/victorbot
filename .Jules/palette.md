# Diario de Diseño (Palette) 🎨

Este diario registra las decisiones de UX, accesibilidad y diseño visual de VictorBot.

## 2025-05-22 - Inicialización del Diario
**Aprendizaje:** Mantener un registro de UX ayuda a mantener la consistencia en el desarrollo.
**Acción:** Crear este archivo y definir los principios de diseño.

## 2026-07-27 - Accesibilidad en Barras de Progreso SVG y Navegación
**Learning:** Las barras de progreso SVG embebidas en Markdown se benefician enormemente al incluir un atributo `aria-label` descriptivo, un `role="img"`, y una etiqueta `<title>` interna para ofrecer la mejor compatibilidad con lectores de pantalla. Adicionalmente, el uso de migas de pan con la página actual deshabilitada y destacada en negrita optimiza el Developer Experience (Dev-UX).
**Action:** Utilizar el formato estandarizado y responsivo de 200x20px con `role="img"`, `aria-label`, y `<title>` anidado en el SVG de progreso, y mantener enlaces limpios en la navegación.

## 2026-07-27 - Evitar Colisión de IDs de Cabecera con Anclajes HTML Explícitos
**Learning:** El uso de anclajes HTML explícitos aplicados directamente sobre las cabeceras (ej. `<h2 id="fase-1">`) evita las colisiones de ID y la fragilidad de los enlaces internos debidos a los algoritmos de autogeneración de slugs de los diferentes renderizadores de Markdown. Además, los enlaces compactos "Volver al índice" (`[⬆️ Volver al índice](#indice-fases)`) mejoran la navegación sin saturar la vista móvil.
**Action:** Usar identificadores únicos directamente en las etiquetas de encabezado HTML e incluir enlaces sutiles de retorno al índice para optimizar la navegación interna en documentos extensos.
