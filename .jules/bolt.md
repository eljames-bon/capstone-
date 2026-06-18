# Bolt's Journal - Critical Learnings Only

## 2024-06-14 - [Minimizing Layout Overhead and Refining Font Compatibility]
**Learning:** `overflow: clip` is a modern alternative to `overflow: hidden` that tells the browser the element doesn't need to be a scroll container, skipping certain layout and paint overhead. Comprehensive system font stacks that include `BlinkMacSystemFont` and specific emoji fallbacks ensure maximum efficiency across all OS/browser combinations and prevent costly system-wide font lookups for emojis. Disabling font synthesis using `font-synthesis: none` prevents the browser from using CPU cycles to computationally generate bold or italic styles, further improving performance.
**Action:** Use `overflow: clip` for non-scrolling overflow needs, provide an exhaustive system font stack, and disable font synthesis to minimize rendering delays and overhead.

## 2024-06-15 - [Inlining Critical CSS and Direct Preconnects to Asset Hosts]
**Learning:** Inlining critical CSS into the HTML entry point eliminates a render-blocking network request, which is particularly effective for small applications where the overhead of an additional HTTP request outweighs the benefits of CSS caching. Additionally, specifying `preconnect` hints for the final destination host of redirected assets (like S3 buckets for GitHub assets) bypasses the latency of serial connection setups during redirects.
**Action:** Inline critical CSS for small landing pages and identify final asset hosts for direct prewarming.

## 2024-06-16 - [Avoiding content-visibility: auto on LCP Containers]
**Learning:** While `content-visibility: auto` is excellent for off-screen content, applying it to containers that house above-the-fold or Largest Contentful Paint (LCP) elements can be an anti-pattern. The browser may delay rendering the content while it performs visibility checks, potentially delaying the LCP. Furthermore, using `link rel="preload"` with `fetchpriority="high"` specifically for the LCP image and pre-warming connections for primary outbound links significantly improves perceived and actual performance.
**Action:** Use `content-visibility: auto` primarily for off-screen content or elements guaranteed to be below the fold, and always prioritize LCP image preloading.

## 2024-06-18 - [Leveraging Speculation Rules API for Near-Instant Navigations]
**Learning:** The Speculation Rules API provides a more powerful and flexible way to prefetch or even prerender future navigations compared to traditional `<link rel="prefetch">`. By defining rules for specific URLs (like the primary CTA), the browser can perform the connection setup and download the document in the background with higher confidence, leading to near-instant page transitions when the user eventually clicks.
**Action:** Use `<script type="speculationrules">` to speculatively prefetch or prerender high-probability next-page targets.
