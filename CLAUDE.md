# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## What this project is

A Next.js (App Router) site that migrates **dxdasia.com** off WordPress (theme `bw-digiflow` + Elementor + Responsive Lightbox plugin) while keeping WordPress as the live content source. Pages/posts are fetched from the WP REST API at build/request time and rendered as raw HTML, with the WP theme's CSS/JS vendored into this repo for pixel parity. There is no local database and no CMS admin here — content is authored in WordPress; this app is a rendering/SEO layer in front of it.

## Commands

```bash
npm install      # node_modules is not checked in; run this first
npm run dev       # dev server at http://localhost:3000
npm run build     # production build (also runs generateStaticParams for all WP pages/posts)
npm run start     # serve the production build
```

There is no lint script, no test script, and no ESLint config in this repo — don't assume `npm run lint`/`npm test` exist.

`screenshot.js` is a one-off Playwright helper (`node screenshot.js`) that loads `http://localhost:3000/`, dumps browser console errors, and saves a full-page screenshot. Its output path is hardcoded to a scratchpad path from the session that created it — update the `path:` before reuse, and make sure `npm run dev` is already running first.

## Environment

`WP_BASE_URL` (see `.env.local.example`) is the WordPress origin used both as the REST API host and as the fallback for asset/sitemap URLs. Defaults to `https://dxdasia.com` if unset.

## Architecture

**Data layer (`src/lib/wp.ts`)** — the only place that talks to WordPress. Two tiers of fetches:
- `getAllPages`/`getPageBySlug`/`getAllPosts`/`getPostBySlug` hit `${WP_BASE_URL}/wp-json/wp/v2` and throw on a non-OK response — a real content fetch failure should 404/error the page.
- `getElementorCss`, `fetchHtml` (+ `getPluginInlineCss`/`getPluginInlineJs`, which regex-scrape the live page HTML for plugin `<style>`/`<script>` blocks the REST API doesn't expose) swallow errors and return `null` instead of throwing, so a flaky live-WP connection doesn't fail the static build.

**Routing mirrors WordPress, not the other way round:**
- `src/app/page.tsx` — the Next.js homepage renders the WP page whose slug is hardcoded as `FRONT_PAGE_SLUG = "home-2"` (WordPress's "front page" setting), not a slug called `home`.
- `src/app/[slug]/page.tsx` — catch-all for every other WP page, `generateStaticParams` sourced from `getAllPages()`.
- `src/app/blog/page.tsx` / `src/app/blog/[slug]/page.tsx` — WP posts list/detail.
- `src/app/robots.ts` / `src/app/sitemap.ts` — point at `WP_BASE_URL`'s own sitemap / enumerate pages+posts via the same `lib/wp.ts` calls.

**Rendering approach:** page/post bodies are injected via `dangerouslySetInnerHTML` of WordPress's `content.rendered` (Elementor-generated markup), not rebuilt as React components — this is deliberate, matching the "vendor WP's own output" migration strategy. When touching these routes, preserve that pattern rather than introducing component-based rendering for WP content.

**SEO (`src/lib/seo.ts`)** — translates the Yoast SEO plugin's `yoast_head_json` (embedded on each WP entity) into Next's `Metadata` and a JSON-LD `<script>` blob, so SEO config stays authored in WordPress/Yoast rather than duplicated here.

**Images (`src/lib/lazyImages.ts`)** — WP/LiteSpeed serve images with a placeholder in `src` and the real URL in `data-src`/`data-srcset`, normally swapped in by a lazyload script this app doesn't ship. `resolveLazyImages()` does that swap server-side via regex on the raw HTML; every place that injects WP HTML (`page.tsx`, `[slug]/page.tsx`, `blog/[slug]/page.tsx`, `SiteHeader`, `SiteFooter`) must run content through it.

**Header/footer (`src/content/{header,footer}.html` + `src/components/Site{Header,Footer}.tsx`)** — static HTML snapshots of the live WP header/footer (not fetched per-request), read from disk at module load with `fs.readFileSync`, and also passed through `resolveLazyImages`. Edit the `.html` files directly to change header/footer markup; there's no WP API call backing them.

**Styling (`src/styles/*.css`, imported in `src/app/layout.tsx`)** — the WP theme/Elementor/plugin CSS is vendored wholesale rather than reimplemented in Tailwind, split by concern: `wp-theme-vars.css` (Customizer-generated `--bzo-*` custom properties — without these most theme text falls back to black/invisible), `elementor-frontend.css`, `wp-global-styles.css`, `wp-kit-global.css`, `wp-custom.css`, `wp-header.css`, `wp-footer.css`, `wp-mobile-menu.css`, `wp-megamenu-{1,2}.css`, `wp-theme-full.css` (~1.2MB minified — treat as an opaque vendored asset, don't hand-edit), `wp-responsive-lightbox.css`. Several of these files are currently empty stubs (`elementor-frontend.css`, `wp-footer.css`, `wp-kit-global.css`, `wp-mobile-menu.css`, `wp-megamenu-1.css`, `wp-megamenu-2.css`) — the migration hasn't populated them yet, they aren't dead code to delete. Tailwind (`globals.css`) is only used for the base `<body>`/font-variable styling, not for the ported WP content.

**Theme JS** — `public/scripts/{jquery.min.js,wp-config.js,wp-theme.js}` are self-hosted and loaded in `layout.tsx` via `next/script` with `strategy="afterInteractive"`, since the ported theme markup (menus, etc.) depends on the original jQuery-based behavior.

**Static asset mirroring** — `public/wp-content/{plugins,themes}` and `public/wp-includes` mirror WordPress's own static asset paths so that HTML/CSS pulled from WP (which references those URLs literally) resolves locally instead of round-tripping to the live `WP_BASE_URL` for every asset.
