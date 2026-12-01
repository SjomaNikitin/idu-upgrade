# NIDU (idu-upgrade)

NIDU restyles the IDU school dashboard (idu.edu.pl). It works by injecting one
JavaScript bundle and one CSS file into the real IDU page. The same bundle is
used by the iOS app and the Android app.

## Requirements

- Node.js 24 (`package.json` requires `>=24 <25`)
- npm
- A Mac with Xcode and an iOS 18.6 or newer simulator runtime

## Setup

```sh
git clone https://github.com/SjomaNikitin/idu-upgrade.git
cd idu-upgrade
npm install
```

## Run locally

Run the iOS dev app in the iPhone Simulator. It loads your local build into
the real IDU site, the same way the published app does.

> **Sign-in note:** IDU has a login check that can reject sign-ins from
> anything other than its own website, and shows a notice asking you to use the
> web version. If you hit it, NIDU won't get past the login page. The login
> page itself is still restyled, so you can review that screen; pages behind the
> login need a sign-in that IDU accepts.

### iPhone Simulator with the dev app

Requires a Mac with Xcode and an iOS 18.6 or newer simulator runtime.

1. Start the dev server and leave it running:

   ```sh
   npm run dev:watch
   ```

   It serves the current build at `http://localhost:8787/content.js` and
   `http://localhost:8787/my-styles.css`, and rebuilds when `src/` or `css/`
   change.

2. Open `ios/IDU2/IDU2.xcodeproj` in Xcode.
3. Choose the **IDU2** scheme and any iPhone simulator (for example iPhone 16
   Pro), then press **Run** (⌘R).

   If Xcode shows a signing error, open the IDU2 and IDU2Widget targets →
   **Signing & Capabilities** and pick your own Team.

Debug builds on the simulator load the files from your local dev server
instead of the published ones, and never reuse a cached copy (see
`ios/IDU2/IDU2/AppConfig.swift`). So after you change code, wait for
`dev:watch` to rebuild and press ⌘R again to relaunch the app.

Builds on a real iPhone, and Release builds, load the published files from
Cloudflare instead (see *Release* below).

From the command line instead of Xcode:

```sh
xcodebuild -project ios/IDU2/IDU2.xcodeproj -scheme IDU2 \
  -configuration Debug -destination 'platform=iOS Simulator,name=iPhone 16 Pro' build
```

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
- iOS: see *Run locally* above. The app is a WKWebView shell that opens idu.edu.pl and injects `content.js` and `styles.css`; `ios/IDU2/IDU2Widget` is the home-screen schedule widget.
