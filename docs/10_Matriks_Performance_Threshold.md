# 10 — Matriks Performance Threshold (Metrik 4 Quality Gate)

Praktikum Quality Assurance · Aplikasi: **Lernova Web v0.1.0**
Kelompok: `Kelompok 4`
Anggota:

1. Muhammad Adzkia Madani / 23076012
2. Alim Kurniadi / 23076003
3. Muhammad Hariadi / 23076043
4. Zekia Rahmaddiano / 23076056

> Dokumen ini melanjutkan `09_WSTG_Security_Test.md` bagian 5.2 (performance smoke P-01 dan P-02) dan mengisi **metrik 4 "Performance threshold"** pada Quality Gate Matrix (bagian 6). Kolom hasil hanya diisi setelah pengukuran benar-benar dijalankan.

## 1. Tujuan dan Cakupan

Mengukur performa dasar Lernova, membandingkannya dengan ambang batas kelompok, lalu menentukan status metrik 4 (Go / Conditional Go / No-Go).

| Masuk cakupan | Di luar cakupan |
| --- | --- |
| Lighthouse (Performance) pada `/login`, `/tes`, dan `/hasil` | Load test dan stress test (banyak pengguna sekaligus) |
| Waktu respons `GET /api/seed`, `GET /api/test-results`, dan `POST /api/test-results` | Pengukuran pada mode produksi (`npm run build` gagal, DEF-07) |
| Mode `npm run dev` di `localhost:3000` | Pengukuran di server hosting (Firebase Hosting) |
| | Halaman guru dan admin |

Aturan pengujian sama dengan P04 dan dokumen 09: hanya project Firebase uji milik kelompok, data dummy, tanpa akses database atau Firebase Console, dan API key serta token disensor pada screenshot.

## 2. Requirement yang Diuji (usulan untuk P03)

P03 belum memiliki requirement performa, sehingga P-01 dan P-02 tidak dapat ditelusuri di RTM. Diusulkan requirement non-fungsional berikut:

| ID | Isi |
| --- | --- |
| **REQ-11** (usulan) | Halaman utama siswa (`/login`, `/tes`, `/hasil`) dimuat dengan cepat dan stabil, dan API yang dipakai alur tes merespons tanpa jeda yang mengganggu. |
| **AC-11** (usulan) | Pada pengukuran Lighthouse Desktop, tiap halaman utama memiliki skor ≥ 90, LCP ≤ 2,5 s, CLS ≤ 0,1, TBT ≤ 200 ms. Waktu respons terlama dari 3 percobaan tiap endpoint ≤ 500 ms. |
| **R-12** (usulan) | Halaman atau API lambat sehingga siswa meninggalkan tes atau mengira tes gagal terkirim. |

## 3. Ambang Batas (Threshold)

Ambang Go diambil dari `09_WSTG_Security_Test.md` bagian 6, metrik 4.

| Metrik | Go | Conditional Go | No-Go | Sumber ambang |
| --- | --- | --- | --- | --- |
| Skor Lighthouse Performance | ≥ 90 | 50–89 | < 50 | Kategori skor Lighthouse |
| LCP | ≤ 2,5 s | 2,5–4,0 s | > 4,0 s | Batas "good" dan "poor" Core Web Vitals Google |
| CLS | ≤ 0,1 | 0,1–0,25 | > 0,25 | Batas "good" dan "poor" Core Web Vitals Google |
| TBT | ≤ 200 ms | 200–600 ms | > 600 ms | Batas Lighthouse |
| Waktu respons API (terlama) | ≤ 500 ms | 500–2.000 ms | > 2.000 ms | Usulan kelompok |

**Halaman utama** dalam dokumen ini adalah `/login`, `/tes`, dan `/hasil`.

