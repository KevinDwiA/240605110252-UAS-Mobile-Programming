
# Rasa — Temukan Rasa, Ciptakan Cerita

Rasa merupakan aplikasi penjelajah resep makanan berbasis Flutter yang dikembangkan untuk memenuhi tugas Ujian Akhir Semester (UAS) Praktikum Mobile Programming. Aplikasi ini merupakan pengembangan dari project UTS dengan penambahan berbagai fitur dan peningkatan antarmuka pengguna.

## Identitas Mahasiswa

| Keterangan | Informasi |
| --- | --- |
| Nama | Muhamad Kevin Dwi Arisandi |
| NIM | 240605110252 |
| Program Studi | Teknik Informatika |
| Mata Kuliah | Praktikum Mobile Programming |
| Universitas | UIN Maulana Malik Ibrahim Malang |

## Deskripsi Aplikasi

Rasa dirancang untuk membantu pengguna menemukan inspirasi memasak, mencari resep makanan, mengenal kuliner dari berbagai negara, serta memanfaatkan bahan makanan yang tersedia di rumah.

Aplikasi ini menggunakan REST API TheMealDB sebagai sumber data resep dan Firebase sebagai layanan autentikasi serta penyimpanan data pengguna. Pengguna dapat menyimpan resep favorit, mengelola stok bahan makanan, memperoleh rekomendasi resep, dan mengatur pengingat memasak harian.

## Fitur Utama

- **Beranda:** menampilkan kategori makanan, rekomendasi resep, resep acak, dan pilihan tingkat kesulitan.
- **Pencarian Resep:** mencari resep berdasarkan nama, kategori, dan negara.
- **Detail Resep:** menampilkan foto makanan, kategori, negara asal, bahan, takaran, serta langkah memasak.
- **Jelajah Kuliner:** menemukan berbagai resep makanan berdasarkan negara atau wilayah.
- **Bahan Saya (Pantry):** mengelola daftar bahan makanan dan memperoleh rekomendasi resep berdasarkan bahan yang tersedia.
- **Favorit:** menyimpan dan mengelola koleksi resep pilihan.
- **Autentikasi:** registrasi, login, reset password, dan logout.
- **Profil:** menampilkan informasi akun dan memperbarui nama pengguna.
- **Pengaturan:** mengatur tema aplikasi dan pengingat memasak.

## Pengembangan UTS ke UAS

Pada versi UTS, aplikasi Rasa memiliki tiga halaman utama, yaitu Beranda, Pencarian Resep, dan Detail Resep. Pada versi UAS, aplikasi dikembangkan dengan penambahan fitur, integrasi Firebase, serta navigasi yang lebih lengkap.

| Aspek | Versi UTS | Versi UAS |
| --- | --- | --- |
| Navigasi | Tiga halaman utama | Lima menu utama |
| Beranda | Kategori dan inspirasi resep ayam | Rekomendasi dinamis, resep acak, dan tingkat kesulitan |
| Pencarian | Pencarian manual | Pencarian otomatis |
| Detail resep | Bahan dan instruksi memasak | Checklist bahan, progres, favorit, dan tingkat kesulitan |
| Autentikasi | Belum tersedia | Login, registrasi, reset password, dan logout |
| Jelajah negara | Belum tersedia | Eksplorasi resep berdasarkan negara |
| Pantry | Belum tersedia | Pengelolaan bahan dan rekomendasi resep |
| Favorit | Belum tersedia | Penyimpanan resep berdasarkan akun pengguna |
| Profil | Belum tersedia | Informasi akun dan edit nama |
| Tema | Tema terang | Tema terang dan gelap |
| Notifikasi | Belum tersedia | Pengingat memasak harian pada Android |
| Penyimpanan data pengguna | Belum tersedia | Cloud Firestore |

## Fitur Baru pada UAS

### 1. Autentikasi Pengguna

Firebase Authentication digunakan untuk mengelola registrasi dan login menggunakan email dan password. Pengguna juga dapat melakukan reset password serta keluar dari akun.

### 2. Jelajah Kuliner Dunia

