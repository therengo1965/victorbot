# Bolt's Journal - VictorBot Performance Learnings

This journal documents critical performance learnings discovered by Bolt.

## 2026-06-04 - [Documentation Redirect Optimization]
**Learning:** Even documentation can have performance bottlenecks. Assets like progress bars that use redirection services (e.g., `geps.dev` redirecting to Google Cloud Functions) introduce an extra HTTP round-trip for a 301 redirect.
**Action:** Always verify asset URLs in documentation using `curl -I`. If a redirect is found, use the direct target URL to save milliseconds on page load.