| Status metrik 4 | Aturan |
| --- | --- |
| **Go** | Semua angka pada semua halaman dan endpoint berada di kolom Go |
| **Conditional Go** | Tidak ada angka di kolom No-Go, tetapi minimal satu angka berada di kolom Conditional Go, dan rencana perbaikan ditulis |
| **No-Go** | Minimal satu angka berada di kolom No-Go, atau salah satu halaman utama gagal dimuat |

> Catatan: dokumen 09 hanya mendefinisikan Conditional Go untuk skor 50–89 dan No-Go untuk skor < 50. Kolom Conditional Go dan No-Go untuk LCP, CLS, TBT, dan API ditambahkan agar setiap kemungkinan hasil punya status. Perlu disepakati kelompok dan disamakan ke dokumen 09.

## 4. Cara Menghitung

| Pengukuran | Diulang | Nilai yang dipakai | Alasan |
| --- | --- | --- | --- |
| Lighthouse | 3 kali per halaman | **Median per metrik** (skor, LCP, CLS, TBT dihitung terpisah) | Hasil Lighthouse naik-turun antar percobaan. Median mengurangi pengaruh satu percobaan yang kebetulan lambat atau cepat. |
| Waktu respons API | 3 kali per endpoint | **Waktu terlama** | Mengikuti dokumen 09. Memakai kasus terburuk agar penilaian tidak terlalu optimis. |

**Pemanasan:** mode dev mengompilasi halaman dan route API saat pertama kali diminta. Karena itu, setiap halaman dan endpoint dibuka **satu kali lebih dulu tanpa dicatat**, baru kemudian 3 percobaan dicatat.

**Percobaan tidak valid:** percobaan Lighthouse dianggap tidak valid bila gambar terakhir pada filmstrip belum menampilkan isi halaman (misalnya masih layar loading), karena yang terukur bukan halaman yang sebenarnya. Percobaan tidak valid tetap dicatat di tabel beserta alasannya, tidak dipakai untuk median, lalu diganti dengan percobaan baru. Percobaan dengan peringatan "The page loaded too slowly to finish within the time limit" tetap valid selama isi halaman tampil di filmstrip, dan peringatannya dicatat.

## 5. Lingkungan Pengukuran

| Item | Isi |
| --- | --- |
| Tanggal pengukuran | 11 Desember 2026, pukul 19.32–20.10 WIB (P-01) |
| Pelaksana | |
| Perangkat (CPU / RAM) | |
| Sistem operasi | Windows |
| Browser dan versi | Chromium 159.0.0.0 (Google Chrome), jendela biasa dengan profil pengguna, **bukan Incognito** |
| Lighthouse | 13.6.0, Emulated Desktop, Initial page load, Single page session |
| Mode aplikasi | `npm run dev`, `http://localhost:3000` |
| Koneksi internet | |
| Pengaturan Lighthouse | Mode Navigation, Device Desktop, kategori Performance saja, Simulated throttling (default), "Clear storage" **tidak** dicentang |
| Akun uji | siswa1 (`siswa@lernova.com`) |
| Kondisi sesi saat /login diukur | Belum login (siswa1 sudah keluar sesi). /tes dan /hasil diukur dalam keadaan login siswa1 |

> Penyimpangan dari langkah: pengukuran dilakukan di jendela Chrome biasa, bukan Incognito, dan pada sebagian percobaan ada tab lain yang terbuka. Keduanya dapat memengaruhi hasil (lihat bagian 12).

## 6. Test Case Performa

