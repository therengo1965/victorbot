# Bolt Journal (Rendimiento)

Este diario documenta aprendizajes específicos sobre rendimiento, cuellos de botella detectados e impacto medible de las optimizaciones.

## 2025-06-08 - Inlining de SVGs para optimización de carga de documentación
**Learning:** Integrar SVGs pequeños (< 2KB) directamente en el Markdown elimina la latencia de red (DNS, TCP, TLS handshakes) y reduce el número de peticiones HTTP, lo cual es crítico para la experiencia de "Speed as a Feature" en la documentación del proyecto.
**Action:** Inlinear assets visuales pequeños en archivos Markdown y eliminar los archivos fuente redundantes para mantener una única fuente de verdad y maximizar el rendimiento de carga.
