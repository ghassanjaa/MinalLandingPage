# Mina landing page

Static site for [Mina](https://github.com/smartaxis/TownScaper), a harbour-town builder for
iPhone and iPad. Plain HTML/CSS, no build step.

- `index.html` — landing page
- `privacy.html` — Privacy Policy (App Store Connect "Privacy Policy URL")
- `terms.html` — Terms of Use
- `style.css` — shared stylesheet, palette pulled from the app's own `Palette.swift`
- `assets/` — app icon at a few sizes, used for the hero art, nav mark and favicon

## Serving locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Publishing

Enable GitHub Pages on this repo (Settings → Pages → Deploy from a branch → `main` / `/ (root)`).
Once enabled, the three URLs to put into App Store Connect are:

- Support URL: the Pages root, or `.../index.html#get`
- Marketing URL: the Pages root
- Privacy Policy URL: `.../privacy.html`

## Updating

The App Store Connect fields (name, keywords, description) and the ASO reasoning behind them
live in `APP_STORE.md` in the main TownScaper/Mina app repo, not here. This repo is presentation
only — if a feature listed here changes in the app, update the matching copy in both places.
