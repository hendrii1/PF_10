# Laravel Third Party Packages — Pemrograman Framework (Modul 10)

**Pengembang:**
- **Nama:** Muhammad Hendri Adi Fardana
- **NIM:** `1204220127`
- **Kelas:** `IS-05-01` — S1 Sistem Informasi, Telkom University Surabaya

---

## Ringkasan & Highlight Proyek

Praktikum integrasi *third-party package* dan fitur interaktif pada aplikasi **Laravel** (`modul_10`) untuk pengelolaan data karyawan (*Employee Data Master*), meliputi tabel dinamis, notifikasi *popup*, ekspor laporan, grafik, dan modal form.

- **DataTables & Seeder:** Menambahkan *factory* data karyawan (`Employee::factory()->count(200)->create()`) serta menerapkan *basic DataTables* dan *server-side processing* (`/getemployees`) dengan logika *frontend* terpisah di `resources/js/employee.js`.
- **SweetAlert, Export & Charts:** Mengintegrasikan SweetAlert untuk notifikasi tambah/ubah/hapus serta konfirmasi penghapusan, ekspor data ke **Excel** (`EmployeesExport.php`) dan **PDF** (DomPDF), serta grafik posisi dengan jumlah karyawan terbanyak menggunakan **Laravel Charts (Larapex)** pada halaman *home*.
- **Modal Tambah Karyawan:** Menyediakan *modal pop-up* **Tambah Karyawan** untuk input data karyawan termasuk pilihan *position* dan *upload* CV.

## Tautan & Stack Utama

- **Repository GitHub:** `https://github.com/hendrii1/PF_10`
- **Teknologi:** Laravel, PHP, DataTables, SweetAlert, Laravel Excel, DomPDF, Larapex Charts, JavaScript, Blade

## Cara Menjalankan

1. Jalankan *seeder* data dan pasang dependensi proyek:
   ```bash
   composer install
   npm install
   php artisan db:seed --class=EmployeeSeeder