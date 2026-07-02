# Palette's Journal - VictorBot UX/Accessibility Learnings

This journal records critical UX and accessibility learnings discovered during the development of VictorBot.

## 2025-05-22 - Documentation Scannability
**Learning:** In long documentation files like `ROADMAP.md`, users struggle to navigate between phases without a Table of Contents or "Back to top" links. Explicit HTML anchors are more reliable than auto-generated Markdown slugs for internal navigation.
**Action:** Implement a horizontal TOC and "Back to top" links using explicit HTML anchors in all major documentation files.
