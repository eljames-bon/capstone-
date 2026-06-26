## 2026-06-26 - Optimizing Documentation-Only Repositories
**Learning:** In repositories containing only a README, performance can still be improved by optimizing Largest Contentful Paint (LCP) for the primary banner and fixing malformed HTML to prevent browser repair overhead.
**Action:** Always check the README for malformed tags and critical images that can benefit from `fetchpriority="high"` and `decoding="async"`.
