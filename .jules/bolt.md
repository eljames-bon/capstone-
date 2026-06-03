# Bolt's Journal - Critical Learnings Only

## 2026-06-01 - [Project Initialization]
**Learning:** Found that the project is in a very early stage with no `package.json` yet, but has some assets and a `src/index.css` in a feature branch.
**Action:** Always check all branches (`git branch -a`) when the `main` branch appears empty or incomplete.

## 2026-06-03 - [Perceived Performance with CSS Fallbacks]
**Learning:** Complex CSS properties like `linear-gradient` require browser computation that can slightly delay the First Paint of an element.
**Action:** Always provide a solid `background-color` fallback for complex backgrounds to improve perceived performance and ensure a better user experience during the initial render.
