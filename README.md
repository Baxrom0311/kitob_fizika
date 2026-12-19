# Fizika Kafedrasi — Print & Web Design Set

Design set for a university physics department: booklets, a flyer, a notepad and a
slide deck, each exported as a **self-contained HTML document** that prints to
press-ready pages.

[![HTML](https://img.shields.io/badge/HTML-documents-E34F26?logo=html5&logoColor=white)](.)
[![Print](https://img.shields.io/badge/print-A4%20%2F%20A2-555)](.)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Documents

| File | Format |
|---|---|
| `Fizika Kafedrasi Buklet.dc.html` | Booklet |
| `Fizika Kafedrasi Buklet A4.dc.html` | Booklet, A4 |
| `Fizika Kafedrasi Buklet v2.dc.html` | Booklet, second revision |
| `Fizika Kafedrasi Fleyer.dc.html` | Flyer |
| `Fizika Kafedrasi Bloknot.dc.html` | Notepad |
| `Fizika Kafedrasi Slaydlar.dc.html` | Slide deck |

## How the documents work

Each `.dc.html` is a page-based document: `doc-page.js` lays out fixed-size pages,
`deck-stage.js` handles the slide variant, and `image-slot.js` manages the
replaceable photo slots (state tracked in `.image-slots.state.json`). Shared design
tokens and typography come from `_ds/` and `styles.css`.

## Use

```bash
python3 -m http.server 8000      # then open any .dc.html
```

To export: open the document and print to PDF. Page size and bleed are already set
in the stylesheet, so no scaling is needed.

Photography and laboratory equipment images live in `assets/` and `uploads/`.

## License

MIT — see [LICENSE](LICENSE).
