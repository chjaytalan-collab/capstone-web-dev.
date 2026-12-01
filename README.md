# Roamly Travels – Travel Agency Website

**Theme:** Travel Agency Website (Web Dev I – Lab Assignment 5, Capstone)

## Sections implemented
- Header with logo, primary navigation, "Skip to main content" link and mobile menu toggle
- Hero banner with title, tagline, CTA button and a fade/slide-up keyframe animation
- Popular destinations (CSS Grid cards)
- Tour packages with prices and inclusions
- How it works (ordered list of steps)
- Sample itinerary (accordion built with `<details>`)
- Reviews (`<blockquote>` cards with star ratings)
- Travel notes (blog) with a newsletter `<aside>`
- Inquiry form (labels, placeholders, required, select, date, radio, textarea)
- Footer with contact links, SVG social icons and copyright

## Layout techniques & breakpoints
- Flexbox: header, nav, footer, blog layout, form stacking
- CSS Grid: destination, package, review and step cards, form rows
- CSS variables in `:root` for colours, fonts, spacing
- Breakpoints: **≥1440px** (large screens, bigger root size), **≤1024px** (tablet, 2-column cards), **≤768px** (single column, stacked layout, hamburger menu), **≤480px** (small phones)
- Hover effects, `transition: all .25s ease`, one `@keyframes` hero animation, `prefers-reduced-motion` support

## How to run
1. Download or clone the repo.
2. Open `index.html` in any browser. No build step or JavaScript needed.
3. Optional: publish on GitHub Pages (Settings → Pages → deploy from `main`).

## Notes
- Images in `images/` are lightweight SVG illustrations. Replace them with your own photos (keep the filenames or update the `src` and `alt` attributes).
- Add `screenshot-desktop.png` and `screenshot-mobile.png` before submitting.
