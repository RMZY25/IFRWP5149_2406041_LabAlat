1. METADATA STUDI KASUS TERBIMBING (LAB)

ID artefak                  : LAB-P09-CMP
Judul                       : Component Diagram Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus
Pertemuan                   : 09
Sumber kebutuhan            : Class Diagram dan Package LabAlat Pertemuan 8 (P08_2406041_LAB_class_v01), Sequence Diagram Pertemuan 7 (P07_2406041_LAB_sequence_v01), serta Tabel Skenario Pertemuan 5
Tabel skenario sumber       : LAB-UC01 s.d. LAB-UC04, LAB-UC06, LAB-UC08 s.d. LAB-UC12 (Tabel Skenario Pertemuan 5), serta pemetaan komponen Tabel 9.1 Jobsheet Pertemuan 9
Unsur komponen digunakan    : Tiga komponen dengan stereotype component, nama komponen, dan ikon komponen (Antarmuka Peminjaman, Pengelola Peminjaman, Pengelola Peralatan), dua provided interface berbentuk bola (Layanan Peminjaman dengan operasi ajukan(), prosesKeputusan(), catatPengembalian(); serta Layanan Peralatan dengan operasi tambah(), ubah(), hapus(), periksaKetersediaan(), periksaKondisi()), dua required interface berbentuk soket dengan nama pasangan sama persis, satu port pada batas kiri Pengelola Peminjaman untuk Layanan Peminjaman, dua assembly connector penghubung soket ke bola, serta dua dependency putus-putus berlabel dependency (Antarmuka Peminjaman ke Pengelola Peminjaman dan Pengelola Peminjaman ke Pengelola Peralatan)
Unsur proses baru           : Tidak ada (seluruh komponen diturunkan dari package LabAlat dan class diagram Pertemuan 8 serta objek antarmuka :Sistem Peminjaman Pertemuan 7; tidak ada operasi/fungsi baru yang dikarang; artifact, manifestation, dan delegation connector tidak digambar pada diagram final)
Jenis/status                : Component Diagram Desain / Tugas Praktikum (1 berkas final .drawio dan .png pada 04_model_analisis/P09/LAB dengan nama P09_2406041_LAB_component_v01, disusun bertahap dari Tahap 1 sampai Tahap 3)
Kakas                       : draw.io
Pembuat                     : Muhammad Ramzy Sunda Permana - 2406041
Versi dan tanggal           : v01 / 11-12-2026
Asumsi                      : Hak akses sesuai; Bukti Pengajuan dan Laporan Peminjaman bukan bagian perangkat lunak penyedia interface sehingga tidak digambar sebagai komponen; dokumen pertemuan sebelumnya tidak diubah dan tidak ditimpa
Pemeriksaan                 : Berhasil diperiksa sesuai checklist penilaian Bagian C.4 (setiap komponen tertelusur dengan stereotype component dan ikon, operasi interface sama persis dengan method class P08, pasangan bola provided dan soket required interface serta assembly connector tepat, port tergambar pada Pengelola Peminjaman, arah panah dependency dari pemakai ke penyedia beserta alasan tertulis, serta catatan revisi mandiri tercatat pada logbook)
Riwayat revisi              : v01 (11-12-2026) - Penyusunan bertahap component diagram LAB (Tahap 1 s.d. Tahap 3/Final), pengecekan dengan berkas pembanding serta checklist Bagian C.4, dan pencatatan alasan pengelompokan komponen, nama interface, arah dependensi, serta revisi mandiri pada logbook

------------------------------------------------------------------------

2. METADATA TUGAS PRAKTIK (SIA)

ID artefak                  : SIA-P09-CMP
Judul                       : Component Diagram Sistem Informasi Akademik (Input Nilai Mata Kuliah sampai Lihat KHS dan Kelola Data Mahasiswa)
Pertemuan                   : 09
Sumber kebutuhan            : Class Diagram dan Package Akademik Pertemuan 8 (P08_2406041_SIA_class_v01), Sequence Diagram SIA Pertemuan 7 (P07_2406041_SIA_sequence_v01), serta Dokumen Skenario Pertemuan 5 (P05_2406041_SIA_skenario_v01.md)
Tabel skenario sumber       : Tabel Skenario SIA-UC08 (Input Nilai Mata Kuliah), SIA-UC09 (Lihat KHS), dan SIA-UC10 s.d. SIA-UC13 (Kelola Data Mahasiswa) pada Pertemuan 5, serta Tabel 9.2 Cakupan Tugas SIA Pertemuan 9
Unsur komponen digunakan    : Komponen dengan stereotype component, nama komponen, dan ikon komponen meliputi komponen antarmuka (dari objek :Sistem Hasil Studi) dan komponen pengelola dalam package Akademik (Pengelola Nilai untuk class Nilai Mata Kuliah dan Pengelola Mahasiswa untuk class Mahasiswa), pasangan provided interface (bola) dan required interface (soket) dengan operasi sama persis seperti method Pertemuan 8 (inputNilai(nilai: int) dan publikasikan() pada Nilai Mata Kuliah; serta tambah(), ubah(), dan hapus() pada Mahasiswa), port pada batas komponen penyedia utama, assembly connector penghubung setiap soket ke bola pasangannya, serta panah putus-putus berlabel dependency dari komponen pemakai ke komponen penyedia
Unsur proses baru           : Tidak ada (seluruh operasi interface tertelusur ke method class Pertemuan 8 tanpa fungsi atau rincian atribut baru; KHS tidak digambar sebagai komponen karena merupakan dokumen keluaran hasil baca; Kalender Akademik tetap ditandai sebagai keputusan terbuka dan tidak digambar sebagai komponen; artifact, manifestation, dan delegation connector tidak digambar)
Jenis/status                : Component Diagram Desain / Tugas Praktikum (1 berkas utuh .drawio dan .png pada 04_model_analisis/P09/SIA dengan nama P09_2406041_SIA_component_v01)
Kakas                       : draw.io
Pembuat                     : Muhammad Ramzy Sunda Permana - 2406041
Versi dan tanggal           : v01 / 11-12-2026
Asumsi                      : Hak akses sesuai; KHS hanya merupakan keluaran hasil baca dari data Mahasiswa dan Nilai Mata Kuliah sehingga bukan komponen penyedia interface; Kalender Akademik tetap merupakan keputusan terbuka; dokumen pertemuan sebelumnya tidak diubah
Pemeriksaan                 : Berhasil diperiksa sesuai checklist penilaian Bagian C.4 (seluruh komponen tertelusur ke package Akademik P08 dan objek :Sistem Hasil Studi P07, operasi interface memuat parameter inputNilai(nilai: int) secara persis, assembly connector dan port tergambar tepat, arah dependency dari pemakai ke penyedia beralasan tertulis, KHS dan Kalender Akademik tidak dijadikan komponen, serta alasan desain dicatat pada logbook)
Riwayat revisi              : v01 (11-12-2026) - Pembuatan awal component diagram utuh Sistem Informasi Akademik beserta alasan tertulis pengelompokan komponen, penamaan interface, arah dependensi, catatan KHS dan keputusan terbuka, serta hasil pemeriksaan checklist pada logbook