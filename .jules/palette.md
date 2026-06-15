# Diario de Diseño (Palette) 🎨

Este archivo registra decisiones críticas de UX, accesibilidad y patrones de diseño para VictorBot.

## 2025-06-15 - Implementación de Navegación en Documentación
**Aprendizaje:** El uso de anclajes HTML explícitos (`<a id="..."></a>`) y enlaces de "Volver al índice" mejora significativamente la navegabilidad en archivos Markdown largos dentro de plataformas como GitHub.
**Acción:** Mantener este patrón en todos los documentos técnicos y hojas de ruta.

## 2025-06-15 - Barra de Progreso Inlined
**Aprendizaje:** Inyectar el SVG de la barra de progreso directamente en el README.md (inlining) elimina latencias de red y problemas de carga de assets externos o locales, mejorando la disponibilidad inmediata de la información visual.
**Acción:** Preferir SVGs inlined para indicadores de estado críticos.