| ID | P-01 |
| --- | --- |
| Uji | Lighthouse halaman utama |
| Requirement / Risiko / AC | REQ-11 (usulan) · R-12 (usulan) · AC-11 (usulan) |
| Prioritas | Sedang |
| Precondition | `npm run dev` berjalan. Chrome Incognito. Untuk `/tes` dan `/hasil`, siswa1 sudah login dan punya minimal satu hasil tes. |
| Langkah | Lihat bagian 7, P-01 |
| Data uji | Akun siswa1 |
| Expected (oracle) | Median tiap halaman: skor ≥ 90, LCP ≤ 2,5 s, CLS ≤ 0,1, TBT ≤ 200 ms |
| Actual | Median /login: skor 100, LCP 0,2 s, CLS 0, TBT 0 ms. Median /tes: skor 95, LCP 1,1 s, CLS 0, TBT 0 ms. Median /hasil: skor 98, LCP 0,9 s, CLS 0, TBT 0 ms. Satu percobaan /tes tidak valid (Lighthouse berhenti saat halaman masih di layar loading, soal tampil setelahnya) dan diganti. Satu percobaan /login menyimpang (skor 73, TBT 380 ms). Peringatan "page loaded too slowly" muncul pada /tes dan /hasil. Detail di bagian 8.1. |
| Status | **Pass** |
| Evidence | Lihat bagian 8.4 |

| ID | P-02 |
| --- | --- |
| Uji | Waktu respons API alur tes |
| Requirement / Risiko / AC | REQ-11 (usulan) · R-12 (usulan) · AC-11 (usulan) |
| Prioritas | Sedang |
| Precondition | `npm run dev` berjalan. siswa1 login. UID siswa1 diketahui. |
| Langkah | Lihat bagian 7, P-02 |
| Data uji | UID siswa1; 15 jawaban tes yang valid |
| Expected (oracle) | Waktu terlama dari 3 percobaan tiap endpoint ≤ 500 ms |
| Actual | Waktu terlama dari 3 percobaan: GET /api/seed 374 ms, GET /api/test-results 394 ms, POST /api/test-results 722 ms. POST melampaui ambang 500 ms (kategori Conditional Go, di bawah 2.000 ms). Detail di bagian 8.2 dan 8.3. |
| Status | **Fail** (POST 722 ms > 500 ms) |
| Evidence | PERF-02_seed.png, PERF-02_get-results.png, PERF-02_post-results.png |

## 7. Langkah Pengukuran

### P-01 — Lighthouse

1. Jalankan `npm run dev`. Tutup aplikasi lain yang berat.
2. Buka Chrome **Incognito** (Ctrl+Shift+N) agar ekstensi tidak memengaruhi skor.
3. Buka `http://localhost:3000/login` sekali dan tunggu sampai selesai (pemanasan, tidak dicatat).
4. F12 → tab **Lighthouse**. Klik ikon roda gigi dan **hapus centang "Clear storage"**, agar sesi login tidak terhapus. Pilih Mode **Navigation**, Device **Desktop**, centang **Performance** saja.
5. Klik **Analyze page load**. Catat skor, LCP, CLS, TBT. Ulangi sampai **3 kali**.
6. Login sebagai siswa1 di tab yang sama, buka `/tes` sekali (pemanasan), lalu ulangi langkah 5.
7. Buka `/hasil` sekali (pemanasan), lalu ulangi langkah 5.
8. Hitung median tiap metrik. Screenshot satu laporan per halaman.

### P-02 — Waktu respons API

1. Masih login siswa1. Buka tab baru, F12 → tab **Network**, centang **Disable cache**.
2. **GET /api/seed:** buka `/tes`, tunggu halaman selesai (pemanasan). Tekan F5 tiga kali; setiap kali catat kolom **Time** baris `seed`.
3. **GET /api/test-results:** buka `http://localhost:3000/api/test-results?userId=UID_SISWA1` (UID tanpa tanda `< >`) sekali untuk pemanasan, lalu muat ulang 3 kali dan catat **Time** baris `test-results`.
4. **POST /api/test-results:** kerjakan tes di `/tes` (15 soal) dan klik **Kirim**. Di tab Network, catat **Time** baris `test-results` dengan method POST. Ulangi 3 kali. Setiap pengiriman menambah 1 hasil tes untuk siswa1; catat ini di bagian Keterbatasan.
5. Ambil waktu **terlama** dari 3 percobaan untuk tiap endpoint. Screenshot tab Network yang memperlihatkan kolom Time dan Method.

## 8. Hasil Pengukuran

