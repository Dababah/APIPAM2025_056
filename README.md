# API Documentation - SmartReturn App


## Informasi Proyek
Aplikasi **SmartReturn** dirancang untuk bekerja secara mandiri (*standalone*) dengan mengutamakan privasi data pengguna dan aksesibilitas offline. Berdasarkan kebutuhan teknis yang didefinisikan dalam SRS (Software Requirements Specification), aplikasi ini menggunakan penyimpanan data internal.

## Arsitektur Data
Aplikasi ini tidak menggunakan API eksternal (REST API)untuk operasional utamanya. Sebagai gantinya, seluruh manajemen data dikelola menggunakan:

* **Android Jetpack Room:** Digunakan sebagai abstraksi layer di atas SQLite untuk menyimpan riwayat simulasi secara lokal.
* **EncryptedSharedPreferences:** Digunakan melalui library `androidx.security.crypto` untuk menyimpan data autentikasi (login) secara aman di level perangkat.

## Alasan Penggunaan Local Storage (Room)
1. **Offline Capability:** Pengguna dapat melakukan simulasi return investasi kapan saja tanpa bergantung pada koneksi internet.
2. **Security:** Data finansial simulasi tersimpan di *sandbox* aplikasi sehingga tidak berpindah melalui jaringan publik.
3. **Performance:** Query data langsung ke disk lokal memberikan respon UI yang jauh lebih cepat dibandingkan *network call*.

