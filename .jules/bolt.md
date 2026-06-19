# Bolt's Journal - Critical Learnings Only

## 2026-06-19 - [Optimizing LCP Image Loading in Markdown]
**Learning:** While hosting platforms often strip advanced HTML attributes like `fetchpriority` from README renders, adding them is a low-risk, high-reward optimization for environments that do support them (like local previews or custom doc sites). It signals the browser to prioritize the download of critical above-the-fold images, improving LCP.
**Action:** Apply `fetchpriority="high"` and `decoding="async"` to the primary visual asset in the README.
