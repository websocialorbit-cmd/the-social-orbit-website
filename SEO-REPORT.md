# The Social Orbit SEO Audit & Completion Report

**Original audit:** 2026-11-24  
**Latest revalidation:** 2026-12-06  
**Site:** https://www.thesocialorbit.in/  
**Project scope:** Static website source plus live deployment validation. The currently verified public sitemap and routes are healthy; the latest local SEO metadata, image-dimension, and copy updates have not been deployed.

## Current revalidation — 2026-12-06

- The local source has nine public HTML pages. Each has a unique title, meta description, canonical URL, one H1, page-specific Open Graph/Twitter metadata, and valid JSON-LD. All ten JSON-LD blocks parse successfully.
- `sitemap.xml` is valid and lists exactly the nine canonical page URLs. The public sitemap returns HTTP 200, and all nine listed URLs returned HTTP 200 during this revalidation. No sitemap edit was needed; no `lastmod` dates were added without reliable page-publication dates.
- The public `robots.txt` allows crawling and references the sitemap. It was left unchanged.
- All 428 statically authored HTML image elements have alt attributes and explicit dimensions. The four shared navigation/footer/chat images injected by `site.js` also have measured dimensions. The 67 external images were measured from their assets rather than guessed.
- Homepage, shared footer, and selected page descriptions now describe The Social Orbit as Mumbai-based and serving brands across India and the UAE, including Dubai. Organization and Service `areaServed` data explicitly includes India and the UAE. No Dubai office or physical team is claimed.
- Added a Clients link to the shared desktop header; the mobile menu already had it. The link was browser-tested and its destination returns HTTP 200.
- Social-share image metadata was updated locally for the About, Services, Work, Process, Team, and Estimator pages. These local image-preview changes are not live until deployment; the homepage keeps its existing homepage-specific share image.
- The Clients page collaboration image was replaced locally with the user-provided artwork. No CSS, layout, routes, forms, calculator behavior, contact links, WhatsApp links, `robots.txt`, or sitemap contents were changed. The latest SEO metadata, image-dimension, and copy updates remain local and have not been deployed.
- Search Console indexing, rankings, and Core Web Vitals were not available for verification; no ranking or performance-score improvement is claimed.

The sections below preserve the earlier baseline and implementation notes. Where their status differs from the current revalidation above, use the current revalidation as the source of truth.

## Initial audit — before implementation

### Architecture and verified public routes

- The project is a static, multi-page HTML site with shared CSS and vanilla JavaScript; it has a Vercel-style Node serverless chat handler at `api/chat.js`.
- The workspace contains nine HTML pages: `index.html`, `about.html`, `services.html`, `work.html`, `team.html`, `clients.html`, `process.html`, `contact.html`, and `calculator.html`.
- The primary content is present in HTML and is crawlable without JavaScript. JavaScript builds shared navigation/footer chrome and handles the estimator, contact form, chat, video dialog, and portfolio filters.
- All nine local `.html` files returned HTTP 200 on the local static preview.
- The initial audit recorded clean URLs as working. After deployment, live verification found the extensionless routes return HTTP 404 while the existing `.html` routes return HTTP 200. Routing was not changed; canonicals and sitemap entries were corrected to match the served routes.
- A nonexistent production path returned HTTP 404.
- No package manifest, build script, or automated test configuration is present in the workspace.

### Baseline metadata and indexability

- All nine pages have a unique `<title>` and a unique meta description. Existing titles range from 22–78 characters; descriptions range from 101–152 characters.
- Each page has one H1. The homepage and About page include an H3 before an H2; this is a heading-order concern, but changing heading markup could affect the existing presentation, so visible markup was not changed during the audit.
- No page has a canonical link, robots meta directive, Open Graph metadata, Twitter Card metadata, or JSON-LD structured data.
- The project has no `robots.txt` or `sitemap.xml`.
- On production, `/sitemap.xml` returned 404. `/robots.txt` returned a content-signal document but no conventional crawler allow/disallow rules or sitemap declaration.
- The public pages are indexable by default; no global `noindex` directive was found.

### Content, images, links, and rendering