### 8.1 P-01 — Lighthouse

| Halaman | Percobaan | Jam | Skor | LCP (s) | CLS | TBT (ms) | Keterangan |
| --- | --- | --- | --- | --- | --- | --- | --- |
| /login | 1 | 19.34.27 | 100 | 0,2 | 0 | 0 | Valid |
| /login | 2 | 20.02.30 | 73 | 0,3 | 0 | 380 | Valid, menyimpang. Speed Index 11,3 s; filmstrip hitam sampai frame terakhir. Ada tab lain terbuka |
| /login | 3 | 20.03.27 | 100 | 0,2 | 0 | 0 | Valid |
| **/login** | **Median** | | **100** | **0,2** | **0** | **0** | |
| /tes | 1 | 19.35.08 | 90 | 1,1 | 0 | 0 | Valid |
| /tes | 2 | 19.39.32 | 95 | 1,1 | 0 | 0 | Valid, ada peringatan "page loaded too slowly". Soal tampil di frame terakhir |
| /tes | 3 | 19.42.38 | 100 | 0,2 | 0 | 10 | **Tidak valid**, tidak dipakai. Saat Lighthouse berhenti, halaman masih di layar "Lagi Beresin Lembar Tes...", sehingga yang terukur adalah layar loading. Soal baru tampil beberapa saat kemudian. Ada peringatan "page loaded too slowly" |
| /tes | 4 (pengganti) | 19.50.11 | 99 | 0,9 | 0 | 0 | Valid, ada peringatan. Soal tampil sejak frame ke-6 |
| **/tes** | **Median (1, 2, 4)** | | **95** | **1,1** | **0** | **0** | |
| /hasil | 1 | 19.36.36 | 99 | 0,8 | 0 | 0 | Valid, ada peringatan |
| /hasil | 2 | 20.04.23 | 96 | 1,1 | 0 | 0 | Valid, ada peringatan. Hasil tampil di frame terakhir |
| /hasil | 3 | 20.10.19 | 98 | 0,9 | 0 | 0 | Valid, ada peringatan. Hasil tampil di dua frame terakhir |
| **/hasil** | **Median** | | **98** | **0,9** | **0** | **0** | |

Data tambahan (di luar cakupan): halaman `/` (beranda), 19.32.18, skor 100, LCP 0,4 s, CLS 0, TBT 0 ms.

**Catatan temuan P-01:**

1. **Peringatan batas waktu pada halaman yang memuat data.** Seluruh 6 laporan `/tes` dan `/hasil` yang diperiksa menampilkan peringatan "The page loaded too slowly to finish within the time limit". Laporan `/login` yang diperiksa tidak menampilkannya. Pada filmstrip, `/tes` dan `/hasil` menampilkan layar loading pada sebagian besar frame dan isi halaman baru muncul di akhir. Dugaan: halaman terus membuka koneksi ke Firestore atau ke server dev sehingga Lighthouse tidak pernah melihat halaman dalam keadaan selesai dimuat. Dugaan ini belum diverifikasi.
2. **Soal `/tes` muncul terlambat.** Pada satu dari empat percobaan `/tes`, soal baru tampil setelah Lighthouse berhenti, sejalan dengan peringatan batas waktu pada butir 1. Soal tampil normal sesudahnya, jadi ini bukan kegagalan memuat halaman. Skor 100 pada percobaan itu mengukur layar loading, bukan halaman tes, sehingga percobaan tersebut tidak valid dan tidak dipakai.
3. **Satu percobaan /login menyimpang** (skor 73, TBT 380 ms, Speed Index 11,3 s). Dua percobaan lainnya bernilai 100. Penyimpangan ini kemungkinan dipengaruhi kondisi browser saat itu (tab lain terbuka), sehingga dicatat tetapi tidak mengubah median.
4. Lighthouse menandai **Network dependency tree**, **LCP breakdown**, dan **Render-blocking requests** pada ketiga halaman sebagai peluang perbaikan.

