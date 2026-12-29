# App Store and website assets

Placeholder folders for marketing assets. Nothing here ships inside the app.

- `public/assets/icon/` — the 1024 x 1024 app icon master (opaque PNG), once issue #4 is settled. Favicons and the header logo are derived from it.
- `public/assets/screenshots/` — iPhone 6.9" Simulator screenshots (1320 x 2868), raw and framed with a headline. The landing page expects `live-scorecard.png`, `games-payouts.png` and `squads-seasons.png`.
- `public/assets/og-image.png` — 1200 x 630 preview image for links shared in Messages and social apps.

The site is plain HTML and CSS with no build step. The published files live in `public/`; set Cloudflare Pages' Build output directory to `public` (or upload the `public/` folder by Direct Upload) so `ckjs-spike/`, `app-store/`, `_layouts/` and the root `.md` files are not served.
