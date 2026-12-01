# NIDU (idu-upgrade)

NIDU restyles the IDU school dashboard (idu.edu.pl). It works by injecting one
JavaScript bundle and one CSS file into the real IDU page. The same bundle is
used by a development browser extension, the iOS app and the Android app.

## Requirements

- Node.js 24 (`package.json` requires `>=24 <25`)
- npm
- Chrome or Edge, for local testing

## Setup

```sh
git clone https://github.com/SjomaNikitin/idu-upgrade.git
cd idu-upgrade
npm install
```

## Run locally (browser extension)

```sh
npm run dev        # builds once, then starts the dev server on http://localhost:8787
npm run dev:watch  # same, but rebuilds when src/ or css/ change
```

This writes `extension/content.js` and `extension/styles.css` (not committed).
Then load the extension once:

1. Open `chrome://extensions` (or `edge://extensions`).
2. Turn on **Developer mode**.
3. Click **Load unpacked** and choose the `extension/` folder.
4. Open https://idu.edu.pl, pass the Cloudflare check normally, and log in.

After each rebuild, click **Reload** on the extension and refresh the IDU tab.
More detail: [extension/README.md](extension/README.md).

To build the extension without starting the server: `npm run build:extension`.

## Project layout

| Path | What it is |
| --- | --- |
| `src/content/` | Preact UI (header, footer, parent widget home, student profile, attendance, tutorial, Christmas theme) |
| `css/content/*.js` | Classic scripts sharing one global scope (theme, loader, mobile, login, IDU page scraper, bootstrap) |
| `css/content/generated/18-app.js` | Generated Preact bundle written by `npm run dev`; do not edit by hand |
| `css/styles.css`, `css/assets/` | Styles; `url("assets/…")` images are inlined as data URIs at build time |
| `scripts/` | `build-extension.js`, `release.js`, `build-elastic-beanstalk.sh` |
| `src/worker.js`, `dev-server.js` | Legacy reverse proxy (Cloudflare Worker) and its local Express wrapper |
| `ios/`, `android/` | Native WebView apps that download the published bundle at launch |
| `docs/` | Public website (GitHub Pages, idu2.com); see [docs/README.md](docs/README.md) |

The script order in `css/content/` is listed in four places and must stay in
sync: `scripts/build-extension.js`, `scripts/release.js`, `src/worker.js`,
`css/app.js`.

## Tests

```sh
npm test
```

## Release (maintainers only)

```sh
npm run release   # builds minified dist/content.js and dist/styles.css (committed, so reviewers can see the shipped output)
npm run publish   # release + deploy dist/ to the Cloudflare project idu-upgrade-assets
```

The iOS and Android apps fetch the published files at launch, so UI changes
reach users without an App Store or Play Store release. Publishing needs
Cloudflare credentials (`wrangler login`).

## Mobile apps

- Android: see [android/README.md](android/README.md).
- iOS: open `ios/IDU2/IDU2.xcodeproj` in Xcode and run the `IDU2` scheme.
