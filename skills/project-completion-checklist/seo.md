# Search engines and SEO

A finished project tells search engines what exists and what changed, and every public page
describes itself to search results and to link previews.

## Discovery and submission

- [ ] **A sitemap exists** at a stable URL: absolute URLs, UTF-8, at most 50,000 URLs or 50 MB per
      file, with a sitemap index beyond that. Only public, indexable, canonical pages are listed.
- [ ] **`lastmod` tracks the last significant change** and matches reality. Google uses it to
      schedule crawls; it ignores `changefreq` and `priority`, so they add nothing.
- [ ] **`robots.txt` names the sitemap** with a `Sitemap:` line, and blocks nothing public.
- [ ] **Google: the sitemap is submitted in Search Console** (or through the Search Console API),
      and the property is verified. The sitemap ping endpoint was retired in 2023 and returns 404;
      code still calling it is dead and should go.
- [ ] **Bing: the site is verified in Bing Webmaster Tools** and the sitemap is submitted there.
      Bing retired anonymous sitemap ping in 2022 and recommends IndexNow instead.
- [ ] **IndexNow is wired**: a public change (create, update, delete of a public page) submits the
      changed URLs.
  - Key: 8 to 128 characters from `[A-Za-z0-9-]`, served as UTF-8 text at `/{key}.txt` on the
    host root (a `keyLocation` elsewhere only covers URLs under its own directory).
  - Single URL by `GET /indexnow?url=…&key=…`; batches by `POST /indexnow` with
    `{ host, key, keyLocation?, urlList }`, at most 10,000 URLs.
  - 200 and 202 are success; 400, 403, 422 and 429 are failures and are recorded, never swallowed.
  - One participating engine is enough, since they share submissions: Bing, Yandex, Seznam, Naver,
    Yep, Internet Archive, Amazonbot. **Google does not participate**, which is why Search Console
    submission stays on this list.
- [ ] **Non-production hosts are not indexed**: staging and preview deployments send
      `noindex` and never submit to IndexNow.

## Every public page

- [ ] **`<title>`**: unique, descriptive, matching the page's main `h1`, brand after a delimiter
      ("Pricing · Acme"). No length limit; Google truncates to the device width, so the
      distinguishing words come first.
- [ ] **Meta description**: unique and specific to the page, never a keyword list or a site-wide
      default. Google may use it or build its own snippet from the content.
- [ ] **Canonical URL** (`<link rel="canonical">`), absolute, one per page.
- [ ] **Open Graph**: `og:title`, `og:type`, `og:image`, `og:url` (the four required), plus
      `og:description`, `og:site_name`, `og:locale`. Every `og:image` has `og:image:alt`, and
      `og:image:width` / `og:image:height` so previews render without fetching first.
- [ ] **X card**: `twitter:card` (`summary_large_image` for pages with a preview image, otherwise
      `summary`); X falls back to Open Graph for title, description and image.
- [ ] **JSON-LD structured data** for what the page is, per the table below, in a
      `<script type="application/ld+json">`.
  - It describes only what is visible on that page, includes every required property, and passes
    Google's Rich Results Test.
  - Values come from the same data that renders the page, so they cannot drift from it.
- [ ] **Private, signed-in and utility pages** (account, checkout, admin, search results) send
      `noindex` and are left out of the sitemap.
- [ ] **Content pages show their dates**: a visible published date, and an updated date when it
      differs, in `<time datetime>`, matching `datePublished` and `dateModified` in the JSON-LD.
      Google reads the visible date as corroboration; structured data alone is weaker.

## Internal linking

Crawlers find pages by following links. The XML sitemap says a page exists; links say it matters.

- [ ] **No orphan pages**: every page in the sitemap is linked from at least one other indexable
      page.
- [ ] **Every indexable page is reachable in a few clicks from the home page**, through
      navigation, listings or the HTML site map.
- [ ] **An HTML site map** is linked from the footer and lists every section, chunked into pages
      of a few hundred links where a section is large, every chunk linked from the hub.
- [ ] **Detail pages link onward**: previous and next, related items, or the parent listing, so no
      page is a dead end. Order prev/next by something stable, such as creation order.
