# APK ve AAB Oluşturma Rehberi

- **APK (Doğrudan telefona kurulum/test):** `assembleDebug` veya `assembleRelease` ile `app/build/outputs/apk/.../*.apk` üretilir.
- **AAB (Google Play Store yükleme):** `bundleRelease` ile `app/build/outputs/bundle/release/*.aab` üretilir.
- **Bilgisayarsız / GitHub Actions:** Dosyaları GitHub deposuna yüklediğinizde `.github/workflows/build-apk-aab.yml` iş akışı otomatik çalışır ve Artifacts bölümünden `.apk` ile `.aab` dosyalarını indirebilirsiniz.
- **Not:** Google Play Store'da yeni uygulama yayınlamak için `.aab` formatı gereklidir; `.apk` dosyası doğrudan cihazda kurulum ve test için uygundur.
