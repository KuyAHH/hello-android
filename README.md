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

## Tampilan

![Screenshot aplikasi](docs/screenshot.png)

Dijalankan di emulator **HelloPixel** (Android 15 / API 35, `google_apis/x86_64`).

## Status build

Build debug sudah diverifikasi di mesin pengembangan:

```
BUILD SUCCESSFUL in 4m 23s
app/build/outputs/apk/debug/app-debug.apk  (9.0 MB)
package: com.kuyahh.helloandroid  versionCode: 1  versionName: 1.0
minSdkVersion: 24  targetSdkVersion: 35
```

## Prasyarat

- [x] **JDK 17** — `C:\Users\ThinkPad\tools\jdk-17.0.21.1+2` (`JAVA_HOME`)
- [x] **Android Studio** `2026.2.3.6` — `C:\Program Files\Android\Android Studio`
- [x] **Android SDK** — `C:\Users\ThinkPad\AppData\Local\Android\Sdk`
      (platform `android-35`, `build-tools 35.0.0` & `34.0.0`, `platform-tools`)

Kalau proyek di-clone di komputer lain, ulangi pemasangan di atas lalu buat
`local.properties` berisi `sdk.dir`.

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
