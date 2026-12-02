# Rancangan Praktik Aplikasi Terintegrasi (Modul 13)
**Nama:** Alfa Julyana  
**NIM:** 2401020007  
**Mata Kuliah:** Praktikum Pemrograman Web (INF11197)  
**Repository:** https://github.com/allj16/pemrograman_web_2401020007  

---

## 1. Lembar Kebutuhan Pengguna
| Pengguna / Aktor | Masalah yang Dihadapi | Kebutuhan Terukur |
| :--- | :--- | :--- |
| **Admin** (Petugas Lab) | Daftar buku sulit ditelusuri saat koleksi bertambah banyak. | Dapat mencari buku berdasarkan judul dan memfilter berdasarkan kategori, serta tetap memiliki akses penuh CRUD (Tambah, Ubah, Hapus). |
| **Pembaca** (Mahasiswa) | Kesulitan menemukan buku spesifik secara cepat pada daftar katalog. | Dapat mencari judul dan memfilter kategori secara *read-only* tanpa akses ke fungsi tulis. |

---

## 2. Matriks Hak Akses (Otorisasi)
| Fitur / Route | Admin | Pembaca | Kriteria Penerimaan & Aturan |
| :--- | :---: | :---: | :--- |
| Login & Logout | Ya | Ya | Menggunakan kredensial ter-hash; logout menghapus sesi pengguna. |
| Daftar Buku (`GET /buku`) | Ya | Ya | Menampilkan tabel berisi kode, judul, dan kategori buku. |
| Cari Judul (`GET /buku?cari=...`) | Ya | Ya | Pencarian `cari=Laravel` hanya menampilkan baris `BK002`. |
| Filter Kategori (`GET /buku?kategori_id=...`) | Ya | Ya | Filter kategori `Pemrograman` menampilkan `BK001` dan `BK002`. |
| Tambah / Ubah / Hapus Buku | Ya | Tidak | Dilindungi Gate `kelola-buku`; pembaca mendapat `403 Forbidden` jika mengakses URL tulis secara langsung. |

---

## 3. Skema Basis Data (3 Tabel)
| Tabel | Atribut Pokok | Kunci, Relasi & Aturan Integritas |
| :--- | :--- | :--- |
| `users` | `id`, `name`, `email`, `password`, `role` | `id` (PK); `email` (Unique); `role` bernilai `'admin'` atau `'pembaca'` (default `'pembaca'`). |
| `kategoris` | `id`, `nama` | `id` (PK); `nama` (Unique); relasi *one-to-many* ke tabel `bukus`. |
| `bukus` | `id`, `kode`, `judul`, `kategori_id` | `id` (PK); `kode` (Unique); `kategori_id` (FK merujuk ke `kategoris.id`). |

---

## 4. Alur MVC Fitur Pencarian & Filter (`GET /buku`)
1. **Routing (`routes/web.php`):** Pengguna terautentikasi (`middleware('auth')`) mengirimkan permintaan `GET /buku` dengan parameter opsional `cari` dan/atau `kategori_id` menuju `BukuController@index`.
2. **Validasi Input (`BukuController@index`):** Memvalidasi parameter query agar `cari` berupa teks maksimal 100 karakter (`nullable|string|max:100`) dan `kategori_id` valid merujuk tabel kategori (`nullable|exists:kategoris,id`).
3. **Model & Query Eloquent (`Buku` & `Kategori`):** Mengambil seluruh data `Kategori` untuk opsi dropdown, lalu membangun kueri `Buku::with('kategori')` menggunakan klausa kondisional `when()` untuk filter judul (`LIKE %cari%`) dan `kategori_id`.
4. **View (`resources/views/buku/index.blade.php`):** Merender form pencarian HTML polos (tanpa CSS) yang mempertahankan nilai filter aktif (`request('cari')` dan `request('kategori_id')`), serta membungkus tombol **Tambah Buku** dan kolom **Aksi** di dalam `@can('kelola-buku')`.
5. **Proteksi Rute Tulis:** Seluruh rute tulis (`create`, `store`, `edit`, `update`, `destroy`) tetap terisolasi di dalam grup `middleware('can:kelola-buku')` sehingga akses langsung oleh pembaca ditolak dengan status `403`.

---

## 5. Backlog Implementasi (Modul 14)
| Urutan | Langkah Kerja (Backlog) | Bukti Selesai (*Definition of Done*) |
| :---: | :--- | :--- |
| 1 | Menambahkan validasi query `cari` (≤100 karakter) dan `kategori_id` (`exists:kategoris,id`) pada `BukuController@index`. | Input tidak valid ditolak dengan pesan error; input valid diproses. |
| 2 | Menerapkan filter Eloquent bersyarat pada `BukuController@index` untuk judul dan kategori. | `GET /buku?cari=Laravel` hanya mengembalikan `BK002`. |
| 3 | Memperbarui `resources/views/buku/index.blade.php` dengan form filter HTML polos serta mempertahankan tampilan kondisional `@can('kelola-buku')`. | Admin melihat form filter + kolom Aksi; pembaca hanya melihat form filter + daftar baca. |
| 4 | Menguji skenario pencarian, filter kategori, kombinasi keduanya, input kosong, CRUD admin, dan blokir URL tulis pembaca. | Seluruh skenario uji lulus tanpa error. |
| 5 | Melakukan commit pekerjaan pada branch `praktik/filter-buku` dan menyusun laporan akhir. | Riwayat commit Git dan tangkapan layar aplikasi lengkap. |

---

## 6. Kriteria Penerimaan (*Acceptance Criteria*)
1. **Pencarian Judul oleh Pembaca:** Diberikan akun `pembaca` serta data awal `BK001` dan `BK002`; ketika mengakses `GET /buku?cari=Laravel`; maka hanya baris `BK002` (Belajar Laravel) yang tampil dan kolom `Aksi` tidak dirender.
2. **Filter Kategori oleh Admin:** Diberikan akun `admin`; ketika memilih kategori `Pemrograman` (`GET /buku?kategori_id=1`) dan menekan tombol `Terapkan`; maka `BK001` dan `BK002` tampil lengkap dengan tombol `Ubah` dan `Hapus`.
3. **Filter Kosong / Reset:** Diberikan input `cari` kosong dan pilihan kategori `Semua`; ketika mengirimkan form `GET /buku`; maka seluruh data buku ditampilkan kembali.
4. **Validasi Input Tidak Sah:** Diberikan parameter `cari` lebih dari 100 karakter atau `kategori_id` yang tidak ada di database; ketika mengirim permintaan `GET /buku`; maka aplikasi menolak input dan menampilkan pesan validasi.
5. **Proteksi Akses Tulis Lintas Peran:** Diberikan akun `pembaca`; ketika mengetik URL `GET /buku/create` secara langsung di browser; maka server mengembalikan halaman `403 Forbidden`.

---

## 7. Catatan Konsultasi dan Revisi Rancangan
* **Hasil Konsultasi:** Rancangan matriks peran, skema tiga tabel, alur MVC, dan wireframe telah diperiksa. Perlu dipastikan pengguna dapat mengembalikan daftar buku ke tampilan semula setelah melakukan filter kategori.
* **Revisi Rancangan:** Menambahkan opsi default `Semua` (`value=""`) pada elemen `<select name="kategori_id">` di spesifikasi wireframe dan alur View agar pengguna dapat mereset filter kategori dengan mudah.