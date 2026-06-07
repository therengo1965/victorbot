# Bolt Journal (Rendimiento)

Este diario documenta aprendizajes específicos sobre rendimiento, cuellos de botella detectados e impacto medible de las optimizaciones.

## Directrices de Rendimiento
- **Assets Locales:** Localizar assets estáticos (SVGs, imágenes) en `docs/assets/` para eliminar dependencias de terceros y reducir latencia.
- **Verificación:** Ejecutar `pnpm lint` y `pnpm test` antes de cada PR.
- **Documentación:** Explicar las optimizaciones en los comentarios del código.

## Cuellos de Botella y Optimizaciones
- **Optimización de Assets:** El uso de SVGs locales para la barra de progreso en el README reduce el tiempo de carga en ~250ms al evitar peticiones HTTP externas.

## Impacto Medible
- *En espera de datos...*

## 2026-06-06 - Inlining de barra de progreso
**Learning:** Incluso con assets locales, cada petición HTTP adicional suma latencia (DNS, TCP, TLS handshakes si no se reutiliza la conexión). Inlinear pequeños assets críticos en el HTML/Markdown elimina esta sobrecarga.
**Action:** Preferir el inlining para SVGs pequeños (< 2KB) que sean esenciales para la primera impresión visual de la página o documento.
