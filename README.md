# Capstone – Wanderlust Travel Agency (Web Dev I, Lab Assignment 5)

**Theme:** Travel Agency Website
A fully responsive static website built with only **HTML5 and CSS3** (no JavaScript, no frameworks).

## Sections Implemented
- **Header / Nav:** logo, primary navigation with internal links, "Skip to main content" link, CSS-only hamburger menu on mobile
- **Hero Banner:** title, tagline, CTA button, keyframe fade/slide-in animation
- **Popular Destinations:** image cards for Maldives, Paris, Bali, New York (CSS Grid)
- **Tour Packages:** three package cards with feature lists, prices and Book Now buttons
- **Itinerary:** accordion built with `<details>` / `<summary>` (Paris Discovery, 5 days)
- **How It Works:** ordered list of 3 steps with CSS counters
- **Testimonials / Reviews:** `<figure>` and `<blockquote>` review cards with star ratings
- **Travel Blog + Aside:** blog posts with an Early Bird offer `<aside>`
- **Inquiry Form:** labelled fields, placeholders, `required` validation (name, email, package, date, travellers, message)
- **Footer:** contact links, SVG social icons, copyright

## Semantic HTML Used
`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<figcaption>`, `<address>`, `<footer>`

## Layout Techniques
- **Flexbox:** header, navigation, footer, form fields
- **CSS Grid:** destination, package, step, review and blog layouts, form rows
- **CSS variables** in `:root` for colors, fonts, spacing, radius and shadows
- Relative units (`rem`, `%`, `vw` via `clamp`) with a root font-size

## Breakpoints
| Screen | Breakpoint | Behaviour |
|---|---|---|
| Large desktop | `min-width: 1440px` | Slightly larger root font-size |
| Desktop | `max-width: 1024px` | 4-column grid becomes 2 columns |
| Tablet | `max-width: 768px` | Single-column grids, stacked header, hamburger menu |
| Mobile | `max-width: 480px` | Smaller root font, full-width buttons |

## Visual Polish
Google Font (Montserrat), consistent blue and orange palette, `transition: all 0.25s ease` hover effects on links, buttons, cards and form fields, `@keyframes heroFade`, and `prefers-reduced-motion` support.

## Accessibility
Meaningful `alt` text on all images, `aria-label` on navigation and the menu toggle, every form field has a `<label>`, visible focus outlines, good color contrast.

## Project Structure
```
capstone-lab5/
├── index.html
├── style.css
├── README.md
└── images/
    ├── hero.svg
    ├── maldives.svg
    ├── paris.svg
    ├── bali.svg
    └── newyork.svg
```

## How to Run
**Locally:** download or clone the repo and open `index.html` in any browser (an internet connection is needed only to load the Google Font).

**GitHub Pages (optional):** Repo → Settings → Pages → Deploy from branch `main` / root. Link: _add your link here_

## Screenshots (optional)
Add `screenshot-desktop.png` and `screenshot-mobile.png` to the repo.
