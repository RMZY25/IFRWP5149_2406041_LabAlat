1. METADATA STUDI KASUS TERBIMBING (LAB)

ID artefak                  : LAB-P07-SEQ
Judul                       : Sequence Diagram Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus (LAB-UC03, LAB-UC11, dan LAB-UC06)
Pertemuan                   : 07
Sumber kebutuhan            : Tabel Skenario Jobsheet Pertemuan 5 (P05_2406041_LAB_skenario_v01.md) dan Kandidat Class LAB Pertemuan 7 (P07_2406041_LAB_class_v01.drawio)
Tabel skenario sumber       : LAB-UC03 beserta include LAB-UC04 dan extend LAB-UC05 (Tabel 5.1), LAB-UC11 beserta include LAB-UC12 (Tabel 5.12 dan 5.13), dan LAB-UC06 (Tabel 5.10), serta penjabaran pesan collaboration LAB-CO01 dan LAB-CO02
Unsur sequence digunakan    : Aktor (Peminjam, Petugas Laboratorium), Lifeline dan nama objek (:Sistem Peminjaman, :Peminjaman, :Peralatan, :Pengembalian), Activation bar, Pesan sinkron, Pesan balasan, Pesan ke diri sendiri, Fragmen ref, Fragmen alt (dengan guard), dan Fragmen opt (dengan condition dan extension point)
Unsur proses baru           : Tidak ada (seluruh pesan dan method tertelusur ke skenario Pertemuan 5 dan kandidat class Pertemuan 7: periksaKetersediaan(), ajukan(), periksaKondisi(), catatPengembalian(), dan prosesKeputusan())
Jenis/status                : Sequence Diagram / Tugas Praktikum (3 berkas .drawio dan .png pada 04_model_analisis/P07/LAB, yaitu peminjaman, pengembalian, dan keputusan)
Kakas                       : draw.io
Pembuat                     : Muhammad Ramzy Sunda Permana - 2406041
Versi dan tanggal           : v01 / 27-11-2026
Asumsi                      : Hak akses sesuai; autentikasi di luar latihan; diagram use case P04, skenario P05, activity diagram P06, dan kandidat class P07 tidak diubah
Pemeriksaan                 : Berhasil diperiksa sesuai checklist penilaian Bagian C.4 (3 diagram LAB lengkap, urutan pesan selaras langkah skenario, seluruh method cocok dengan kompartemen kandidat class, fragmen ref/alt/opt sesuai aturan OMG UML 2.5.1, serta tugas mandiri LAB-UC06 telah dicocokkan dengan berkas pembanding dan dicatat pada logbook perbaikan)
Riwayat revisi              : v01 (27-11-2026) - Pembuatan awal 3 sequence diagram untuk studi kasus LAB (termasuk pengerjaan mandiri Sequence Keputusan LAB-UC06 sebelum pengecekan berkas pembanding serta pencatatan logbook perbaikan)

------------------------------------------------------------------------

2. METADATA TUGAS PRAKTIK (SIA)

ID artefak                  : SIA-P07-SEQ
Judul                       : Sequence Diagram Input Nilai Mata Kuliah sampai Lihat KHS (Sistem Informasi Akademik)
Pertemuan                   : 07
Sumber kebutuhan            : Dokumen Skenario P05_2406041_SIA_skenario_v01.md, Activity Diagram SIA Pertemuan 6, dan Kandidat Class SIA Pertemuan 7 (P07_2406041_SIA_class_v01.drawio)
Tabel skenario sumber       : Tabel Skenario SIA-UC08 (Input Nilai Mata Kuliah) dan SIA-UC09 (Lihat KHS) pada Pertemuan 5 (Tabel 5.14), disambung alur pengesahan dan publikasi dari Activity SIA Pertemuan 6, serta penjabaran collaboration SIA-CO01 dan SIA-CO02
Unsur sequence digunakan    : Aktor (Dosen, Admin Akademik, Mahasiswa), Lifeline dan nama objek (:Sistem Hasil Studi, :Nilai Mata Kuliah), Activation bar, Pesan sinkron, Pesan balasan, dan Fragmen alt (dengan guard)
Unsur proses baru           : Tidak ada (seluruh interaksi objek dan method inputNilai() serta publikasikan() tertelusur ke skenario SIA-UC08, SIA-UC09, activity SIA P06, dan kandidat class SIA P07; KHS ditampilkan sebagai pesan hasil baca dan bukan sebagai lifeline)
Jenis/status                : Sequence Diagram / Tugas Praktikum (1 berkas utuh .drawio dan .png pada 04_model_analisis/P07/SIA)
Kakas                       : draw.io
Pembuat                     : Muhammad Ramzy Sunda Permana - 2406041
Versi dan tanggal           : v01 / 27-11-2026
Asumsi                      : Hak akses sesuai; autentikasi di luar latihan; nilai hanya diinput dosen pengampu dengan status awal belum terpublikasi, dipublikasikan setelah pengesahan Admin Akademik, dan KHS hanya menampilkan semester yang telah dipublikasikan
Pemeriksaan                 : Berhasil diperiksa sesuai checklist penilaian Bagian C.4 (lifeline peserta wajib lengkap tanpa menjadikan KHS sebagai lifeline, method sesuai kandidat class SIA, fragmen alt untuk rentang nilai di luar batas sah dan semester belum dipublikasikan telah terpasang, serta hasil pemeriksaan dicatat pada logbook)
Riwayat revisi              : v01 (27-11-2026) - Pembuatan awal sequence diagram utuh Input Nilai Mata Kuliah sampai Lihat KHS untuk tugas praktik SIA