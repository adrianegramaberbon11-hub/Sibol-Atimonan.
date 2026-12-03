# Sibol Atimonan: Mobile App (Android)

## Pinakamadali: APK sa cloud (walang kailangang i-install)
1. Gumawa ng libreng account sa github.com, tapos New repository (hal. `sibol-atimonan`).
2. I-upload ang LAHAT ng laman ng folder na ito (kasama ang `.github`, `www`, `assets`).
3. Pumunta sa tab na **Actions** > **Build Android APK**. Hintayin ang ~5-8 minuto.
4. Buksan ang natapos na run > **Artifacts** > i-download ang `Sibol-Atimonan-APK`.
5. Ipasa ang `app-debug.apk` sa Android phone at i-install (payagan ang "Install unknown apps").

## Sa sarili mong computer
Kailangan: Node.js 20, Java 17, Android Studio.
    npm install
    npm run android
    npx cap open android      (Build > Generate Signed Bundle/APK)

## PWA (walang app store)
I-host ang laman ng `www/` sa Netlify/GitHub Pages, buksan sa phone, "Add to Home Screen".

## Para sa Google Play
- Gumawa ng release signing key at i-build ang AAB (Build > Generate Signed Bundle).
- $25 one-time Google Play Developer fee.
- Palitan ang `com.sibol.atimonan` sa `capacitor.config.json` kung gusto ng sariling ID.

## Dapat gawin bago ilabas sa publiko
- Backend (Firebase/Supabase) para sa accounts, price alerts at "kasabay na order".
- Tunay na Facebook Login (Meta App ID) at live weather API.
- Palitan ang Messenger link (`FB` sa `www/index.html`) ng tunay na page.
