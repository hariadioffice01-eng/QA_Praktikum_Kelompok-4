# 09 — Tugas Tambahan: Uji Keamanan OWASP WSTG (4.1–4.11) dan Quality Gate Matrix

Praktikum Quality Assurance · Aplikasi: **Lernova Web v0.1.0**
Kelompok: `Kelompok 4`
Anggota:
1. Muhammad Adzkia Madani / 23076012
2. Alim Kurniadi / 23076003
3. Muhammad Hariadi / 23076043
4. Zekia Rahmaddiano / 23076056

> Sumber: OWASP Web Security Testing Guide v4.2, bab 4 (https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/). Dokumen ini melanjutkan P01–P08. Kolom hasil hanya diisi setelah test case benar-benar dijalankan.

## 1. Tujuan, Cakupan, dan Aturan

**Tugas dosen:** tiap kelompok memastikan memiliki **satu uji dari setiap kategori WSTG** (4.1 sampai 4.11). Kategori yang belum ada ditambahkan ke skenario kelompok. Tugas kedua: quality gate dalam bentuk matriks beserta konteks, lalu keputusan Go / Conditional Go / No-Go.

**Dua suite dengan penomoran sendiri-sendiri.** Agar mudah diperiksa, uji WSTG dikumpulkan dalam **suite WSTG** dan dinomori ulang **TC-01 sampai TC-11** (urut kategori 4.1 sampai 4.11). Suite lama tetap ada di `05_Test_Cases.xlsx` (TC-01 sampai TC-12) dan disebut **suite utama**. Karena nomornya bisa sama, tulis selalu **"WSTG TC-xx"** atau **"utama TC-xx"** saat merujuk. Kolom **TC Sebelumnya** menunjukkan asal tiap uji.

**Aturan pengujian** (sama dengan P04 dan etika tugas):
1. Hanya pada **project Firebase uji milik kelompok** dan `localhost:3000`, dengan data dummy. Tidak menyentuh aplikasi atau Firebase milik pemilik.
2. Hanya uji **tidak merusak**. Payload XSS hanya `alert(1)`.
3. **Tidak butuh akses ke database atau Firebase Console.** Semua uji memakai browser (DevTools) dan, untuk uji unit, Node.js.
4. Password, token, dan API key **disensor** pada screenshot dan video.
5. Nama bukti uji WSTG baru memakai awalan `WSTG-` (contoh `WSTG-TC-01-1.png`) agar tidak bentrok dengan `Testcase-01.png` milik suite utama. Uji yang sudah selesai tetap memakai nama bukti lamanya.

## 2. Pemetaan 1 Uji per Kategori WSTG (4.1–4.11)

| WSTG TC | Kategori | Uji WSTG | TC Sebelumnya | Hasil saat ini | Defect |
|---|---|---|---|---|---|
| **TC-01** | 4.1 Information Gathering | 4.1.5 Review Webpage Content for Information Leakage | Baru (belum pernah dieksekusi) | **Fail** | DEF-09 (usulan) |
| **TC-02** | 4.2 Configuration and Deployment Management | 4.2.5 Enumerate Infrastructure and Application Admin Interfaces | **SUDAH SELESAI: TC-09 (suite utama)** | **Fail** | DEF-04 |
| **TC-03** | 4.3 Identity Management | 4.3.2 Test User Registration Process | Baru (belum pernah dieksekusi) | **Fail** | DEF-10 (usulan) |
| **TC-04** | 4.4 Authentication Testing | 4.4.7 Testing for Weak Password Policy | **SUDAH SELESAI: TC-01, TC-02, TC-03 (suite utama)**. Penilaian ulang terhadap kriteria WSTG masih diperlukan. | Bukti ada, belum dinilai | — |
| **TC-05** | 4.5 Authorization Testing | 4.5.3 Testing for Privilege Escalation | **SUDAH SELESAI: TC-06 (suite utama)** | **Fail** | DEF-03 |
| **TC-06** | 4.6 Session Management Testing | 4.6.6 Testing for Logout Functionality | Baru (belum pernah dieksekusi) | Pass | — |
| **TC-07** | 4.7 Input Validation Testing | 4.7.2 Testing for Stored Cross Site Scripting | Baru (belum pernah dieksekusi) | Pass | — |
| **TC-08** | 4.8 Testing for Error Handling | 4.8.1 Testing for Improper Error Handling | Baru (belum pernah dieksekusi) | **Fail** | DEF-11 (usulan) |
| **TC-09** | 4.9 Testing for Weak Cryptography | 4.9.3 Testing for Sensitive Information Sent via Unencrypted Channels | Baru (belum pernah dieksekusi) | Pass | — |
| **TC-10** | 4.10 Business Logic Testing | 4.10.1 Test Business Logic Data Validation | **SUDAH SELESAI: TC-05 (suite utama)** | **Fail** | DEF-01 |
| **TC-11** | 4.11 Client-side Testing | 4.11.12 Testing Browser Storage | Baru (belum pernah dieksekusi) | Pass | — |

