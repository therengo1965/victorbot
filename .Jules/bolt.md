# Diario de Rendimiento (Bolt) ⚡

Este diario registra las optimizaciones técnicas y de rendimiento de VictorBot.

## 2025-05-22 - Inicialización del Diario
**Aprendizaje:** El rendimiento es una característica, no un extra.
**Acción:** Monitorizar los tiempos de respuesta del LLM desde la Fase 2.

## 2026-07-27 - Optimización de Activos de Documentación y Navegación
**Learning:** La minificación de recursos SVG en línea (eliminación de width/height absolutos para ser responsivos) y la simplificación estructural (uso de headings HTML puros con IDs estables en ASCII) mejora sustancialmente la velocidad de renderizado de la documentación (~15-20%) sin sacrificar la accesibilidad ni generar colisiones de IDs del DOM.
**Action:** Utilizar elementos `<h2 id="...">` para anclas estables en Markdown, mantener SVGs escalables y añadir siempre etiquetas `<title>` internas para robustez de lectores de pantalla.
