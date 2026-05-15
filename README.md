# karavoke-pages

Marketing + legal site for **Karavoke** — dynamic lyrics for CarPlay.

Static HTML/CSS, no build step. Hosted on GitHub Pages.

## Pages

- `index.html` — landing
- `terms.html` — Terms of Use
- `privacy.html` — Privacy Policy
- `assets/styles.css` — shared stylesheet

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

1. Push to the `main` branch of `hanifsgy/karavoke-pages`.
2. In the repo: **Settings → Pages → Source = `Deploy from a branch`, Branch = `main` / `(root)`**.
3. The site goes live at `https://hanifsgy.github.io/karavoke-pages/`.

`.nojekyll` is included so GitHub Pages serves files as-is and skips Jekyll processing.