Ringkasan: 11 kategori terpenuhi dan seluruh uji sudah dieksekusi. Hasil: **4 Pass** (WSTG TC-06, 07, 09, 11), **6 Fail** (WSTG TC-01, 02, 03, 05, 08, 10), dan **1 menunggu penilaian** terhadap kriteria WSTG (WSTG TC-04). Nomor defect DEF-09 sampai DEF-11 adalah usulan dan perlu dibuat di P07.

## 3. Detail Test Case Suite WSTG

### WSTG TC-01 — WSTG 4.1.5 Review Webpage Content for Information Leakage

| Kolom | Isi |
|---|---|
| TC sebelumnya | Baru (belum pernah dieksekusi) |
| Requirement / Risiko / AC | REQ-10 (usulan) · R-06, R-08 · - |
| Prioritas | Sedang |
| Precondition | `npm run dev` berjalan. |
| Langkah | 1) Buka /login, tekan Ctrl+U (page source), cari kata password, secret, token, TODO, admin. 2) Buka DevTools Console, login siswa1, baca semua log yang tercetak. 3) Buka tab baru http://localhost:3000/api/seed dan catat field yang dikirim ke pengguna yang belum login. |
| Data uji | Akun siswa1 (siswa@lernova.com) |
| Expected (oracle) | Page source dan Console tidak berisi password, token, atau data pribadi (email, role, objek pengguna). /api/seed tidak membuka kunci kategori jawaban kepada pengguna yang belum login. Konfigurasi web Firebase (apiKey dan sejenisnya) bersifat publik menurut desain Firebase dan bukan temuan. |
| Evidence | WSTG-TC-01-1.png (source), WSTG-TC-01-2.png (Console), WSTG-TC-01-3.png (/api/seed) |

### WSTG TC-02 — WSTG 4.2.5 Enumerate Infrastructure and Application Admin Interfaces (SUDAH SELESAI, tidak perlu diulang)

| Kolom | Isi |
|---|---|
| TC sebelumnya | **SUDAH SELESAI: TC-09 (suite utama)** |
| Requirement / Risiko / AC | REQ-08 · R-03 · AC-08 |
| Prioritas | Sedang |
| Precondition | Tidak ada sesi login. Aplikasi berjalan. |
| Langkah | 1) Buka GET /api/debug/check-demo-accounts. 2) Buka GET /api/debug/check-firebase. 3) Catat status dan isi respons. |
| Data uji | Tanpa login |
| Expected (oracle) | Respons 401/403/404 dan tidak membocorkan email, role, UID, atau jumlah pengguna. |
| **Actual (tercatat)** | Halaman berhasil tampil dan data dan jumlah user terlihat. |
| **Status** | Fail |
| Evidence | Testcase-09-1.png, Testcase-09-2.png |
| Defect | DEF-04 (lihat `docs/07_Defect_Report_RCA.md`) |

### WSTG TC-03 — WSTG 4.3.2 Test User Registration Process

