# Mina landing page

Static site for [Mina](https://github.com/smartaxis/TownScaper), a harbour-town builder for
iPhone and iPad. Plain HTML/CSS, no build step.

- `index.html` — landing page
- `privacy.html` — Privacy Policy (App Store Connect "Privacy Policy URL")
- `terms.html` — Terms of Use
- `style.css` — shared stylesheet, in the app's own colours (`Brand`, `Gold`, `Glass` in `HomeView.swift`)
- `assets/` — app icon, launch picture, app screenshots and style pictures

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

The App Store text lives in the app repo under `AppStore/<version>/`. If a feature listed here changes in the app,
update the matching copy. If what the app sends off the device changes, update `privacy.html` and the App Privacy
answers in App Store Connect together.
