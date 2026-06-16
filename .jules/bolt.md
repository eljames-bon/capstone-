# Bolt's Journal - Critical Learnings Only

## 2024-06-14 - [Minimizing Layout Overhead and Refining Font Compatibility]
**Learning:** `overflow: clip` is a modern alternative to `overflow: hidden` that tells the browser the element doesn't need to be a scroll container, skipping certain layout and paint overhead. Comprehensive system font stacks that include `BlinkMacSystemFont` and specific emoji fallbacks ensure maximum efficiency across all OS/browser combinations and prevent costly system-wide font lookups for emojis. Disabling font synthesis using `font-synthesis: none` prevents the browser from using CPU cycles to computationally generate bold or italic styles, further improving performance.
**Action:** Use `overflow: clip` for non-scrolling overflow needs, provide an exhaustive system font stack, and disable font synthesis to minimize rendering delays and overhead.

## 2024-06-15 - [Inlining Critical CSS and Direct Preconnects to Asset Hosts]
**Learning:** Inlining critical CSS into the HTML entry point eliminates a render-blocking network request, which is particularly effective for small applications where the overhead of an additional HTTP request outweighs the benefits of CSS caching. Additionally, specifying `preconnect` hints for the final destination host of redirected assets (like S3 buckets for GitHub assets) bypasses the latency of serial connection setups during redirects.
**Action:** Inline critical CSS for small landing pages and identify final asset hosts for direct prewarming.

## 2026-06-16 - [Avoiding content-visibility: auto on LCP Containers]
**Learning:** While `content-visibility: auto` is excellent for off-screen content, applying it to containers that house above-the-fold or Largest Contentful Paint (LCP) elements can be an anti-pattern. The browser may delay rendering the content while it performs visibility checks, potentially delaying the LCP. Furthermore, using `link rel="preload"` with `fetchpriority="high"` specifically for the LCP image and pre-warming connections for primary outbound links significantly improves perceived and actual performance.
**Action:** Use `content-visibility: auto` primarily for off-screen content or elements guaranteed to be below the fold, and always prioritize LCP image preloading.