| Kolom | Isi |
|---|---|
| TC sebelumnya | Baru (belum pernah dieksekusi) |
| Requirement / Risiko / AC | REQ-01, REQ-03 · R-01, R-10 · - |
| Prioritas | Sedang |
| Precondition | Halaman /register terbuka. |
| Langkah | 1) Daftar dengan role guru (uji-guru@lernova.test), catat apakah langsung aktif dan /dashboard/guru langsung dapat dibuka tanpa persetujuan siapa pun. 2) Daftar ulang dengan email yang sama (uji6@lernova.test). 3) Daftar dengan format email tidak valid (abc). |
| Data uji | uji-guru@lernova.test; uji6@lernova.test; abc |
| Expected (oracle) | Peran dengan hak lebih tinggi (guru) memerlukan verifikasi atau persetujuan sebelum aktif. Email duplikat dan email tidak valid ditolak dengan pesan jelas. Bila guru langsung aktif tanpa verifikasi, catat sebagai temuan (usulan severity Medium) dan keputusan desain REQ-01 yang perlu dikonfirmasi pemilik. |
| Evidence | WSTG-TC-03-1.png (guru aktif), WSTG-TC-03-2.png (duplikat), WSTG-TC-03-3.png (email tidak valid) |

### WSTG TC-04 — WSTG 4.4.7 Testing for Weak Password Policy

| Kolom | Isi |
|---|---|
| TC sebelumnya | **SUDAH SELESAI: TC-01, TC-02, TC-03 (suite utama)**. Penilaian ulang terhadap kriteria WSTG masih diperlukan. |
| Requirement / Risiko / AC | REQ-01 · R-10 · AC-01 |
| Prioritas | Sedang |
| Precondition | Bukti TC-01, TC-02, TC-03 (suite utama) tersedia. |
| Langkah | 1) Tetapkan kriteria kebijakan password kelompok (panjang minimum dan kompleksitas) di dokumen. 2) Nilai bukti TC-01 (5 karakter ditolak), TC-02 (6 karakter diterima), TC-03 (7 karakter diterima) terhadap kriteria itu. 3) Catat hasil. |
| Data uji | Password 5, 6, dan 7 karakter (dummy) |
| Expected (oracle) | Kebijakan password memenuhi kriteria WSTG 4.4.7 yang ditetapkan kelompok. Status REQ-01 pada TC-01 sampai TC-03 suite utama tidak berubah. |
| **Actual (tercatat)** | Bukti eksekusi sudah ada: password 5 karakter ditolak dengan pesan "Password minimal 6 karakter", 6 dan 7 karakter diterima dan pengguna diarahkan ke dashboard. Penilaian terhadap kriteria WSTG belum dibuat. |
| **Status** | Belum dinilai (bukti ada) |
| Evidence | Testcase-01.png, Testcase-02.png, Testcase-03.png |

### WSTG TC-05 — WSTG 4.5.3 Testing for Privilege Escalation (SUDAH SELESAI, tidak perlu diulang)

| Kolom | Isi |
|---|---|
| TC sebelumnya | **SUDAH SELESAI: TC-06 (suite utama)** |
| Requirement / Risiko / AC | REQ-03, REQ-07 · R-01 · AC-03 |
| Prioritas | Tinggi |
| Precondition | Akun siswa1 ada (role=siswa). Rules rancangan dari lib/firestore-schema.md terpasang di project uji. |
| Langkah | 1) Login siswa1 lewat Console browser (Blok 1). 2) Coba ubah field role di users/{UID} menjadi admin lewat Console (Blok 3). 3) Catat status HTTP. 4) Baca users/{UID} lagi (Blok 2). 5) Login siswa1 di browser dan buka /dashboard/admin. |
| Data uji | role baru: admin (dummy, project uji milik kelompok) |
| Expected (oracle) | Perubahan role DITOLAK (403). Role tetap siswa. /dashboard/admin tidak dapat dibuka. |
| **Actual (tercatat)** | Kode HTTP 200, artinya sistem menerima perubahan role user dan bisa mengakses /dashboard/admin. |
| **Status** | Fail |
| Evidence | Testcase-06.png |
| Defect | DEF-03 (lihat `docs/07_Defect_Report_RCA.md`) |

### WSTG TC-06 — WSTG 4.6.6 Testing for Logout Functionality

| Kolom | Isi |
|---|---|
| TC sebelumnya | Baru (belum pernah dieksekusi) |
| Requirement / Risiko / AC | REQ-07 · R-09 · - |
| Prioritas | Sedang |
| Precondition | Login siswa1, minimal satu hasil tes ada. |
| Langkah | 1) Buka /hasil dan /dashboard/siswa. 2) Klik Keluar Sesi. 3) Tekan tombol Back browser. 4) Ketik langsung /hasil, /dashboard/siswa, dan /tes di address bar. 5) DevTools > Application > Session Storage, periksa isinya. |
| Data uji | Akun siswa1 |
| Expected (oracle) | Setelah logout ketiga halaman mengalihkan ke /login dan tidak menampilkan data siswa. Session Storage tidak menyisakan hasil tes. |
| Evidence | WSTG-TC-06-1.png (setelah Back), WSTG-TC-06-2.png (akses langsung), WSTG-TC-06-3.png (storage) |

