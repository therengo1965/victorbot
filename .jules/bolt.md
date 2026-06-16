# Diario de Rendimiento (Bolt) ⚡

Este archivo registra optimizaciones de rendimiento y métricas de velocidad para VictorBot.

## 2025-06-15 - Optimización de Assets de Documentación
**Aprendizaje:** Localizar assets (como SVGs) o inyectarlos directamente en el Markdown reduce las peticiones HTTP y elimina redirecciones (301), lo que acelera la carga de la documentación en entornos con baja conectividad.
**Acción:** Continuar monitoreando el tamaño del repositorio al usar assets locales vs inlined.

## 2026-06-15 - Inyección y Minificación de SVG en ROADMAP.md
**Aprendizaje:** Inyectar SVGs minificados directamente en archivos Markdown de alta rotación como el ROADMAP elimina peticiones HTTP (ahorrando ~50-100ms de latencia) y garantiza que los indicadores visuales de progreso sean visibles incluso sin conexión a internet.
**Acción:** Implementar inlining para todos los micro-assets visuales (< 1KB) que forman parte del núcleo de la documentación.
