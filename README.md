# Dreams Medical — Website Clone

A static mirror of [https://dreams-medical.netlify.app/](https://dreams-medical.netlify.app/) — Dreams Medical (@dreams__medical): FMGE · NEET PG · INI-CET · Nursing preparation site.

## What's included

| Path | Description |
| --- | --- |
| `index.html` | Full single-page app (HTML + CSS + JS + all embedded study data) |
| `favicon.ico` | Site icon |
| `assets/logo.png`, `assets/favicon.png`, `assets/apple-touch-icon.png`, `assets/og-logo.jpg` | Brand images / icons / social preview |
| `assets/pdf.min.js`, `assets/pdf.worker.min.js` | PDF.js library used by the in-page book reader |
| `assets/r/*.dat` | 24 protected book/atlas/instrument/drug PDF bundles (served obfuscated, decoded in-browser by the site) |

## Run locally

It's a pure static site — no build step. Open `index.html` directly, or serve the folder:

```bash
python -m http.server 8080
# then open http://localhost:8080/
```

## Deploy

Any static host works (Netlify, Cloudflare Pages, GitHub Pages, Vercel). Publish directory: `/` (repository root).

## Notes

- Student accounts, group chat, likes/comments, rankers and Quiz War rooms are powered by the original site's Supabase backend, which is referenced from `index.html`. Those features talk to the live backend when online.
- Protected PDFs in `assets/r/` are kept exactly as served by the original site; the reader in `index.html` decodes and renders them in-page.
- All content and branding belong to their original owner, Dreams Medical (@dreams__medical).