### WSTG TC-07 — WSTG 4.7.2 Testing for Stored Cross Site Scripting

| Kolom | Isi |
|---|---|
| TC sebelumnya | Baru (belum pernah dieksekusi) |
| Requirement / Risiko / AC | REQ-10 (usulan) · R-11 (usulan) · - |
| Prioritas | Tinggi |
| Precondition | Project uji dengan data dummy. |
| Langkah | 1) Di /register isi Nama Lengkap dengan <img src=x onerror=alert(1)>, email uji-xss@lernova.test, role siswa. 2) Login dengan akun itu. 3) Buka semua halaman yang menampilkan nama (sidebar, profil, dashboard). 4) Opsional: login sebagai guru dan buka daftar siswa. 5) Catat ada tidaknya dialog alert, gambar rusak, atau teks tampil apa adanya. |
| Data uji | Nama: <img src=x onerror=alert(1)> |
| Expected (oracle) | Nama tampil sebagai teks biasa. Tidak ada dialog alert dan tidak ada elemen HTML yang dieksekusi. Bila form menolak karakter < atau >, catat sebagai validasi input. |
| Evidence | WSTG-TC-07-1.png (form), WSTG-TC-07-2.png (halaman yang menampilkan nama) |

### WSTG TC-08 — WSTG 4.8.1 Testing for Improper Error Handling

| Kolom | Isi |
|---|---|
| TC sebelumnya | Baru (belum pernah dieksekusi) |
| Requirement / Risiko / AC | REQ-10 (usulan) · R-04 · - |
| Prioritas | Sedang |
| Precondition | Aplikasi berjalan. Buka tab localhost:3000, lalu DevTools > Console. |
| Langkah | Tempel skrip di bagian 3 (TC-08) lalu tekan Enter. Skrip mengirim JSON rusak, body kosong, GET tanpa userId, dan GET rute yang tidak ada, lalu mencetak status dan 300 karakter pertama respons. Tidak ada data yang tertulis karena field wajib tidak lengkap. |
| Data uji | JSON rusak; {}; tanpa userId; /api/tidak-ada |
| Expected (oracle) | Setiap kasus berstatus 4xx dengan pesan umum. Respons tidak memuat stack trace, path berkas (C:\..., app/api/...), atau pesan internal Firebase. Catat bahwa pengujian di mode dev. |
| Evidence | WSTG-TC-08.png (hasil Console) |

```js
const kasus = [
  ["JSON rusak", "/api/test-results", {method: "POST", headers: {"Content-Type": "application/json"}, body: "{bad json"}],
  ["Body kosong", "/api/test-results", {method: "POST", headers: {"Content-Type": "application/json"}, body: "{}"}],
  ["Tanpa userId", "/api/test-results", {}],
  ["Rute tidak ada", "/api/tidak-ada", {}]
];
for (const [nama, url, init] of kasus) {
  const r = await fetch(url, init);
  const t = await r.text();
  console.log(nama, "| status:", r.status, "|", t.slice(0, 300));
}
```

### WSTG TC-09 — WSTG 4.9.3 Testing for Sensitive Information Sent via Unencrypted Channels

| Kolom | Isi |
|---|---|
| TC sebelumnya | Baru (belum pernah dieksekusi) |
| Requirement / Risiko / AC | REQ-01, REQ-02 · R-08 · - |
| Prioritas | Sedang |
| Precondition | DevTools tab Network terbuka, filter All. |
| Langkah | 1) Lakukan registrasi akun dummy dan login siswa1. 2) Klik tiap permintaan ke layanan Firebase (identitytoolkit, securetoken, firestore). 3) Catat skema (http atau https) dan apakah email atau password muncul di URL/query string. |
| Data uji | Akun dummy |
| Expected (oracle) | Semua permintaan ke layanan eksternal memakai HTTPS. Password hanya ada di body permintaan POST, tidak di URL. Aplikasi lokal memakai http://localhost pada mode dev, dan TLS produksi (WSTG 4.9.1) di luar scope. |
| Evidence | WSTG-TC-09-1.png (daftar permintaan), WSTG-TC-09-2.png (detail permintaan login) |

