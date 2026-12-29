# App Store and website assets

Placeholder folders for marketing assets. Nothing here ships inside the app.

- `assets/icon/` — the 1024 x 1024 app icon master (opaque PNG), once issue #4 is settled. Favicons and the header logo are derived from it.
- `assets/screenshots/` — iPhone 6.9" Simulator screenshots (1320 x 2868), raw and framed with a headline. The landing page expects `live-scorecard.png`, `games-payouts.png` and `squads-seasons.png`.
- `assets/og-image.png` — 1200 x 630 preview image for links shared in Messages and social apps.

The site is plain HTML and CSS with no build step. Upload the repository folder (without `.git`) to Cloudflare Pages by Direct Upload.

## App Store Connect URLs

- Privacy Policy URL: `https://agscoring.com/privacy/`
- License agreement: AG Scoring uses Apple's Standard EULA (`https://www.apple.com/legal/internet-services/itunes/dev/stdeula/`), so no custom EULA is needed.
