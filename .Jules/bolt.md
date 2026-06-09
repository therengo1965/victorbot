# Bolt Journal (Rendimiento)

Este diario documenta aprendizajes específicos sobre rendimiento, cuellos de botella detectados e impacto medible de las optimizaciones.

## Directrices de Rendimiento
- **Assets Locales:** Localizar assets estáticos (SVGs, imágenes) en `docs/assets/` para eliminar dependencias de terceros y reducir latencia.
- **Verificación:** Ejecutar `pnpm lint` y `pnpm test` antes de cada PR.
- **Documentación:** Explicar las optimizaciones en los comentarios del código.

## Cuellos de Botella y Optimizaciones
- **Optimización de Assets:** Inlinear SVGs pequeños (< 2KB) directamente en Markdown elimina por completo el round-trip de red (DNS, TCP, TLS) para esos assets.

## 2026-06-09 - Inlining de Assets en Markdown
**Learning:** Inlinear un SVG de progreso directamente en el README.md en lugar de usar un asset local (o remoto) elimina una petición HTTP adicional y el tiempo de procesamiento del navegador para resolver la ruta del asset.
**Action:** Preferir el inlining para elementos visuales estáticos y pequeños que forman parte de la estructura crítica de la documentación.

## Impacto Medible
- **Latencia de Red:** Reducción de 1 petición HTTP (ahorro estimado de 50-100ms dependiendo de la red).
- **Rendimiento de Renderizado:** El navegador procesa el SVG como parte del DOM inicial.
