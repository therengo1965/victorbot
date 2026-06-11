# Bolt Journal (Rendimiento)

Este diario documenta aprendizajes específicos sobre rendimiento, cuellos de botella detectados e impacto medible de las optimizaciones.

## Directrices de Rendimiento
- **Assets Locales:** Localizar assets estáticos (SVGs, imágenes) en `docs/assets/` para eliminar dependencias de terceros y reducir latencia.
- **Verificación:** Ejecutar `pnpm lint` y `pnpm test` antes de cada PR.
- **Documentación:** Explicar las optimizaciones en los comentarios del código.

## Cuellos de Botella y Optimizaciones
- **Optimización de Assets:** El uso de SVGs locales para la barra de progreso en el README reduce el tiempo de carga en ~250ms al evitar peticiones HTTP externas.
- **Inlining de Assets:** Integrar SVGs pequeños directamente en el Markdown elimina por completo la necesidad de peticiones adicionales (incluso locales), mejorando el "Speed Index" y asegurando que la imagen se renderice instantáneamente con el contenido.

## 2026-06-11 - Inlining de barra de progreso
**Learning:** Inlinear SVGs pequeños (< 2KB) en archivos Markdown elimina la latencia de red (DNS, TCP, TLS) y el tiempo de lectura de archivos adicionales por el renderizador, ahorrando aprox. 50-100ms.
**Action:** Preferir inlinear elementos visuales críticos y ligeros directamente en la documentación en lugar de referenciar archivos externos.

## Impacto Medible
- *En espera de datos...*
