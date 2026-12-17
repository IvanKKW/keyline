Keyline piano — self-hosting

Bluetooth and MIDI only work when the page is served over HTTPS (or http://localhost).

1. Upload every file in this folder to one directory on any HTTPS web server
   (your own server, GitHub Pages, Cloudflare Pages, Netlify ...).
2. Open https://<your-host>/<folder>/ on your phone:
   - Android: Chrome. Tap Setup > Pair Bluetooth piano.
   - iPhone: Safari cannot do Bluetooth/MIDI. Open the URL in the Bluefy browser (Web Bluetooth)
     or Web MIDI Browser (Web MIDI).
3. Add it to the home screen. After the first visit it works offline (sw.js caches it).

Files: index.html (app), library.json (601 pieces, ~3.6 MB; serve with gzip if you can),
manifest.webmanifest + icons (installable app), sw.js (offline cache), CREDITS.txt (licences).
