# ceetee91.github.io

The source of https://ceetee91.github.io/: plain HTML and CSS, no build step.

- `index.html`: the home page
- `amithlon/`: the AmithlonUp pages (about, using it, 3D showcase)
  - `img/`: the full-size screenshots (PNG)
  - `thumb/`: their 640-pixel WebP thumbnails, made with
    `cwebp -q 80 -resize 640 0 img/X.png -o thumb/X.webp`

All paths are relative (and links name `index.html`), so the pages also work
opened straight from disk: open `index.html` in a browser.