Halaman Jelajah memungkinkan pengguna mencari dan menemukan resep makanan berdasarkan negara atau wilayah. Data resep diperoleh dari TheMealDB dan dilengkapi dengan koleksi resep lokal pada aplikasi.

### 3. Tingkat Kesulitan Resep

Tingkat kesulitan resep ditentukan berdasarkan jumlah bahan dan panjang instruksi memasak.

| Tingkat | Kriteria |
| --- | --- |
| Mudah | Maksimal 7 bahan dan 100 kata instruksi |
| Sedang | Maksimal 12 bahan dan 250 kata instruksi, di luar kategori mudah |
| Sulit | Resep yang tidak memenuhi kriteria mudah dan sedang |

### 4. Pantry dan Rekomendasi Resep

Pengguna dapat menambahkan dan menghapus bahan makanan yang tersedia di rumah. Daftar bahan tersebut digunakan untuk memberikan rekomendasi resep berdasarkan persentase kecocokan bahan.

Persentase kecocokan dihitung menggunakan rumus:

**Kecocokan = (Jumlah bahan tersedia / Jumlah bahan unik dalam resep) × 100%**

Hasil rekomendasi menampilkan persentase kecocokan, bahan yang tersedia, dan bahan yang masih dibutuhkan.

### 5. Favorit Resep

Pengguna dapat menyimpan resep yang disukai melalui halaman detail resep. Data favorit disimpan menggunakan Cloud Firestore berdasarkan akun pengguna.

### 6. Checklist Persiapan Bahan

Pengguna dapat mencentang bahan yang telah disiapkan pada halaman detail resep. Indikator progres menampilkan perkembangan persiapan bahan sebelum memasak.

### 7. Profil Pengguna

Halaman profil menampilkan informasi akun, nama pengguna, serta jumlah resep favorit. Pengguna dapat memperbarui nama profil dan melakukan logout.

### 8. Tema Terang dan Gelap

Pengguna dapat memilih tema terang atau gelap melalui halaman pengaturan. Preferensi tema disimpan menggunakan Shared Preferences.

### 9. Pengingat Memasak

Pengguna dapat mengatur waktu pengingat memasak harian melalui halaman pengaturan. Notifikasi dijadwalkan berdasarkan zona waktu perangkat dan tersedia pada platform Android.

### 10. Koleksi Resep Pelengkap

Aplikasi menyediakan 25 resep pelengkap lokal untuk memperluas pilihan resep pada kategori, pencarian, dan wilayah tertentu.

## Teknologi dan Package

| Teknologi / Package | Versi | Kegunaan |
| --- | --- | --- |
| Flutter | SDK | Framework pengembangan aplikasi |
| Dart | >=3.3.0 <4.0.0 | Bahasa pemrograman |
| http | ^1.2.0 | Mengakses REST API |
| firebase_core | ^5.2.0 | Integrasi Firebase |
| firebase_auth | ^7.1.0 | Autentikasi pengguna |
| cloud_firestore | ^7.2.0 | Penyimpanan data pengguna |
| shared_preferences | ^2.5.6 | Penyimpanan preferensi aplikasi |
| flutter_local_notifications | 19.5.0 | Notifikasi lokal |
| flutter_timezone | 4.1.1 | Informasi zona waktu perangkat |
| timezone | ^0.10.1 | Penjadwalan notifikasi |
| flutter_lints | ^6.0.0 | Analisis dan standar penulisan kode |

## REST API TheMealDB

Aplikasi menggunakan TheMealDB sebagai sumber data resep makanan.

- Website: https://www.themealdb.com/
- Dokumentasi API: https://www.themealdb.com/api.php
- Base URL: https://www.themealdb.com/api/json/v1/1/

| Endpoint | Kegunaan |
| --- | --- |
| categories.php | Menampilkan kategori makanan |
| search.php?s= | Mencari resep berdasarkan nama |
| filter.php?c= | Menampilkan resep berdasarkan kategori |
| list.php?a=list | Menampilkan daftar negara atau wilayah |
| filter.php?a= | Menampilkan resep berdasarkan negara |
| random.php | Menampilkan resep secara acak |
| lookup.php?i= | Menampilkan detail resep |
| list.php?i=list | Menampilkan daftar bahan makanan |
| filter.php?i= | Mencari resep berdasarkan bahan |

