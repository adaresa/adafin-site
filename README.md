# adafin.app

The website for [AdaFin](https://github.com/adaresa/adafin-app), an iPhone app for your own Jellyfin server.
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

GitHub Pages, from the public repo `adaresa/adafin-site`:

- **Settings → Pages → Build and deployment:** Source "Deploy from a branch", branch `main`, folder `/ (root)`.
- **Custom domain:** `adafin.app` (the `CNAME` file in this repo sets it; keep the file).
- **Enforce HTTPS:** on, once GitHub has issued the certificate. `.app` is on the browsers' HSTS preload list,
  so the site only loads over HTTPS and shows nothing until the certificate exists.
- `.nojekyll` turns off Jekyll processing; the files are served as they are.

Pushing to `main` publishes the site.

## DNS (Namecheap → Domain List → adafin.app → Advanced DNS)

Pages records for the apex domain:

| Type | Host | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `adaresa.github.io.` |

Remove Namecheap's default parking records (the `@` URL redirect and the `www` CNAME to `parkingpage.namecheap.com`)
before adding these. With `www` pointing at Pages, GitHub redirects `www.adafin.app` to `adafin.app`.

Recommended: verify the domain for the account under GitHub **Settings → Pages → Add a verified domain**, which
asks for a `TXT` record at `_github-pages-challenge-adaresa` with a value GitHub generates. That stops anyone
else's repo from claiming `adafin.app`.

Mail (forwarding `kasper@adafin.app`) uses separate records that Namecheap adds when **Mail Settings** is set to
**Email Forwarding**: the `MX` records for `eforward1`–`eforward5.registrar-servers.com` and the SPF `TXT` record
(`v=spf1 include:spf.efwd.registrar-servers.com ~all`). Leave them in place; they don't conflict with the Pages
records.

Check after DNS has propagated:

```sh
dig +short adafin.app A
dig +short adafin.app AAAA
dig +short www.adafin.app CNAME
```
