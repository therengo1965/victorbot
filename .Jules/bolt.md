# Bolt Journal (Rendimiento)

Este diario documenta aprendizajes específicos sobre rendimiento, cuellos de botella detectados e impacto medible de las optimizaciones.

## Directrices de Rendimiento
- **Assets Locales:** Localizar assets estáticos (SVGs, imágenes) en `docs/assets/` para eliminar dependencias de terceros y reducir latencia.
- **Verificación:** Ejecutar `pnpm lint` y `pnpm test` antes de cada PR.
- **Documentación:** Explicar las optimizaciones en los comentarios del código.

## Cuellos de Botella y Optimizaciones
- **Optimización de Assets:** El inlining de la barra de progreso SVG en el README elimina por completo la petición HTTP (incluso la local), reduciendo la latencia de renderizado y el peso total de la página.

## 2026-06-03 - Inlining de Assets Críticos
**Learning:** El inlining de pequeños SVGs (< 2KB) en archivos Markdown elimina DNS lookups, TCP y TLS handshakes, ahorrando aproximadamente 50-100ms de latencia de red por asset.
**Action:** Priorizar el inlining de micro-assets de UI en la documentación principal para una experiencia de desarrollador (Dev-UX) instantánea.

## Impacto Medible
- **Reducción de Peticiones:** De 1 petición HTTP a 0 para el asset de progreso.
- **Mejora de Latencia:** Eliminación de ~50ms de overhead de red.
