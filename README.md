# Read to me

A free read-aloud web app. Paste a chapter or open an EPUB, PDF or TXT file, press play, and follow the highlighted paragraph while it reads.

## Features

- Reads paragraph by paragraph and dims the rest so you can read along
- Chapter picker; pasted chapters are filed in chapter order
- Continue listening card that shows where you stopped
- Paper, Sepia and Night themes, text size, speed and voice choice
- Installs to the home screen and works offline after the first visit

## Privacy

Books stay on the reader's device (IndexedDB). The app has no server and collects nothing. Some browsers' online voices send the spoken text to their voice service.

## Deploy

It is a static site: upload this folder as is.

- **Netlify or Cloudflare Pages (recommended):** applies `_headers` (CSP, HSTS, no framing, nosniff).
- **GitHub Pages:** works with the CSP in `index.html`; `_headers` is ignored there.

## Dependencies

Shipped in `vendor/` and `fonts/`, versions pinned in `package.json`. Run `npm audit` there to re-scan.

- [PDF.js](https://github.com/mozilla/pdf.js) 6.5.438, Apache 2.0
- [JSZip](https://github.com/Stuk/jszip) 3.10.2, MIT
- [Literata](https://github.com/googlefonts/literata) and [Geist](https://github.com/vercel/geist-font) fonts, SIL Open Font License 1.1
