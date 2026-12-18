LAPORAN REVIEW DAN LAPORAN SINGKAT PRAKTIKUM PERTEMUAN 10
Deployment Diagram: Dari Komponen ke Lingkungan Implementasi

Mata Kuliah : Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
NIM : 2406041
Nama : Muhammad Ramzy Sunda Permana
Status Artefak : DEPLOYMENT DIAGRAM

------------------------------------------------------------------------

A. Tujuan Praktikum
Praktikum pertemuan kesepuluh ini bertujuan agar mahasiswa mampu menentukan node dan execution environment studi kasus LAB dari peran pemakai dan penyedia interface pada component diagram Pertemuan 9 tanpa mengarang infrastruktur yang tidak ditetapkan dokumen, menentukan artifact yang memanifestasikan setiap komponen Pertemuan 9 secara satu berbanding satu dengan nama artifact tanpa ekstensi berkas karangan, menempatkan setiap artifact pada node dengan deployment relation beralasan tertulis serta membedakan penempatan yang tertelusur ke dokumen dari contoh keputusan desain, menggambar communication path antar node mengikuti arah dependensi komponen Pertemuan 9 dengan label generik tanpa nama protokol karangan, menjelaskan mengapa node dan artifact basis data bersifat opsional (contoh keputusan desain), serta merancang deployment diagram SIA dari komponen Pertemuan 9 tugas sendiri diikuti revisi mandiri diagram LAB berdasarkan checklist penilaian dan pencatatan perubahan pada logbook.

B. Dasar Teori
Deployment diagram adalah diagram struktur statis UML yang memodelkan lingkungan implementasi sistem, yaitu tempat komponen Pertemuan 9 dijalankan, bentuk artifact yang mewujudkannya, serta jalur komunikasi antar node. Penyusunan diagram ini merujuk pada component diagram Pertemuan 9 dan class diagram Pertemuan 8 berdasarkan aturan notasi OMG UML 2.5.1 sebagai berikut:
1. Node, Device, dan Execution Environment: Node digambar sebagai kubus tiga dimensi yang merepresentasikan sumber daya komputasi tempat artifact dijalankan; device adalah node perangkat keras berstereotype `<<device>>` (seperti perangkat pemakai); sedangkan execution environment berstereotype `<<executionEnvironment>>` adalah lingkungan perangkat lunak di dalam node yang menjalankan artifact tanpa nama produk karangan.
2. Artifact (`<<artifact>>`): Kotak berlipat berstereotype `<<artifact>>` yang merepresentasikan berkas hasil implementasi untuk ditempatkan pada node, dengan nama tanpa ekstensi berkas karangan.
3. Manifestation (`<<manifest>>`): Garis panah putus-putus berlabel `<<manifest>>` dari artifact menuju komponen Pertemuan 9 yang diwujudkannya.
4. Deployment Relation (`<<deploy>>`): Garis panah putus-putus berlabel `<<deploy>>` dari artifact ke batas node penampungnya yang menyatakan penempatan secara eksplisit.
5. Communication Path: Garis penghubung antar node yang mengikuti arah dependensi komponen Pertemuan 9 dengan label generik (misalnya *jalur komunikasi*) tanpa nama protokol karangan.
6. Batasan Elemen Non-Artifact: Dokumen keluaran seperti Bukti Pengajuan, Laporan Peminjaman, dan KHS tidak digambar sebagai artifact karena merupakan hasil baca atau cetak.

C. Hasil Praktikum
Seluruh artefak Pertemuan 10 disusun di dalam direktori `04_model_analisis/P10` pada folder induk `IFRWP5149_2406041_LabAlat` tanpa mengubah maupun menimpa berkas pertemuan sebelumnya, menggunakan kakas draw.io / diagrams.net:

1. Studi Kasus Terbimbing - Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus (Kode: LAB):
   Menyusun satu berkas deployment diagram final (`P10_2406041_LAB_deployment_v01.drawio` dan `.png`) pada `04_model_analisis/P10/LAB` melalui tiga tahapan pengerjaan:
