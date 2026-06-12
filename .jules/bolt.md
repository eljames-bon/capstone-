# Bolt's Journal - Critical Learnings Only

## 2026-06-12 - [System Font Stack for Zero-Overhead Typography]
**Learning:** A comprehensive system font stack (including system-ui, -apple-system, BlinkMacSystemFont, and specific emoji fallbacks) eliminates font download overhead, prevents Cumulative Layout Shift (CLS), and avoids costly system-wide font searches for emojis.
**Action:** Default to system font stacks for performance-critical applications to achieve instant text rendering.
