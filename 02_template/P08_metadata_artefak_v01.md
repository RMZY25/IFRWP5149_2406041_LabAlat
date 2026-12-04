1. METADATA STUDI KASUS TERBIMBING (LAB)

ID artefak                  : LAB-P08-CLS
Judul                       : Class Diagram Desain Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus
Pertemuan                   : 08
Sumber kebutuhan            : Tabel 7.2 dan Tabel 7.3 Jobsheet Pertemuan 7, Sequence Diagram Pertemuan 7 (P07_2406041_LAB_sequence_v01), Tabel Skenario Pertemuan 5 (Tabel 5.1 langkah 6 dan Tabel 5.7), serta State Machine Pertemuan 10
Tabel skenario sumber       : LAB-UC01 s.d. LAB-UC04, LAB-UC06, LAB-UC08 s.d. LAB-UC12 (Tabel 5.1 langkah 6 dan Tabel 5.7), serta katalog class Tabel 7.2 dan Tabel 7.3 Pertemuan 7
Unsur class digunakan       : Package (LabAlat), tiga class domain (Peralatan, Peminjaman, Pengembalian) dengan kompartemen lengkap, visibility (- private untuk atribut, + public untuk method), tipe data gaya Java (boolean, String, Date, void), dua enumeration (StatusPeminjaman, KondisiPeralatan), satu baris responsibility per class, Association (Peminjaman ke Peralatan, multiplisitas 1 di ujung Peralatan dan 0..* di ujung Peminjaman), dan Composition (Peminjaman ke Pengembalian, multiplisitas 1 di ujung Peminjaman dan 0..1 di ujung Pengembalian)
Unsur proses baru           : Penambahan atribut desain nomorPengajuan: String pada class Peminjaman dari Tabel 5.1 langkah 6; tidak ada class, method, aggregation, maupun generalization baru (generalization aktor dan use case Pertemuan 4 tidak disalin ke class)
Jenis/status                : Class Diagram Desain / Tugas Praktikum (1 berkas final .drawio dan .png pada 04_model_analisis/P08/LAB dengan nama P08_2406041_LAB_class_v01, disusun bertahap dari Tahap 1 sampai Tahap 3)
Kakas                       : draw.io
Pembuat                     : Muhammad Ramzy Sunda Permana - 2406041
Versi dan tanggal           : v01 / 04-12-2026
Asumsi                      : Hak akses sesuai; tidak ada contoh aggregation dan generalization class pada kasus LAB; Bukti Pengajuan dan Laporan Peminjaman ditolak sebagai class; dokumen pertemuan sebelumnya tidak diubah
Pemeriksaan                 : Berhasil diperiksa sesuai checklist penilaian Bagian C.4 (visibility atribut - dan method + konsisten, method selaras dengan pesan sequence diagram P07, empat nilai status Peminjaman dan tiga nilai kondisi Peralatan lengkap, alasan relasi composition dan multiplisitas tertulis jelas, serta catatan revisi mandiri tercatat pada logbook)
Riwayat revisi              : v01 (04-12-2026) - Penyusunan bertahap class diagram desain LAB (Tahap 1 s.d. Tahap 3/Final), pengecekan dengan berkas pembanding serta checklist Bagian C.4, dan pencatatan alasan multiplisitas serta revisi mandiri pada logbook

------------------------------------------------------------------------

2. METADATA TUGAS PRAKTIK (SIA)

ID artefak                  : SIA-P08-CLS
Judul                       : Class Diagram Desain Sistem Informasi Akademik (Input Nilai Mata Kuliah sampai Lihat KHS dan Kelola Data Mahasiswa)
Pertemuan                   : 08
Sumber kebutuhan            : Dokumen Skenario P05_2406041_SIA_skenario_v01.md, Sequence Diagram SIA Pertemuan 7 (P07_2406041_SIA_sequence_v01), dan State Machine Pertemuan 10
Tabel skenario sumber       : Tabel Skenario SIA-UC08 (Input Nilai Mata Kuliah), SIA-UC09 (Lihat KHS), dan SIA-UC10 s.d. SIA-UC13 (Kelola Data Mahasiswa) pada Pertemuan 5
Unsur class digunakan       : Package (Akademik), dua class domain wajib (Mahasiswa dan Nilai Mata Kuliah) dengan kompartemen lengkap, visibility (- private untuk atribut data mahasiswa, nilai: int, dan statusPublikasi: StatusPublikasi; + public untuk method tambah(), ubah(), hapus(), inputNilai(nilai: int): void, dan publikasikan(): void), enumeration StatusPublikasi (Belum Terpublikasi, Terpublikasi), satu baris responsibility per class, dan Association (Nilai Mata Kuliah ke Mahasiswa dengan label nilai milik mahasiswa, multiplisitas 1 di ujung Mahasiswa dan 0..* di ujung Nilai Mata Kuliah)
Unsur proses baru           : Tidak ada (seluruh atribut dan method tertelusur ke skenario Pertemuan 5, sequence diagram Pertemuan 7, dan state machine Pertemuan 10; KHS tidak digambar sebagai kotak class karena merupakan keluaran hasil baca, dan Kalender Akademik tetap ditandai sebagai keputusan terbuka)
Jenis/status                : Class Diagram Desain / Tugas Praktikum (1 berkas utuh .drawio dan .png pada 04_model_analisis/P08/SIA dengan nama P08_2406041_SIA_class_v01)
Kakas                       : draw.io
Pembuat                     : Muhammad Ramzy Sunda Permana - 2406041
Versi dan tanggal           : v01 / 04-12-2026
Asumsi                      : Hak akses sesuai; batas rentang angka nilai tidak ditetapkan spesifik dalam dokumen; KHS hanya menampilkan data hasil baca dari Mahasiswa dan Nilai Mata Kuliah yang berstatus Terpublikasi
Pemeriksaan                 : Berhasil diperiksa sesuai checklist penilaian Bagian C.4 (package Akademik dan dua class wajib lengkap, visibility - dan + sesuai, method inputNilai() dan publikasikan() cocok dengan sequence diagram P07, KHS tidak dijadikan kotak class, alasan multiplisitas dan catatan keputusan terbuka tercantum, serta hasil pemeriksaan dicatat pada logbook)
Riwayat revisi              : v01 (04-12-2026) - Pembuatan awal class diagram desain utuh Sistem Informasi Akademik beserta alasan tertulis multiplisitas, catatan keputusan terbuka, dan pencatatan pemeriksaan checklist pada logbook