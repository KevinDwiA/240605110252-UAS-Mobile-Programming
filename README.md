# Rasa — Temukan Rasa, Ciptakan Cerita

Rasa adalah aplikasi penjelajah resep makanan berbasis Flutter yang dikembangkan untuk Ujian Akhir Semester (UAS) Praktikum Mobile Programming. Aplikasi ini merupakan pengembangan dari project UTS dengan nama yang sama.

## Identitas Mahasiswa

| Keterangan | Informasi |
| --- | --- |
| Nama | Muhamad Kevin Dwi Arisandi |
| NIM | 240605110252 |
| Program Studi | Teknik Informatika |
| Mata Kuliah | Praktikum Mobile Programming |
| Universitas | UIN Maulana Malik Ibrahim Malang |

## Deskripsi Aplikasi

Rasa membantu pengguna mencari ide memasak, mengenal kuliner berbagai negara, dan menyiapkan bahan makanan sebelum memasak. Informasi resep, kategori, bahan, dan gambar diperoleh dari REST API TheMealDB. Aplikasi juga menyediakan koleksi resep pelengkap lokal untuk negara atau pencarian tertentu.

Pada versi UAS, pengguna dapat memiliki akun, menyimpan resep favorit, mencatat bahan yang tersedia di dapur, mendapatkan rekomendasi berdasarkan kecocokan bahan, serta mengatur tampilan dan pengingat memasak. Data profil, favorit, dan pantry menggunakan Cloud Firestore berdasarkan akun pengguna.

## Fitur Utama

- **Beranda:** kategori makanan, rekomendasi dinamis hingga enam resep, tombol resep acak, dan pilihan tingkat kesulitan.
- **Pencarian resep:** pencarian berdasarkan nama dengan jeda 500 milidetik setelah pengguna berhenti mengetik, serta penyaringan hasil berdasarkan kategori atau negara.
- **Detail resep:** foto, asal makanan, kategori, bahan dan takaran, instruksi memasak, perkiraan kesulitan, tombol favorit, serta checklist bahan dengan indikator progres.
- **Jelajah kuliner dunia:** daftar negara/wilayah yang dapat dicari dan dipilih untuk melihat resep dari daerah tersebut.
- **Bahan saya (Pantry):** daftar bahan milik pengguna dan rekomendasi resep berdasarkan bahan yang tersedia.
- **Favorit:** menyimpan, mencari, membuka, dan menghapus resep favorit.
- **Akun dan profil:** registrasi, login, reset password melalui email, perubahan nama profil, dan logout.
- **Pengaturan:** tema terang/gelap dan pengingat memasak harian yang dapat dijadwalkan pada Android.

## Pengembangan UTS ke UAS

Versi UTS mempunyai tiga halaman utama, yaitu Beranda, Daftar/Pencarian, dan Detail Resep. Versi UAS mempertahankan fitur tersebut dan memperluas navigasi menjadi lima menu utama: Beranda, Jelajah, Bahan, Favorit, dan Profil.

| Aspek | UTS | UAS |
| --- | --- | --- |
| Sumber resep | TheMealDB | TheMealDB dan koleksi resep pelengkap lokal |
| Beranda | Kategori dan inspirasi resep ayam | Kategori, rekomendasi dinamis, resep acak dan tingkat kesulitan |
| Pencarian | Submit pencarian | Pencarian otomatis dengan debounce 500 ms, filter negara/kategori |
| Detail resep | Informasi bahan dan cara memasak | Checklist bahan, progres, favorit dan estimasi kesulitan |
| Navigasi | Tiga halaman melalui Navigator | Lima menu utama dengan NavigationBar serta halaman lanjutan |
| Autentikasi | Tanpa akun | Login, registrasi, reset password, dan logout |
| Jelajah negara | Belum tersedia | Pencarian dan daftar resep berdasarkan negara/wilayah |
| Pantry | Belum tersedia | Tambah/hapus bahan dan rekomendasi kecocokan resep |
| Favorit | Belum tersedia | Penyimpanan per akun menggunakan Firestore |
| Profil | Belum tersedia | Informasi akun, edit nama, jumlah favorit |
| Tema | Tema terang | Tema terang/gelap dengan preferensi lokal |
| Notifikasi | Belum tersedia | Pengingat memasak harian khusus Android |