- The nine pages contain 429 `<img>` elements. All have an `alt` attribute. Empty alts are used on decorative/hidden artwork and the duplicated, `aria-hidden` client-logo carousel set; the visible client-logo set has descriptive alt text.
- No image has explicit `width` and `height` attributes. There are 362 local image references (287 unique local files) and 67 externally hosted image references.
- There are 309 lazy-loaded images, all on the work page. Most below-the-fold images on the other pages are eager-loaded.
- A static check found no broken local HTML `href`/`src` references. External links and third-party media were not exhaustively checked.
- All pages include a mobile viewport declaration. Main page copy is server-rendered HTML; client-side navigation/footer rendering does not gate the primary content.
- A number of inline hero background URLs use `../images/...` while the source files live under `assets/images/`. This may resolve incorrectly at the deployed clean URLs. Fixing those URLs could make existing artwork appear where it currently does not, so it is held for visual review rather than silently changed in this SEO-only pass.

### Performance baseline

- CSS is approximately 80 KB and the shared JavaScript approximately 40 KB. Local font files are small and already use `font-display: swap`.
- The site has two autoplaying, muted preview videos (approximately 3.55 MB and 2.49 MB); both use `preload="metadata"` and a poster.
- 39 unique referenced local images exceed 500 KB. The largest are a 4800×2700 poster (~4.50 MB), a 6912×10368 poster (~2.90 MB), and a 768×960 poster (~1.31 MB). Several campaign graphics are also around 0.8–0.9 MB.
- No Core Web Vitals lab or field measurements were available during the audit. No LCP, INP, or CLS score is claimed.

### Baseline checklist

| Check | Baseline |
|---|---|
| Existing pages/routes inventoried | PASS |
| Unique titles and descriptions | PASS |
| One H1 per page | PASS |
| Mobile viewport tags | PASS |
| Local HTML references resolve | PASS |
| Canonical URLs | FAIL — absent |
| Robots directives and sitemap reference | FAIL — absent from project |
| Production XML sitemap | FAIL — 404 |
| Open Graph and Twitter metadata | FAIL — absent |
| Structured data | FAIL — absent |
| Image intrinsic dimensions | FAIL — absent |
| Core Web Vitals measured | NEEDS REVIEW |
| External links and media exhaustively checked | NEEDS REVIEW |
| Search Console ownership/index status | NEEDS REVIEW — no account access |

## Implementation and final validation

### Changes implemented

- Added a unique title, description, canonical URL, `index, follow` directive, Open Graph title/description/image/URL, and Twitter large-image card metadata to each of the nine existing pages.
- After deployment revealed that extensionless URLs return 404, canonicals, Open Graph URLs, and sitemap entries were corrected to use the existing `.html` routes. Existing routes were not changed.
- Added root `robots.txt` rules that allow public crawling and reference the sitemap. No private paths were found that require a crawl block; the public chat endpoint was not blocked.
- Added `sitemap.xml` with the nine public canonical routes. `lastmod` is intentionally omitted because no reliable deployment modification dates are available.
- Added `Organization`, `WebSite`, and homepage `WebPage` JSON-LD using verified site name, domain, public contact details, and Mumbai/Dubai service areas.
- Added a `Service` JSON-LD entity to the Services page for the services already described there.
- Did not add `LocalBusiness` because no verified public street address is available. Did not add `BreadcrumbList` because there is no visible breadcrumb UI, or `VideoObject` because verified upload dates and dedicated video-page details are unavailable.
- Added explicit intrinsic `width` and `height` attributes to all 428 static image elements: 361 local and 67 externally hosted. The four shared images injected by `site.js` also have attributes. External dimensions were measured from the referenced image assets; no CSS sizing or image files were changed.
- Added native lazy loading to 102 additional below-the-fold images. There are now 411 lazy-loaded images out of 429; first-section imagery remains eager-loaded. Existing image files were not altered.
- The latest SEO pass updates location copy and metadata only; it does not change the layout, CSS, routes, forms, buttons, contact flows, or existing image/video files.

### Page metadata and keyword mapping

