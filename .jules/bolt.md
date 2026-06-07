# Bolt's Journal - Critical Learnings Only

## 2026-06-07 - [Application-Focused Optimization]
**Learning:** Optimizing documentation (like README images) is often ineffective due to platform-side sanitization and lack of impact on the actual application runtime. Furthermore, unconfigured framework directives (like @tailwind without a build step) and complex CSS without fallbacks create unnecessary overhead and poor perceived performance.
**Action:** Focus optimizations on the application's core assets (CSS, JS, etc.). Always remove dead or unconfigured code and provide rendering hints (like CSS containment and fallbacks) to the browser for faster initial paint and layout stability.
