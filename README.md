# Melto Android app

Native Android shell for the Melto website (pizza, burgers and wraps near Lahore Smart City).
It opens the live site full screen with a branded splash screen, an offline page and WhatsApp/phone links that open the real apps.

## Download
**Latest APK:** https://github.com/musman550/melto-app/releases/latest/download/Melto.apk
Open the file on your phone and allow "install unknown apps" for your browser when Android asks.

## iPhone
No App Store account is needed: open the Melto website in Safari, tap Share, then "Add to Home Screen".

## Build it yourself
The APK is built by GitHub Actions (`.github/workflows/android.yml`). Run it from the Actions tab ("Build Android app", enter a tag such as `v1.0.1`), or push a tag starting with `v`.
- Signing: add the repository secrets `KEYSTORE_B64` (base64 of a PKCS12 keystore), `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`. Without them a debug-signed APK is built.
- Keep the keystore safe: every future update must be signed with the same key.
- Website address: change `server.url` and `allowNavigation` in `capacitor.config.json` (for example to `https://melto.pk/?app=android`) and run the workflow again.

## Local build
    npm install
    npx cap sync android
    cd android && ./gradlew assembleDebug      # needs JDK 17 and the Android SDK

<!-- BRANDING:START -->

---

🌐 Website: [musfiraai.com](https://musfiraai.com/)

* ▶️ YouTube: [Automate With Musfira AI](https://www.youtube.com/@automatewithmusfiraai)
* 💼 LinkedIn: [Musfira AI](https://www.linkedin.com/in/musfira-ai-b3218b39b)
* 📸 Instagram: [@musma_n55](https://instagram.com/musma_n55)

<!-- BRANDING:END -->
