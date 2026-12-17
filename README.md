# Tree House of Smoky — Guest Guide

Guest guide for Tree House of Smoky, 3850 Twilight Way, Pigeon Forge, TN 37863.

Live site: https://treehousesmoky.github.io/guide/
QR landing page: https://treehousesmoky.github.io/guide/qr.html

## Files

| File | What it is |
|---|---|
| `index.html` | The guide page |
| `qr.html` | Printable QR landing page for the cabin |
| `guest-guide.pdf` | Print / download version of the guide |
| `guest-guide-qr.png` | QR code that opens the live site |
| `cabin-logo.jpg`, `assets/img/cabin-logo.webp` | Logo (440 × 440) |
| `cabin-home.jpg`, `assets/img/cabin-home.webp` | House photo (1100 × 732) |
| `assets/css/styles.css`, `assets/js/main.js` | Styles and the section open/close behaviour |

## Publish on GitHub Pages

1. Signed in as **TreeHouseSmoky**, create a new **public** repository named exactly `guide`.
2. Upload every file and folder in this directory (keep the `assets` folder structure), then commit to `main`.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`**, and save.
4. After a minute or two the site is live at https://treehousesmoky.github.io/guide/.

The page is set to `noindex, nofollow`, so search engines won't list the cabin's address. Share the link and QR code with booked guests only.

## Updating

- Edit `index.html`, commit, and the site updates within a couple of minutes.
- If you change the content, regenerate `guest-guide.pdf` so the download matches the page.
- If the repository or account name ever changes, update the URLs in `index.html` (canonical and share tags) and regenerate `guest-guide-qr.png`.
