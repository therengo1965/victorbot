# Diario de Diseño (Palette) 🎨

Este diario registra las decisiones de UX, accesibilidad y diseño visual de VictorBot.

## 2026-07-08 - Visual Progress Indicator Accessibility in Markdown
**Learning:** In documentation-only files or interfaces where state representation is static, providing high-contrast visual cues like inline SVGs is highly effective. To guarantee screen-reader compatibility (a11y), these SVGs must include an explicit role="img", an informative aria-label, and a nested <title> tag. Additionally, minifying inline SVG files by removing redundant XML namespaces, viewBoxes, and custom font definitions keeps Markdown readable and lightweight.
**Action:** Always wrap inlined documentation SVGs with a role, aria-label, and <title> tag, while keeping the SVG elements stripped of unnecessary namespace noise to maintain documentation asset optimization.
