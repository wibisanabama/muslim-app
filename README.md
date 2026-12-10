# Muslim App

Aplikasi mobile berbasis Flutter untuk membaca Al-Quran, memantau jadwal shalat, menentukan arah kiblat, mencatat aktivitas ibadah, dan mengakses asisten tanya jawab keislaman.

## Fitur Utama

- **Al-Quran**: Daftar surah dengan terjemahan bahasa Indonesia dan penanda bacaan terakhir (berbasis data JSON lokal dengan dukungan pembaruan daring).
- **Jadwal Shalat**: Waktu shalat berdasarkan kota menggunakan deteksi lokasi GPS atau pemilihan manual.
- **Arah Kiblat**: Penentuan arah kiblat menggunakan koordinat lokasi dan sensor kompas perangkat.
- **Doa, Asmaul Husna, dan Hadits**: Kumpulan doa harian, Asmaul Husna, serta pencarian dan penyimpanan hadits.
- **Tasbih Digital**: Penghitung dzikir dengan umpan balik getaran.
- **Catatan Ibadah**: Pencatatan shalat, catatan ceramah, dan catatan infaq.
- **Asisten AI**: Tanya jawab keislaman terintegrasi dengan Gemini API.
- **Akun dan Sinkronisasi**: Autentikasi Google, sinkronisasi data ke Cloud Firestore saat login dan perubahan data, serta dukungan tema terang dan gelap.

## Arsitektur dan Teknologi

| Komponen | Teknologi |
| :--- | :--- |
| Framework | Flutter (Dart SDK `^3.12.0`) |
| State Management | Provider (`^6.1.5+1`) |
| Backend & Auth | Firebase Authentication, Cloud Firestore |
| Penyimpanan Lokal | SharedPreferences, Flutter Secure Storage |
| Layanan Eksternal | MyQuran API, EQuran API, Hadith Gading API, Gemini API |

## Prasyarat

- Flutter SDK dengan Dart SDK `^3.12.0` (`>=3.12.0 <4.0.0`).
- Android SDK Platform 36 (`compileSdk 36`, `targetSdk 36`) dan Java 17.
- Perangkat fisik Android atau emulator (fitur kompas kiblat memerlukan sensor magnetometer).
- Project Firebase dengan **Google Sign-In** dan **Cloud Firestore** aktif.
- API key Gemini yang valid.

> Konfigurasi platform yang terdokumentasi dan diuji pada repositori ini ditujukan untuk Android (`id.muslimapp.app`). Direktori `ios/` tersedia namun belum dilengkapi konfigurasi Firebase.

## Instalasi dan Konfigurasi

### 1. Kloning Repositori dan Unduh Dependensi

```bash
git clone https://github.com/wibisanabama/muslim-app.git
cd muslim-app
flutter pub get
```

### 2. Konfigurasi Firebase

1. Daftarkan aplikasi Android dengan package name `id.muslimapp.app` pada Firebase Console.
2. Aktifkan penyedia login **Google** dan tambahkan SHA-1/SHA-256 sertifikat penandatanganan aplikasi.
3. Tempatkan file konfigurasi berikut (keduanya dikecualikan oleh `.gitignore`):
   - `android/app/google-services.json` (unduh dari Firebase Console).
   - `lib/firebase_options.dart` (hasilkan menggunakan FlutterFire CLI dengan kelas `DefaultFirebaseOptions`).
4. Sesuaikan `.firebaserc`, `firebase.json`, dan `firestore.rules` dengan project Firebase yang digunakan, lalu deploy aturan keamanan Firestore sebelum menjalankan aplikasi.

### 3. Konfigurasi Gemini API

Buat file `lib/gemini_config.dart` (dikecualikan oleh `.gitignore`):

```dart
class GeminiConfig {
  static const String apiKey = 'GEMINI_API_KEY';
}
```

> Catatan Keamanan: Klien Flutter saat ini memanggil Gemini API secara langsung menggunakan `GeminiConfig.apiKey`, sehingga API key dapat diekstrak dari biner aplikasi. Direktori `functions/` berisi kode proxy Firebase Functions, namun belum diintegrasikan ke klien.

### 4. Menjalankan Aplikasi

```bash
flutter run
```

## Build Rilis Android

1. Untuk build rilis bertanda tangan produksi, buat file `android/key.properties`:

   ```properties
   storePassword=<password_keystore>
   keyPassword=<password_key>
   keyAlias=<alias_key>
   storeFile=<path_relatif_terhadap_android/app>
   ```

2. Jalankan perintah build:

   ```bash
   flutter build apk --release
   ```

Output APK dihasilkan pada `build/app/outputs/flutter-apk/app-release.apk`. Jika `android/key.properties` tidak tersedia, Gradle akan menggunakan debug key (tidak layak untuk distribusi publik).

## Verifikasi Kode

Jalankan pemeriksaan format dan analisis statis sebelum melakukan commit:

```bash
dart format --output=none --set-exit-if-changed lib
flutter analyze
```

## Struktur Proyek

```text
.
├── android/        # Konfigurasi build dan native Android
├── assets/         # Data JSON lokal (Al-Quran, doa, Asmaul Husna) dan ikon
├── functions/      # Proxy Gemini API berbasis Firebase Functions
├── ios/            # Konfigurasi native iOS
└── lib/
    ├── constants/  # Definisi endpoint API
    ├── model/      # Model data
    ├── repository/ # Akses API eksternal, autentikasi, dan persistensi data
    ├── utils/      # Utilitas logging dan pemformatan error
    ├── view/       # Halaman dan komponen antarmuka (UI)
    └── viewmodel/  # Pengelolaan state dan logika bisnis (Provider)
```
