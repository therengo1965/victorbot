# Diario de Diseño (Palette) 🎨

Este diario registra las decisiones de UX, accesibilidad y diseño visual de VictorBot.

## 2025-05-22 - Inicialización del Diario
**Aprendizaje:** Mantener un registro de UX ayuda a mantener la consistencia en el desarrollo.
**Acción:** Crear este archivo y definir los principios de diseño.

## 2026-07-08 - Optimización de Navegación y Accesibilidad de Elementos en Hoja de Ruta
**Learning:** Los enlaces de navegación que apuntan a sí mismos rompen el flujo lógico del usuario, por lo que deshabilitar y destacar en negrita la página actual en las migas de pan mejora el Dev-UX. Asimismo, el uso de anclas con caracteres no-ASCII en Markdown suele causar problemas de renderizado e interpretación en diferentes navegadores, siendo preferible la utilización de identificadores ASCII puros. Por último, para asegurar la accesibilidad (a11y) de barras de progreso inlined basadas en SVG, es vital proveer tanto un atributo `aria-label` como un elemento `<title>` interno dentro del SVG para los lectores de pantalla.
**Action:** Evitar auto-enlaces en migas de pan de la documentación, estandarizar el uso de anclas ASCII puras en enlaces de secciones, y siempre incluir la etiqueta `<title>` junto con roles semánticos en componentes visuales SVG incrustados.
