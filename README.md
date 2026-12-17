# Praktikum Pertemuan 14 - Aplikasi Data Siswa (Firebase Firestore)

Aplikasi Android berbasis **Jetpack Compose** dengan arsitektur **MVVM** yang terhubung ke **Firebase Cloud Firestore** untuk mengelola data siswa secara penuh (Create, Read, Update, Delete / CRUD).

## Struktur Project

- `modeldata/` — Model data `Siswa`, `DetailSiswa`, `UIStateSiswa`, serta fungsi konversi data.
- `repositori/` — `RepositorySiswa`, `FirebaseRepositorySiswa` (koneksi CRUD Firestore koleksi `siswa`), dan `ContainerApp` (`AplikasiDataSiswa`).
- `view/` — Komponen UI Compose (`HalamanHome`, `HalamanEntry`, `HalamanDetail`, `HalamanEdit`, `SiswaTopAppBar`).
  - `view/route/` — Definisi rute navigasi (`DestinasiNavigasi`, `DestinasiHome`, `DestinasiEntry`, `DestinasiDetail`, `DestinasiEdit`).
  - `view/controllNavigasi/` — Pengatur graf navigasi `PetaNavigasi.kt` (`DataSiswaApp` & `HostNavigasi`).
- `viewmodel/` — `HomeViewModel`, `EntryViewModel`, `DetailViewModel`, `EditViewModel`, dan `PenyediaViewModel`.

---

## Screenshot Hasil Running dan Operasi Aplikasi

> Simpan file screenshot hasil running ke dalam folder `screenshots/` sesuai nama file di bawah ini agar gambar langsung tampil otomatis di halaman README GitHub.

### 1. Tampilan Awal Halaman Home
![Halaman Home Awal](screenshots/01_halaman_home_awal.png)

### 2. Operasi Tambah Data Siswa (Halaman Entry)
![Tambah Data Siswa](screenshots/02_tambah_siswa.png)

### 3. Hasil Daftar Siswa di Halaman Home (Read Data)
![Daftar Siswa](screenshots/03_daftar_siswa.png)

### 4. Data Tersimpan di Firebase Firestore Console
![Data Firestore](screenshots/04_firebase_firestore.png)

### 5. Operasi Lihat Detail Siswa (Halaman Detail)
![Detail Siswa](screenshots/05_detail_siswa.png)

### 6. Operasi Edit Data Siswa (Halaman Edit)
![Edit Siswa](screenshots/06_edit_siswa.png)

### 7. Hasil Perubahan Data Siswa Setelah Diedit
![Hasil Edit Siswa](screenshots/07_hasil_edit_siswa.png)

### 8. Konfirmasi Hapus Data Siswa (Dialog Delete)
![Konfirmasi Hapus Siswa](screenshots/08_konfirmasi_hapus.png)

### 9. Hasil Daftar Siswa Setelah Data Dihapus
![Hasil Hapus Siswa](screenshots/09_hasil_hapus_siswa.png)