| Page | Canonical URL | SEO title | Meta description | Primary topic / keyword mapping |
|---|---|---|---|---|
| Home | `https://www.thesocialorbit.in/` | Ad Film Production Company in Mumbai \| The Social Orbit | Mumbai-based ad film production company creating AI ad films, TVCs, commercials and brand films. Serving brands across India and the UAE, including Dubai. | Ad film production Mumbai; AI ads; TVCs; India and UAE service area |
| About | `https://www.thesocialorbit.in/about.html` | About The Social Orbit \| Mumbai Film Production | Learn about The Social Orbit, a Mumbai-based film production and post-production partner serving brands across India and the UAE, including Dubai. | Company profile; Mumbai production partner; India and UAE |
| Services | `https://www.thesocialorbit.in/services.html` | Ad Film & Video Production in Mumbai \| The Social Orbit | Mumbai-based production for ad films, AI ads, TVCs, corporate and brand films, plus editing and color grading for clients across the UAE, including Dubai. | Ad films, AI ads, TVCs, corporate/brand films, editing, color grading |
| Work | `https://www.thesocialorbit.in/work.html` | Ad Film, TVC & Commercial Portfolio \| The Social Orbit | Explore The Social Orbit's ad films, TVCs, commercials and brand film portfolio, plus post-production work for businesses in Mumbai, India and the UAE. | Advertising film production; commercial films; portfolio |
| Team | `https://www.thesocialorbit.in/team.html` | Film Production Team in Mumbai \| The Social Orbit | Meet the Mumbai-based directors, producers, editors, colorists and VFX specialists behind The Social Orbit's commercial, corporate and brand film work. | Film production team Mumbai; production company India |
| Clients | `https://www.thesocialorbit.in/clients.html` | The Social Orbit Clients & Brand Campaigns \| Mumbai | Explore client brands and campaign work across film production, advertising, post-production and digital services by The Social Orbit, Mumbai. | Brand campaigns; advertising production |
| Process | `https://www.thesocialorbit.in/process.html` | Ad Film & Video Production Process \| The Social Orbit Mumbai | See how our Mumbai-based team develops a brief through creative direction, production, post-production and delivery for clients across India and the UAE. | Film and commercial production process |
| Contact | `https://www.thesocialorbit.in/contact.html` | Contact The Social Orbit \| Mumbai Ad Film Production | Contact The Social Orbit in Mumbai about ad films, AI ads, TVCs, corporate and brand films, or post-production for clients across the UAE, including Dubai. | Ad film production Mumbai; enquiries; UAE client service |
| Estimator | `https://www.thesocialorbit.in/calculator.html` | Film Project Estimator \| The Social Orbit | Scope a film, post-production, marketing or digital project with The Social Orbit's estimator. Mumbai-based, serving brands across India and the UAE. | Film production estimator; production planning |

Each page has its own description and matching Open Graph/Twitter descriptions. The homepage title targets ad-film production in Mumbai; its description and visible supporting copy also state India and UAE service coverage. Descriptions remain page-specific and natural rather than repeating every target phrase on every page.

### Validation results

| Check | Result | Notes |
|---|---|---|
| Nine page titles and descriptions unique | PASS | Titles are 41–60 characters; descriptions are 142–155 characters. |
| Canonical and robots metadata on each page | PASS | All nine source pages have one expected canonical and `index, follow`. |
| Open Graph and Twitter metadata | PASS | All nine pages have page-specific titles, descriptions, URLs, and existing image assets. |
| JSON-LD syntax | PASS | Both JSON-LD blocks parse as JSON. External Google/schema validators were not run. |
| Sitemap XML | PASS locally | XML parses and contains exactly the nine canonical URLs. |
| Robots configuration | PASS locally | Allows public crawling and references the sitemap. |
| Local routes and SEO files | PASS | All nine `.html` pages, `robots.txt`, and `sitemap.xml` return HTTP 200 on the local server; an unknown path returns 404. |
| Production route behavior | PASS | All nine public sitemap URLs use the existing canonical `.html` routes and returned HTTP 200 during revalidation. No route changes are needed. |
| Production sitemap | PASS | The public sitemap matches the nine canonical page URLs; all listed routes returned HTTP 200. |
| Production robots file | PASS | The deployed file allows public crawling and references the sitemap. |
| Vercel chat endpoint | NEEDS REVIEW | `GET /api/chat` returns the expected 405, confirming the function is deployed. No billable POST was sent. The local handler now supports ordered Gemini, OpenAI, Claude, and Nemotron fallback using `AI_PROVIDER_ORDER` and each provider's server-side key/model; redeploy these changes before using fallback in production. |
| Image alt attributes | PASS | No missing `alt` attributes; empty values are on decorative or hidden duplicate imagery. |
| Image dimensions and lazy loading | PASS | All 428 static image elements and four shared runtime images have width and height attributes. A browser check across all nine routes found no missing dimensions or alt attributes and no mobile horizontal overflow. First-section images stay eager. |
| Broken local HTML references | PASS | No broken local `href`/`src` references were found in the baseline scan. |
| Visual and interaction regression | NEEDS REVIEW | Browser checks across all nine routes found no mobile horizontal overflow or missing image dimensions/alt text. No screenshot baseline or full form/animation/WhatsApp interaction test was run. |
| Core Web Vitals | NEEDS REVIEW | No Lighthouse lab run, CrUX data, or Search Console field data was available. |
| Search Console ownership/index status | NEEDS REVIEW | No Search Console account access was available; no indexing claim is made. |