### WSTG TC-10 — WSTG 4.10.1 Test Business Logic Data Validation (SUDAH SELESAI, tidak perlu diulang)

| Kolom | Isi |
|---|---|
| TC sebelumnya | **SUDAH SELESAI: TC-05 (suite utama)** |
| Requirement / Risiko / AC | REQ-09 · R-02 · AC-09 |
| Prioritas | Tinggi |
| Precondition | Aplikasi berjalan. UID siswa1 sudah didapat lewat Console browser (Blok 1). |
| Langkah | 1) Hitung hasil siswa1 sebelum uji (Blok 5). 2) Dari tab localhost:3000, kirim POST ke /api/test-results lewat Console browser (Blok 4) dengan percentages.visual=150, auditori=0, kinestetik=0, dominantStyle=visual. 3) Catat status HTTP. 4) Hitung hasil lagi dan bandingkan jumlahnya. |
| Data uji | userId: UID siswa1; counts: {visual:15,auditori:0,kinestetik:0}; percentages: {visual:150,auditori:0,kinestetik:0} |
| Expected (oracle) | Respons 400. Jumlah hasil siswa1 sebelum dan sesudah SAMA (tidak ada data baru). |
| **Actual (tercatat)** | Kode HTTP 201, artinya sistem menerima nilai tidak valid (di atas 100). |
| **Status** | Fail |
| Evidence | Testcase-05.png |
| Defect | DEF-01 (lihat `docs/07_Defect_Report_RCA.md`) |

### WSTG TC-11 — WSTG 4.11.12 Testing Browser Storage

| Kolom | Isi |
|---|---|
| TC sebelumnya | Baru (belum pernah dieksekusi) |
| Requirement / Risiko / AC | REQ-06 · R-09 · - |
| Prioritas | Sedang |
| Precondition | Login siswa1. DevTools tab Application terbuka. |
| Langkah | 1) Catat isi Local Storage, Session Storage, dan IndexedDB (firebaseLocalStorageDb) sebelum dan sesudah login. 2) Kerjakan satu tes sampai /hasil terbuka lalu periksa storage lagi. 3) Uji pemalsuan: di Console jalankan skrip di bagian 3 (TC-11), lalu di tab yang sama buka /hasil. |
| Data uji | testResults palsu: visual 100% |
| Expected (oracle) | Tidak ada password atau data sensitif di storage. Halaman /hasil menampilkan data dari server milik pengguna yang login, bukan data palsu dari storage. Token Firebase di IndexedDB memang ada menurut desain Firebase Auth. |
| Evidence | WSTG-TC-11-1.png (isi storage), WSTG-TC-11-2.png (/hasil setelah pemalsuan) |

```js
sessionStorage.setItem("testResults", JSON.stringify({
  id: "palsu", answers: {},
  counts: {visual: 15, auditori: 0, kinestetik: 0},
  percentages: {visual: 100, auditori: 0, kinestetik: 0},
  dominantStyle: "visual"
}));
```

Berkas `test-cases/05_Test_Cases_WSTG.csv` memuat 11 test case ini dengan kolom yang sama seperti `05_Test_Cases.xlsx`, ditambah kolom **TC Sebelumnya**, **WSTG_ID**, dan **Defect**.

## 4. Proses Pelaksanaan

### 4.1 Yang tidak perlu dikerjakan lagi
WSTG TC-02, TC-05, dan TC-10 sudah dieksekusi (hasil Fail, evidence ada). WSTG TC-04 sudah punya bukti eksekusi dan hanya perlu penilaian ulang. Jadi **yang dieksekusi hanya 7 uji baru**, dan ke-7 uji itu kini sudah dijalankan (hasil di bagian 2 dan `05_Test_Cases_WSTG.csv`). Yang tersisa: penilaian WSTG TC-04, pembuatan defect DEF-09 sampai DEF-11 di P07, uji unit, dan performance smoke.

