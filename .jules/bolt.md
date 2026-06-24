# Bolt's Journal - Critical Learnings Only

## 2026-06-24 - [Optimizing LCP in Documentation-First Repositories]
**Learning:** In repositories where the `README.md` acts as the primary landing page or application entry point, applying standard frontend performance attributes like `fetchpriority="high"` and `decoding="async"` to the hero image can significantly improve the Largest Contentful Paint (LCP) and perceived performance. Additionally, fixing malformed HTML tags (e.g., mismatched header tags) ensures consistent rendering and prevents browser repair logic overhead.
**Action:** Always inspect the main entry point (even if it's a README) for LCP optimization opportunities and HTML structural integrity.
