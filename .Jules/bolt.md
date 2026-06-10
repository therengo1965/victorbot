# Bolt Journal (Rendimiento)

Este diario documenta aprendizajes específicos sobre rendimiento, cuellos de botella detectados e impacto medible de las optimizaciones.

## Directrices de Rendimiento
- **Assets Locales:** Localizar assets estáticos (SVGs, imágenes) en `docs/assets/` para eliminar dependencias de terceros y reducir latencia.
- **Inlining de Assets:** Inlinear SVGs pequeños (< 2KB) en Markdown para eliminar peticiones HTTP adicionales.
- **Verificación:** Ejecutar `pnpm lint` y `pnpm test` antes de cada PR.
- **Documentación:** Explicar las optimizaciones en los comentarios del código.

## Cuellos de Botella y Optimizaciones

## 2026-06-10 - Inlining de Barra de Progreso en README
**Learning:** Inlinear un SVG directamente en el README.md en lugar de usar un asset local (o remoto) elimina una petición HTTP adicional y el tiempo de procesamiento del navegador para resolver la ruta del asset. Esto es especialmente beneficioso para elementos estructurales críticos de la documentación.
**Action:** Preferir el inlining para elementos visuales estáticos y pequeños que forman parte de la estructura crítica de la documentación para maximizar la velocidad de carga.

## Impacto Medible
- **Reducción de Peticiones:** Reducción de 1 petición HTTP por cada visualización del README.
- **Latencia:** Ahorro estimado de 50-100ms (DNS/TCP/TLS + HTTP Round-trip) por cada asset inlineado.
- **Consistencia:** El asset siempre está disponible, incluso si falla la resolución de rutas relativas en ciertos visores de Markdown.
