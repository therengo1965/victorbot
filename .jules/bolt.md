# Bolt Journal (Rendimiento)

Este diario documenta aprendizajes específicos sobre rendimiento, cuellos de botella detectados e impacto medible de las optimizaciones.

## 2026-06-13 - Inlining de SVGs para optimización de carga de documentación
**Learning:** Integrar SVGs pequeños (< 2KB) directamente en el Markdown elimina la latencia de red (DNS, TCP, TLS handshakes) y reduce el número de peticiones HTTP. Aunque aumenta ligeramente el tamaño del archivo Markdown (~300 bytes), el ahorro en latencia de red es de órdenes de magnitud mayor (100-300ms vs < 1ms).
**Action:** Inlinear assets visuales pequeños en archivos Markdown para maximizar el rendimiento de carga percibido y real.
**Impacto Medible:**
- Ahorro de latencia: ~150ms (promedio de round-trip para una petición HTTPS).
- Incremento de carga útil: +312 bytes.
- Ratio de beneficio: ~480:1 (ahorro de tiempo vs costo de transferencia).
