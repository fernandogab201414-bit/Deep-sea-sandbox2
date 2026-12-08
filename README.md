# Deep Sea Sandbox - mobile packaging

Game = `www/index.html` (single file, works offline).

## Option 1: Install as an app (PWA) - easiest
1. Upload the `www/` folder to any HTTPS host (Netlify Drop, GitHub Pages, Cloudflare Pages).
2. Open the URL on your phone.
   - Android Chrome: menu > Install app.
   - iPhone Safari: Share > Add to Home Screen.
It then launches fullscreen and works offline.

## Option 2: Real Android APK (no Android Studio needed)
1. Put this folder in a new GitHub repo and push.
2. Actions tab > "Build Android APK" > run. Download `deep-sea-sandbox-apk` (app-debug.apk) and install it (allow "install unknown apps").

## Option 3: Local build
npm install && npx cap add android && npx cap sync android && npx cap open android
(iOS: npx cap add ios, needs a Mac + Xcode.)
