# Bolt's Journal - Critical Learnings Only

## 2026-06-01 - [Project Initialization]
**Learning:** Found that the project is in a very early stage with no `package.json` yet, but has some assets and a `src/index.css` in a feature branch.
**Action:** Always check all branches (`git branch -a`) when the `main` branch appears empty or incomplete.

## 2026-06-03 - [Perceived Performance with CSS Fallbacks]
**Learning:** Complex CSS properties like `linear-gradient` require browser computation that can slightly delay the First Paint of an element.
**Action:** Always provide a solid `background-color` fallback for complex backgrounds to improve perceived performance and ensure a better user experience during the initial render.

## 2026-06-05 - [Optimizing LCP and Rendering]
**Learning:** `fetchpriority="high"` and `decoding="async"` on critical above-the-fold images can significantly improve Largest Contentful Paint (LCP). Additionally, `contain: content` in CSS helps the browser optimize rendering by isolating element layout and paint. Removing unused or unconfigured CSS directives (like `@tailwind` without a build step) reduces parsing overhead.
**Action:** Use priority hints for LCP assets, apply CSS containment to stable UI components, and keep CSS lean by avoiding unconfigured framework directives to boost both loading and rendering performance.

## 2026-06-07 - [Rendering Stability and Initial Paint Optimization]
**Learning:** `color-scheme` in CSS allows the browser to render the initial UI (background, form controls) immediately based on the user's preferred theme, reducing "flash of unstyled content" (FOUC). `scrollbar-gutter: stable` prevents Cumulative Layout Shift (CLS) when dynamic content triggers a scrollbar. Disabling mobile font boosting with `text-size-adjust` ensures predictable rendering performance across devices.
**Action:** Always apply `color-scheme` and `scrollbar-gutter` to the root element, and fix the viewport text adjustment to improve rendering stability and perceived speed.

## 2026-06-09 - [Optimizing Font Stack and Background Rendering]
**Learning:** Using the `background` shorthand resets `background-color` to transparent, which can break performance fallbacks. Additionally, relying on web fonts like 'Inter' can introduce network latency and layout shifts (CLS) compared to system font stacks.
**Action:** Use `background-image` when applying gradients over a fallback color, and prefer modern system font stacks to eliminate font-related performance bottlenecks.
