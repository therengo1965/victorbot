# Diario de Rendimiento (Bolt) ⚡

Este diario registra las optimizaciones técnicas y de rendimiento de VictorBot.

## 2025-05-22 - Inicialización del Diario
**Aprendizaje:** El rendimiento es una característica, no un extra.
**Acción:** Monitorizar los tiempos de respuesta del LLM desde la Fase 2.

## 2026-07-08 - Optimización de Assets y Navegación de Documentación
**Learning:** Minificar SVGs inlined removiendo atributos redundantes (`viewBox`, `xmlns`, `font-family`) reduce su tamaño en más de un 12% (incluso al añadir etiquetas `<title>` de accesibilidad). Adicionalmente, el uso de enlaces internos Markdown nativos en lugar de HTML acelera el renderizado y la navegación en visores Markdown estándar.
**Action:** Inlinear, minificar y documentar todos los recursos visuales en la documentación del proyecto, eliminando elementos innecesarios y garantizando la accesibilidad mediante etiquetas semánticas.