Perbandingan versi UTS didasarkan pada dokumentasi UTS sebelumnya.

## Penjelasan Fitur Baru dan Pengembangan

### 1. Autentikasi dan profil pengguna

Firebase Authentication digunakan untuk registrasi dan login menggunakan email dan password. AuthGate memantau perubahan sesi pengguna dan mengarahkan pengguna ke halaman login atau halaman utama. Pengguna juga dapat meminta email reset password, mengubah nama profil, dan keluar dari akun.

### 2. Favorit resep

Pengguna dapat menambah atau menghapus resep dari favorit melalui halaman detail. Data favorit disimpan di Cloud Firestore sesuai UID pengguna. Halaman Favorit menyediakan pencarian dan penghapusan resep pilihan.

### 3. Jelajah kuliner dunia

Daftar negara/wilayah berasal dari TheMealDB dan dilengkapi dengan negara yang mempunyai resep lokal. Aplikasi mencoba variasi nama negara/wilayah, kata kunci makanan khas, dan resep pelengkap lokal ketika hasil pencarian wilayah tidak tersedia. Hasil pencarian wilayah disimpan dalam cache selama sesi aplikasi.

### 4. Tingkat kesulitan resep

Tingkat kesulitan merupakan perkiraan berbasis aturan sederhana (heuristik), bukan penilaian resmi TheMealDB atau model kecerdasan buatan.

| Tingkat | Kriteria |
| --- | --- |
| Mudah | Maksimal 7 bahan dan 100 kata instruksi |
| Sedang | Maksimal 12 bahan dan 250 kata instruksi, serta tidak memenuhi kriteria Mudah |
| Sulit | Selain kedua kriteria tersebut |

Jika data bahan atau instruksi tidak lengkap, tingkat kesulitan tidak ditampilkan. Daftar resep berdasarkan kesulitan menggunakan hasil pencarian chicken, beef, pasta, fish, dan soup sebagai kandidat, bukan seluruh katalog TheMealDB.

### 5. Pantry dan rekomendasi berdasarkan bahan

Pengguna memilih bahan dari daftar bahan TheMealDB, menyimpannya ke pantry, menghapus satu bahan, atau mengosongkan seluruh daftar. Bahan disimpan per akun di Firestore dan dicegah agar tidak duplikat.

Saat pengguna mencari rekomendasi, aplikasi mengambil kandidat resep berdasarkan bahan yang dimiliki, membaca detail bahan setiap kandidat, kemudian menghitung persentase kecocokan:

**Kecocokan = (jumlah bahan tersedia / jumlah seluruh bahan resep yang unik) × 100%**

Hasil menampilkan persentase, bahan yang tersedia, dan bahan yang masih kurang, serta diurutkan dari kecocokan tertinggi. Pencocokan menggunakan normalisasi nama bahan, tanpa memperhitungkan jumlah stok atau pengganti bahan. Untuk membatasi permintaan API, pencarian memakai maksimal delapan bahan sebagai sumber kandidat, maksimal 20 hasil per bahan, maksimal 24 detail kandidat, dan menampilkan hingga 15 rekomendasi. Fitur rekomendasi pantry menggunakan resep dari TheMealDB.

### 6. Checklist bahan

Pada halaman detail, pengguna dapat mencentang bahan yang sudah disiapkan, melihat progres persiapan, dan mereset checklist. Checklist bersifat sementara pada halaman detail; tidak disimpan ke database atau otomatis mengubah isi pantry.

### 7. Tema terang dan gelap

Aplikasi menggunakan Material 3 dengan pilihan tema terang dan gelap. Preferensi tema disimpan di Shared Preferences sehingga dapat digunakan kembali saat aplikasi dibuka.

### 8. Pengingat memasak harian

Pengguna dapat mengaktifkan atau menonaktifkan pengingat harian, memilih jam pengingat, dan mencoba notifikasi. Penjadwalan menggunakan zona waktu perangkat. Pengingat bersifat lokal pada perangkat Android dan membutuhkan izin notifikasi; fitur ini tidak tersedia di web.

