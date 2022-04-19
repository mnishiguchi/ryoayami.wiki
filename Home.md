Welcome to the ryoayami wiki!

## Stylesheets

- `site/assets/scss/main.scss` is compiled to a single `.css` file at the build time.
- the build result is automatically linked in the HTML `head` tag.

## JavaScript

- `site/assets/js/main.js` is compiled to a single `.js` file at the build time.
- the build result is automatically linked in the HTML `head` tag.

## Data files

- all the data files (`.json` or `.yaml`) in the `site/data` directory can be available as `window.siteData` from our JavaScript code by using the `site-data` partial template.

```html
<!-- In a layout file -->
{{ partial "site-data" . }}
```