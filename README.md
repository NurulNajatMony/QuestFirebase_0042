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
<img width="177" height="385" alt="image" src="https://github.com/user-attachments/assets/1580d00b-5c51-4068-b6d6-96e301e99824" />


### 2. Operasi Tambah Data Siswa (Halaman Entry)
<img width="199" height="410" alt="image" src="https://github.com/user-attachments/assets/9127da07-c29b-4ff7-a56e-1000076b2426" />


### 3. Hasil Daftar Siswa di Halaman Home (Read Data)
<img width="200" height="395" alt="image" src="https://github.com/user-attachments/assets/6d1ba7c3-d9f2-4ef6-9d4c-2a4ed160549a" />


### 4. Data Tersimpan di Firebase Firestore Console
<img width="957" height="440" alt="image" src="https://github.com/user-attachments/assets/249fbdfe-a381-4b93-82a7-43be3401574d" />


### 5. Operasi Lihat Detail Siswa (Halaman Detail)
<img width="186" height="405" alt="image" src="https://github.com/user-attachments/assets/d128e355-a92e-487d-88ee-82e19d631ed3" />


### 6. Operasi Edit Data Siswa (Halaman Edit)
<img width="196" height="400" alt="image" src="https://github.com/user-attachments/assets/6c0b5bed-a906-4214-ba32-e7ec5dc1c24c" />


### 7. Hasil Perubahan Data Siswa Setelah Diedit
<img width="180" height="407" alt="image" src="https://github.com/user-attachments/assets/6e7f0e72-61ff-4e1c-a9cc-06c6ec2e2c0d" />

### 8. Konfirmasi Hapus Data Siswa (Dialog Delete)
<img width="212" height="420" alt="image" src="https://github.com/user-attachments/assets/7cb258ff-fa82-4939-8b7d-eff71d1d5ae1" />


### 9. Hasil Daftar Siswa Setelah Data Dihapus
<img width="178" height="410" alt="image" src="https://github.com/user-attachments/assets/1f9bd09c-b5d4-4662-adb0-6bdb68c7fd34" />






**Activity 12 - Firebase 2**
1. <img width="960" height="540" alt="Screenshot 2026-12-25 033845" src="https://github.com/user-attachments/assets/ed40a2a2-6b66-471d-8263-9b1387b6bd75" />
2. <img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/0afdbefa-0053-43de-94ab-15fe3ae41e8c" />
3. <img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/ab369447-8e03-4510-b01c-071d0911770a" />
4. <img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/7f3e44aa-5ac7-4fba-a1c2-ba6ca71357d8" />
5. <img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/e3a94a64-2fc8-4e72-8aa2-3e0441331fc3" />
6. <img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/dab60c7d-dd33-4f7d-8394-2dbcdc1fcb03" />
7. <img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/d951fea6-f3e9-4452-a4a7-de5553dfd7ec" />
8. <img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/b23ef7db-f0e7-4352-9fdf-570ab3769feb" />



