# Diario de Rendimiento (Bolt) ⚡

Este diario registra las optimizaciones técnicas y de rendimiento de VictorBot.

## 2026-08-05 - Inlining y Minificación de SVG con Encabezados Directos HTML en ROADMAP.md
**Learning:** El inlining y la minificación extrema de micro-assets SVG (< 1KB) para la barra de progreso en archivos de documentación crítica elimina las peticiones de red y latencia de carga. Además, el uso de encabezados HTML explícitos `<h2 id="fase-X">` previene colisiones de ID con procesadores automáticos de slugs, optimiza la velocidad de navegación del motor y garantiza compatibilidad total con lectores de pantalla mediante roles y títulos de accesibilidad.
**Action:** Usar siempre SVGs inlined minificados con roles de accesibilidad adecuados y encabezados HTML explícitos para enlaces estables y de alto rendimiento en documentación Markdown.