### 8.2 P-02 — Waktu respons API

| Endpoint | Percobaan 1 (ms) | Percobaan 2 (ms) | Percobaan 3 (ms) | **Terlama (ms)** |
| --- | --- | --- | --- | --- |
| GET /api/seed | 374 | 342 | 344 | **374** |
| GET /api/test-results?userId=... | 376 | 394 | 350 | **394** |
| POST /api/test-results | 722 | 645 | 393 | **722** |

### 8.3 Perbandingan dengan Ambang

Isi kolom Kategori dengan Go, Conditional Go, atau No-Go sesuai tabel bagian 3.

| ID | Halaman / Endpoint | Metrik | Ambang Go | Aktual | Kategori |
| --- | --- | --- | --- | --- | --- |
| P-01 | /login | Skor | ≥ 90 | 100 | Go |
| P-01 | /login | LCP | ≤ 2,5 s | 0,2 s | Go |
| P-01 | /login | CLS | ≤ 0,1 | 0 | Go |
| P-01 | /login | TBT | ≤ 200 ms | 0 ms | Go |
| P-01 | /tes | Skor | ≥ 90 | 95 | Go |
| P-01 | /tes | LCP | ≤ 2,5 s | 1,1 s | Go |
| P-01 | /tes | CLS | ≤ 0,1 | 0 | Go |
| P-01 | /tes | TBT | ≤ 200 ms | 0 ms | Go |
| P-01 | /hasil | Skor | ≥ 90 | 98 | Go |
| P-01 | /hasil | LCP | ≤ 2,5 s | 0,9 s | Go |
| P-01 | /hasil | CLS | ≤ 0,1 | 0 | Go |
| P-01 | /hasil | TBT | ≤ 200 ms | 0 ms | Go |
| P-02 | GET /api/seed | Terlama | ≤ 500 ms | 374 ms | Go |
| P-02 | GET /api/test-results | Terlama | ≤ 500 ms | 394 ms | Go |
| P-02 | POST /api/test-results | Terlama | ≤ 500 ms | 722 ms | Conditional Go |

### 8.4 Evidence

Satu file per laporan dan per bagian laporan (skor, metrics, insights). Nama file asal dari folder `foto` ditulis agar mudah diganti nama.

