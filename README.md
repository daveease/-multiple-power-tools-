# Multiple Power Tools Co. Nig. Ltd. — Showroom Website
Static frontend-only site (HTML/CSS/JS, Three.js via CDN). No backend. WhatsApp enquiries open in the visitor's own WhatsApp app and are not submitted to any server.

## Deploy on GitHub Pages
1. Create a new GitHub repository (e.g. `multiple-power-tools`).
2. Upload everything in this folder (including the hidden `.nojekyll` file) to the repository root.
3. Repository **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
4. After 1–2 minutes the site is live at `https://<your-username>.github.io/<repository>/`.

## After going live
- Open the live URL on a phone and a computer and check the gallery, the 3D showroom and WhatsApp links.
- For rich link previews on WhatsApp/Facebook, change `og:image` in `index.html` to the full URL, e.g. `https://<user>.github.io/<repo>/assets/showroom-hero.webp`, and add `og:url`.
- A custom domain can be added under Settings → Pages.

## Known limits
- Needs internet (Three.js and Google Fonts load from CDNs).
- 208 of 225 catalogue images are illustrative stock photos, not the listed products; see `IMAGE-COVERAGE-REPORT.csv`.
- No prices or stock levels are shown; confirm with the company.