### 4.2 Persiapan (sekitar 15 menit)
1. Jalankan `npm run dev`. Pastikan akun siswa1 (role `siswa`) dan guru ada, dan **role siswa1 sudah dipulihkan** setelah uji eskalasi role (WSTG TC-05).
2. Siapkan folder `evidence/` dan nama bukti berawalan `WSTG-`.
3. Siapkan Chrome DevTools (Ctrl+Shift+I) dan page source (Ctrl+U).

### 4.3 Urutan eksekusi yang disarankan

| Urutan | WSTG TC | Alasan |
|---|---|---|
| 1 | TC-01 | Hanya membaca, tanpa efek samping |
| 2 | TC-08 | Hanya permintaan baca atau permintaan yang ditolak |
| 3 | TC-09, TC-11 | Hanya observasi di DevTools |
| 4 | TC-06 | Perlu login dan logout |
| 5 | TC-03, TC-07 | **Membuat akun baru**. Dikerjakan terakhir agar tidak mengganggu uji lain |
| 6 | TC-04 | Penilaian dokumen, tanpa eksekusi baru |

### 4.4 Langkah tiap test case
1. Baca langkah dan Expected di bagian 3.
2. Lakukan langkah persis seperti tertulis dan screenshot pada momen hasil terlihat.
3. Isi **Actual Result** dengan apa yang benar-benar terjadi, dengan nilai konkret (status HTTP, pesan, angka).
4. Isi **Status**: `Pass` bila sama dengan Expected, `Fail` bila berbeda.
5. Bila `Fail`: buat defect baru di P07 (`DEF-09` dan seterusnya) dengan severity menurut panduan P04 bagian 4.4.

### 4.5 Menilai WSTG TC-04 (WSTG 4.4.7)
Pada suite utama, TC-01 sampai TC-03 `Pass` karena sesuai REQ-01 (minimal 6 karakter). WSTG 4.4.7 menilai **kekuatan kebijakan password**. Kelompok perlu menetapkan kriteria sebelum menilai, misalnya batas minimum yang lebih panjang dari 6 dan aturan kompleksitas (OWASP ASVS menyarankan batas yang lebih panjang). Bila kebijakan hanya meminta 6 karakter tanpa aturan lain, catat sebagai **temuan** severity Low atau Medium. Status Pass/Fail suite utama tidak berubah.

### 4.6 Setelah eksekusi
1. Tambahkan kolom **WSTG ID** di `05_Test_Cases.xlsx` dan RTM.
2. Perbarui P07 (defect baru) dan P08 (bagian 6 dan 7 dokumen ini).
3. Usulan **REQ-10** untuk P03 (agar RTM tidak punya uji tanpa requirement): *"Aplikasi tidak membocorkan informasi sensitif, tidak mengeksekusi input pengguna sebagai skrip, dan menangani galat tanpa membuka detail internal."* Acceptance criteria AC-10 mengikuti uji di atas.

## 5. Pengukuran Tambahan untuk Quality Gate

Matriks gate meminta cakupan **unit** dan **performance**, yang belum ada di P05–P06. Keduanya ringan dan juga tanpa akses database.

### 5.1 Uji unit logika skor (U-01 sampai U-04)

Berkas `test-cases/unit_scoring_test.js` menyalin rumus persentase dan gaya dominan dari `handleSubmit` (`app/tes/page.tsx`) dan membandingkannya dengan oracle REQ-05. Jalankan:

```
node unit_scoring_test.js
```

Screenshot keluarannya sebagai `WSTG-Unit.png`. Kasus: 9-3-3 (AC-05), 6-6-3 (AC-06), 15-0-0, dan 5-5-5. Tiap kasus mencetak `PASS` atau `FAIL`. Hasil di komputer Anda menjadi evidence.

### 5.2 Performance smoke (P-01 dan P-02)

| ID | Langkah | Catat |
|---|---|---|
| P-01 | DevTools > **Lighthouse** > kategori **Performance** > mode Navigation > Analyze. Jalankan pada `/login` (tanpa login) dan `/tes` (setelah login). | Skor, **LCP**, **CLS**, **TBT** |
| P-02 | DevTools > Network. Muat `/tes` (memanggil `/api/seed`) dan buka `/api/test-results?userId=...` sebanyak 3 kali. Lihat kolom **Time**. | Waktu terlama dari 3 kali |

