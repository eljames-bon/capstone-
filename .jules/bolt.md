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
