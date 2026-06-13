# Bolt's Journal - Critical Learnings Only

## 2026-06-10 - [Minimizing Layout Overhead and Refining Font Compatibility]
**Learning:** `overflow: clip` is a modern alternative to `overflow: hidden` that tells the browser the element doesn't need to be a scroll container, skipping certain layout and paint overhead. Comprehensive system font stacks that include `BlinkMacSystemFont` and specific emoji fallbacks ensure maximum efficiency across all OS/browser combinations and prevent costly system-wide font lookups for emojis. Disabling font synthesis using `font-synthesis: none` prevents the browser from using CPU cycles to computationally generate bold or italic styles, further improving performance.
**Action:** Use `overflow: clip` for non-scrolling overflow needs, provide an exhaustive system font stack, and disable font synthesis to minimize rendering delays and overhead.
