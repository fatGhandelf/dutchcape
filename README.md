# Dutch Cape website

Static site for [dutchcape.co.za](https://dutchcape.co.za), published by GitHub Pages from the `main` branch of this repository.

## Live homepage

`index.html` is the AeroMatrix landing page: a Matrix-style rain screen with a "Touch thumb to jack in" button that starts the drone game. It uses the favicon files in the root (`favicon.ico`, `favicon.svg`, `apple-touch-icon.png`) and loads Tailwind, Three.js and Google Fonts from public CDNs.

`CNAME` sets the custom domain to `dutchcape.co.za`. Leave it unchanged.

## Other pages still in the repo

- `404.html` is the GitHub Pages "page not found" page. It still uses the earlier Fynbos styling: `style.css`, `i18n.js` and `app.js`. It links to `privacy.html`.
- `privacy.html` uses the same Fynbos styling.
- `discover.html` is an earlier standalone "Onder die Suiderkruis" page. No other page links to it.

The unused arcade and solitaire scripts, and the solitaire card images, were removed because no page loaded them.
