# Apple.rent — Flutter + Firebase

Starter aplikasi Android Flutter berdasarkan desain PDF Figma Apple.rent.

## Fitur yang sudah dibuat pada starter ini
- Beranda dan katalog produk dari Cloud Firestore.
- Pencarian dan filter sederhana.
- Detail produk dan pemilihan tarif sewa 12/24 jam.
- Login, daftar, dan reset password Firebase Authentication.
- Form checkout: tanggal mulai, data penyewa, alamat, catatan.
- Pembuatan booking dengan transaksi Firestore dan pengurangan stok atomik.
- Metode pembayaran COD atau transfer (transfer masih menunggu verifikasi admin).
- Daftar pesanan pelanggan.
- Panel admin dasar untuk melihat pesanan dan memperbarui status.
- Firestore Security Rules awal.

## Persiapan di Windows
1. Install Flutter SDK dan Android Studio.
2. Buka folder proyek `apple_rent_flutter` di Android Studio / VS Code.
3. Pastikan Flutter terdeteksi: `flutter doctor`.
4. Buat project Firebase di https://console.firebase.google.com dan tambahkan aplikasi Android.
5. Gunakan applicationId/package name `com.applerent.app` (samakan di `android/app/build.gradle`).
6. Install FlutterFire CLI:
   `dart pub global activate flutterfire_cli`
7. Dari folder proyek jalankan:
   `flutterfire configure`
   Pilih project Firebase dan platform Android. Perintah ini menghasilkan `lib/firebase_options.dart`.
8. Jalankan:
   `flutter pub get`
   `flutter run`

> File `firebase_options.dart` sengaja tidak dibuat palsu. File tersebut harus dihasilkan oleh `flutterfire configure` memakai konfigurasi project Firebase milik pemilik aplikasi.

## Konfigurasi Firebase Console
1. Authentication > Sign-in method > aktifkan Email/Password.
2. Firestore Database > Create database.
3. Rules: salin isi `firestore.rules`, lalu Publish.
4. Buat koleksi `products`, tambahkan dokumen contoh seperti berikut:

```json
{
  "name": "iPhone 15 Pro",
  "storage": "1 TB",
  "color": "Natural Titanium",
  "price12": 250000,
  "price24": 300000,
  "stock": 3,
  "imageUrl": "",
  "description": "Unit resmi iBox, battery health terjaga, termasuk kabel dan adaptor original.",
  "available": true
}
```

Contoh produk lainnya:
- iPhone 15 — 512 GB — 200000 / 250000
- iPhone 13 Pro — 256 GB — 190000 / 230000
- iPhone 14 Pro — 256 GB — 220000 / 270000
- iPhone 13 — 256 GB — 150000 / 180000
- iPhone 12 Pro Max — 256 GB — 160000 / 190000
- iPhone 12 Pro — 256 GB — 150000 / 180000
- iPhone 11 Pro Max — 256 GB — 120000 / 150000
- iPhone 11 — 256 GB — 90000 / 120000

Semua harga dalam Rupiah.

## Membuat akun admin
1. Daftarkan akun admin melalui aplikasi.
2. Di Firestore, buka `users/{uid}` untuk akun tersebut.
3. Ubah field `role` menjadi `admin`.
4. Keluar dan masuk kembali. Panel Admin akan muncul di halaman Profil.

## Build APK
Setelah konfigurasi Firebase selesai:
`flutter build apk --release`

Hasil APK:
`build/app/outputs/flutter-apk/app-release.apk`

## Catatan produksi
Starter ini belum mengintegrasikan payment gateway, OTP WhatsApp, live tracking kurir, notifikasi push, unggah foto KTP, invoice PDF, maupun validasi bentrok jadwal sewa. Pembayaran transfer belum dianggap lunas otomatis. Fitur-fitur tersebut perlu integrasi layanan dan pengujian tambahan sebelum aplikasi dipakai pelanggan sungguhan.
