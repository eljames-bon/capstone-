# Bolt Performance Journal

## 2026-07-07 - GitHub README Optimization Constraints
**Learning:** GitHub's Markdown renderer strips `<link>` tags (preconnect, dns-prefetch, speculation rules) from `README.md`. However, it typically preserves attributes like `fetchpriority` and `decoding` on `<img>` tags, making them the primary vehicle for documentation-only performance wins.
**Action:** Focus on `<img>` tag attributes and HTML structural integrity when optimizing documentation-only repositories, rather than using `<link>`-based resource hints.
