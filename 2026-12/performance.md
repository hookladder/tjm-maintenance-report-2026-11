<p class="eyebrow">Report</p>

# Performance scores

I tested the same three templates as in November: the **home page**, the **blog archive** (`/blogue/`) and a **menu category** (`/menus/livraison-a-emporter/pizzas/`). The first round ran right after the December updates; the second ran after H+L Render Guard had refreshed every cache and warmed the pages again.

## Real-user data (CrUX)

Chrome's field data reflects what actual visitors experienced over the last 28 days. The home page **passes Core Web Vitals on mobile and desktop**, and mobile loading has improved since November.

| Metric (home page) | Mobile | Desktop | Threshold |
|---|---|---|---|
| Largest Contentful Paint | **1.7 s** (2.1 s in Nov) | **1.5 s** | ≤ 2.5 s |
| Interaction to Next Paint | **164 ms** | **95 ms** | ≤ 200 ms |
| Cumulative Layout Shift | **0.08** | **0.02** | ≤ 0.1 |
| First Contentful Paint | **1.7 s** | **1.4 s** | ≤ 1.8 s |

## GTmetrix — home page

<div class="shots">
  <figure class="shot">
    <a href="2026-12/assets/gtmetrix-before.png" target="_blank" rel="noopener"><img src="2026-12/assets/gtmetrix-before.png" alt="GTmetrix after the updates: grade A, 94% performance"></a>
    <figcaption><b>After the updates</b> Dec 8 · Grade A · 94% · LCP 1.2 s</figcaption>
  </figure>
  <figure class="shot">
    <a href="2026-12/assets/gtmetrix-after.png" target="_blank" rel="noopener"><img src="2026-12/assets/gtmetrix-after.png" alt="GTmetrix after the cache refresh: grade A, 96% performance"></a>
    <figcaption><b>After the refresh</b> Dec 8 · Grade A · 96% · LCP 1.0 s</figcaption>
  </figure>
</div>

| Metric | After the updates | After the refresh |
|---|---|---|
| Grade | A | **A** |
| Performance / Structure | 94% / 95% | **96% / 95%** |
| Largest Contentful Paint | 1.2 s | **1.0 s** |
| Total Blocking Time | 0 ms | 17 ms |
| Cumulative Layout Shift | 0.01 | **0.01** |
| Fully Loaded | 2.8 s | **2.6 s** |
| CSS transferred | 223 KB | **94 KB** |
| Page size / requests | 2.65 MB / 92 | **2.52 MB / 86** |

The refresh let Hummingbird rebuild its compressed copies of the updated plugins' stylesheets, which cut the CSS transferred by more than half.

## PageSpeed Insights

Scores are **Performance / Accessibility / Best Practices / SEO**.

| Page | Device | After the updates | After the refresh | CLS |
|---|---|---|---|---|
| Home | Desktop | 99 / 93 / 100 / 100 | **99** / 93 / 100 / 100 | **0.03** |
| Blog | Desktop | 99 / 93 / 100 / 100 | **96** / 93 / 100 / 100 | **0.02** |
| Menu — Pizzas | Desktop | 96 / 93 / 100 / 92 | **97** / 93 / 100 / 92 | **0** |
| Home | Mobile | 86 / 97 / 100 / 100 | **86** / 97 / 100 / 100 | **0.01** |
| Blog | Mobile | 79 / 94 / 100 / 100 | **91** / 94 / 100 / 100 | **0.01** |
| Menu — Pizzas | Mobile | 89 / 94 / 100 / 92 | 83 / 94 / 100 / 92 | **0** |

<div class="shots">
  <figure class="shot">
    <a href="2026-12/assets/pagespeed-home-desktop-after.png" target="_blank" rel="noopener"><img src="2026-12/assets/pagespeed-home-desktop-after.png" alt="PageSpeed home desktop: 99"></a>
    <figcaption><b>Home · desktop</b> 99 · LCP 0.7 s · TBT 0 ms · Core Web Vitals passed</figcaption>
  </figure>
  <figure class="shot">
    <a href="2026-12/assets/pagespeed-home-mobile-after.png" target="_blank" rel="noopener"><img src="2026-12/assets/pagespeed-home-mobile-after.png" alt="PageSpeed home mobile: 86"></a>
    <figcaption><b>Home · mobile</b> 86 · TBT 0 ms · CLS 0.011 · Core Web Vitals passed</figcaption>
  </figure>
</div>

Desktop sits at **96–99** on every template, blocking time stays at or near **0 ms** and layouts are stable everywhere. Mobile lab scores move a few points between runs: pages and menu templates load their full stylesheets before the first paint so the menu plugin always renders correctly, and Lighthouse's simulated slow 4G weighs that against the score. The menu category also lists every item with its photo. Real visitors on mobile pass every Core Web Vital.

<div class="shots single">
  <figure class="shot">
    <a href="2026-12/assets/home-mobile-live.jpg" target="_blank" rel="noopener"><img src="2026-12/assets/home-mobile-live.jpg" alt="Home page on mobile, hero fully rendered" style="max-width:320px"></a>
    <figcaption><b>Home · mobile, live</b> Hero, headline and calls to action rendered for a first-time visitor</figcaption>
  </figure>
</div>
