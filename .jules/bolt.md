# ⚡ Diario de Rendimiento (Bolt)

Este diario documenta las optimizaciones de rendimiento realizadas en VictorBot.

## Filosofía de Bolt
- La velocidad es una característica.
- Cada milisegundo cuenta.
- Medir primero, optimizar después.
- No sacrificar la legibilidad por micro-optimizaciones.

## 2025-05-21 - Optimización de Assets de Documentación
**Aprendizaje:** El uso de servicios externos de insignias (como Shields.io) o assets locales referenciados introduce latencia de red (DNS, TCP, TLS) y dependencia del sistema de archivos. Incrustar SVGs minificados directamente en el Markdown elimina estas solicitudes.
**Acción:** Inlinear y minificar SVGs de progreso en archivos de documentación crítica para asegurar una carga instantánea y visualización consistente.
