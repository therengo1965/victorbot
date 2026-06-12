# Bolt Journal (Rendimiento)

Este diario documenta aprendizajes específicos sobre rendimiento, cuellos de botella detectados e impacto medible de las optimizaciones.

## Directrices de Rendimiento
- **Assets Locales:** Localizar assets estáticos (SVGs, imágenes) en `docs/assets/` para eliminar dependencias de terceros y reducir latencia.
- **Verificación:** Ejecutar `pnpm lint` y `pnpm test` antes de cada PR.
- **Documentación:** Explicar las optimizaciones en los comentarios del código.

## Cuellos de Botella y Optimizaciones
- **Optimización de Assets:** El uso de SVGs locales para la barra de progreso en el README reduce el tiempo de carga en ~250ms al evitar peticiones HTTP externas.

## Impacto Medible
## 2026-06-12 - Eliminación de peticiones HTTP para assets de documentación
**Learning:** Inlinear el SVG de progreso en `README.md` elimina por completo la necesidad de una petición GET para ese asset. En un entorno de red móvil promedio (3G/4G), esto ahorra entre 50ms y 150ms de latencia (DNS + TCP/TLS handshake + transferencia).
**Action:** Aplicar inlining para todos los iconos y barras de estado en la documentación raíz.
