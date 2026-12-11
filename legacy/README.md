# My Orange — legacy frame build

This is the version **before** the touch/coarse-pointer responsive fix. It is kept as a
separate site so the earlier behaviour can be compared with the main app.

- Main app: `../` (full-screen on any touch phone, even in desktop mode)
- This legacy app: width-only responsive rule

On a normal iPhone/iPad viewport the old width-only rule was already active, so this build
is **full-screen** there. The iPhone-in-iPhone frame only appears when the page is given a
wide desktop viewport. To see it on an iPhone:

1. Open this page in Safari.
2. Tap **aA** in the address bar.
3. Choose **Request Desktop Website**.
4. The page becomes wide and the decorative iPhone frame appears.

This legacy app has its own `localStorage`, separate from the main app. Tickets bought here
do not appear in the main app and vice versa.

## GitHub Pages

Upload this whole `legacy` folder next to the main site's `index.html` (do not put its
contents at the repository root, or they would replace the main app). The URL becomes:

```text
https://YOUR-USER.github.io/my-orange/legacy/
```

It has its own manifest/service worker, so it can be added to the Home Screen separately
as **My Orange Legacy**.
