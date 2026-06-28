# Bolt's Performance Journal

## 2026-06-28 - HTML Structure and LCP Optimization
**Learning:** Malformed HTML tags (like `<h1>` closed with `</h2>`) trigger browser parser repair logic, adding avoidable overhead to the initial rendering process. While modern browsers handle this gracefully, it's a non-zero performance cost. Furthermore, explicit priority hints (`fetchpriority="high"`) on banner images significantly improve Largest Contentful Paint (LCP) by signalling the asset's importance to the browser's resource loader early on.

**Action:** Maintain strict HTML validity even in documentation files to ensure optimal parsing speed. Proactively identify above-the-fold assets and apply `fetchpriority="high"` and `decoding="async"` to optimize the critical rendering path.
