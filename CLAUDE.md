# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static marketing site (three pages) for **LaunchpadHorizon**, an offline Android 2D space game by JMB Studios IT (Google Play id `com.jmbstudiosit.launchpadhorizon`). The site is hosted on GitHub Pages, and the privacy policy's "Hosting" section says so.

- `index.html`: landing page (hero, scroll-driven "mission route" feature cards, Google Play badge)
- `privacy.html`: privacy policy for the app, which the Play Store listing links to
- `impressum.html`: legal notice (§ 5 DDG). It was generated from `privacy.html`'s head, header, footer and script, so keep header and footer changes in sync across all three pages. The postal address is intentionally omitted for now, at the owner's request.
- `404.html`: page GitHub Pages serves for unknown paths, also deeper ones, so all its URLs start with `/launchpadhorizon-website/` (relative paths would break). It is self-contained (no header or footer), picks the language from `?lang` or the browser and is `noindex`.
- `sitemap.xml`: the three pages with DE/EN `hreflang` alternates; update `lastmod` when pages change. There is no `robots.txt`, because crawlers only read it at the domain root, which a project site does not control.
- `assets/`: app icon (also used as hero artwork), DE/EN Google Play badges and `earth-coastline.svg`. `screenshot-*.webp` (1200×750) are real in-game scenes for the "Inside the game" gallery on `index.html`, captured from the Windows build with the German UI. The background sky on all three pages is a fixed `.starfield` with parallax layers: `milky-way.webp` (a procedurally generated Milky Way, not a photo; it moves at most 240px) and the tiled `stars-mid.svg`/`stars-near.svg`, moved by each page's scroll script

There is no build step, package manager, linter or test suite. Each page is a single file with inline `<style>` and `<script>`; images come only from `assets/`. Keep it that way, with no frameworks, CDNs, web fonts or third-party scripts. The privacy policy states that the site sets no cookies and uses no tracking, so adding any of these would make it false.

To preview, open the HTML files directly in a browser, or serve the folder, for example with `python -m http.server`.

## Bilingual content (DE/EN)

Both pages hold the full German **and** English content in the same file. German is the primary language and the default.

- Every language-specific element has `data-lang="de"` or `data-lang="en"`. English elements start out with the `hidden` attribute.
- Buttons with `data-set-lang` toggle `hidden` on all `[data-lang]` elements. They also update `<html lang>` and `document.title` from a `titles`/`TITLES` map in each page's script.
- The language lives **only** in the `?lang=en` query parameter. German removes the parameter. Nothing is stored in cookies or localStorage, and the privacy policy relies on that.
- The initial language comes from `?lang`, then the browser language (any `de*` gives German, anything else English). `privacy.html` also checks `#de-…`/`#en-…` anchors.
- Links between the pages carry the language: `privacy.html?lang=de|en` from the footer, and `.home-link` gets rewritten to `index.html?lang=en`.
- Without JavaScript, `privacy.html` shows only German. Its `<noscript>` block hides the language switch and the English nav links.

**Any content change must be made in both language versions.** For new elements, add the matching `data-lang` pair. In `index.html`, also keep the `tabindex` handling working for hidden links.

## Design (Liquid Glass / glassmorphism)

Both pages use frosted-glass surfaces: translucent gradients, `backdrop-filter: blur() saturate()`, a 1px light border and an inset top highlight. There is no shared stylesheet. `privacy.html` carries its own copy of the header styles ("Shared project header styles"), so header changes must be made in both files.

- **Fallbacks**: each page has an `@supports not (backdrop-filter…)` block with opaque fills. Extend it when you add a new glass surface.
- **Light edge**: in `index.html`, `.hero`, `.panel`, `.card`, `.explore`, `.game-art`, `.button` and `.shot` get a gradient light edge via `::after` (a mask trick). `::before` is already taken on several of these: `.hero::before` is a glow and `.mission-card::before` is the route dot.
- **Mission route**: the script in `index.html` draws an SVG flight path (`.flight-svg`) from the Earth card to the Mars card on scroll and resize, measuring the cards' positions. If you change card layout, margins or the `.earth-scene`/`.mars-scene` offsets, check that the rocket path still lines up at all three breakpoints (760px, 520px, desktop). The mission section and the screenshot gallery each sit in a glass `.panel`; on desktop `.mission-panel` has 72px left padding because the path runs left of the cards. Above 520px, `.mission-route` has a 70px top margin so the path runs in the gap below the section heading instead of crossing its text. Scroll updates are throttled with `requestAnimationFrame`. `updateRoutes` only measures the path and sets a target (`route._flight.target`); a separate `requestAnimationFrame` loop (`stepFlight`/`drawFlight`) eases the rocket toward it, scales the flame (`.flight-thrust`) with speed, emits smoke circles into `.flight-smoke` and plays a dust puff on `.mars-touchdown` at landing. With `prefers-reduced-motion` it jumps straight to the target without effects.
- **Headings in `privacy.html`**: the page title is the `h1` in `.intro`, sections are `h2`, and the header brand is a plain `p`. Keep exactly one visible `h1` per language.
- **Language switch**: `.lang` (both pages) slides its pill via `data-active="de|en"`, which each page's `setLang` sets.
- **Bilingual `aria-label`s** in `index.html` come from `data-aria-de` / `data-aria-en`.
- **Mobile**: below 560px the header's text nav links are hidden so the brand and language switch fit. Widths and the header and footer respect `env(safe-area-inset-*)` (`viewport-fit=cover`). Keep touch targets ≥44px, and check for horizontal overflow at 375px.

The two scripts are written in different styles: `index.html` is compact and uses `forEach`, while `privacy.html` is readable ES5 with `for` loops and German comments. Match the file you're editing.

When previewing, note that the in-app browser preview of a local file drops the `?lang=` query. Serve the folder over HTTP to test language selection via the URL.

## Privacy policy maintenance

- The "Stand / Last updated" date appears in several places: the intro meta list, section 08, and the footer, in both languages. Update all of them together.
- The German version is legally binding, as the policy itself says. Keep the English version an accurate translation.
- The policy's claims include: an offline app, no data collection, no ads, no analytics, local save games only, and GitHub Pages hosting. If the app or site changes in any of these ways, the policy text must be updated too.

## Site URL, sharing and search

- The site lives at `https://bluecob007.github.io/launchpadhorizon-website/` (no custom domain). Each page has `og:*` tags, `canonical` and `hreflang` links with that absolute URL, and `index.html` has `MobileApplication` JSON-LD (free, Android). If the URL ever changes, update all of these plus `sitemap.xml`.
- `assets/og-image.jpg` (1200×630) is the link preview for all pages, composed from the Milky Way, the app icon and the map screenshot.

## Interactive extras

- `index.html` has a FAQ panel (`<details>` items, DE/EN) and a lightbox: clicking or pressing Enter on a `.shot img` opens the native `<dialog class="lightbox">`, which closes on Esc, the close button or a backdrop click, and returns focus to the image.
- All pages add a `.shooting-star` and JS-created `.twinkle` dots to the starfield. The twinkle dots sit in `.stars-near` and are repeated every 1024px (the tile height) so the parallax wrap stays seamless. Both are switched off with `prefers-reduced-motion`.
