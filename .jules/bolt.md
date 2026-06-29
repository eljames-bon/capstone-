## 2026-06-29 - README LCP Optimization and HTML Repair
**Learning:** In repositories containing only documentation, performance optimizations can still be applied to the README by using `fetchpriority="high"` and `decoding="async"` on banner images (likely LCP elements) and ensuring HTML validity to prevent browser repair overhead.
**Action:** Always inspect documentation assets for LCP optimization opportunities and structural integrity, especially when no application code is present.
