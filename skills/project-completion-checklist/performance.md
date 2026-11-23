# Performance

Pages load fast and respond fast on a mid-range phone over a mobile connection, which is also
what search engines measure.

## Core Web Vitals

Measured at the 75th percentile of page loads, on mobile and desktop separately. Every key page
(the home page, each landing page, and each step of a key story) is "good" on all three:

- [ ] **Largest Contentful Paint (LCP) at or under 2.5 s.**
- [ ] **Interaction to Next Paint (INP) at or under 200 ms.**
- [ ] **Cumulative Layout Shift (CLS) at or under 0.1.**

Before launch, lab measurements (Lighthouse, PageSpeed Insights) with mobile throttling stand in.
After launch, field data (Search Console's Core Web Vitals report, or the site's own measurement)
is the authority.

## What gets them there

- [ ] **Images** are served in a modern format (AVIF or WebP), sized for their slot with
      `srcset`, carry `width` and `height` so they reserve their space, and below-the-fold images
      load lazily. The LCP image is not lazy and is prioritised.
- [ ] **Fonts** are self-hosted or preconnected, subset where possible, and use `font-display`
      so text shows while they load.
- [ ] **JavaScript** shipped to each page is only what that page uses: routes split, heavy
      components loaded on demand, no library pulled in for one function.
- [ ] **Third-party scripts** (analytics, chat, embeds) load after the page is usable and are
      each justified.
- [ ] **Static assets are cached** with long-lived, content-hashed URLs; HTML and API responses
      carry deliberate cache headers.
- [ ] **Text responses are compressed** (Brotli or gzip).
- [ ] **Nothing shifts layout after load**: banners, embeds and ads reserve their space.

## Server

- [ ] **Key API responses and server-rendered pages respond in under 500 ms** at the server
      (time to first byte), measured in production.
- [ ] **List reads are paginated** and fetch only the fields shown.
- [ ] **Queries behind key pages use indexes**; none scans a whole collection or table.
- [ ] **Slow work runs in the background** (sending email, processing images, calling slow
      vendors) rather than holding a request open.

## How to check

Run PageSpeed Insights or Lighthouse (mobile) on every key page and record the three vitals and
the score. Check the network panel for image formats, sizes and cache headers. After launch,
read Search Console's Core Web Vitals report.

## Sources

- Core Web Vitals and thresholds: web.dev/articles/vitals
- Optimising LCP, INP, CLS: web.dev/articles/optimize-lcp, web.dev/articles/optimize-inp,
  web.dev/articles/optimize-cls
