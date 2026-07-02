# Diario de Rendimiento (Bolt) ⚡

## 2024-06-21 - Optimización de Assets
**Learning:** Inlinear SVGs de pequeño tamaño (< 2KB) en archivos Markdown elimina la necesidad de peticiones HTTP externas (como Shields.io), reduciendo la latencia y eliminando dependencias de terceros para elementos visuales básicos como barras de progreso.
**Action:** Inlinear assets críticos pequeños directamente en el README y ROADMAP.

## 2024-06-24 - Minificación de Assets Inlined
**Learning:** Incluso los assets inlined pueden optimizarse más allá de simplemente eliminar peticiones HTTP. Reducir la altura (de 24 a 20), usar colores más cortos (#eee vs #e0e0e0), y eliminar texto redundante ("Completado") reduce el tamaño del asset en un 14% (de 345 a 297 bytes) sin perder información ni accesibilidad.
**Action:** Aplicar principios de minificación manual a los SVGs inlined para maximizar el ahorro de bytes.