### Performance and image findings

- The project references 39 unique local images larger than 500 KB. The largest measured files include a 4800×2700 poster (~4.50 MB), a 6912×10368 poster (~2.90 MB), and a 768×960 poster (~1.31 MB).
- The two local preview videos are approximately 3.55 MB and 2.49 MB and already use `preload="metadata"` with posters.
- The stylesheet is approximately 80 KB and the JavaScript approximately 40 KB. Local font faces already use `font-display: swap`.
- No images or videos were recompressed or replaced because the brief prohibits changing existing media. Consider creating appropriately sized WebP/AVIF derivatives in a separately approved performance pass; preserve the originals and visual quality.
- The primary first-section images were not lazy-loaded. The page uses visible hero imagery and autoplay previews, so actual LCP should be measured with Lighthouse and CrUX after deployment rather than inferred from source.

### Remaining issues and recommendations

- Several hero sections use inline `url('../images/...')` paths while the assets are under `/assets/images/`. The corresponding `/images/...` production URLs return 404, while `/assets/images/...` returns 200. Correcting these paths may make previously absent artwork visible, so this was not changed under the strict no-visual-change requirement. Review and approve separately.
- The public sitemap and all nine canonical `.html` routes were verified to return HTTP 200. The latest local metadata, copy, and image-dimension changes remain undeployed.
- After deploying the latest source changes, recheck the sitemap and self-referencing canonicals. The site uses existing `.html` URLs; no routing behavior was changed.
- No Search Console property was added, no sitemap was submitted, and no indexing status was confirmed.
- For local visibility, keep the same public phone/email and Mumbai service area across the site and any eligible business profiles. Consider a Google Business Profile only if the business meets Google's current eligibility requirements. Choose the closest currently available primary category (for example, a video-production category if offered), add only accurate production/post-production services, use the real Mumbai business address/service area, and do not create an unstaffed Dubai listing.

### Google Search Console setup

1. In Google Search Console, add a **Domain** property for `thesocialorbit.in` to cover both `www` and non-`www`, HTTP and HTTPS variants.
2. Verify ownership by adding the DNS TXT record Google provides at the domain's DNS host, then click **Verify**. Do not remove the record after verification.
3. Confirm `https://www.thesocialorbit.in/robots.txt` and `https://www.thesocialorbit.in/sitemap.xml` return HTTP 200 and contain the expected crawler rules and canonical URLs. They were verified during this revalidation.
4. In Search Console, open **Sitemaps**, submit `sitemap.xml`, and review the processing result.
5. Use **URL Inspection** for `https://www.thesocialorbit.in/`. Run **Test Live URL**, confirm crawling is allowed and the user-declared canonical is the expected URL, then request indexing if appropriate.
6. Inspect representative service, work, and contact URLs. Monitor **Page indexing**, **Sitemaps**, **Core Web Vitals**, **Manual actions**, and **Search results** over time. Indexing and ranking are not guaranteed.

### Final checklist

- [x] Baseline audit documented before source changes.
- [x] Every existing public page has unique metadata and a canonical.
- [x] Sitemap and robots files created and validated locally.
- [x] JSON-LD added only for supported organization/site/service entities.
- [x] Existing visual copy and media files preserved.
- [x] Local source routes and sitemap/robots files return expected statuses.
- [x] Deploy the new website to Vercel from GitHub (`c8697ab`); the site and standard robots file return HTTP 200.
- [ ] Deploy the latest local SEO metadata, copy, and image-dimension updates.
- [ ] Run a browser-level visual and interaction regression review.
- [ ] Measure Core Web Vitals and validate structured data with Google's tools.
- [ ] Verify and submit through Google Search Console.
