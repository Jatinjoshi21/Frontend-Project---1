# Frontend Landing Page

A minimal single-page frontend prototype built with HTML, CSS, and JavaScript. It features a fullscreen animated background and text reveal interactions using GSAP and Shery.js.

## Features

- Fullscreen responsive landing page layout
- Animated background image effect via `Shery.js`
- Click-triggered vertical text animation using `GSAP`
- Simple navigation header and hero section
- Custom background image panel and info card

## Files

- `index.html` — page structure and linked assets
- `style.css` — responsive layout and visual styling
- `script.js` — animation logic and interactivity
- `images/` — hero and background images used by the page

## Setup

1. Clone or copy the project folder.
2. Open `index.html` in your browser.

> No build tools or package installs are required. The page uses CDN-hosted dependencies for GSAP, Three.js, ControlKit, and Shery.js.

## Usage

- Click anywhere in the main page area to trigger the text transition animation.
- Use the navigation links as placeholders for product/about/cart sections.

## Notes

- The project depends on images in the `images/` folder. If any image path is broken, replace the image files or update the `src` values in `index.html`.
- `Shery.imageEffect` is applied to the `#back` container to create the background visual effect.
