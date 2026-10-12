# Phone App (PWA)

The site can be installed like an app: it gets its own icon on the home screen, opens **full screen** without the browser bar, and shows up in the app switcher. No app store; it's the same website, so updates arrive with every deploy.

## Installing

| Device | How |
|---|---|
| **iPhone / iPad** (Safari) | Share button → **Add to Home Screen** → Add. Apple never shows an install prompt; this manual step is the only way. |
| **Android** (Chrome) | An **Install app** prompt appears, or menu ⋮ → **Install app** / *Add to Home screen*. |
| **Desktop** (Chrome / Edge) | Install icon at the right of the address bar, or menu → *Install Calorie Tracker*. Opens in its own window. |

Logging in works as in the browser (*Remember me* keeps you logged in). Links from emails (confirm address, reset password) open in the normal browser, which is expected.

## What's offline

Nothing is stored for offline use: saving entries and AI estimates need the server. Without a connection, opening the app or a page shows a **"You're offline"** page with *Try again* instead of the browser's error.

## How it works

| File | Purpose |
|---|---|
| `public/manifest.webmanifest` | Name (*Calorie Tracker*, short *Calories*), `display: standalone` (full screen), `start_url: /`, colours (theme `#2f855a`, background `#f6f7f4` = page background, used for the splash screen), icons. |
| `public/icons/` | `icon.svg` (source: green square, white plate, fork and knife), PNGs rendered from it: `icon-192.png`, `icon-512.png` (also the Android *maskable* icon: the drawing stays inside the safe zone), `apple-touch-icon.png` (180×180, iPhone), `favicon-32.png`. |
| `public/sw.js` | Service worker. On install it caches only `/offline.html` and the icon; for page loads (`GET` navigations) it goes to the network and falls back to the offline page on failure. Form posts and all other requests are untouched, so the app is never shown out of date. Bump `VERSION` when the offline page or icon changes. |
| `public/offline.html` | The offline page (static, no Symfony). |
| `templates/base.html.twig` | `<link rel="manifest">`, `theme-color`, `apple-touch-icon`, app title for iOS, favicon. |
| `assets/app.js` | Registers the service worker. |
| `docker/Caddyfile` | Serves the manifest as `application/manifest+json` (not in Caddy's built-in types). |

Requires HTTPS (Railway provides it; `127.0.0.1` counts as secure for local development).

### Changing the icon

Edit `public/icons/icon.svg`, then render the PNGs at 512, 192, 180 and 32 px (any SVG renderer; it was done with a headless browser screenshot) and bump `VERSION` in `sw.js`. Keep the drawing within the central ~60 % so Android's round masks don't cut it.

## Tests

`tests/Functional/PwaTest.php`: the head tags point to existing files, the manifest is valid with `standalone`, 192/512 PNG icons whose real sizes match what they claim, a maskable icon and a 180×180 iPhone icon, and the service worker caches the offline page and never intercepts form posts.
