# Geometry AI Solver (`geometricmathsolver.com`)

Static marketing website and free browser geometry calculators for **Geometry AI Solver** (iOS App Store: [AI Geometry Solver: Scan Math](https://apps.apple.com/us/app/ai-geometry-solver-scan-math/id6756427476)).

## Stack

- Pure static **HTML5**, **CSS3**, and **Vanilla JavaScript** (zero frameworks, zero build step)
- Fonts: `Cormorant Garamond`, `DM Sans`, and `JetBrains Mono` (`display=swap`)
- Apache / Hostinger `.htaccess` for HTTPS/non-www canonicalization, clean trailing-slash URLs, caching, gzip, and security headers

## Project Structure

- `index.html` — Main landing page
- `styles.css` — Complete design system, responsive breakpoints (`<= 900px`, `<= 768px`, `<= 600px`), and `prefers-reduced-motion` support
- `app.js` — Scroll-driven animations, 4-tab worked-example switcher, draggable coordinate triangle, and interactive phone previews
- `coordinate-geometry-calculator/` — Distance, midpoint, slope, and line equation calculator
- `geometry-diagram-maker/` — Interactive 2D SVG shape builder & exporter
- `geometry-dilation-calculator/` — Coordinate dilation calculator
- `about/`, `help/`, `privacy-policy/`, `terms/` — Editorial trust, support, and legal pages
- `robots.txt`, `sitemap.xml`, `llms.txt`, `.htaccess` — Search, AI crawler, and Apache/Hostinger configuration
