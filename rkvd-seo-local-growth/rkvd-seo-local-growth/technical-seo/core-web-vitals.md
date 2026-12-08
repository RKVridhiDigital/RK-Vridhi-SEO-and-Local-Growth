# Core Web Vitals and Page Experience

## Core Web Vitals

- **LCP (Largest Contentful Paint):** loading performance.
- **INP (Interaction to Next Paint):** responsiveness to interactions.
- **CLS (Cumulative Layout Shift):** visual stability.

Use current thresholds from official web.dev documentation when assessing pass/fail status; thresholds and guidance can change.

## Data sources

- PageSpeed Insights: field data where available plus lab diagnostics.
- Chrome UX Report: aggregated real-user experience data for eligible pages/origins.
- Lighthouse: controlled lab diagnostics.
- Browser performance tools: deeper debugging.

## Common improvement areas

- Optimise the main image and critical resources.
- Improve server response and caching.
- Reduce unnecessary JavaScript and long tasks.
- Reserve space for images, embeds and ads.
- Use efficient image formats and responsive sizing.
- Review third-party scripts.
- Test on representative mobile devices and networks.

## Workflow

Measure representative templates, identify the largest user-impacting bottleneck, implement, re-test and monitor field data. Avoid treating one lab score as the whole user experience.

---

*Repository note: Validate platform-specific guidance against current official documentation before implementation. Record project-specific evidence, dates and limitations; do not present illustrative examples as verified results.*
