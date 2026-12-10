# HelloAndroid

Aplikasi Android native (Kotlin + Jetpack Compose) — proyek awal yang sudah terhubung ke Git & GitHub.

## Info proyek

| Item | Nilai |
|---|---|
| Bahasa | Kotlin 2.0.21 |
| UI | Jetpack Compose (Material 3, BOM 2024.12.01) |
| Build system | Gradle 8.9 + Android Gradle Plugin 8.7.3 |
| compileSdk / targetSdk | 35 |
| minSdk | 24 (Android 7.0) |
| Java toolchain | JDK 17 |
| Package | `com.kuyahh.helloandroid` |

## Struktur folder

```
hello-android/
├── app/
│   ├── build.gradle.kts          # konfigurasi modul aplikasi
│   ├── proguard-rules.pro        # aturan R8/ProGuard
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/kuyahh/helloandroid/
│       │   ├── MainActivity.kt   # entry point + UI Compose
│       │   └── ui/theme/         # Color, Type, Theme
│       └── res/                  # strings, themes, xml backup, ikon
├── gradle/
│   ├── libs.versions.toml        # version catalog (semua versi di sini)
│   └── wrapper/                  # Gradle wrapper 8.9
├── build.gradle.kts              # konfigurasi root
├── settings.gradle.kts
├── gradle.properties
├── .gitignore
└── .gitattributes
```

## Prasyarat

Proyek ini **belum bisa di-build** di mesin ini karena toolchain belum terpasang:

- [ ] **JDK 17** — `winget install --id Microsoft.OpenJDK.17 -e`
- [ ] **Android Studio** — `winget install --id Google.AndroidStudio -e`
- [ ] **Android SDK** (Platform 35 + Build-Tools) — otomatis lewat Setup Wizard Android Studio

## Cara menjalankan

1. Buka **Android Studio** → `File > Open` → pilih folder `hello-android`.
2. Tunggu **Gradle Sync** selesai (unduhan pertama bisa 5–15 menit).
3. Buat **Virtual Device** (Device Manager) atau sambungkan HP dengan USB Debugging.
4. Klik **Run ▶**.

Build lewat terminal (setelah JDK + SDK siap):

```bash
./gradlew assembleDebug        # APK debug
./gradlew test                 # unit test
./gradlew lint                 # pemeriksaan kode
```

> Di Windows gunakan `gradlew.bat assembleDebug`.
>
> Jika muncul `SDK location not found`, buat file `local.properties` berisi:
> ```
> sdk.dir=C\:\\Users\\ThinkPad\\AppData\\Local\\Android\\Sdk
> ```
> File ini sudah masuk `.gitignore` sehingga tidak akan ter-commit.

## Alur kerja Git

```bash
git status
git add .
git commit -m "pesan perubahan"
git pull
git push
```

## Catatan keamanan

`.gitignore` sudah mengecualikan hal-hal yang **tidak boleh** masuk repo:

- `local.properties` (path SDK lokal)
- `*.jks` / `*.keystore` (signing key — kalau bocor, aplikasi bisa dibajak)
- `keystore.properties`, `secrets.properties`, `.env`
- Folder `build/`, `.gradle/`, `.idea/`

Sebelum merilis ke Play Store, simpan keystore di tempat aman dan **jangan** pernah commit.
