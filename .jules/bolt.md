# Bolt's Performance Journal

## 2026-06-27 - GitHub README Optimization Limits
**Learning:** GitHub sanitizes HTML in README files, stripping `<link>` tags and other performance-related metadata. Hardcoding ephemeral redirect targets (like specific S3 buckets) is an anti-pattern and fragile.
**Action:** Focus README optimizations on standard attributes like `fetchpriority` and `decoding` which are more likely to be preserved by modern renderers, and ensure basic HTML syntax is valid to avoid parser repair overhead.
