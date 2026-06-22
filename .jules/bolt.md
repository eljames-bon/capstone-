# Bolt's Journal - Critical Learnings Only

## 2026-06-21 - [Fixing Malformed HTML and LCP in Documentation]
**Learning:** Even in documentation-heavy repositories, malformed HTML (like mismatched header tags) can trigger browser repair logic that slightly delays initial rendering. Adding `fetchpriority="high"` and `decoding="async"` to critical images in the README ensures that the Largest Contentful Paint (LCP) is optimized for users viewing the project on GitHub or other markdown-rendering platforms that support these attributes.
**Action:** Always audit documentation HTML for structural integrity and apply speculative rendering hints to critical visual assets.
