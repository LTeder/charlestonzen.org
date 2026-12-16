# charlestonzen.org

The website of the Charleston Zen Group: one plain HTML page and one stylesheet, served free by GitHub Pages.

There is deliberately **no build step, no framework, no JavaScript and no third-party code**. What you see in this folder is exactly what is published, so nothing can break when no one touches it for years.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole home page: all the text lives here |
| `style.css` | All the styling. The site follows each visitor's light/dark setting: the colors are variables at the top, with the dark palette right below them. |
| `404.html` | The "page not found" page |
| `logo.svg`, `favicon.ico` | The logo and the browser-tab icon |
| `map.webp`, `map-dark.webp` | The location map, light and dark versions. They're drawn from OpenStreetMap data, not loaded from a map service, so keep the OSM credit under the map. A script to redraw them is kept outside this repo. |
| `fonts/` | Raleway and Gentium Book Plus, self-hosted (SIL Open Font License: see the `*-OFL.txt` files) |
| `CNAME` | Tells GitHub Pages the site's domain. **Don't delete it.** |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are |

## Changing the text (no tools needed)

1. On GitHub, open `index.html` and click the pencil icon.
2. Edit the text between the tags. The schedule is marked with a `SCHEDULE` comment.
3. Click **Commit changes**. The live site updates in a minute or two (progress shows in the **Actions** tab).

## Previewing changes on your own computer

Open `index.html` in a browser, or run this from this folder and visit http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Rules that keep the site safe

- **The repo is public: never commit passwords, keys or personal details.** The site needs no secrets. Account credentials belong in the group's password manager, not here.
- **Don't add scripts, trackers, embeds or files from other websites.** The page's Content-Security-Policy (`<meta http-equiv="Content-Security-Policy">` at the top of `index.html` and `404.html`) blocks anything not served from this site, so outside resources will silently fail to load unless you change that line, deliberately. (GitHub Pages can't send security headers, so this tag is the only CSP the site has, and it can't stop other sites from framing the page. That's an accepted limit for a page with no logins or forms.)
- Commit with your GitHub "noreply" email address (GitHub → Settings → Emails → Keep my email address private), so your personal address isn't published in the history.

## Hosting setup (for reference)

- GitHub Pages: repo Settings → Pages → **Deploy from a branch**, `main`, `/ (root)`. Custom domain `charlestonzen.org`, **Enforce HTTPS** on.
- The domain is verified on the owner's GitHub account (Settings → Pages → Verified domains), which stops anyone else's repo from claiming it. The `_github-pages-challenge-…` TXT record in DNS must stay.
- Domain registrar and DNS: Porkbun. Email: Google Workspace. Donations: Donorbox.
- DNS records the site needs (check GitHub's "Managing a custom domain" docs if these ever stop working):

  | Type | Host | Value |
  |---|---|---|
  | A | (apex) | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
  | AAAA | (apex) | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
  | CNAME | `www` | `<github-username>.github.io` |
  | TXT | `_github-pages-challenge-<github-username>` | the value GitHub shows when verifying the domain |

  The email records (MX, SPF, DKIM, DMARC, Google verification) are separate. Don't delete them when touching the website records.
- `404.html` uses absolute paths (`/style.css`) so it works at any address. That's why it looks unstyled if you open it straight from disk.

## Who holds what

Every account behind this site (domain, GitHub, email, donations, mailing list) should have a primary and a backup holder, so one person leaving can't strand it again. **Keep that list in the group's password manager, not in this public repo.**
