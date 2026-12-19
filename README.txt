NOURISHLOG — ANDROID APK BUILD KIT
==================================

Files included in this folder:
  - index.html             Complete NourishLog app (72 foods, 8 vitamins, Trends, Goals, Dark/Light mode)
  - manifest.json          Web App Manifest (standalone display, icons, colors)
  - sw.js                  Offline-first Service Worker
  - icon.svg               Scalable SVG app icon
  - icon-192.png           192x192 PNG icon (for Android & PWABuilder)
  - icon-512.png           512x512 PNG icon (for Android splash/maskable icon & PWABuilder)
  - capacitor.config.json  Capacitor config (optional local Android Studio build)
  - package.json           Minimal Capacitor dependencies (optional local build)


OPTION 1: FASTEST — NO CODING (PWABuilder + Netlify Drop)
---------------------------------------------------------
1. Unzip this folder on your computer.
2. Go to https://app.netlify.com/drop (or push the files to a GitHub Pages repo).
3. Drag and drop the unzipped folder into Netlify Drop to get a free HTTPS URL.
4. Go to https://www.pwabuilder.com and paste your new HTTPS URL.
5. Click "Start" -> once checks pass, select "Android" -> "Package for stores" / "Generate APK".
6. Download the generated APK zip, transfer the .apk file to your Android phone, and install it!

Tip: You can also open the HTTPS URL directly in Android Chrome and tap
Menu (three dots) -> "Install app" / "Add to Home screen" for instant full-screen offline use.


OPTION 2: LOCAL BUILD (Node.js + Capacitor + Android Studio)
------------------------------------------------------------
Prerequisites: Node.js (LTS) and Android Studio installed on your computer.

1. Open a terminal inside this unzipped folder.
2. Run:
     npm install
     npx cap add android
     npx cap sync
     npx cap open android
3. In Android Studio, wait for Gradle sync to finish, then click:
     Build -> Build Bundle(s) / APK(s) -> Build APK(s)
4. Locate your APK inside:
     android/app/build/outputs/apk/debug/app-debug.apk
