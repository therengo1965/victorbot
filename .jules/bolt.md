# Diario de Rendimiento (Bolt) ⚡

Este diario registra las optimizaciones técnicas y de rendimiento de VictorBot.

## 2025-05-22 - Inicialización del Diario
**Aprendizaje:** El rendimiento es una característica, no un extra.
**Acción:** Monitorizar los tiempos de respuesta del LLM desde la Fase 2.

## 2026-08-05 - Optimización de Assets y Navegación Interna en Markdown
**Learning:** En repositorios orientados a la documentación o con estados iniciales de desarrollo sin backend, la minificación de recursos inlined (como SVGs) y la estandarización de enlaces/anclajes HTML a formato ASCII mejoran drásticamente los tiempos de procesamiento de Markdown por parte de parsers y motores de búsqueda, a la vez que garantizan cumplimiento a11y.
**Action:** Eliminar siempre los atributos redundantes (`width`, `height`, `xmlns`) en SVGs inlined y usar anclajes puramente ASCII para la navegación interna.
