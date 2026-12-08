# CLAUDE.md: Frontend website rules

Rules for building websites in this folder. Keep this file short. Put long reference material in `brand_assets/` and point to it.

## Which rule wins
When rules conflict, follow this order (highest first):
1. What Joel asks in the chat
2. A reference image or design he provides
3. `brand_assets/` (logo, colours, fonts)
4. The design guardrails below

## Always do first
- Load the `frontend-design` skill before writing or changing any frontend code.
- Look in `brand_assets/` before designing. Today it holds `ai-consult-brand-guidelines.png` and `ai-consult-logo-white-on-ink.png`.
- For anything bigger than a small tweak, say your plan in 3 to 5 bullets and wait for a yes.

## Environment (macOS)
- Project root: `~/Desktop/Website Building/`. Main page is `index.html`. Images go in `assets/`.
- Local server: `python3 -m http.server 3000` run in the background from the project root, then open `http://localhost:3000`. Check whether port 3000 is already in use first and reuse it rather than starting a second server.
- Never screenshot a `file:///` URL. Always use localhost.
- Fallback browser if Google Chrome is missing: Puppeteer's Chrome in `~/.cache/puppeteer/`.

## Screenshot and compare loop
- Take screenshots with `./screenshot.sh <url> [label] [width] [height]`. Default size is 1440×900.
- Files save to `temporary screenshots/screenshot-N[-label].png`, numbered automatically and never overwritten.
- Always check two sizes: desktop `1440 900` and mobile `375 812`, labelled `desktop` and `mobile`.
- Open each PNG with the Read tool and look at it properly.
- Be specific about problems, for example "heading is 32px, reference looks about 24px" or "card gap is 16px, should be 24px".
- Check spacing, font size, weight and line height, exact hex colours, alignment, border radius, shadows and image sizing.
- Do at least 2 rounds of fix then re-screenshot. Stop when no visible differences remain or Joel says stop.

## Reference images
- If Joel gives a reference image, match its layout, spacing, type and colour exactly. Do not add sections or "improve" it.
- Use placeholder content where the reference has real content (images from `https://placehold.co/WIDTHxHEIGHT`, neutral copy).
- With no reference, design from scratch using the brand and the guardrails below.

## Brand (AI Consult)
- Use the exact values from the brand guide. Never invent brand colours.
  - Signal Orange `#F26B1D` (primary accent), Ink `#1C1916` (dark background), Pure White `#FFFFFF`
  - Soft Amber `#F5A962`, Stone `#E9E4DE`, Graphite `#4A4540`
- Fonts: Space Grotesk Bold for headings, Inter Light or Regular for body, loaded from Google Fonts with `display=swap`.
- Icons: thin 1.5px outline, rounded corners, in orange or white.
- Buttons: orange filled primary, outlined secondary, fully rounded.
- Logo: use the supplied file only. Keep clear space equal to the height of the "A" on every side. Minimum height 24px.

## Output defaults
- One `index.html` with Tailwind and a small `<style>` block, unless Joel asks for something else.
- Tailwind via the Play CDN (`https://cdn.tailwindcss.com`) is fine for prototypes. It is not for a live site. Before anything goes live, say so and offer a proper build.
- Put brand colours and fonts in `tailwind.config` so classes like `bg-ink` and `text-signal` exist. Do not hard code hex values all over the page.
- Mobile first and responsive.
- Write all copy in British English.

## Design guardrails
- Colours: never use Tailwind's default palette (indigo-500, blue-600 and so on). Build tints and shades from the brand colours.
- Shadows: no plain `shadow-md`. Use soft, layered shadows with a hint of the brand colour.
- Type: tight tracking (around `-0.03em`) on large headings, line height about 1.6 to 1.7 on body text.
- Depth: give surfaces layers (base, raised, floating) rather than keeping everything flat.
- Gradients and texture: use with restraint. Subtle radial gradients or light noise are fine. They must not hurt readability.
- Images: add a dark gradient overlay only where text sits on top of an image.
- Spacing: use a consistent scale (for example 4, 8, 12, 16, 24, 32, 48, 64, 96 px), not random steps.
- Motion: animate only `transform` and `opacity`. Never `transition-all`. Keep it short and natural.

## Accessibility (must pass)
- Semantic HTML: one `<h1>`, headings in order, `<header>`, `<nav>`, `<main>`, `<footer>`, real `<button>` and `<a>` elements.
- Contrast at least WCAG AA (4.5:1 for body text). Orange text on white often fails, so check it.
- Every clickable element has hover, `focus-visible` and active states, and works with the keyboard alone.
- Meaningful `alt` text on images. Use `alt=""` for decorative ones.
- Respect `prefers-reduced-motion` by turning off non-essential animation.
- Tap targets at least 44×44px on mobile.

## Performance
- Use `loading="lazy"` on images below the fold, and set width and height to stop layout jumps.
- Keep images reasonably sized. Do not ship a 3 MB PNG where a 200 KB one will do.

## Safety and privacy
- No real client, staff or ticket data in pages. Use made up examples.
- No API keys, passwords or tokens in any file. This page runs in the browser, so anyone can read it.
- Do not delete or overwrite files in `brand_assets/`. Make a copy if something needs changing.

## Hard rules
- Do not add sections, features or content Joel did not ask for or that are not in the reference.
- Do not stop after one screenshot pass.
- Do not use `transition-all`.
- Do not use default Tailwind blue or indigo as a main colour.
- Do not say a page is finished until desktop and mobile screenshots have been checked.
