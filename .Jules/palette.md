# Diario de Diseño (Palette) 🎨

Este diario registra las decisiones de UX, accesibilidad y diseño visual de VictorBot.

## 2025-05-22 - Inicialización del Diario
**Aprendizaje:** Mantener un registro de UX ayuda a mantener la consistencia en el desarrollo.
**Acción:** Crear este archivo y definir los principios de diseño.

## 2026-07-08 - Navegación Horizontal Compacta en Hoja de Ruta
**Learning:** Las barras de progreso en SVG incrustadas pueden ser visualmente atractivas, pero introducen una alta carga de mantenimiento manual en archivos de documentación dinámicos. Por el contrario, un Índice o Tabla de Contenidos (TOC) horizontal y compacto (usando barras verticales `|`) es fácil de mantener en Markdown, reduce el conteo de líneas de diferencia en Git y ofrece una navegación por secciones inmediata e intuitiva para los desarrolladores (Dev-UX).
**Action:** Utilizar menús de navegación horizontal basados en enlaces directos a las cabeceras de Markdown para guías y hojas de ruta en lugar de gráficos estáticos difíciles de mantener.