## Penyimpanan Data

Cloud Firestore digunakan untuk menyimpan data berdasarkan UID pengguna dengan struktur sebagai berikut:

- `users/{uid}` — informasi profil pengguna.
- `users/{uid}/favorites/{mealId}` — koleksi resep favorit.
- `users/{uid}/pantry/ingredients` — daftar bahan makanan pengguna.

Shared Preferences digunakan untuk menyimpan preferensi tema dan pengaturan notifikasi pada perangkat. Autentikasi dan pengelolaan password ditangani oleh Firebase Authentication.

## Struktur Project

```text
rasa_app/
├── android/
├── web/
├── docs/
├── lib/
│   ├── main.dart
│   ├── firebase_options.dart
│   ├── models/
│   │   ├── meal.dart
│   │   └── meal_difficulty.dart
│   ├── screens/
│   │   ├── area_screen.dart
│   │   ├── auth_gate.dart
│   │   ├── difficulty_screen.dart
│   │   ├── favorite_screen.dart
│   │   ├── home_screen.dart
│   │   ├── login_screen.dart
│   │   ├── main_screen.dart
│   │   ├── meal_detail_screen.dart
│   │   ├── meal_list_screen.dart
│   │   ├── pantry_screen.dart
│   │   ├── profile_screen.dart
│   │   ├── register_screen.dart
│   │   └── settings_screen.dart
│   ├── services/
│   │   ├── auth_service.dart
│   │   ├── extra_recipes.dart
│   │   ├── local_storage.dart
│   │   ├── meal_api.dart
│   │   ├── notification_service.dart
│   │   ├── pantry_service.dart
│   │   └── theme_service.dart
│   └── widgets/
│       └── components.dart
├── firebase.json
├── pubspec.yaml
├── pubspec.lock
└── README.md
```

## Cara Menjalankan Aplikasi

### Prasyarat

- Flutter SDK yang kompatibel dengan dependensi project.
- Dart SDK.
- Git.
- Visual Studio Code atau Android Studio.
- Android SDK, emulator, perangkat Android, atau Google Chrome.
- Koneksi internet.
- Layanan Firebase Authentication dan Cloud Firestore yang aktif.

### 1. Clone Repository

```bash
git clone https://github.com/KevinDwiA/240605110252-UAS-Mobile-Programming.git
cd 240605110252-UAS-Mobile-Programming
```

### 2. Instal Dependensi

```bash
flutter pub get
```

### 3. Konfigurasi Firebase

Konfigurasi Firebase tersedia pada file `lib/firebase_options.dart` untuk platform Android dan Web.

Layanan Email/Password Authentication dan Cloud Firestore harus aktif agar fitur akun dan penyimpanan data dapat digunakan. Aturan keamanan Firestore harus membatasi akses data berdasarkan UID pengguna.

Untuk menggunakan project Firebase lain, konfigurasi dapat diperbarui melalui FlutterFire CLI:

```bash
flutterfire configure
```

### 4. Menjalankan Aplikasi

Periksa perangkat yang tersedia:

```bash
flutter devices
```

Jalankan aplikasi pada emulator atau perangkat Android:

```bash
flutter run
```

Jalankan aplikasi melalui Google Chrome:

```bash
flutter run -d chrome
```

Fitur pengingat memasak tersedia pada Android dan memerlukan izin notifikasi dari pengguna.

### 5. Build APK

```bash
flutter build apk --release
```

File APK hasil build tersimpan pada:

```text
build/app/outputs/flutter-apk/app-release.apk
```

## Referensi

- Flutter — https://flutter.dev/
- Dart — https://dart.dev/
- Firebase — https://firebase.google.com/
- TheMealDB — https://www.themealdb.com/
- Pub.dev — https://pub.dev/
