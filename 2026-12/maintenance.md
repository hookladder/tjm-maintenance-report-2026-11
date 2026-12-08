<p class="eyebrow">Technical log</p>

# Maintenance log

| # | Task | Result |
|---|---|---|
| 1 | WordPress core and plugin updates | WordPress **7.2** · **14** plugins updated |
| 2 | Automatic clean-up after the updates | Elementor styles regenerated · Hummingbird files cleared · **15 pages fine** |
| 3 | Cache refresh with H+L Render Guard | Page, hosting and CDN caches purged and warmed · **22 pages fine** |
| 4 | Front-end check as a visitor | 5 key pages · cache **HIT** · **0** console errors |

## 1. Updates

| Component | From | To |
|---|---|---|
| WordPress | 7.1.5 | **7.2** |
| Hummingbird Pro | 4.0.3 | **4.1.0** |
| JetEngine | 3.9.1.2 | **3.9.2** |
| JetSmartFilters | 3.8.7 | **3.9.0** |
| JetPopup | 2.2.3.4 | **2.2.3.5** |
| Happy Elementor Addons / Pro | 3.53.0 / 4.4.0 | **3.54.1 / 4.5.1** |
| Polylang / Connect Polylang for Elementor | 3.9.2 / 2.5.5 | **3.9.3 / 2.6.0** |
| WPConsent | 1.2.1 | **1.2.2** |
| Widgets for Google Reviews | 15.0 | **15.1** |
| Web Accessibility by accessiBe | 2.13 | **2.14** |
| Smash Balloon TikTok Feed | 1.10.0 | **1.10.1** |
| Simple History | 5.36.0 | **5.38.0** |
| All-in-One WP Migration | 7.113 | **7.114** |

Elementor and Elementor Pro stay on **4.4.2**. All 24 active plugins and the Hello Elementor child theme are on their current versions.

## 2. Automatic clean-up

H+L Render Guard detects plugin and core updates. Right after this batch it regenerated Elementor's styles, cleared Hummingbird's optimized files so they are rebuilt from the new plugin versions, and checked 15 pages five minutes later. All of them loaded correctly.

## 3. Cache refresh

I ran **Refresh pages** in H+L Render Guard. It flushed the object cache, purged the WPMU DEV static server cache and Hummingbird, visited the 22 key pages (FR and EN) to warm them, waited for Hummingbird to finish rebuilding its files and then verified each page: every page answered, every stylesheet loaded as CSS and no plugin styles were missing.

<div class="shots single">
  <figure class="shot">
    <a href="2026-12/assets/render-guard-refresh.png" target="_blank" rel="noopener"><img src="2026-12/assets/render-guard-refresh.png" alt="H+L Render Guard: all 22 pages fine"></a>
    <figcaption><b>Tools → Render Guard</b> Refresh finished · all 22 pages fine · no missing styles · health monitor 14 / 14 fine</figcaption>
  </figure>
</div>

## 4. Front-end check

I loaded the home page (FR and EN), the blog, a menu category and the offers page in a clean browser at mobile (390 px) and desktop (1440 px) widths, as a first-time visitor.

| Check | Result |
|---|---|
| Server cache | **HIT** on every page |
| Elementor frontend, sliders and carousels | Initialised on load |
| Console errors | **0** |
| Header, hero and calls to action | Rendered on first paint |
| Find a restaurant | Redirects to `locations.toujoursmikes.ca` as intended |
