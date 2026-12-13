# RightPapers

**A bilingual (English / Indonesian) paper catalog for design students.**
Pick a project, choose a paper, and see its specs, photo and real-size stack thickness.

**Live demo:** `https://<your-username>.github.io/RightPapers/` (after enabling GitHub Pages, see below)

## Features

- **Browse by project:** All, Book, Zine & Magazine, Cover (softcover / hardcover), Poster & Flyer, Packaging, Business Card.
- **Curated picks:** papers marked with ★ are design-taste recommendations for each project, with a short note on why. They are not a price comparison.
- **Paper details:** description, weight range (gsm), best uses, colours, sheet sizes, print methods, finishing and notes, plus a photo of the paper surface.
- **Real-size thickness:** a stack of 1, 10, 50 or 100 sheets drawn to scale next to a millimetre ruler and a bank-card edge (0.76 mm) for reference. Calibrate once with a bank card and the size matches your physical screen.
- **Search, sort and collapsible list** for quick navigation on mobile.
- **Bilingual UI:** switch between English and Indonesian with the globe icon.
- **Light and dark themes**, responsive layout, no tracking, no dependencies.

## How thickness is estimated

Thickness = weight (gsm) × a typical bulk factor for the paper type, in micrometres per sheet.
It is an estimate and can be off by about 20%. Measure a physical sample before production decisions.

| Paper type | Bulk factor |
| --- | --- |
| Coated (Art Paper, Art Board, Magno, E-Photo) | 0.85 |
| Covering materials | 1.15 |
| Synthetic (YUPO) | 1.25 |
| Commodity boards | 1.35 |
| Other (creative, fine, digital) | 1.30 |

## Project structure

```
RightPapers/
├── index.html   # the whole app: HTML, CSS, JS, data, fonts and images (single file)
├── README.md
├── LICENSE
└── .gitignore
```

The app is a single static file with no build step. Paper data, categories, recommendations and translations live in the `<script>` block of `index.html`.

## Run locally

Open `index.html` in any modern browser. No server or install is needed.

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be available at `https://<your-username>.github.io/<repository-name>/`.

## Credits and licensing

- **Author:** Zainufri Aziz · [Instagram](https://www.instagram.com/zainufri) · [LinkedIn](https://www.linkedin.com/in/zainufri) · [Behance](https://www.behance.net/zainufri)
- **Source code:** MIT License (see `LICENSE`).
- **Paper data and photos:** sourced from the catalog of **PT. Surya Palacejaya** (suryapalacejaya.com), December 2026. These materials belong to Surya Palacejaya and the respective paper brands and are **not** covered by the MIT License. Get permission from the owners before publishing or reusing them. For information and stock availability, contact them directly:
  - PT. Surya Palacejaya, Jl. K.H. Moh. Mansyur 208, Jakarta 11210, Indonesia · +62 21 659 1788 · sales@suryapj.com
  - PT. Surya Prima Jayatama, Jl. Widodaren 31-33, Surabaya 60251, Indonesia · +62 31 545 9933 · sales@suryaprima.com
- **Fonts:** [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (SIL Open Font License, loaded from Google Fonts) and ZenNote for the wordmark (check the font's own license before redistributing).

## Disclaimer

Thickness values are estimates, and the weight ranges per project are general rules of thumb. Always confirm specifications and availability with the supplier before ordering.
