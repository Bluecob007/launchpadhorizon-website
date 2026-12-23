# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static, two-page marketing site for **LaunchpadHorizon**, an offline Android 2D space game by JMB Studios IT (Google Play id `com.jmbstudiosit.launchpadhorizon`). The site is hosted on GitHub Pages, and the privacy policy's "Hosting" section says so.

- `index.html`: landing page (hero, scroll-driven "mission route" feature cards, Google Play badge)
- `privacy.html`: privacy policy for the app, which the Play Store listing links to
- `assets/`: app icon (also used as hero artwork), DE/EN Google Play badges and `earth-coastline.svg`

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
- **Light edge**: in `index.html`, `.hero`, `.card`, `.explore`, `.game-art` and `.button` get a gradient light edge via `::after` (a mask trick). `::before` is already taken on several of these: `.hero::before` is a glow and `.mission-card::before` is the route dot.
- **Mission route**: the script in `index.html` draws an SVG flight path (`.flight-svg`) from the Earth card to the Mars card on scroll and resize, measuring the cards' positions. If you change card layout, margins or the `.earth-scene`/`.mars-scene` offsets, check that the rocket path still lines up at all three breakpoints (760px, 520px, desktop).
- **Language switch**: `.lang` (both pages) slides its pill via `data-active="de|en"`, which each page's `setLang` sets.
- **Bilingual `aria-label`s** in `index.html` come from `data-aria-de` / `data-aria-en`.
- **Mobile**: below 560px the header's text nav links are hidden so the brand and language switch fit. Widths and the header and footer respect `env(safe-area-inset-*)` (`viewport-fit=cover`). Keep touch targets ≥44px, and check for horizontal overflow at 375px.

The two scripts are written in different styles: `index.html` is compact and uses `forEach`, while `privacy.html` is readable ES5 with `for` loops and German comments. Match the file you're editing.

When previewing, note that the in-app browser preview of a local file drops the `?lang=` query. Serve the folder over HTTP to test language selection via the URL.

## Privacy policy maintenance

- The "Stand / Last updated" date appears in several places: the intro meta list, section 08, and the footer, in both languages. Update all of them together.
- The German version is legally binding, as the policy itself says. Keep the English version an accurate translation.
- The policy's claims include: an offline app, no data collection, no ads, no analytics, local save games only, and GitHub Pages hosting. If the app or site changes in any of these ways, the policy text must be updated too.
