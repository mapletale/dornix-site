# dornix.com

Source of the [dornix.com](https://dornix.com/) website.

- `public/` is the site itself: `index.html` and `assets/`. Everything in it is copied to the server as is.
- `.github/workflows/deploy.yml` uploads `public/` to the web server over SSH (rsync) on every push to `main`
  that changes the site. It can also be started by hand from the Actions tab (Deploy → Run workflow).

Files are only added or overwritten on the server, never deleted, so anything else in the web root stays.

## Deploy secrets

Set in Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| `SSH_HOST` | server address, e.g. `dornix.com` or an IP |
| `SSH_USER` | user that owns the web root |
| `SSH_PORT` | SSH port, optional (default 22) |
| `SSH_PATH` | absolute path of the web root, e.g. `/var/www/dornix.com` |
| `SSH_PRIVATE_KEY` | private half of a key made only for deploys |
| `SSH_KNOWN_HOSTS` | output of `ssh-keyscan -p PORT HOST` |

Until all of them are set, the workflow runs but skips the upload.

## Preview locally

Open `public/index.html` in a browser.
