# Bolt's Journal - Critical Learnings Only

## 2026-06-20 - [Optimizing Documentation LCP and Preload Hints]
**Learning:** Even in documentation-only environments, attributes like `fetchpriority="high"` and `decoding="async"` on the Largest Contentful Paint (LCP) image can improve the perceived loading speed on platforms that support them. Ensuring correct HTML semantics (e.g., matching header tags) prevents the browser from having to perform extra work to repair the DOM, contributing to faster initial rendering.
**Action:** Always identify the LCP element and apply appropriate loading hints, and maintain strict HTML tag matching.
