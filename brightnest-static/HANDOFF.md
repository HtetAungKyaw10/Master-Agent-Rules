# Handoff — Site #3: Static HTML → WordPress Theme ("BrightNest")

Project folder: `D:\OpenCodeProjects\brightnest (site #3)`
Original static site: six self-contained HTML files (`index.html`, `about.html`, `services.html`,
`service-areas.html`, `reviews.html`, `contact.html`) — left untouched.
Deliverable: `brightnest/` (complete custom WordPress theme, done).

## Project rules (from the original brief — still binding)

- **Theme-only conversion.** No ACF, no CPTs, no taxonomies, no custom fields, no repeaters,
  no admin/editability systems. All page content is hardcoded in templates by design.
- Faithful conversion, not a redesign: preserve design, copy, layout, responsive behavior,
  animations, and JS behavior exactly unless a change was required for WordPress.

## What the static site was

- Zero external assets except Google Fonts (DM Sans). All visuals are inline SVG; there are
  **no raster images** anywhere.
- Each page = inline `<style>` block (shared core + page-specific sections) + inline `<script>`
  (shared modules + page-specific modules).
- An SVG icon sprite (`#i-star`, `#i-check`, `#i-arrow`, `#i-phone`) existed only in the bodies
  of contact.html and reviews.html; now rendered once in `header.php` for all pages.
- Two forms (home mini-quote, contact two-step wizard), plus ZIP checker, FAQ accordions,
  review filters/distribution bars, and two before/after sliders — **all front-end only,
  no backend submission existed in the original either.**

## Theme structure (as delivered)

```
brightnest/
  style.css              theme metadata header only
  functions.php          enqueues, brightnest_page_link()/brightnest_current() helpers,
                         per-page meta descriptions via wp_head, title-tag support
  header.php             <head> (charset/viewport/theme-color/data-URI favicon/preconnects/
                         wp_head), body_class(), skip link, SVG sprite, site header + nav,
                         opens <main id="main">
  footer.php             closes <main>, footer (PHP year via date_i18n), wp_footer
  index.php              fallback template incl. simple "Page not found" state
  front-page.php         home (hero, trust strip, services, why, how-it-works,
                         before/after, reviews, areas, final CTA with mini quote form)
  page-about.php         PAGE HERO, stats band, story, approach, team, trust & safety,
                         local connection (final CTA styles come from main.css)
  page-services.php      PAGE HERO, jump nav, trust strip, 5 service blocks,
                         what's included, pricing, FAQ
  page-service-areas.php PAGE HERO, ZIP check band, trust strip, main city, travel,
                         areas grid, FAQ, final CTA
  page-reviews.php       PAGE HERO (rating poster), summary band, highlights,
                         filterable review wall, before/after
  page-contact.php       PAGE HERO, two-step quote form, sidebar, same-day band,
                         hours/location (no final CTA — matches original)
  README.md              install instructions
  assets/css/main.css    shared core (tokens, reset, type helpers, buttons, header,
                         footer, reveal, inner-page FINAL CTA)
  assets/css/pages/*.css home/about/services/service-areas/reviews/contact — page-specific
                         styles, verbatim; enqueued only on that page, after main.css
  assets/js/main.js      sticky header, mobile nav, scroll reveal
  assets/js/pages/*.js   home (BA slider + mini form), services (FAQ),
                         service-areas (FAQ + ZIP), reviews (bars/filters/BA),
                         contact (two-step form + ?service= deep-link)
```

## Setup steps for the next person

1. Copy `brightnest/` to `wp-content/themes/`, activate.
2. Create pages with **exact slugs** (templates auto-attach via `page-{slug}.php`):
   `about`, `services`, `service-areas`, `reviews`, `contact`. Leave editor content empty.
3. Settings → Reading: static homepage pointing at a page for the home template
   (`front-page.php` handles whatever is the front page).

## Architecture decisions made (do not undo casually)

