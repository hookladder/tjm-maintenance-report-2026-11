<p class="eyebrow">Technical log</p>

# Hummingbird Pro notes

Hummingbird Pro is the right optimization layer for this site: WPMU DEV, our host, builds it, and it drives the host's static cache and CDN directly. With the configuration below, the site performs well and every plugin, including the MLR menu plugin, keeps working. H+L Render Guard covers the points where the tool needs help after updates.

## Current configuration

| Module | Setting |
|---|---|
| Version | Hummingbird Pro **4.1.0** |
| Page caching | Static server · 24-hour lifetime · purge on update |
| Minify | CSS and JavaScript minified as individual files · combine off for plugin compatibility · fonts off |
| CDN | WPMU DEV CDN on |
| Critical CSS | On · remaining stylesheets load asynchronously · pages, menu items and the MLR plugin load their full CSS up front |
| Delay JavaScript | On · 20 s timeout · inline scripts not excluded · whole plugins excluded: Elementor, Elementor Pro, the active theme, Happy Addons + Pro, JetEngine, JetPopup, JetSmartFilters, MLR Menu Core, Smush Pro, WPConsent, Polylang · core libraries excluded by file |
| Text compression | Brotli (HTML, CSS, JS) |

## Tool limitations and how we handle them

| Limitation | How we handle it |
|---|---|
| **Optimized copies outlive plugin updates.** After an update, Hummingbird can keep serving files built from the previous plugin version. | H+L Render Guard clears Hummingbird's optimized files after every update and rebuilds them; this cycle it cut the home page's CSS transfer from 223 KB to 94 KB. |
| **A purge leaves pages cold.** The first visitor after a purge gets an uncached, slower page. | Render Guard warms the 22 key pages after every refresh, so visitors land on cached pages. |
| **Dashboard status can differ from the front end.** | After any asset change, I verify the live pages as a logged-out visitor; Render Guard checks that every stylesheet loads and no plugin styles are missing. |
| **Critical CSS is a generic above-the-fold extract.** Templates built from listings or plugin markup can paint incomplete if only the extract loads first. | Pages, menu items and the MLR plugin load their full CSS up front, minified and served from the CDN. |
| **Combining files can change stylesheet order.** Plugins that rely on load order, such as the MLR menu plugin, can render differently once merged. | Files are minified individually and served over HTTP/2, so the extra requests cost little. |
| **"Exclude inline JavaScript" breaks delayed dependencies.** Inline snippets attached to delayed files run before their file and log errors. | Inline scripts stay delayed together with their files; the visitor check shows 0 console errors. |
| **Delay JavaScript has no page-builder awareness.** | The plugins that drive the interface are excluded as whole plugins, so scripts added in their updates are covered automatically. |
| **Cache lifetime is capped at 24 hours.** | Purges are event-driven through H+L Render Guard, so 24 hours is enough for this content. |
