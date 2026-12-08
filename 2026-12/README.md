<p class="eyebrow">Toujours Mikes × Hook + Ladder · Web Team</p>

# Web Maintenance Report — December 2026

<div class="band">
  <div><b>Property</b><span>toujoursmikes.ca (FR · EN)</span></div>
  <div><b>Window</b><span>Nov 2 – Dec 8, 2026</span></div>
  <div><b>Stack</b><span>WordPress 7.2 · Elementor Pro · Polylang · JetEngine · Happy Addons</span></div>
  <div><b>Hosting</b><span>WPMU DEV · Static Server Cache · Hummingbird Pro · H+L Render Guard</span></div>
</div>

## Overview

This cycle kept the site current and fast. I updated WordPress to **7.2** along with 14 plugins, refreshed every cache with H+L Render Guard and checked the key pages as a first-time visitor. The home page holds **grade A on GTmetrix (96%)**, desktop PageSpeed sits at **96–99** on every template and real visitors **pass Core Web Vitals on mobile and desktop**. All 22 key pages render correctly.

<div class="cards">
  <div class="card good">
    <h5>GTmetrix · Home</h5>
    <div class="big">96% <small>A · 95% structure</small></div>
    <span class="delta up">▲ LCP 1.2 s → 1.0 s</span>
    <p>TBT 17 ms · CLS 0.01 · 2.52 MB</p>
  </div>
  <div class="card good">
    <h5>PageSpeed · Desktop</h5>
    <div class="big">96–99</div>
    <span class="delta up">▲ Blog mobile 79 → 91</span>
    <p>Home · blog · menu · TBT 0 – 130 ms</p>
  </div>
  <div class="card good">
    <h5>Core Web Vitals · Real users</h5>
    <div class="big">Passed <small>mobile · desktop</small></div>
    <span class="delta up">▲ Mobile LCP 2.1 s → 1.7 s</span>
    <p>INP 164 ms · CLS 0.08 (28-day window)</p>
  </div>
  <div class="card good">
    <h5>H+L Render Guard</h5>
    <div class="big">22 / 22 <small>pages fine</small></div>
    <span class="delta up">Caches refreshed and warmed</span>
    <p>No missing styles · 0 console errors</p>
  </div>
</div>

### At a glance

| Area | Result |
|---|---|
| WordPress core | 7.1.5 → **7.2** |
| Plugins | **14** updated · 24 active, all current |
| Page, hosting and CDN caches | **Refreshed and warmed** with H+L Render Guard |
| Key pages verified | **22 / 22** fine · no missing styles |
| Home CSS transferred (GTmetrix) | 223 KB → **94 KB** |
| Console errors on key pages | **0** |

> PageSpeed lab scores are simulated (slow 4G, mid-range Android) and vary a few points between runs. Real-user Core Web Vitals are a 28-day rolling average.