1. **Shared core + per-page CSS/JS split.** The 6 pages shared a core with tiny page-level
   divergences. `main.css`/`main.js` carry the superset shared core; each page's own CSS/JS is
   verbatim from the original and loads only on that page (after the core), so there are no
   cascade conflicts. The front page's few divergent shared values (section padding
   `clamp(3.4rem,7vw,6rem)`, `scroll-padding-top:90px`, `.section-head h2` clamp, hero spacing)
   live in an "HOME OVERRIDES OF THE SHARED CORE" block at the top of `home.css`.
   The inner-page FINAL CTA styles live in `main.css` (identical on 4 inner pages); the home
   variant is fully re-specified in `home.css` and wins by cascade order.
2. **Nav unified to WP permalinks** (`home_url()` / `get_permalink()` via
   `brightnest_page_link($slug)`, which falls back to a pretty permalink if the page doesn't
   exist). `aria-current="page"` is set dynamically via `brightnest_current($slug)`.
   Header CTA behavior matches the originals: home → `#quote` (on-page form), contact page →
   `contact permalink + '#quote-form'`, other pages → contact permalink.
3. **Footer year** is PHP (`date_i18n('Y')`), replacing the JS year-filler; the JS year module
   was dropped. Everything else in main.js is verbatim.
4. **Fixed static-only dependencies (documented, intentional edits):**
   - `service-areas.js` ZIP checker injected `contact.html` → now reads
     `data-quote-url` on the form (rendered from PHP in `page-service-areas.php`).
     A dead `|| "contact.html"` fallback string remains — harmless, it's the only ".html"
     string left in the theme.
   - `contact.js` (two-step form) and `reviews.js` (distribution bars) used a `reduceMotion`
     variable declared in the shared reveal module → each now declares it locally.
5. **Contact `?service=…` deep-link** module kept as-is. No markup links use the query param;
   it only activates if someone lands on the contact page with `?service=…`.
6. **Titles** use `add_theme_support('title-tag')` — WP native "Page – Site Name" format
   replaces the original bespoke `<title>` strings (originals are documented in the source
   HTML files if the client insists on exact titles).
7. Per-page **meta descriptions** are printed via a `wp_head` hook in `functions.php`
   (verbatim from the original pages).

## Verification already done

- Every CSS section and JS module in the theme was byte-compared against its source in the
  HTML files — 0 mismatches (except the three documented JS edits above).
- All cross-page section anchor IDs verified present (`#standard/#deep/#move/#recurring/#airbnb`
  on services; `#quote` home; `#quote-form` contact; `#zip-check`; `#all-reviews`; `#team/#trust`).
- All JS-referenced element IDs verified present in the matching templates
  (`ba/baHandle/baBefore`, `quoteForm/quoteSuccess`, `backBtn/nextBtn/wizBar/stepLabel1/2/
  q-service1`, `dist/reviewWall/filterCount`, `zipForm/zip/zipResult`, `.faq-list details`).
- No `.html` links remain (except the dead JS fallback); no BOM; no encoding mangling
  (UTF-8 no-BOM enforced in generation scripts, which were deleted after use).
- No ACF/CPT/taxonomy/meta-box code anywhere (grep-verified).

## Not yet tested — needs a real WordPress + browser

No PHP binary or browser existed in the building environment, so:

1. Activate the theme; confirm no PHP notices/warnings.
2. Create the 5 pages + static front page; click through every nav, footer, breadcrumb link.
3. Forms: home mini-quote, contact 2-step wizard, ZIP checker — verify success/error UI
   (front-end only; no email backend exists — flag to client as in the original).
4. Mobile nav toggle, before/after sliders (mouse + keyboard), review filters,
   distribution bar animation, FAQ accordions, scroll-reveal staggering.
5. Sticky header under the WP admin bar (logged-in overlap is normal WP behavior).
6. Decide whether bespoke `<title>`s must be restored (see decision 6).
7. Original HTML files still sit in the project root — remove or archive when the client
   signs off.
