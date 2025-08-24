# For My Love — iPhone Installable Web App (PWA)

## Files
- index.html
- manifest.webmanifest
- sw.js
- icon-180.png, icon-192.png, icon-512.png

## How to deploy (GitHub Pages)
1. Create a new GitHub repo and upload these files at the root.
2. Settings → Pages → Source: GitHub Actions or Deploy from branch (main / root).
3. Open your site in Safari on iPhone → Share → Add to Home Screen.
4. Open from the Home Screen icon (works offline).

## How to deploy (Netlify)
1. Drag this folder onto https://app.netlify.com/drop
2. Open your site URL in Safari on iPhone → Add to Home Screen.

## Update the app
If you edit files, bump the cache name in sw.js (e.g., love-v2) so updates install cleanly.
