# Bolt's Journal - VictorBot Performance Learnings

This journal documents critical performance learnings discovered by Bolt.

## 2026-06-05 - [Documentation Asset Localization]
**Learning:** External services for documentation assets (like progress bars) introduce unnecessary HTTP requests, DNS lookups, and latency (~250ms per load). Hosting these assets locally ensures they are served as fast as the documentation itself and removes third-party dependencies.
**Action:** Prefer localizing static documentation assets (SVGs, small images) to eliminate external round-trips.
