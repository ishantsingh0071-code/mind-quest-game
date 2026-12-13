MIND QUEST — PWA-ready package

FILES
- index.html: the playable game
- manifest.webmanifest: installable app metadata
- sw.js: offline caching service worker
- icon-192.png and icon-512.png: app icons

TEST LOCALLY
Open index.html in a browser. Service worker installation requires HTTPS or localhost, so offline caching/PWA install will only work after hosting on HTTPS.

HOSTING + ANDROID PACKAGE
1. Upload all five files to a public HTTPS host.
2. Confirm the site opens and the manifest is reachable.
3. Open PWABuilder and enter the hosted URL.
4. For a test-install APK, choose the Android "Other Android" package option if offered. Google Play packaging produces an AAB and has additional publishing requirements.
5. Follow the generated package's signing and asset-links instructions. Keep signing key details private and safe.
