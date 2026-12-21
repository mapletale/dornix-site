# dornix.com

Source of the [dornix.com](https://dornix.com/) website, served by GitHub Pages.

- `public/` is the site itself: `index.html`, `assets/` and `CNAME` (the custom domain).
- `.github/workflows/pages.yml` publishes `public/` to GitHub Pages on every push to `main`.
  It can also be started by hand from the Actions tab (Pages → Run workflow).

## One-time setup

1. Settings → Pages → Build and deployment → Source: **GitHub Actions**.
2. Settings → Pages → Custom domain: `dornix.com`, then **Enforce HTTPS** once the certificate is issued.
3. DNS at the registrar:
   - `dornix.com`: A records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
     (optionally AAAA `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`)
   - `www`: CNAME `mapletale.github.io`

## Preview locally

Open `public/index.html` in a browser.
