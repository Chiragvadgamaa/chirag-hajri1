CHIRAG PARMAR HAJRI & PAGAR — PWA

Files:
- index.html = app
- manifest.json = installable app settings
- sw.js = offline support
- icon-192.png / icon-512.png = app icons

IMPORTANT:
Chrome Android normally requires the PWA to be served from HTTPS (or localhost) before
"Install app / Add to Home screen" appears. Opening index.html directly from Downloads
(file://) is not enough.

Recommended:
1. Upload these files to any HTTPS static hosting service.
2. Open the HTTPS address in Chrome on Android.
3. Chrome menu (⋮) -> Add to Home screen / Install app.
