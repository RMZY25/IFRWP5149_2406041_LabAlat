LAPORAN REVIEW DAN LAPORAN SINGKAT PRAKTIKUM PERTEMUAN 7
Sequence Diagram: Interaksi Objek Berdasarkan Skenario dan Kandidat Class

Mata Kuliah : Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
NIM : 2406041
Nama : Muhammad Ramzy Sunda Permana
Status Artefak : SEQUENCE DIAGRAM

------------------------------------------------------------------------

A. Tujuan Praktikum
Praktikum pertemuan ketujuh ini bertujuan agar mahasiswa mampu menentukan aktor, objek, dan lifeline sequence diagram dari tabel skenario Pertemuan 5 dan kandidat class Pertemuan 7 dengan penamaan objek yang identik dengan nama class, menyusun pesan secara kronologis dari atas ke bawah mengikuti langkah pada tabel skenario, memetakan relasi include menjadi fragmen ref, cabang Skenario Alternative menjadi fragmen alt, dan relasi extend menjadi fragmen opt, menggambarkan activation bar serta pesan balasan pada titik pengembalian hasil yang tepat, memvalidasi konsistensi setiap method yang dipanggil terhadap kompartemen method kandidat class tujuan, serta mencatat perbandingan pengerjaan mandiri pada logbook perbaikan.

B. Dasar Teori
Sequence diagram adalah diagram interaksi UML yang memodelkan urutan pengiriman pesan antar peserta (aktor dan objek) dari atas ke bawah untuk satu use case tertentu. Masukan utama penyusunan sequence diagram pada pertemuan ini adalah tabel skenario Pertemuan 5 sebagai sumber alur dan kandidat class Pertemuan 7 sebagai sumber objek serta method, dengan aturan pemetaan dan simbol OMG UML 2.5.1 sebagai berikut:
1. Lifeline dan Nama Objek: Merepresentasikan peserta interaksi beserta garis waktu vertikal putus-putus selama use case berjalan. Objek ditulis menggunakan format `:NamaClass` (objek anonim) sesuai nama kandidat class, sedangkan aktor ditulis tanpa titik dua. Dokumen keluaran seperti bukti pengajuan, KHS, dan laporan tidak digambar sebagai lifeline melainkan sebagai pesan hasil.
2. Activation Bar: Persegi panjang tipis yang menempel pada lifeline untuk menandai rentang waktu aktif suatu peserta sejak menerima panggilan pesan hingga mengirimkan pesan balasan.
3. Pesan Sinkron, Balasan, dan Ke Diri Sendiri: Pesan sinkron digambar menggunakan garis mendatar utuh berpanah penuh untuk panggilan method atau aksi; pesan balasan digambar menggunakan garis putus-putus berpanah terbuka pada saat hasil tersedia; sedangkan pesan ke diri sendiri (self-message) memodelkan pekerjaan internal satu objek tanpa melibatkan objek lain.
4. Combined Fragment (ref, alt, dan opt): Fragmen `ref` merujuk pada sequence use case lain yang disertakan pada relasi include tanpa menyalin langkahnya; fragmen `alt` memodelkan percabangan Skenario Alternative dengan dua operand berlabel guard saling lepas; sedangkan fragmen `opt` memodelkan blok pesan bersyarat pada relasi extend lengkap dengan condition dan extension point.
5. Konsistensi Method Class: Setiap pemanggilan method pada label pesan wajib terdaftar pada kompartemen method milik class tujuannya.

C. Hasil Praktikum
Seluruh artefak Pertemuan 7 disusun di dalam direktori `04_model_analisis/P07` pada folder induk `IFRWP5149_2406041_LabAlat` tanpa mengubah berkas pertemuan sebelumnya maupun berkas class perangkat pendamping, menggunakan kakas draw.io / diagrams.net:

1. Studi Kasus Terbimbing - Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus (Kode: LAB):
   Menyusun tiga berkas sequence diagram (`.drawio` dan `.png`) pada `04_model_analisis/P07/LAB` yang diturunkan dari tabel skenario Pertemuan 5 dan kandidat class Pertemuan 7:
