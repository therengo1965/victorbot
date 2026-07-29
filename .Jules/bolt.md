# Diario de Rendimiento (Bolt) ⚡

Este diario registra las optimizaciones técnicas y de rendimiento de VictorBot.

## 2025-05-22 - Inicialización del Diario
**Aprendizaje:** El rendimiento es una característica, no un extra.
**Acción:** Monitorizar los tiempos de respuesta del LLM desde la Fase 2.

## 2026-07-27 - Optimización de Rendimiento de Navegación y Peso de Recursos Visuales
**Learning:** El uso de anclajes HTML semánticos e identificadores ASCII puros (`<h2 id="...">`) directamente en los encabezados elimina la duplicación de IDs de slugificación, acelera la interpretación del navegador y optimiza la velocidad de navegación del documento. Adicionalmente, el inlinear SVGs de forma minificada (removiendo metadatos innecesarios y omitiendo namespaces pesados como `xmlns` donde sea posible) reduce el tiempo de renderizado y elimina las peticiones HTTP externas, conservando la plena accesibilidad mediante etiquetas semánticas y la etiqueta `<title>` para lectores de pantalla.
**Action:** Inlinear, minificar y estructurar de manera óptima todos los recursos visuales y enlaces de navegación interna en la documentación, manteniendo un estricto control sobre el tamaño del diff para evitar el ruido de scaffolding.