| File | Isi | File asal |
| --- | --- | --- |
| `evidence/PERF-01_login_1_metrics.png` | /login percobaan 1 (19.34.27), metrics | screenshot chat |
| `evidence/PERF-01_login_2_skor.png` | /login percobaan 2 (20.02.30), skor 73 | WhatsApp Image 2026-12-11 at 20.11.44.jpeg |
| `evidence/PERF-01_login_2_metrics.png` | /login percobaan 2, metrics | WhatsApp Image 2026-12-11 at 20.11.441.jpeg |
| `evidence/PERF-01_login_2_insights.png` | /login percobaan 2, filmstrip dan insights | a.jpeg |
| `evidence/PERF-01_login_3_skor.png` | /login percobaan 3 (20.03.27), skor 100 | b.jpeg |
| `evidence/PERF-01_login_3_metrics.png` | /login percobaan 3, metrics | c.jpeg |
| `evidence/PERF-01_login_3_insights.png` | /login percobaan 3, filmstrip dan insights | d.jpeg |
| `evidence/PERF-01_tes_1_metrics.png` | /tes percobaan 1 (19.35.08), metrics | screenshot chat |
| `evidence/PERF-01_tes_2_skor.png` | /tes percobaan 2 (19.39.32), skor 95 dan peringatan | screenshot chat |
| `evidence/PERF-01_tes_2_metrics.png` | /tes percobaan 2, metrics dan filmstrip | screenshot chat |
| `evidence/PERF-01_tes_3_tidak-valid.png` | /tes percobaan 3 (19.42.38), tidak valid: pratinjau dan filmstrip laporan Lighthouse menampilkan layar loading, plus metrics | screenshot chat |
| `evidence/PERF-01_tes_4_skor.png` | /tes percobaan 4 (19.50.11), skor 99 | screenshot chat |
| `evidence/PERF-01_tes_4_metrics.png` | /tes percobaan 4, metrics dan filmstrip | screenshot chat |
| `evidence/PERF-01_lingkungan.png` | Info Lighthouse 13.6.0, Emulated Desktop, Chromium 159 | screenshot chat (bagian bawah laporan /tes 19.50.11) |
| `evidence/PERF-01_hasil_1_skor.png` | /hasil percobaan 1 (19.36.36), skor 99 dan peringatan | screenshot chat |
| `evidence/PERF-01_hasil_1_metrics.png` | /hasil percobaan 1, metrics | screenshot chat |
| `evidence/PERF-01_hasil_2_skor.png` | /hasil percobaan 2 (20.04.23), skor 96 dan peringatan | e.jpeg |
| `evidence/PERF-01_hasil_2_metrics.png` | /hasil percobaan 2, metrics dan filmstrip | f.jpeg |
| `evidence/PERF-01_hasil_2_insights.png` | /hasil percobaan 2, insights | g.jpeg |
| `evidence/PERF-01_hasil_3_skor.png` | /hasil percobaan 3 (20.10.19), skor 98 dan peringatan | h.jpeg |
| `evidence/PERF-01_hasil_3_metrics.png` | /hasil percobaan 3, metrics | i.jpeg |
| `evidence/PERF-01_hasil_3_insights.png` | /hasil percobaan 3, filmstrip dan insights | j.jpeg |
| `evidence/PERF-02_seed.png` | Tab Network, baris seed (GET) dengan kolom Method dan Time, percobaan 1 (374 ms, terlama) | screenshot chat |
| `evidence/PERF-02_get-results.png` | Tab Network, baris test-results (GET) dengan kolom Method dan Time, percobaan 2 (394 ms, terlama) | screenshot chat |
| `evidence/PERF-02_post-results.png` | Tab Network, tiga baris test-results (POST, status 201) dengan kolom Method dan Time: 645, 722 (terlama), dan 393 ms | screenshot chat |

## 9. Status Metrik 4

| Item | Isi |
| --- | --- |
| Status P-01 (Lighthouse) | **Go**. Semua median /login, /tes, dan /hasil berada di kolom Go |
| Status P-02 (API) | **Conditional Go**. GET /api/seed dan GET /api/test-results berada di kolom Go; POST /api/test-results (722 ms) berada di kolom Conditional Go |
| Status metrik 4 | **Conditional Go**. Tidak ada angka di kolom No-Go, satu angka di kolom Conditional Go |
| Alasan | Waktu respons POST /api/test-results terlama 722 ms (percobaan 645, 722, 393 ms), di atas ambang Go 500 ms dan di bawah batas No-Go 2.000 ms. Angka lainnya (Lighthouse semua halaman, GET /api/seed 374 ms, GET /api/test-results 394 ms) berada di kolom Go |
| Rencana perbaikan (jika Conditional Go) | Ukur ulang POST /api/test-results setelah build produksi berhasil (setelah DEF-07 diperbaiki), karena mode dev bersifat indikatif. Bila tetap di atas 500 ms, periksa proses penulisan ke Firestore pada route POST. Defect: DEF-12 (Low) |

Baris untuk ditempel ke `09_WSTG_Security_Test.md` bagian 6, metrik 4:

| Kolom | Isi |
| --- | --- |
| Aktual | Median: /login skor 100, LCP 0,2 s, CLS 0, TBT 0 ms; /tes skor 95, LCP 1,1 s, CLS 0, TBT 0 ms; /hasil skor 98, LCP 0,9 s, CLS 0, TBT 0 ms; GET /api/seed maks 374 ms; GET /api/test-results maks 394 ms; POST /api/test-results maks 722 ms (detail di `10_Matriks_Performance_Threshold.md`) |
| Status | Conditional Go |