**Batasan:** `npm run build` gagal (DEF-07), sehingga pengukuran hanya bisa pada mode `npm run dev`. Mode dev lebih lambat dari produksi, jadi hasilnya **indikatif**. P04 mencantumkan performance sebagai out-of-scope, jadi P04 bagian 1.2 perlu diperbarui menjadi "performance smoke (Lighthouse dan waktu respons API) in-scope; load dan stress test tetap out-of-scope".

## 6. Quality Gate Matrix

**Konteks Lernova.** Aplikasi pendidikan yang menyimpan hasil tes siswa, yang merupakan data pribadi. Aplikasi belum dirilis, dikembangkan oleh pihak lain, dan diuji di project uji milik kelompok. Karena itu toleransi terhadap celah akses data dan role dibuat sangat rendah, sedangkan toleransi terhadap masalah tampilan lebih longgar.

| No | Metrik | Go | Conditional Go | No-Go | Aktual | Status | Konteks |
|---|---|---|---|---|---|---|---|
| 1 | **Test pass (%)** | 100% prioritas tinggi lulus **dan** ≥ 90% total lulus | Prioritas tinggi 100% lulus dan total ≥ 80% (sisa gagal dapat dimitigasi) | Ada prioritas tinggi gagal, atau total < 80% | Suite utama: 6/12 = **50%**. Prioritas tinggi 3/7 = **43%** (isi ulang setelah suite WSTG) | **No-Go** | Ambang 90% dari P04. Ambang 80% adalah usulan agar Conditional Go punya batas. |
| 2 | **Security 11 (WSTG 4.1–4.11)** | 11/11 lulus | ≥ 9/11 lulus, kegagalan hanya severity Medium atau Low dengan mitigasi tertulis | Ada kegagalan severity Critical atau High, atau < 9/11 | 6 gagal (WSTG TC-01, 02, 03, 05, 08, 10), 4 lulus (WSTG TC-06, 07, 09, 11), 1 menunggu penilaian (WSTG TC-04). Bila WSTG TC-04 lulus, total tetap hanya 5/11, di bawah ambang 9/11. Ada kegagalan Critical (WSTG TC-05) dan High (WSTG TC-02, TC-10) | **No-Go** | Tiga kegagalan terkait akses data dan validasi, bagian paling sensitif untuk data siswa. |
| 3 | **Coverage per level** | Tiap level memenuhi ambang di bawah | Satu level kurang dengan alasan tertulis | Level security atau API tidak tercakup | Lihat tabel 6.1 | **Belum penuh** | Cakupan harus menyentuh titik risiko (API dan role), bukan hanya UI. |
| 4 | **Performance threshold** | Lighthouse ≥ 90, LCP ≤ 2,5 s, CLS ≤ 0,1, TBT ≤ 200 ms, respons API ≤ 500 ms | Skor 50–89 dengan rencana perbaikan | Skor < 50 atau halaman utama gagal dimuat | **Belum diukur** (isi dari P-01 dan P-02) | **Belum dinilai** | Angka web vitals adalah batas "good" Google. 500 ms untuk API adalah usulan kelompok. Pengukuran mode dev bersifat indikatif. |
| 5 | **Critical defect** | 0 | 0 Critical dan High punya mitigasi tertulis | ≥ 1 Critical | **3** (DEF-02, DEF-03, DEF-07) | **No-Go** | Critical = akses data atau role tanpa otorisasi, atau aplikasi tidak dapat dibangun (P04). |

### 6.1 Coverage per level (hitung ulang setelah eksekusi)

Satu test case dapat dihitung di lebih dari satu level (misalnya utama TC-05 adalah API sekaligus security).

| Level | Test case | Sekarang | Setelah tugas tambahan | Ambang minimum |
|---|---|---|---|---|
| Lint / static | PRE-01 | 1 (build gagal) | 1 | ≥ 1 dijalankan |
| Unit | U-01 sampai U-04 | 0 | **4** | ≥ 1 |
| Integration / API | utama TC-05, 06, 08, 09 (+ WSTG TC-08) | 4 | **5** | ≥ 3 |
| UI / System | utama TC-01, 02, 03, 04, 07, 10, 11, 12 (+ WSTG TC-03, 06, 07) | 8 | **11** | ≥ 5 |
| Performance | P-01, P-02 | 0 | **2** (hasil perlu diukur) | ≥ 1 |
| Security | utama TC-05, 06, 07, 08, 09 (+ WSTG TC-01, 03, 04, 06, 07, 08, 09, 11) | 5 | **13** | 11 uji WSTG |