- [ ] **Every page has outgoing internal links** in its content, beyond the shared header and
      footer.
- [ ] **A site audit crawler** (Ahrefs, Semrush, Screaming Frog, or Bing Webmaster's site scan)
      reports no orphan pages, no pages without outgoing links, and no broken internal links.

## Favicon and app icons

| File | Size | Used by |
| --- | --- | --- |
| `favicon.ico` at the site root | 16, 32 and 48 px in one file | Browser tabs, bookmarks, and tools that request `/favicon.ico` without reading the page |
| A PNG or SVG declared with `rel="icon"` | 48 px or larger, square; 96 or 192 px gives headroom | Google search results, which require a square of at least 8 px and recommend larger than 48 px |
| `apple-touch-icon.png` | 180 × 180 px, opaque background | iOS and iPadOS home-screen shortcuts |
| Web app manifest `icons` | 192 × 192 and 512 × 512 px PNG | Android home screen, install prompts and splash screens; Chromium requires both |
| A manifest icon with `"purpose": "maskable"` | 512 × 512 px, the logo inside the central safe zone | Android adaptive icons, which crop to a circle or squircle |

- [ ] **Every file in the table exists** and is declared in the home page `<head>`: `rel="icon"`,
      `rel="apple-touch-icon"`, and `rel="manifest"`.
- [ ] **One icon per hostname at a stable URL**, crawlable by Googlebot and Googlebot-Image, never
      blocked in `robots.txt`.
- [ ] **The icon reads at 16 px**: a simplified mark rather than the full logo with its wordmark.

## Structured data by kind of page

Required properties are Google's, for rich-result eligibility. schema.org allows more; add what
the page actually shows.

| Page | Type | Required |
| --- | --- | --- |
| Home page | `Organization` (or a subtype such as `OnlineStore`) and `WebSite` | None; add `name`, `url`, `logo`, `sameAs` |
| Any page below the top level | `BreadcrumbList` of `ListItem` | `itemListElement` (2+); each item `position`, `name`, `item` (URL, optional on the last) |
| Blog post, news, article | `Article`, `BlogPosting` or `NewsArticle` | None; add `headline`, `image`, `author`, `datePublished`, `dateModified` |
| Physical business, service area | `LocalBusiness` or the most specific subtype (`Restaurant`, `Dentist`, …) | `name`, `address` (`PostalAddress`); add `telephone`, `openingHoursSpecification`, `geo` |
| Product page | `Product` | `name`, and one of `offers`, `review`, `aggregateRating` |
| App or SaaS product | `SoftwareApplication` (or `WebApplication`, `MobileApplication`) | `name`, `offers.price`, and one of `aggregateRating`, `review`; add `applicationCategory`, `operatingSystem` |
| Event | `Event` | `name`, `startDate`, `location` with `address` |
| Person or member profile | `ProfilePage` with a `Person` as `mainEntity` | Check the guide |
| Video page | `VideoObject` | Check the guide |

Other supported types are listed in Google's search gallery: course list, dataset, discussion
forum, job posting, recipe, review snippet, vacation rental, Q&A, image metadata, paywalled
content. **FAQ rich results were discontinued in May 2026**; `FAQPage` markup earns nothing in
Google and is no reason to add it.

## Sources

- Google structured data gallery and rules:
  developers.google.com/search/docs/appearance/structured-data/search-gallery,
  .../intro-structured-data, and each feature's own guide
- Google titles and snippets: developers.google.com/search/docs/appearance/title-link, .../snippet
- Google sitemaps and ping retirement:
  developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap,
  developers.google.com/search/blog/2023/06/sitemaps-lastmod-ping
- Bing ping retirement:
  blogs.bing.com/webmaster/may-2022/Spring-cleaning-Removed-Bing-anonymous-sitemap-submission
- IndexNow: indexnow.org/documentation, indexnow.org/searchengines.json
- Open Graph: ogp.me
- Favicon in search: developers.google.com/search/docs/appearance/favicon-in-search
- Manifest icons: web.dev/articles/add-manifest