## 10. Tindak Lanjut Jika Gagal

| Kondisi | Tindakan |
| --- | --- |
| Ada angka di kolom Conditional Go atau No-Go | Buat defect baru di P07 (`DEF-12` dan seterusnya), satu defect per halaman atau endpoint yang gagal |
| Severity | **Low** bila Conditional Go, **Medium** bila No-Go. Tidak dinaikkan ke High karena hasil mode dev bersifat indikatif |
| Priority | Rendah, setelah DEF-02, DEF-03, dan DEF-07 (Critical) diperbaiki. Ukur ulang setelah build produksi berhasil |
| Semua di kolom Go | Tidak ada defect. Tulis Pass pada P-01 dan P-02 |

## 11. Pengaruh ke Quality Gate

- **Metrik 4** diisi dari bagian 9 dokumen ini.
- **Coverage level Performance** (09 bagian 6.1) menjadi 2 uji (P-01, P-02), memenuhi ambang minimum ≥ 1.
- **Keputusan akhir tetap mengikuti aturan bagian 7 dokumen 09.** Metrik 1, 2, dan 5 sudah berada di kolom No-Go, jadi hasil performa tidak mengubah keputusan No-Go. Pengukuran ini tetap diperlukan agar matriks lengkap.

## 12. Keterbatasan

- Diukur pada mode `npm run dev`. Mode dev tidak memperkecil (minify) kode dan mengompilasi halaman saat diminta, sehingga lebih lambat dari produksi. Hasil bersifat **indikatif**. Mode produksi tidak dapat diukur karena build gagal (DEF-07).
- Server berjalan di komputer yang sama dengan browser, sehingga waktu respons tidak memperhitungkan jarak jaringan ke server hosting.
- Firestore diakses lewat internet, sehingga waktu respons API dipengaruhi kecepatan koneksi saat pengukuran.
- Lighthouse diukur sebagai Desktop. Hasil pada perangkat mobile kemungkinan lebih rendah.
- Pengukuran POST menambah hasil tes pada akun siswa1: 1 tes pemanasan (dikerjakan sebelum pengukuran) dan 3 percobaan yang dicatat. Jumlah hasil siswa1 sebelum 3 percobaan POST adalah 10; sesudahnya 13 (dicek lewat GET /api/test-results). Jumlah ini tidak lagi sama dengan saat uji suite utama.
- Tidak ada uji beban, jadi performa saat banyak siswa mengerjakan tes bersamaan tidak diketahui.
- Pengukuran dilakukan di jendela Chrome biasa (bukan Incognito) dan pada sebagian percobaan ada tab lain yang terbuka. Ekstensi dan tab lain dapat memperlambat hasil; kemungkinan ini terlihat pada /login percobaan 2.
- Laporan `/tes` dan `/hasil` memuat peringatan "page loaded too slowly", sehingga Lighthouse menyatakan hasilnya mungkin tidak lengkap. Angka kedua halaman itu dibaca sebagai perkiraan, dan percobaan yang filmstrip-nya tidak menampilkan isi halaman tidak dipakai.

## 13. Dokumen yang Perlu Diperbarui

| Dokumen | Perubahan |
| --- | --- |
| P03 | Tambahkan REQ-11, AC-11, dan R-12 (usulan bagian 2) |
| P04 bagian 1.2 | Ubah scope: performance smoke (Lighthouse dan waktu respons API) in-scope; load dan stress test tetap out-of-scope |
| `05_RTM.csv` | Tambahkan baris REQ-11 → R-12 → AC-11 → P-01, P-02 |
| `09_WSTG_Security_Test.md` | Isi kolom Aktual dan Status metrik 4 (bagian 6), dan samakan aturan Conditional Go / No-Go bila disepakati |
| P07 | Defect baru bila ada angka yang gagal (bagian 10) |
| P08 | Tambahkan hasil metrik 4 pada audit akhir |
