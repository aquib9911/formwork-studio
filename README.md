# Formwork Studio

An animated agency website: two static pages, no build step.

- `index.html`: home page (intro loader, morphing menu, hero image tiles, pinned 3D work carousel, method cards, client marquee, curtain footer)
- `work.html`: endless work grid driven by wheel, drag and arrow keys

Built with [GSAP](https://gsap.com) + ScrollTrigger and [Lenis](https://lenis.darkroom.engineering) smooth scroll, loaded from CDNs.

## Live site

Published with GitHub Pages: https://aquib9911.github.io/formwork-studio/

## Editing

- Brand name, copy and images are placeholders. Images come from picsum.photos; swap the `src` URLs for your own.
- Work page projects live in the `CASES` list near the top of the script in `work.html`.
- Colours and fonts are CSS variables at the top of each page's `<style>` block.

To preview locally, run `python3 -m http.server` in this folder and open http://localhost:8000.
