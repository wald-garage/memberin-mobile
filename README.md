# Memberin Mobile (Android APK)

Capacitor wrapper untuk memberin.vercel.app — build APK via EAS cloud (tidak perlu Android Studio).

## Cara build APK (tanpa Android Studio)

### Opsi A: EAS Build (cloud, direkomendasikan)

1. **Install EAS CLI**
   ```bash
   npm install -g eas-cli
   ```

2. **Login Expo** (buat akun gratis di expo.dev)
   ```bash
   eas login
   ```

3. **Build APK**
   ```bash
   cd memberin-mobile
   eas build --platform android --profile preview
   ```

4. Tunggu ~5 menit → dapat link download `.apk`

### Opsi B: Android Studio (lokal)

1. Install [Android Studio](https://developer.android.com/studio)
2. Buka folder `android/` di Android Studio
3. Build → Generate Signed Bundle/APK → APK

## Struktur
- `capacitor.config.json` — konfigurasi utama (app id, url web app)
- `www/` — splash loading screen awal
- `android/` — project Android native (Capacitor generated)
- `eas.json` — konfigurasi EAS build

## Update URL web app
Edit `capacitor.config.json` → `server.url`, lalu jalankan `npx cap sync android`