- `P07_2406041_LAB_sequence_peminjaman_v01` (dari LAB-UC03, dikerjakan bertahap melalui Tahap 1 s.d. Tahap 3 dengan peserta Peminjam, `:Sistem Peminjaman`, `:Peminjaman`, dan `:Peralatan`. Memuat fragmen `ref` Periksa Ketersediaan LAB-UC04, fragmen `alt` ketersediaan peralatan dan kelengkapan isian, pesan ke diri sendiri pemeriksaan isian, pemanggilan `ajukan()` dengan status Menunggu Keputusan, pesan balasan nomor pengajuan, serta fragmen `opt` extend LAB-UC05 Cetak Bukti Pengajuan).
- `P07_2406041_LAB_sequence_pengembalian_v01` (dari LAB-UC11 dan LAB-UC12, melibatkan aktor Petugas Laboratorium serta objek `:Sistem Peminjaman`, `:Pengembalian`, `:Peminjaman`, dan `:Peralatan`. Memuat fragmen `ref` Periksa Kondisi Peralatan yang memanggil `periksaKondisi()`, fragmen `alt` status peminjaman bukan Dipinjam, fragmen `alt` kondisi Rusak Ringan atau Rusak Berat tanpa denda, serta pemanggilan `catatPengembalian()` dan pembaruan status peminjaman menjadi Selesai).
- `P07_2406041_LAB_sequence_keputusan_v01` (dari LAB-UC06 yang dikerjakan secara mandiri terlebih dahulu sebelum dibandingkan dengan lampiran, melibatkan Petugas Laboratorium, `:Sistem Peminjaman`, dan `:Peminjaman`. Memuat fragmen `alt` apabila pengajuan tidak ditemukan atau status sudah berubah, serta fragmen `alt` keputusan dengan operand `[petugas menyetujui]` yang memanggil `prosesKeputusan()` menjadi Disetujui dan `[petugas menolak]` menjadi Ditolak, disertai catatan logbook perbaikan).

2. Tugas Praktik - Sistem Informasi Akademik, Sequence Input Nilai sampai Lihat KHS (Kode: SIA):
   Menyusun satu sequence diagram utuh pada `04_model_analisis/P07/SIA` bernama `P07_2406041_SIA_sequence_v01.drawio` dan `.png` yang memadukan alur skenario SIA-UC08 Input Nilai Mata Kuliah, alur pengesahan dan publikasi dari Pertemuan 6, hingga SIA-UC09 Lihat KHS. Diagram melibatkan lima peserta (Dosen, Admin Akademik, Mahasiswa, `:Sistem Hasil Studi`, dan `:Nilai Mata Kuliah`), memuat pemanggilan `inputNilai()` dengan status belum terpublikasi, pengesahan oleh Admin Akademik diikuti `publikasikan()`, pengiriman pemberitahuan hasil studi, penampilan KHS beserta IPS, serta dua fragmen `alt` untuk nilai di luar rentang yang sah dan semester yang nilainya belum dipublikasikan.

D. Analisis
Berdasarkan pemeriksaan keterlacakan terhadap tabel skenario Pertemuan 5, kandidat class Pertemuan 7, dan checklist penilaian, penyusunan sequence diagram secara bertahap (dimulai dari alur normal, penambahan fragmen `ref` dan `alt`, hingga penambahan pesan balasan dan `opt`) terbukti menjaga urutan vertikal pesan agar tetap sejalan dengan kronologi sebab-akibat. Pemisahan antara objek antarmuka (`:Sistem Peminjaman` dan `:Sistem Hasil Studi`) dengan objek domain kandidat class juga memastikan setiap tanggung jawab method seperti `periksaKetersediaan()`, `ajukan()`, `catatPengembalian()`, `inputNilai()`, dan `publikasikan()` terpetakan akurat tanpa menjadikan dokumen keluaran (bukti pengajuan atau KHS) sebagai lifeline.

Selain itu, penggunaan fragmen `ref` untuk relasi include (`LAB-UC04` dan `LAB-UC12`) menjaga diagram induk tetap ringkas tanpa pengulangan pesan detail. Pada pengerjaan tugas mandiri Sequence Proses Keputusan Peminjaman (`LAB-UC06`), hasil pemeriksaan terhadap berkas pembanding menunjukkan bahwa struktur lifeline, urutan pesan, dan dua blok fragmen `alt` telah sesuai dengan skenario LAB-UC06, dengan penyempurnaan pada rentang activation bar pesan balasan serta penulisan eksplisit status Menunggu Keputusan, Disetujui, dan Ditolak agar selaras dengan berkas pembanding dan tercatat pada logbook perbaikan. Seluruh berkas sumber `.drawio` juga telah diuji buka ulang dan dipastikan sinkron dengan berkas ekspor `.png`.

E. Kesimpulan
Praktikum Pertemuan 7 berhasil menjabarkan alur interaksi objek dari tabel skenario dan kandidat class ke dalam tiga sequence diagram studi kasus laboratorium dan satu sequence diagram layanan hasil studi akademik. Penerapan lifeline objek tervalidasi, pesan sinkron-balasan yang proporsional, serta combined fragment `ref`, `alt`, dan `opt` secara konsisten menghasilkan model perilaku interaksi yang dapat ditelusuri ke skenario sumber maupun method pada class domain.
