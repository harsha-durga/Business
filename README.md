# Simple – Voice Based Business Assistant (PWA)

Voice billing and credit book for a vegetable shop – Kannada, English or both. Installable on Android as an app and works offline after the first visit.

## Publish on GitHub Pages
1. Create a new **public** repository (for example `simple`).
2. Upload **all files in this folder** to the repository root (including `.nojekyll`). File names must stay in lowercase.
3. Settings → Pages → *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.
4. After about a minute open `https://<your-username>.github.io/<repo-name>/` in **Chrome** (the trailing `/` matters).

## Install on the phone
Open the link in Chrome → ⋮ menu → **Install app** (or **Add to Home screen**). Allow the microphone when asked.

## Updating later
Replace `index.html` on GitHub, then change `VERSION` in `sw.js` (for example `simple-pwa-v2`) so phones fetch the new copy.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Name, colours and icons for installing |
| `sw.js` | Offline support |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |
| `apple-touch-icon.png`, `favicon.png` | iPhone icon and browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

Voice needs Chrome with internet and the microphone allowed. Data is stored on each device – use Records → Backup weekly.
