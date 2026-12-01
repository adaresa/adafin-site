# adafin.app

The website for [Adafin](https://github.com/adaresa/adafin-app), an iPhone app for your own Jellyfin server.
Plain HTML and CSS, no build step, no framework, and nothing loaded from other hosts (no fonts, scripts,
analytics or cookies), so the privacy policy holds for the site as well as the app.

| Path | File |
| --- | --- |
| `/` | `index.html` |
| `/privacy/` | `privacy/index.html` (App Store privacy policy URL) |
| `/support/` | `support/index.html` (App Store support URL) |
| any missing page | `404.html` |

Shared styles are in `assets/site.css`; `assets/mark.svg` is the favicon and header mark. The landing page's
motion is CSS only, finishes within five seconds, and is off entirely under `prefers-reduced-motion`. The App Store badge
goes where the `APP STORE BADGE GOES HERE` comment is in `index.html`, once the app has a listing.

To preview locally, serve the folder from its root (links are root-relative):

```sh
python -m http.server 8000
```

## Deployment

GitHub Pages from `main` (root folder) with the custom domain in `CNAME`. Pushing to `main` publishes the site.
