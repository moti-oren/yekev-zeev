# Site assets

- `branding/`: the winery logo and the active wine-stain texture.
- `photos/`: all 22 personal photographs used in the gallery and introduction.
  See its README for photo sources and selection notes.
- `fonts/`: local WOFF2 fonts, their stylesheet, and OFL licenses.
- `archive/`: retained source images and an earlier texture that are not used by
  the current page. Nothing in this folder is loaded by the site.

Keep new assets in the relevant folder. Gallery image paths are relative to
`assets/` in `galleryPhotos` in `../app.js`; featured photos are also referenced
in `../index.html`. Branding paths appear in `../index.html` and `../styles.css`.
