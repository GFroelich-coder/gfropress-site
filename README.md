# G-Fro Press

One-page hub for the G-Fro Press brand: family-friendly puzzle books, journals, and games.

- Home: [index.html](index.html)
- Missing pages: [404.html](404.html)
- Shared styles: [assets/site.css](assets/site.css)

Books live at [gfrobooks.com](https://gfrobooks.com/). Games live at [gfrogames.com](https://gfrogames.com/).

## Preview locally

From the repo root:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000/](http://localhost:8000/).

No build step is required. This is plain HTML and CSS.

## GitHub Pages

After this branch is merged to `main`, enable Pages with **Deploy from a branch**: `main` / `/ (root)`. The `.nojekyll` file keeps GitHub from running Jekyll on the static files.

Custom domains are not configured in this repo.