### 9. Koleksi resep pelengkap

File extra_recipes.dart menyediakan 25 resep pelengkap lokal sebagai alternatif untuk pencarian, kategori, dan wilayah tertentu. Resep tersebut diberi ID lokal dan atribusi terpisah pada halaman detail. Resep pelengkap yang tidak memiliki foto menggunakan tampilan pengganti.

## Teknologi dan Package

| Package | Versi dalam pubspec.yaml | Kegunaan |
| --- | --- | --- |
| Flutter | SDK | Pengembangan antarmuka dan aplikasi |
| Dart | >=3.3.0 <4.0.0 | Bahasa pemrograman (batas SDK yang dideklarasikan) |
| http | ^1.2.0 | HTTP request ke TheMealDB |
| firebase_core | ^5.2.0 | Inisialisasi Firebase |
| firebase_auth | ^7.1.0 | Autentikasi email/password |
| cloud_firestore | ^7.2.0 | Profil, favorit, dan pantry per akun |
| shared_preferences | ^2.5.6 | Menyimpan tema dan pengaturan pengingat |
| flutter_local_notifications | 19.5.0 | Notifikasi lokal dan penjadwalan Android |
| flutter_timezone | 4.1.1 | Mendapatkan zona waktu perangkat |
| timezone | ^0.10.1 | Konversi waktu dan penjadwalan |
| flutter_lints | ^6.0.0 | Aturan lint dan analisis kode |

## REST API TheMealDB

- Website: https://www.themealdb.com/
- Dokumentasi: https://www.themealdb.com/api.php
- Base URL: https://www.themealdb.com/api/json/v1/1/

| Endpoint GET | Penggunaan |
| --- | --- |
| categories.php | Daftar kategori |
| search.php?s= | Pencarian nama resep |
| filter.php?c= | Resep berdasarkan kategori |
| list.php?a=list | Daftar negara/wilayah |
| filter.php?a= | Resep berdasarkan wilayah |
| random.php | Resep acak dan rekomendasi beranda |
| lookup.php?i= | Detail resep dan bahan |
| list.php?i=list | Daftar bahan pantry |
| filter.php?i= | Kandidat resep berdasarkan bahan |

Data dan foto resep dari TheMealDB mengikuti sumber aslinya. Nama bahan dan instruksi resep API dapat berbahasa Inggris. Aplikasi tidak menyediakan pengelolaan (tambah/edit/hapus) resep di server TheMealDB. Koneksi internet dibutuhkan untuk autentikasi, Firestore, dan pengambilan data API.

## Penyimpanan Data

Cloud Firestore menggunakan struktur berdasarkan UID akun:

- `users/{uid}`: nama, email, dan waktu pembuatan akun.
- `users/{uid}/favorites/{mealId}`: informasi resep favorit.
- `users/{uid}/pantry/ingredients`: daftar nama bahan pada field items.

Meskipun bernama local_storage.dart, layanan tersebut mengakses Firestore untuk profil dan favorit. Shared Preferences digunakan secara terpisah untuk menyimpan pilihan tema serta status dan jam notifikasi. Password dikelola Firebase Authentication, bukan disimpan pada dokumen Firestore.

## Struktur Source Code

```text
lib/
├── main.dart
├── firebase_options.dart
├── models/
│   ├── meal.dart
│   └── meal_difficulty.dart
├── screens/
│   ├── area_screen.dart
│   ├── auth_gate.dart
│   ├── difficulty_screen.dart
│   ├── favorite_screen.dart
│   ├── home_screen.dart
│   ├── login_screen.dart
│   ├── main_screen.dart
│   ├── meal_detail_screen.dart
│   ├── meal_list_screen.dart
│   ├── pantry_screen.dart
│   ├── profile_screen.dart
│   ├── register_screen.dart
│   └── settings_screen.dart
├── services/
│   ├── auth_service.dart
│   ├── extra_recipes.dart
│   ├── local_storage.dart
│   ├── meal_api.dart
│   ├── notification_service.dart
│   ├── pantry_service.dart
│   └── theme_service.dart
└── widgets/
    └── components.dart
```