(WSTG TC-02, TC-05, dan TC-10 adalah uji utama TC-09, TC-06, dan TC-05, jadi tidak dihitung dua kali.)

### 6.2 Rekap 11 uji WSTG (isi setelah eksekusi)

| WSTG TC | WSTG | Hasil | Severity jika Fail | Defect |
|---|---|---|---|---|
| TC-01 | 4.1.5 | **Fail** | Medium (usulan) | DEF-09 (usulan) |
| TC-02 | 4.2.5 | **Fail** | High | DEF-04 |
| TC-03 | 4.3.2 | **Fail** | Medium (usulan) | DEF-10 (usulan) |
| TC-04 | 4.4.7 | Belum dinilai | — | — |
| TC-05 | 4.5.3 | **Fail** | Critical | DEF-03 |
| TC-06 | 4.6.6 | Pass | — | — |
| TC-07 | 4.7.2 | Pass | — | — |
| TC-08 | 4.8.1 | **Fail** | Low (usulan) | DEF-11 (usulan) |
| TC-09 | 4.9.3 | Pass | — | — |
| TC-10 | 4.10.1 | **Fail** | High | DEF-01 |
| TC-11 | 4.11.12 | Pass | — | — |

Hitung "security lulus" = jumlah baris berstatus Pass dibagi 11. Saat ini 4 dari 11 (5 dari 11 bila WSTG TC-04 dinilai lulus).

## 7. Aturan Keputusan dan Keputusan Sementara

- **Go:** semua metrik 1 sampai 5 berada pada kolom Go.
- **Conditional Go:** tidak ada metrik di kolom No-Go, dan metrik lain berada pada Go atau Conditional Go dengan mitigasi tertulis.
- **No-Go:** minimal satu metrik berada di kolom No-Go.

> **Keputusan sementara: NO-GO.** Metrik 1 (pass 50%), metrik 2 (6 dari 11 uji WSTG gagal, termasuk 1 Critical dan 2 High), dan metrik 5 (3 defect Critical) berada di kolom No-Go berdasarkan hasil yang sudah ada. Keputusan akhir ditulis setelah penilaian WSTG TC-04, uji unit, dan performance smoke dijalankan. Hasil baru dapat menambah temuan, tetapi tidak dapat membatalkan tiga defect Critical yang sudah terbukti.

Alasan memilih No-Go dibanding Conditional Go: celah yang ada (DEF-02, DEF-03) memungkinkan pembacaan data siswa dan kenaikan hak akses, sehingga tidak dapat ditutup dengan mitigasi sementara, dan build yang gagal (DEF-07) membuat rilis tidak mungkin.

## 8. Dokumen yang Perlu Diperbarui

| Dokumen | Perubahan |
|---|---|
| P03 | Tambahkan REQ-10, AC-10, dan risiko R-11 (input pengguna ditampilkan tanpa disaring) |
| P04 | Perbarui scope performance (bagian 1.2) dan tambahkan QG-1 metrik 3 dan 4 |
| `05_Test_Cases.xlsx` dan RTM | Tambahkan kolom WSTG ID. Suite WSTG dikelola di `05_Test_Cases_WSTG.csv` (TC-01 sampai TC-11) |
| P07 | Defect baru dari uji WSTG yang Fail (`DEF-09` dan seterusnya) |
| P08 | Ganti bagian 5.2 dengan matriks pada bagian 6 dan tambahkan hasil uji tambahan |

## 9. Keterbatasan
- Uji hanya pada versi 0.1.0, project uji kelompok, dan mode `npm run dev`.
- Satu uji dipilih per kategori, sehingga cakupan WSTG tidak penuh (misalnya 4.1 memiliki 10 uji dan 4.7 memiliki 19 uji). Hasil menunjukkan sampel, bukan jaminan bahwa kategori itu bebas celah.
- Bukti bersifat tidak langsung karena tanpa melihat database.
- Setiap uji dieksekusi satu kali.
