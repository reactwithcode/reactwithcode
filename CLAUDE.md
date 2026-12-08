# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static HTML/CSS/JS freelancer portfolio site for ReactWithCode (Hari). No build step, no bundler, no npm. Two distinct pages:

- `index.html` — main portfolio and lead-gen page
- `rwc-sync/index.html` — product landing page for the RWC:Sync Shopify app (bilingual EN/ID)
- `privacy-policy.html` — legal page

## Running locally

Open any HTML file directly in a browser, or serve with:

```
python3 -m http.server 8080
```

## Architecture

### Scripts (`assets/scripts/`)

**`site.js`** — single IIFE that owns all runtime behaviour on `index.html`:
- **Typing animation** — triggered by `data-typing="N"` on any element (N = ms/char base speed). The full text stays in the DOM in a `.sr-only` span for SEO and screen readers; a visible `aria-hidden` span types it out character by character.
- **Currency detection** — reads `<meta name="visitor-country">` first (host-injected ISO code), then falls back to Cloudflare `/cdn-cgi/trace`, then `api.country.is`. Indonesia (`ID`) → IDR; everywhere else → USD.
- **Pricing** — `CONFIG.prices` and `CONFIG.comparePrices` in `site.js` are **the only place prices live in JS**. HTML elements use `data-price="<key>"` and `data-compare="<key>"` as hooks; `site.js` replaces their text with the formatted value. The static USD fallback is baked into the HTML for no-JS rendering.
- **Contact form** — POSTs to `submit-form.com` with Cloudflare Turnstile CAPTCHA. Validation and status messaging are inline.
- **WhatsApp tracking** — any element with `data-whatsapp="<location>"` fires a `whatsapp_click` GA4 event on click. Location values map to page sections (e.g. `hero`, `pricing-store`, `floating`).

**`app.js`** — PostHog feature flag (`upwork-lead-flow`) A/B variant logic + video modal open/close for the two portfolio demo modals.

**`vwo_static.js`** — vendored VWO A/B testing static snippet.

### Styles (`assets/styles/`)

**`styles.css`** — single stylesheet (~1600 lines) for `index.html`. Sections are commented (hero, proof, pricing, work, etc.). Primary breakpoint at 670px. No preprocessor.

**`animations.css`** — keyframe definitions only (hero photo float, bubble pop, fly-in, etc.).

### Dependencies (`bower_components/`)

Vendored via Bower (no lockfile changes needed): jQuery, Foundation Sites 6, normalize-css, typed.js, custombox. Loaded directly from `bower_components/` via `<script>` and `<link>` tags — no CDN for these.

### Analytics stack

GA4 (`G-P45Q6KW4CB`), Microsoft Clarity (`z6eo6wcju6`), Hotjar (`6389049`), VWO, PostHog. All loaded in `<head>` of `index.html`.

## Key conventions

- **To update prices:** edit only `CONFIG.prices` / `CONFIG.comparePrices` in `site.js`. Also update the static `data-price` fallback text in `index.html` (the USD amount shown before JS runs).
- **To add WhatsApp tracking to a new CTA:** add `data-whatsapp="<section-name>"` to the `<a>` tag. No JS changes needed.
- **To add a new typing element:** add `data-typing="45"` to any element. 45 ms/char is the standard speed used on the H1.
- **To show country-specific currency server-side:** set `<meta name="visitor-country" content="ID">` before the page is served. The JS reads this before making any network calls.
- **rwc-sync page** has its own self-contained `<style>` block and bilingual content (EN/ID) toggled by a language switch button — it does not share CSS with the main site.
