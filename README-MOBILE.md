# Chess Guider Mobile — installable PWA

This is the phone-first, installable web-app edition of Chess Guider. It supports Android and iPhone from one codebase and uses the bundled single-thread Stockfish Lite engine, sized for mobile. It does not require the Mac app once installed.

## Important: HTTPS is required for installation and offline caching

Do not open `index.html` directly from the ZIP (`file://`). A service worker and Home Screen installation need a secure **HTTPS** URL. Upload the contents of this folder to a static HTTPS host (for example, GitHub Pages, Cloudflare Pages, or Netlify). Arena's live preview can be used for a temporary test if it is available in the conversation; use a stable host for long-term installs and updates.

## Install on iPhone

1. Open the HTTPS site in **Safari** while online and wait for the page and Stockfish Lite engine to finish loading.
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Launch **Chess Guider** from the Home Screen. After the first successful online load, the app shell and Lite engine are cached for offline play.

## Install on Android

1. Open the HTTPS site in **Chrome** while online and wait for the page and Stockfish Lite engine to finish loading.
2. Open Chrome's menu and choose **Install app** or **Add to Home screen**.
3. Launch the icon. The cached app and Lite engine work offline after the first load.

## Data and engine notes

- Games are saved in local browser storage on that phone. They do not sync with the Mac app or another phone. Clearing browser/site data can erase saved games.
- This phone edition bundles Stockfish 19 Lite only (about 1.8 MB WASM) to keep first load and offline storage practical. It provides move guidance; no finite search guarantees a mathematically perfect move.
- The first install/cache needs internet and HTTPS. Once installed and cached, you can switch on Airplane Mode to test offline use.

## Contents

- `index.html` — responsive chess board and local-game UI.
- `manifest.webmanifest` — Home Screen/PWA metadata.
- `sw.js` — offline cache for the app shell, chess.js, Stockfish Lite JS/WASM, and icons.
- `engine/` and `vendor/` — local engine and chess rules library.
- `icons/` — Android PWA and iPhone Home Screen icons.
