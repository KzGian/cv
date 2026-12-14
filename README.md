# Gianfranco Casetta · CV

Interactive CV, live at **https://kzgian.github.io/cv/** (English and Spanish).

It is a single static page with no framework and no backend, served by GitHub Pages from the `gh-pages` branch.

## How it is built

```
cv.artifact.html  ──  node build.mjs  ──▶  index.html                    (the site, GSAP inlined, works offline)
                                       ├─▶  Gianfranco-Casetta-CV-EN.pdf (one A4 page, print layout)
                                       └─▶  Gianfranco-Casetta-CV-ES.pdf
og.png                                      designed link preview, 1200 × 627 (not generated)
```

- **One source, two layouts.** `cv.artifact.html` holds the content as data (`CV` object, every string in English and Spanish) and renders it twice. The print rules produce a one-page A4 PDF. The `@media screen` rules produce a scrolling site.
- **The screen version adds** six colour palettes, a live dot grid in the header, wheel stepping between sections, skills that light up the experience where they were used, and three conceptual architecture diagrams under *Selected projects*. The diagrams are inline SVG in the active palette, and they are left out of the PDF.
- **Motion** uses GSAP (ScrollTrigger, ScrollTo, ScrambleText). It is inlined from a local clone in `vendor/GSAP`, which is git-ignored. Motion is skipped for `prefers-reduced-motion`, in print and with `?static=1`.
- **PDFs** are printed by headless Edge or Chrome from the same page (`?static=1#en` / `#es`).

## Build

```bash
git clone --depth 1 --branch 3.15.1 https://github.com/greensock/GSAP vendor/GSAP   # once
node build.mjs
```

Requires Node 20+ and Edge or Chrome. The fonts (Bricolage Grotesque, IBM Plex Sans and Mono) come from Google Fonts at render time.

## Links

- LinkedIn: https://www.linkedin.com/in/kzgian
- Email: casettagian@gmail.com