Folder models memuat struktur data dan aturan kesulitan, screens memuat antarmuka halaman, services menangani API, penyimpanan, autentikasi, tema, dan notifikasi, sedangkan widgets memuat komponen tampilan yang digunakan kembali.

## Cara Menjalankan Aplikasi

### Prasyarat

- Flutter SDK versi stabil yang kompatibel dengan dependensi pada pubspec.yaml (batas Dart minimum yang dideklarasikan tidak menjamin semua package kompatibel).
- Git serta VS Code atau Android Studio.
- Android SDK, emulator atau HP Android dengan USB debugging, atau browser Chrome untuk web.
- Koneksi internet.
- Project Firebase dengan Email/Password Authentication dan Cloud Firestore yang aktif.

### 1. Clone project

Salin URL HTTPS dari tombol Code pada repository GitHub ini dan jalankan:

```bash
git clone https://github.com/KevinDwiA/240605110252-UAS-Mobile-Programming-Rasa.git
cd 240605110252-UAS-Mobile-Programming-Rasa
```

Jika nama repository berbeda, gunakan URL dan nama folder hasil clone yang sesuai.

### 2. Siapkan dependensi

```bash
flutter doctor
flutter pub get
flutter analyze
```

### 3. Siapkan Firebase

Aplikasi menginisialisasi Firebase melalui firebase_options.dart. Pastikan konfigurasi sesuai dengan project Firebase yang aktif dan akun penguji dapat mendaftar atau masuk. Aktifkan Email/Password Authentication dan Cloud Firestore.

Atur security rules agar pengguna terautentikasi hanya dapat mengakses data miliknya, termasuk dokumen favorit dan pantry di bawah UID-nya. Aturan keamanan yang benar perlu diverifikasi melalui Firebase Console; aturan tersebut tidak dapat dipastikan hanya dari kode Dart. Jangan menyertakan private key, service account, atau kredensial admin dalam repository publik.

Jika menggunakan project Firebase lain, instal Firebase CLI dan FlutterFire CLI, login ke Firebase melalui terminal, lalu konfigurasi ulang:

```bash
flutterfire configure
```

Pilih project dan platform Android/web yang sesuai. Pastikan konfigurasi platform Android dan Web ikut diperbarui.

### 4. Jalankan aplikasi

```bash
flutter devices
flutter run
```

Untuk Chrome:

```bash
flutter run -d chrome
```

Konfigurasi Firebase pada source code mendukung Android dan web; platform iOS, macOS, Windows desktop, dan Linux desktop belum dikonfigurasi. Untuk notifikasi Android, pastikan izin notifikasi serta konfigurasi manifest/receiver dan build Android sesuai kebutuhan plugin. Penjadwalan tidak dijamin tepat pada menit yang dipilih karena menggunakan mode inexact.

### 5. Build APK (opsional)

```bash
flutter build apk --release
```

Jika berhasil, APK berada pada `build/app/outputs/flutter-apk/app-release.apk`.

## Checklist Pengujian

Checklist berikut dapat digunakan sebelum pengumpulan:

- [ ] Registrasi, login, reset password, dan logout.
- [ ] Beranda, kategori, resep acak, pencarian dan detail resep.
- [ ] Eksplorasi negara dan filter tingkat kesulitan.
- [ ] Tambah/hapus favorit dan cek data terpisah antar akun.
- [ ] Tambah/hapus bahan pantry, rekomendasi dan persentase kecocokan.
- [ ] Checklist persiapan bahan dan reset.
- [ ] Edit nama profil dan perubahan tema setelah aplikasi dibuka ulang.
- [ ] Izin, tes notifikasi, jadwal harian dan pembatalan pengingat pada Android.
- [ ] Penanganan hasil kosong, error jaringan dan gambar yang gagal dimuat.
- [ ] Keberhasilan flutter analyze dan build/run Android.

Dokumentasi ini menjelaskan fitur berdasarkan pemeriksaan source code. Checklist tersebut bukan pernyataan bahwa seluruh pengujian runtime telah berhasil.

---

**Muhamad Kevin Dwi Arisandi — 240605110252**  
Praktikum Mobile Programming | Teknik Informatika  
UIN Maulana Malik Ibrahim Malang
