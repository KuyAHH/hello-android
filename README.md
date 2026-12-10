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

## Unduh & install

Ambil APK bertanda tangan dari halaman **Releases**:

**https://github.com/KuyAHH/hello-android/releases/latest**

Cara install di HP:

1. Unduh `app-release.apk` dari link di atas.
2. Buka file-nya → muncul peringatan *"Install unknown apps"* → izinkan untuk browser/file manager yang kamu pakai.
3. Klik **Install**. Ukuran hanya ~0,7 MB.

> Android 7.0 (API 24) ke atas. Tidak perlu root.

## Status build

Kedua varian build sudah diverifikasi berjalan di emulator:

| Varian | Perintah | Ukuran | Signing |
|---|---|---|---|
| Debug | `assembleDebug` | 9,0 MB | debug key |
| **Release** | `assembleRelease` | **0,68 MB** | keystore rilis (R8 + shrinkResources) |

```
BUILD SUCCESSFUL in 3m 8s   (assembleRelease)
> Task :app:minifyReleaseWithR8
> Task :app:shrinkReleaseRes

package: com.kuyahh.helloandroid  versionCode: 1  versionName: 1.0
minSdkVersion: 24  targetSdkVersion: 35
```

Sertifikat:

```
DN: CN=KuyAHH, OU=Mobile, O=KuyAHH, L=Jakarta, ST=DKI Jakarta, C=ID
SHA-256: 902feae0be0088352e1948d6e12a8c3a2f9680e1775d31fdd254a7653274957f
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
./gradlew assembleRelease      # APK release bertanda tangan (butuh keystore.properties)
./gradlew bundleRelease        # AAB untuk Play Store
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

## Rilis & signing

Signing dikonfigurasi lewat `keystore.properties` di root proyek (tidak di-commit):

```properties
storeFile=C:/Users/ThinkPad/.android-keystores/hello-android-release.jks
storePassword=<rahasia>
keyAlias=hello-android
keyPassword=<rahasia>
```

`app/build.gradle.kts` membaca file itu secara opsional — kalau tidak ada,
build tetap jalan tapi menghasilkan APK **unsigned** (`app-release-unsigned.apk`).

⚠️ **Keystore = identitas aplikasi.** Kalau hilang atau tidak dicadangkan,
aplikasi tidak bisa di-update lagi di Play Store. Simpan file `.jks` + password
di dua tempat terpisah (password manager + backup offline).

### Menaikkan versi untuk rilis berikutnya

Edit `app/build.gradle.kts`:

```kotlin
versionCode = 2          // WAJIB naik setiap rilis
versionName = "1.1"      // bebas, tampil ke pengguna
```

Lalu buat tag dan release baru:

```bash
git commit -am "release: v1.1"
git tag v1.1
git push origin main --tags
gh release create v1.1 app/build/outputs/apk/release/app-release.apk \
  --title "HelloAndroid v1.1" --notes "Catatan perubahan..."
```

## Catatan keamanan

`.gitignore` sudah mengecualikan hal-hal yang **tidak boleh** masuk repo:

- `local.properties` (path SDK lokal)
- `*.jks` / `*.keystore` (signing key — kalau bocor, aplikasi bisa dibajak)
- `keystore.properties`, `secrets.properties`, `.env`
- Folder `build/`, `.gradle/`, `.idea/`

Sebelum merilis ke Play Store, simpan keystore di tempat aman dan **jangan** pernah commit.
