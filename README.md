# ELLIS website

The project site for [ELLIS](https://github.com/ellis-x/ELLIS), together with [EvolveVista](https://github.com/ellis-x/EvolveVista) and [TraceVista](https://github.com/ellis-x/TraceVista).

It is a plain static site with no build step. Every page is a single HTML file that shares one stylesheet, and the animations are inline SVG driven by CSS and a little vanilla JavaScript.

## Pages

| File | Page |
|---|---|
| `index.html` | Home page with the hero, the three projects and the latest posts |
| `blog.html` | Index of all posts and projects |
| `post-tracevista.html` | TraceVista introduction with an interactive Pi Agent example |
| `post-infraevolve.html` | InfraEvolve technical report |
| `post-inkling2-engine.html` | Inkling-2-Mini demo video |
| `site.css` | Shared design tokens, navigation, post list and footer |
| `assets/` | Logo, figures (SVG), video and thumbnails |

## Preview locally

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening the files directly also works, but a local server matches how GitHub Pages serves them.

## Publish with GitHub Pages

The repository root is the site root, and `.nojekyll` tells Pages to serve the files as they are.

1. Push to GitHub.
2. In **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. The site appears at `https://<owner>.github.io/<repo>/`, or at `https://<owner>.github.io/` if the repository is named `<owner>.github.io`.

## Add a post

1. Copy `post-inkling2-engine.html` (short post) or `post-infraevolve.html` (long post with figures) to a new `post-*.html`.
2. Put its images or video in `assets/`.
3. Add a card for it in the post list of `blog.html`, and in the **Blogs** section of `index.html` if it should appear on the home page.

## Notes

- Figures in the technical report post come from the InfraEvolve report and were converted from PDF to SVG so they stay sharp at any size.
- The inkling video (`assets/inkling2-engine-v2.mp4`, about 13.6 MB) is within GitHub's 100 MB file limit, so Git LFS is not needed.
- Every animation respects `prefers-reduced-motion` and shows its finished state instead.
