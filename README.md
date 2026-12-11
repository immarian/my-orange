# My Orange — iPhone / PWA version

This folder is the same offline replica prepared as an installable web app.

- `index.html` — the app (identical UI and data to `../MyOrange.html`)
- `manifest.webmanifest` — home-screen metadata
- `sw.js` — caches the whole app for offline use
- `icon-180.png`, `icon-192.png`, `icon-512.png` — home-screen icons

## Install on an iPhone (recommended)

The service worker needs an `https://` or `http://localhost` origin — a `file://` page
cannot install or cache reliably.

1. Put this **pwa** folder on any static HTTPS host: GitHub Pages, Cloudflare Pages,
   Netlify Drop, etc. Keep the folder together.
2. Open its URL in **Safari** on the iPhone (for example `https://you.github.io/myorange/pwa/`).
3. Tap **Share → Add to Home Screen**.
4. Launch it from the new icon. After the first load it works offline and opens without
   Safari's address bar.

`localStorage` — tickets, messages, credit, language and theme — belongs to that site's
origin and survives launches. Do not delete the site's Safari data or the home-screen app.

## Truly local, no host

If you do not want to put it on a static host, run a local web server on the iPhone with
an app such as **a-Shell** or **Pythonista**. Put this folder in the app, start the server
from the folder that contains `pwa`, and open `http://localhost:8000/pwa/` in Safari. A
`localhost` origin also supports the service worker, bookmarks and persistent `localStorage`.
The server app has to be running when you open the page (iOS may suspend it when you switch
away).

## Notifications

Safari tabs on iOS do not support the classic `new Notification(...)` API. The replica's
in-app notification banner always works. A true system notification on iOS 16.4+ requires
a push service, a service worker subscription and a backend to send the push — this
standalone demo intentionally has no backend.

## Updating

If you change the app, rebuild and bump `CACHE` in `sw.js` (for example to
`myorange-v2`), then reinstall/reload the home-screen app.