- Tahap 1 (Node dan Execution Environment): Menggambar tiga kubus node berjajar dari kiri ke kanan, yaitu `Perangkat Pengguna` (`<<device>>`), `Server Aplikasi`, dan `Server Basis Data` (ditandai sebagai contoh keputusan desain), serta menambahkan kotak `<<executionEnvironment>>` bernama `Lingkungan Eksekusi Aplikasi` di dalam `Server Aplikasi`.
- Tahap 2 (Artifact dan Manifestation): Menempatkan artifact `Antarmuka Peminjaman` di dalam `Perangkat Pengguna`, artifact `Layanan Peminjaman` dan `Layanan Peralatan` di dalam `Lingkungan Eksekusi Aplikasi`, serta artifact `Basis Data LabAlat` (contoh keputusan desain) di dalam `Server Basis Data`. Tiga artifact pertama masing-masing dihubungkan dengan panah `<<manifest>>` ke komponen Pertemuan 9 di bawahnya (`Antarmuka Peminjaman`, `Pengelola Peminjaman`, dan `Pengelola Peralatan`).
- Tahap 3 (Deployment Relation dan Communication Path): Menambahkan panah `<<deploy>>` dari setiap artifact ke batas node penampungnya, menggambar garis *jalur komunikasi* dari `Perangkat Pengguna` ke `Server Aplikasi` serta dari `Server Aplikasi` ke `Server Basis Data`, lalu melakukan revisi mandiri berdasarkan checklist penilaian dan berkas pembanding.

2. Tugas Praktik - Sistem Informasi Akademik, Deployment Diagram SIA (Kode: SIA):
   Menyusun satu berkas deployment diagram pada `04_model_analisis/P10/SIA` bernama `P10_2406041_SIA_deployment_v01.drawio` dan `.png` yang diturunkan dari component diagram SIA Pertemuan 9. Diagram memuat node perangkat pemakai dan node penyedia layanan (beserta execution environment di dalamnya), artifact untuk setiap komponen Pertemuan 9 tanpa ekstensi berkas karangan yang dihubungkan melalui `<<manifest>>` ke komponennya, deployment relation `<<deploy>>` ke batas node penampung, serta communication path berlabel generik mengikuti arah dependensi komponen. Diagram juga dilengkapi catatan tertulis bahwa KHS bukan artifact dan Kalender Akademik tetap menjadi keputusan terbuka.

D. Analisis
Berdasarkan pemeriksaan keterlacakan terhadap component diagram Pertemuan 9, class diagram Pertemuan 8, dan checklist penilaian, pemetaan node dari kiri ke kanan terbukti selaras dengan arah dependensi komponen: perangkat pemakai berada di sisi kiri, server penyedia layanan di tengah, dan node basis data opsional di sisi kanan. Penempatan artifact `Antarmuka Peminjaman` pada `Perangkat Pengguna` serta artifact `Layanan Peminjaman` dan `Layanan Peralatan` di dalam `Lingkungan Eksekusi Aplikasi` pada `Server Aplikasi` menegaskan pemisahan peran antara pemakai dan penyedia layanan tanpa mengarang nama server, format ekstensi berkas, maupun protokol jaringan.

Selain itu, penandaan `Server Basis Data` dan artifact `Basis Data LabAlat` sebagai contoh keputusan desain sangat penting karena dokumen kebutuhan tidak menetapkan penyimpanan persisten secara eksplisit, sehingga artifact tersebut tidak memanifestasikan komponen Pertemuan 9 mana pun. Pada tahap verifikasi akhir, seluruh dokumen keluaran (Bukti Pengajuan, Laporan Peminjaman, dan KHS) serta Kalender Akademik tidak dimodelkan sebagai artifact atau node, seluruh alasan penempatan dan keputusan desain telah dicatat pada logbook praktikum, dan berkas sumber `.drawio` telah dipastikan sinkron dengan hasil ekspor `.png`.

E. Kesimpulan
Praktikum Pertemuan 10 berhasil memetakan arsitektur komponen perangkat lunak ke dalam lingkungan implementasi berupa satu deployment diagram studi kasus laboratorium dan satu deployment diagram sistem informasi akademik. Penerapan node, execution environment, artifact dengan manifestation satu berbanding satu, deployment relation, serta communication path berlabel generik menghasilkan model implementasi yang konsisten, dapat ditelusuri ke artefak Pertemuan 9, dan terdokumentasi dengan alasan keputusan desain yang jelas.