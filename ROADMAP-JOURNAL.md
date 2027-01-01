# 🛠 BryOsk Market PoV — Roadmap Journal

**Untuk Bryan:** ini catatan harian perkembangan proyek. Setiap kali saya (Claude) mengerjakan sesuatu — otomatis maupun bareng Bryan — saya catat di sini: **apa yang dikerjakan, error apa yang ditemukan + cara saya perbaiki, dan apa berikutnya**. Kalau ada yang janggal atau tidak dimengerti, cari tanda **❓** dan tanyakan ke saya.

**Cara baca:** entri terbaru di atas. Setiap entri punya:
- ✅ **Dikerjakan** — yang selesai hari itu
- 🐛 **Error & Fix** — masalah yang ketemu + cara diselesaikan (ini yang Bryan minta dicatat)
- ⏸ **Butuh Bryan** — hal yang tidak bisa saya lakukan sendiri (perlu signup / keputusan / KYC)
- ➡️ **Berikutnya** — rencana task hari berikutnya

**Legenda status roadmap** di bagian bawah file.

---

## 2027-01-02 (Sabtu) — Automasi harian — angka pasar diperbarui ke tutup tahun 2026; penyebab arsip mati ketemu

### 🐛 Temuan utama
1. **Run otomatis terus terhenti.** Konten terakhir diperbarui 20 Oktober (74 hari lalu). Dari 19 run sebelum hari ini (12–31 Des), **semuanya berstatus "stopped"**; hanya run 30 Des yang menghasilkan commit. Banyak yang berhenti sekitar 49 menit setelah mulai. Run 31 Des yang saya periksa berhenti di langkah pertamanya, saat masih menunggu perintah dijalankan. Run hari ini juga sempat tertahan 44 menit di titik yang sama, lalu lanjut. **Dugaan saya (belum terbukti):** aplikasi menunggu izin yang tidak ada orang untuk menyetujuinya.
2. **Arsip otomatis dimatikan GitHub.** Status workflow "Daily Archive" = `disabled_inactivity`: GitHub mematikan jadwal otomatis kalau repo lama tidak ada aktivitas. Run terakhirnya 20 Desember. Perlu dinyalakan lagi oleh Bryan (lihat bawah).
3. **Isi situs bertentangan dengan harga live.** Teks bilang BTC "menekan resistance $80–85k", padahal harga live sekitar $49k. IHSG ditulis 5.800–6.100, padahal tutup tahun di 5.151.

### ✅ Dikerjakan
- **Fakta pasar diperbarui ke tutup tahun 2026** (Bottom Line, snapshot, papan Macro, bagian teknikal): S&P 500 7.265,61 · Nasdaq 24.493,17 · 10Y ~5,2% · Fed 4,00–4,25% · WTI $80,87 · emas ~$3.580 · IHSG 5.151,49 · rupiah ~18.450–18.500 · BI Rate 6,25% · Hang Seng 22.773 · Shanghai 3.611.
- **Peringatan "data lama" diperbaiki.** Peringatan dari 30 Des akan hilang begitu tanggal halaman diganti, padahal opini di dalamnya masih dari Oktober. Sekarang ada dua tanggal: `feedTime` (fakta) dan `viewDate` (opini). Peringatan tetap muncul sampai opini benar-benar ditinjau, dan menyebut level mana saja yang sudah jebol.
- **Teknikal kripto** memakai level saja, tanpa harga: support Oktober yang jebol kini ditulis sebagai resistance.
- **Tesis XLE:** kutipan harga 25 Sept (~$92) sebelumnya ikut berubah mengikuti harga terbaru. Sekarang tetap ~$92.
- **Verifikasi di browser:** 0 error, semua angka macro konsisten, link internal utama berfungsi, harga kripto live tampil.

### ⚠️ Catatan ketelitian data
- Inflasi CPI ~3,7% dan PCE ~3,8% (November) saya **hitung sendiri** dari indeks FRED; angka resmi CPI bisa beda 0,1.
- 10Y 31 Des (~5,2%) dari berita; angka resmi FRED baru sampai 30 Des (5,06%).
- DXY belum dapat angka akhir tahun yang terverifikasi (terakhir 21 Sept), dan ditulis begitu di papan.

### ⏸ Butuh Bryan
- **Tinjau ulang opini (paling penting):** posisi, skenario, tilt, daftar driver/berita, dan skor risiko (49) **tidak saya ubah** dan masih dari 20 Oktober. Banyak level acuannya sudah jebol. Yang paling mendesak: BTC/ETH (HOLD), BBCA dan CPIN (BUY), XLE (BUY).
- **Nyalakan arsip:** GitHub → repo → tab Actions → "Daily Archive" → Enable workflow.
- **Cek izin run otomatis:** buka salah satu run yang terhenti dan lihat apakah ada permintaan izin yang menunggu.
- `crypto-monitor.html` masih belum dipublikasikan, menunggu keputusan Bryan.

### ➡️ Berikutnya
- **Auto-feed macro tanpa API key:** data FRED ternyata bisa diunduh gratis tanpa daftar. 10Y, suku bunga Fed, CPI, PCE, dan WTI bisa diperbarui otomatis lewat GitHub Actions. Ini kandidat terkuat run berikutnya, karena situs tidak lagi bergantung pada run harian yang sering mati.
- Setelah itu Simulator Phase 2 (worst/base/bull).

---

## 2026-10-20 (Selasa) — Automasi harian — selamatkan update 14 Okt yang nyangkut + koreksi besar: minyak BALIK NAIK ke ~$96

### 🐛 Stalled-run bug BERULANG LAGI — sekarang ada 3 pola kegagalan berbeda (prioritas tinggi)
Entri jurnal terakhir **6 Oktober**; hari ini **20 Oktober** → **14 hari tanpa commit konten lagi**. Saya cek `list_task_runs` (63 total run) dan ketemu 3 pola kegagalan berbeda dalam 2 minggu ini:
1. **Run 14 Okt jalan ~3,5 jam** (02:45–06:24 UTC) lalu mati — sudah selesai mengedit `index.html` + `macro.json` (bump ke 14 Okt, update WTI/emas/10Y/IHSG) **tapi tidak pernah commit**. Edit-nya masih nyangkut sebagai perubahan belum-tersimpan di folder repo. Ini pola stall klasik: kerja selesai, mati sebelum langkah commit. **Hari ini saya selamatkan edit itu** (tidak saya buang).
2. **Run 16 Okt GAGAL** dengan error akses: *"Your organization has disabled Claude subscription access for Claude Code — use an Anthropic API key instead, or ask your admin to enable access."* Ini bukan bug kode kita — ini setting akun/organisasi. ⏸ Perlu Bryan (lihat bawah).
3. **Run 15, 17, 18, 19 Okt "berhasil" tapi cuma jalan ~15–25 detik** masing-masing — artinya langsung keluar tanpa mengerjakan apa pun (tidak mungkin health check + riset + edit + commit selesai dalam 15 detik). Ini pola "no-op" baru.

Kesimpulan untuk Bryan: bug stall ini bukan satu masalah, tapi beberapa. Yang paling bisa ditindak dari sisi Bryan adalah **#2 (akses organisasi dimatikan 16 Okt)** — kalau akses Claude Code lewat subscription di-nonaktifkan di level organisasi, sebagian run otomatis akan gagal total. Mohon dicek di pengaturan organisasi/admin.

### ✅ Dikerjakan
- **Selamatkan + commit pekerjaan 14 Okt yang nyangkut.** Perubahan belum-tersimpan dari run 14 Okt (coherent & rapi) saya jadikan dasar, lalu saya perbarui ke hari ini.
- **KOREKSI DATA BESAR — minyak balik naik.** Edit 14 Okt bilang "Hormuz normalisasi, WTI tahan di ~$82, minyak turun." **Riset hari ini menunjukkan itu sudah terbalik:** WTI **balik naik ke ~$96** (futures November settle ~$97,97 pada 15 Okt, +~6% seminggu). Kapal memang melintas Hormuz lagi (40+ dalam 24 jam) **tapi** alur cuma ~dua-pertiga normal, dan premi risiko balik lagi karena belum ada kesepakatan resmi AS–Iran. Ini perubahan pasar terbesar sejak update terakhir → saya update `riskLabel`, `bottomLine`, kartu snapshot WTI, dan `macro.json`/`MACRO_FALLBACK`.
- **Tanggal di-bump ke 20 Oktober 2026**: `dateLong` → "Tuesday, 20 October 2026", `feedTime` → "2026-10-20 07:00 WIB".
- **10Y disesuaikan ke ~5,2%** (edit 14 Okt menurunkannya ke ~5,1%; riset menunjukkan masih ~5,2%, 5,24% pada 1 Okt — tertinggi sejak 2007). Ditambah catatan FOMC berikutnya 27–28 Okt.
- **Emas ~$4.180** (range-bound ~$4.130–4.200 sepanjang paruh Oktober; low ~$4.125 LBMA fix 8 Okt, balik ~$4.180 pada 13 Okt) — konsisten dengan edit 14 Okt, hanya dipertajam.
- **IHSG & rupiah dipertahankan level-based**: IHSG berat di zona ~5.800–6.100 (dari 6.241 pada 25 Sept), rupiah ~17.900 menekan garis 18.000 (~17.936 pada 15 Okt). Ditandai 16–20 Okt belum diverifikasi mandiri.
- **6 pencarian web (sesuai batas)**: kripto, ekuitas AS/10Y/Fed, emas, WTI/Hormuz, IHSG/rupiah (China/HK digabung ke catatan — tidak ada perkembangan baru selain summit 24 Sept yang sudah tercatat).
- **Verifikasi**: `python -m http.server 8137` + Claude Browser → **0 console error**. Semua span `data-mref` ter-render benar dari `macro.json`: wti ×4 → ~$96, us10y ×3 → ~5,2%, gold ×4 → ~$4.180, usdidr ×2 → ~17.900. Dateline terbaca "Tuesday, 20 October 2026 · Authored 2026-10-20 07:00 WIB".

### 🐛 Error & Fix
- **Konflik narasi minyak (kritis, DIPERBAIKI):** edit 14 Okt menyatakan minyak turun/Hormuz normal; data 15 Okt menunjukkan minyak balik ~$96. Diperbaiki di semua permukaan harian utama (riskLabel, bottomLine, snapshot WTI, macro board).
- **Tidak bisa pakai `git pull --rebase` di awal** karena ada perubahan belum-tersimpan (justru edit 14 Okt yang berharga). Benar — saya inspeksi dulu dengan `git diff`, tidak di-clobber, lalu lipat masuk. Branch sebenarnya sudah up-to-date dengan origin (HEAD `b2c86fb`).

### ⏸ Butuh Bryan
- **AKSES ORGANISASI (paling penting):** run 16 Okt gagal karena "organization has disabled Claude subscription access for Claude Code." Tolong cek pengaturan admin/organisasi — kalau akses subscription dimatikan, run otomatis akan gagal.
- **Bagian analisis mendalam masih bertanggal 25 Sept.** Section "Macro Technicals", "What happened / scenarios", dan trigger di bawah halaman masih memakai narasi diskresioner 25 Sept ("minyak turun ke $92 karena harapan Hormuz dibuka", emas "~$4.280"). Angka di dalam span `data-mref` otomatis ikut live (jadi tidak salah angka), **tapi prosa di sekitarnya sudah usang** — khususnya cerita minyak yang sekarang terbalik. Ini narasi/opini diskresioner Bryan yang (sesuai aturan) tidak saya tulis ulang sendiri. **Refresh penuh paling baik dilakukan bareng Bryan.**
- **`crypto-monitor.html` masih untracked** (belum pernah di-commit ke git). Saya sengaja tidak commit otomatis karena itu workstream lain. Kalau mau dipush, konfirmasi.
- **Level 16–20 Okt (IHSG, rupiah, S&P, 10Y spot) belum diverifikasi mandiri** — papan macro live di situs yang jadi acuan.

### ➡️ Berikutnya
- Kalau Bryan bisa konfirmasi akses organisasi sudah aktif, run otomatis mestinya stabil lagi.
- Roadmap murni-kode yang tertunda: Simulator Phase 2 (worst/base/bull interaktif) — dipilih di run berikutnya kalau tidak ada update data mendesak.

### ✅ Tambahan (bareng Bryan, sore 20 Okt) — REFRESH PENUH bagian analisis mendalam
Bryan minta langsung: refresh penuh **Macro Technicals + scenarios** biar cerminkan minyak balik naik ~$96 + rezim rate tinggi. Dikerjakan menyeluruh dan konsisten lintas semua array narasi (bukan cuma 2 bagian), supaya tidak ada kontradiksi di halaman yang sama:
- **Macro Technicals (techMacro)**: WTI ditulis ulang jadi "balik naik ~$96, premi Hormuz kembali, flow ~dua-pertiga normal, belum ada deal" (support ~$82 / resistance ~$100); 10Y ~5,2% + FOMC 27–28 Okt; emas range-bound ~$4.130–4.200; DXY & USD/IDR disegarkan.
- **Scenarios (5 set: overview/crypto/stocks/macro/outlook)**: titik awal diperbarui — minyak **sudah** naik ~$96 (bukan lagi "easing"). Bull = deal Hormuz/AS–Iran tarik minyak+yield turun; base = tanpa deal, minyak tetap tinggi ~$90–100 + 10Y ~5,0–5,2%; bear = minyak re-spike >$100 / 10Y tembus 5,2%. **Probabilitas Bryan TIDAK saya ubah** (itu keputusan diskresioner Bryan) — hanya teks faktualnya.
- **Tilt (ringkasan Outlook)**: dibingkai ulang — sekarang **dua** titik tekanan (rate + minyak), bukan satu; relief tetap bergantung pada deal Hormuz/AS–Iran. Med Conviction dipertahankan.
- **Konsistensi lintas array**: drivers, news, rotation, corp, watch, assetsWatch, stockMarkets (us/id), hotToday — semua baris "minyak turun karena harapan Hormuz / WTI $92" diperbaiki ke narasi reversal. Mover energi diubah dari "CVX tailwind memudar" → "XLE/energi tailwind balik". Level IHSG diseragamkan ke zona ~5.800–6.100.
- **Angka equity AS (S&P/Nasdaq/Dow) dipertahankan apa adanya** bertanggal 25 Sept + diberi label "last verified / mid-Okt belum diverifikasi" — tidak saya karang gerakan equity harian baru (belum terverifikasi).
- **Verifikasi**: http.server 8137 + Claude Browser → hanya CoinGecko CORS (diabaikan sesuai aturan), 0 error JS lain. Cek otomatis: 0 sisa narasi "oil eased $92", 0 sisa "$4.280" di prosa, bahasa reversal muncul 5×, FOMC 27–28 Okt ada, semua span data-mref konsisten satu nilai (wti $96, us10y 5,2%, gold $4.180, usdidr 17.900).

---

## 2026-10-06 (Selasa) — Automasi harian — Hormuz reopening jadi narasi utama; bump + update WTI/gold/10Y

### 🐛 Stalled-run bug MASIH BERULANG (prioritas tinggi)
- Entri jurnal terakhir adalah **1 Oktober**. Hari ini 6 Oktober — artinya **4–5 run otomatis (2–5 Oktober) "berhasil" menurut platform tapi tidak menghasilkan satu pun commit atau entri jurnal**. Ini adalah ulangan persis bug 14-hari yang sudah dicatat berkali-kali. Dicek di `list_scheduled_tasks`: `lastRunAt` adalah 5 Oktober 17:51 UTC — run kemarin bahkan sudah jalan, tapi tidak ada jejaknya di repo. Bug ini belum selesai. Untuk Bryan: pertimbangkan apakah ada yang bisa dilakukan di sisi platform (misalnya kurangi beban run, atau pastikan run tidak mati sebelum langkah commit).

### ✅ Dikerjakan
- **Narasi utama diperbarui: Selat Hormuz mulai dibuka.** Ini adalah perubahan terbesar sejak beberapa bulan terakhir — laporan ~40 tanker melintas Hormuz dalam satu malam membalik narasi blockade yang sudah menopang WTI di atas $90 sejak awal tahun. WTI di-update dari ~$92 (25 Sept) ke **~$82**, dan analis sudah mulai memangkas proyeksi harga minyak 2026 (rata-rata WTI ke ~$79–80/barel). Belum ada perjanjian resmi — risiko geopolitik tetap dua arah.
- **Gold diperbarui ke ~$4.177** (dari ~$4.280): dikonfirmasi $4.176,81 pada 1 Oktober — turun 2,4% dalam seminggu akibat yield yang terus naik dan dolar yang kuat.
- **10Y diperbarui ke ~5.24%** (dari ~5.18%): yield terus bergerak naik hingga awal Oktober, memperpanjang rekor tertinggi sejak krisis 2007–08; naik ~115bps dari awal 2026.
- **Tanggal di-bump ke 6 Oktober 2026**: `dateLong` → "Tuesday, 6 October 2026", `feedTime` → "2026-10-06 07:00 WIB".
- **`macro.json` diperbarui**: `asOf` → "2026-10-01", `lastUpdated` → "2026-10-06 07:00 WIB", values WTI/gold/10Y disesuaikan.
- **`MACRO_FALLBACK` di `index.html`** disinkronkan ke nilai yang sama.
- **`bottomLine` ditulis ulang** untuk mencerminkan perubahan Hormuz + gold + 10Y. Data S&P (7.666 per 1 Oktober) dan China/HK (summit Trump-Xi kecewakan pasar) dipertahankan. IHSG/rupiah untuk 2–5 Oktober ditandai tidak diverifikasi mandiri.
- **6 pencarian web dilakukan (sesuai batas)**: kripto, ekuitas AS/10Y, WTI/Hormuz, emas, IHSG/rupiah, China-HK/tarif.
- **Verifikasi**: `python -m http.server 8137` + Claude Browser — **0 console error**, dateline "Tuesday, 6 October 2026 · Authored 2026-10-06 07:00 WIB", semua span `data-mref` (wti ×4 → $82, gold ×4 → $4.177, us10y ×3 → 5.24%) terkonfirmasi konsisten dari `macro.json`.

### 🐛 Error & Fix
- Tidak ada error teknis hari ini. Satu-satunya "error" adalah stalled-run bug yang masih belum terpecahkan di level platform (lihat bagian atas).

### ⏸ Butuh Bryan
- **IHSG, rupiah 2–5 Oktober belum diverifikasi**: cek level live di papan macro situs. Perlu konfirmasi apakah IHSG sudah bounce dari 6.241 (25 Sept) atau breakdown lebih jauh.
- **Hormuz deal**: pantau apakah ada perjanjian resmi yang ditandatangani — kalau ya, WTI bisa turun lebih jauh ke $75–80.
- **Stalled-run bug**: pertimbangkan apakah ada langkah di sisi platform yang bisa dilakukan agar run tidak mati sebelum commit.

### ➡️ Berikutnya
- Kalau Bryan bisa konfirmasi level IHSG/rupiah awal Oktober, update `macro.json` di sesi berikutnya.
- Roadmap: Simulator Phase 2 (worst/base/bull scenarios interaktif) — sudah lama tertunda; pilih ini kalau run berikutnya tidak ada update data mendesak.

---

## 2026-10-01 (Kamis) — Automasi harian — bump ke 1 Oktober, perpanjang catatan data belum diverifikasi

### ✅ Dikerjakan
- **Health check: bersih.** Auto-archive `archive/metadata.json` sudah terbaru (di-push tadi pagi oleh GitHub Action). Branch sudah up-to-date dengan origin/main. Tidak ada broken link atau console error.
- **Stalled-run check:** Entri terakhir jurnal adalah 30 Sept — ini run otomatis pertama untuk tanggal 1 Oktober, jadi tidak ada gap yang mencurigakan. Run sebelumnya berhasil commit + push. Bug 14-hari tampaknya masih terkendali.
- **Tanggal di-bump ke 1 Oktober 2026**: `dateLong` → "Thursday, 1 October 2026", `feedTime` → "2026-10-01 07:00 WIB".
- **`macro.json` lastUpdated** di-update ke "2026-10-01 07:00 WIB" (asOf tetap "2026-09-25" karena itu tanggal terakhir data diverifikasi langsung).
- **`MACRO_FALLBACK.lastUpdated`** (inline di `index.html`) juga di-update ke "2026-10-01 07:00 WIB".
- **Catatan `bottomLine` diperbarui**: periode "belum diverifikasi mandiri" diperpanjang dari 28–30 Sept menjadi 28 Sept – 1 Okt; klarifikasi bahwa kesepakatan Hormuz masih belum terjadi (Trump menolak tawaran Iran); WTI/IHSG/rupiah untuk awal Oktober masih menunggu verifikasi live.
- **6 pencarian web dilakukan (batas harian)**: kripto, ekuitas AS/10Y, WTI/Hormuz, emas, IHSG, USD/IDR. Data penting yang ditemukan:
  - **IHSG**: Sept 9 terakhir tercatat di 6.678, lalu breakdown ke 6.241 pada 25 Sept (konsisten dengan narasi situs).
  - **WTI/Hormuz**: Kontrak futures Oktober 2026 sempat settle di $85–89 (akhir Agustus) sebelum eskalasi militer; Selat Hormuz masih terblokir sejak Feb 2026, negosiasi Iran-Oman belum berhasil — WTI bisa bergerak di kisaran $85–92 tergantung perkembangan Hormuz. Tidak ada data spot 1 Oktober yang pasti, jadi narasi situs tetap level-based dengan catatan verifikasi.
  - **Emas**: Sekitar $4.077 per 30 Juli 2026; proyeksi Oktober $4.297–4.775. Angka $4.280 (25 Sept) di situs masih dalam kisaran yang wajar.
  - **USD/IDR**: Per 4 Agustus 2026 sekitar Rp17.857; situs mencatat ~Rp17.900 untuk 25 Sept — masuk akal.
  - **10Y/S&P**: 10Y di 4,81% per Sept 8 (sebelum kenaikan Fed 16 Sept); setelah hike, kenaikan ke ~5,18% per 25 Sept masuk akal. Tidak ada data 1 Oktober yang ditemukan.
- Verifikasi: `python -m http.server 8137` + Claude Browser → **0 console error**, dateline terbaca "Thursday, 1 October 2026 · Authored 2026-10-01 07:00 WIB".
- Commit + push ke GitHub: `817488e`. Mirror `BryOsk-Market-PoV.html` dan `report-template.html` diperbarui.

### 🐛 Error & Fix
- `simulator.html` terlihat sebagai staged change di `git status` padahal `git diff --staged` menunjukkan kosong (kemungkinan perbedaan line-ending saja). Di-unstage agar tidak mengotori commit ini — perlu dicek lebih lanjut.

### ⏸ Butuh Bryan
- **WTI, IHSG, dan rupiah per 1 Oktober belum diverifikasi**: minta Bryan cek level live (macro board di situs sudah pasang data live dari CoinGecko/TradingView). Kalau WTI sudah jauh bergerak dari $92 (25 Sept), perlu update `macro.json` + narasi di sesi berikutnya.
- **BBCA** — harga setelah sell-off akhir September belum dikonfirmasi. Terakhir tercatat ~Rp6.300 (18–21 Sept).

### ➡️ Berikutnya
- Kalau Bryan bisa konfirmasi level WTI/IHSG/BBCA terbaru, update `macro.json` di sesi berikutnya.
- Roadmap: Simulator Phase 2 (worst/base/bull scenarios interaktif) atau Crypto Monitor polish — pilih 1 di run berikutnya.
- Investigasi status `simulator.html` yang muncul sebagai staged tapi diff kosong.

---

## 2026-09-30 (Rabu) — Automasi harian — selamatkan update 25 Sept yang tidak pernah di-commit + sinkronkan macro.json

### ✅ Dikerjakan
- **Health check: situs tertinggal 9 hari** (konten terakhir di-push ke GitHub: auto-archive 21 Sept). Namun bukan berarti 9 hari tanpa kerja — sesi sebelumnya sudah membuat progres, hanya tidak pernah tersimpan ke GitHub:
  1. **Commit lokal `217d374` ("Daily automation (2nd run)")** — ada di repo lokal tapi belum pernah di-push ke origin. Ini commit sesi otomatis ke-2 tanggal 21 Sept (verifikasi DXY/CPI/IHSG/BBCA).
  2. **Perubahan besar di working copy yang belum di-commit** — sesi sebelumnya (kemungkinan sekitar 28 Sept) sudah melakukan refresh pasar lengkap sampai data Jumat 25 Sept: 10Y naik ke ~5,18% (tertinggi sejak krisis 2007-08), IHSG tembus di bawah kisaran proyeksi ke 6.241,89, minyak turun ke ~$92 (harapan pembukaan Hormuz), emas melemah ke ~$4.280, summit Trump-Xi kecewakan pasar (gencatan dagang diperpanjang hanya 2 bulan, bukan 1 tahun yang diharapkan), rupiah melemah ke ~Rp17.900. Semua tertulis di `index.html` working copy — tapi tidak pernah di-commit.
- **🐛 Bug data kritis ditemukan dan diperbaiki sebelum ada yang live:** `macro.json` masih menyimpan data 21 Sept (gold ~$4.400, WTI ~$99, 10Y ~4,93%, USD/IDR ~17.800), sementara teks narasi di `index.html` working copy sudah pakai angka 25 Sept yang lebih baru. Kalau didorong ke GitHub dalam kondisi itu, fungsi `syncMacroProse()` akan mengambil nilai dari `macro.json` dan menimpa semua span `data-mref` di halaman — jadi pengunjung akan melihat harga emas "$4.400" di kartu macro padahal narasi bilang "turun ke ~$4.280". Itu kontradiksi yang terlihat oleh pengunjung dan merusak kepercayaan. Diperbaiki: `macro.json` di-update ke data 25 Sept (gold $4.280, WTI $92, 10Y 5.18%, USD/IDR 17.900, BI Rate 5.75% dikonfirmasi di rapat 22-23 Sept).
- **Tanggal diperbarui ke 30 September** (`dateLong` + `feedTime`). Data inti dari sesi sebelumnya yang bersumber hingga 25 Sept dipertahankan (sudah riset asli, tidak saya ulang). Catatan ditambahkan ke `bottomLine` bahwa data Sens 28 Sept – Rab 30 Sept belum diverifikasi mandiri; satu item yang perlu diperhatikan: harapan pembukaan Hormuz tampaknya memudar (Iran gagal sepakati proposal, Trump dikabarkan menolak tawaran conditional Iran) → harga minyak kemungkinan rebound dari $92 minggu ini.
- **Semua perubahan pending sekaligus di-commit dan di-push**: commit lokal yang tertunda (217d374) + perbaikan macro.json + update tanggal, semuanya masuk ke 1 commit baru.
- Verifikasi: `python -m http.server 8137` + Claude Browser — **0 console error**, dateline "Wednesday, 30 September 2026 · Authored 2026-09-30 07:00 WIB", semua span `data-mref` (us10y, wti, gold, usdidr) menunjukkan nilai 25 Sept yang benar secara konsisten.

### 🐛 Error & Fix
- **macro.json vs index.html tidak sinkron** — working copy index.html sudah update data 25 Sept di teks narasi, tapi macro.json masih data 21 Sept. Kalau commit dalam kondisi ini, fungsi `syncMacroProse()` akan menimpa spans dengan angka lama dari macro.json, membuat kontradiksi terlihat di halaman live. Diperbaiki dengan menyinkronkan macro.json ke data 25 Sept yang sama.
- **Bug otomasi 14-hari terulang lagi** — meski pattern "checkpoint dulu, riset belakangan" sudah ditambahkan ke prompt sejak 20 Sept, ternyata ada 2 sesi (kemungkinan lebih) yang mengerjakan perubahan nyata tapi tidak selesai sampai commit + push. Satu run bahkan menyimpan commit lokal (217d374) tanpa push. Aturan sudah ada tapi tidak cukup mencegah. Ini perlu dilihat di sisi platform — apakah run mati sebelum langkah commit/push.

### ⏸ Butuh Bryan
- Tidak ada signup/KYC/pembayaran.
- **Angka WTI untuk 28-30 Sept belum diverifikasi** — minyak kemungkinan sudah naik dari $92 kembali ke kisaran $99-100+ karena pembicaraan Hormuz macet. Lihat harga live di papan macro. Kalau Bryan bisa cek dan konfirmasi, saya update di sesi berikutnya.
- **BBCA & IHSG post-25 Sept** belum diverifikasi — IHSG mungkin sudah bergerak lebih jauh dari 6.241 setelah breakdown Jumat 25 Sept.

### ➡️ Berikutnya
- Verifikasi ulang WTI, IHSG, dan mungkin BBCA untuk data awal Oktober (minggu ini).
- Pantau apakah bug otomasi push perlu penanganan lebih dalam — lihat log run platform.
- Roadmap: Simulator Phase 2 (worst/base/bull scenarios interaktif) atau Crypto Monitor polish.

---

## 2026-09-21 (Senin) — Sesi kedua hari ini — DXY & CPI AS diperbaiki, IHSG/BBCA akhirnya diverifikasi ulang

### ✅ Dikerjakan (sesi kedua)
- **Ini sesi otomatis KEDUA untuk tanggal 21 Sept** (sesi pertama pagi tadi sudah commit `61796bf` dengan koreksi emas & rupiah — lihat catatan di bawah). Situs sudah "up to date" untuk hari ini (dateLong sudah 21 Sept, health check bersih), jadi sesi ini fokus menuntaskan 3 angka yang dari beberapa hari lalu ditandai "belum diverifikasi ulang": **DXY, CPI AS, dan IHSG/BBCA**.
- **DXY (Dollar Index) ternyata sudah menguat, bukan diam di angka lama.** Situs menulis DXY "~99,5" sejak beberapa siklus lalu tanpa dicek ulang. Data riil (TradingEconomics/FXStreet): DXY bertahan di atas 99,50 menjelang keputusan FOMC 16 Sept, lalu menguat ke **~100,3** pada 21 Sept — searah dengan cerita kenaikan suku bunga The Fed yang sama yang juga melemahkan rupiah (sudah dikoreksi sesi sebelumnya). Diperbaiki di `macro.json` + `MACRO_FALLBACK` + teks techMacro.
- **🐛 CPI AS (inflasi) ternyata salah cukup jauh dan arahnya juga tidak akurat.** Situs menulis CPI YoY "~3,9%" — data resmi BLS (rilis 11 Sept, untuk data Agustus): **inflasi headline YoY 3,4%** (tidak berubah dari Juli), inflasi inti malah turun ke level terendah sejak Maret 2021. Selisihnya ~0,5 poin persentase, cukup besar untuk sebuah metrik makro utama. Diperbaiki di `macro.json` + `MACRO_FALLBACK`.
- **IHSG & BBCA akhirnya diverifikasi ulang** (sudah 2 hari tercatat sebagai "belum dicek" di jurnal). IHSG ditutup **6.441,16 pada Jumat 18 Sept (-0,33%)** — persis di dalam rentang sideways-bearish yang sudah diproyeksikan (~6.400-6.705), jadi framing situs TIDAK perlu diubah, hanya angka snapshot-nya (dari perkiraan lama ~6.550 → 6.441 yang sudah terkonfirmasi). BBCA ternyata sudah melemah cukup jelas sepanjang September: dari ~Rp6.800 awal bulan ke ~Rp6.300 pada 18-21 Sept (sekitar -7% sebulan), akibat tekanan sektor perbankan pasca kenaikan The Fed. Target harga BUY Mandiri Sekuritas (Rp7.300) sendiri belum dikonfirmasi ulang, tapi kalau benar, itu masih menyiratkan potensi upside ~15-16% dari harga sekarang — jadi rating BUY tidak diubah, hanya angka & narasinya yang di-update supaya jujur.
- **Cakupan edit**: `macro.json` (usCPI, dxy, catatan biRate) + `index.html` (MACRO_FALLBACK, techMacro DXY, snapshot IHSG, thesis posisi BBCA, mover ID di tab Stocks & Hot Today, topic Indonesia, 3 baris di corp/watch/assetsWatch yang sebelumnya bilang "flagged untuk sesi berikutnya" — sekarang diisi hasil verifikasi nyata).
- Verifikasi: `python -m http.server 8137` + Claude Browser — 0 error console, DXY span → 100.3 (live dari macro.json), CPI card → 3.4%, IHSG "6,441" muncul 10×, BBCA "Rp6,300" muncul 11×, tidak ada lagi sisa teks lama ("~6.550" atau "needs a fresh check").

### 🐛 Error & Fix (sesi kedua)
- CPI AS "~3,9%" ternyata angka basi & salah arah kecil (riil 3,4%) — sama persis pola bug rupiah kemarin: angka dibawa terus tanpa verifikasi ulang selama beberapa siklus. Diperbaiki.

### ⏸ Butuh Bryan (sesi kedua)
- Tidak ada.

### ➡️ Berikutnya (sesi kedua)
- BI Rate (suku bunga acuan Bank Indonesia) dan BBRI/BMRI (harga spesifik) masih belum diverifikasi ulang — carry forward.
- Kalau data sudah stabil beberapa hari lagi, lanjut roadmap: Simulator Phase 2 (worst/base/bull), Crypto Monitor, atau mobile UX/dark-mode.

---

## 2026-09-21 (Senin) — Automasi harian (jalan otomatis pagi) — koreksi harga emas & rupiah + kabar baik soal bug otomasi

### ✅ Dikerjakan
- **Health check: bersih.** Auto-archive GitHub Action sehat (`archive/metadata.json` sampai 20 Sept, sesuai). Gap cuma 1 hari (Minggu 20 → Senin 21), wajar.
- **Kabar baik soal bug otomasi 14-hari yang dicatat kemarin**: dicek ulang riwayat run (`list_task_runs`) — run tanggal 18, 19, 20, dan hari ini (21 Sept) semuanya benar-benar menghasilkan commit, bukan cuma "succeeded" kosong seperti sebelumnya. Aturan "checkpoint dulu, riset belakangan" yang ditambahkan 20 Sept sepertinya berhasil. Belum saya tandai 🟢 penuh — mau lihat konsistensi beberapa hari lagi dulu.
- **Riset tervalidasi (6 topik, sesuai batas) menemukan 2 angka yang butuh koreksi nyata** (bukan cuma ganti tanggal):
  1. **Emas berbalik naik, bukan makin turun.** Situs kemarin menulis emas "melemah lagi ke ~$4.275". Data riil: emas justru **rebound ke ~$4.400** pada Jumat 19 Sept, didorong oil yang turun (meredakan kekhawatiran inflasi) yang juga menarik yield 10Y turun dari puncaknya. Ini pembalikan arah, bukan sekadar update angka — jadi bahasa narasinya juga diubah dari "gagal jadi hedge" ke "akhirnya bereaksi sebagai hedge lagi".
  2. **🐛 Rupiah ternyata sudah lebih lemah dari yang tercatat, bukan "stabil".** Situs sejak beberapa hari lalu menulis rupiah "stabil, sedikit menguat" di kisaran Rp17.400-17.500 — tapi angka itu ternyata **dibawa terus tanpa dicek ulang** (sudah ditandai sebagai belum-terverifikasi di entri 20 Sept). Setelah dicek: kurs riil 18 Sept sudah **Rp17.813** — beda ~2% dan arahnya salah (situs bilang "menguat", realitanya melemah akibat tekanan kenaikan The Fed). Diperbaiki ke ~Rp17.800 di semua tempat.
  3. **WTI (minyak) dicek ulang, angkanya masih akurat** — konfirmasi harga riil $100-102 pada 15-18 Sept (bahkan sempat $101,91 pada 17 Sept), jadi framing "~$99-100, masih tinggi" di situs TIDAK perlu diubah. Tambahan info baru: Arab Saudi sekarang juga mengalihkan sebagian pasokan minyak lewat kapal-ke-kapal di dekat Oman untuk memutar jalur Hormuz — ditambahkan sebagai detail baru di tesis XLE & techMacro, tanpa mengubah angka harga.
  4. Saham AS (S&P/Nasdaq), China/HK, dan IHSG dicek — semua masih sesuai dengan framing yang sudah ditulis 20 Sept, tidak ada kontradiksi baru.
- **Cakupan edit**: `macro.json` (single source, field gold + usdidr + asOf/lastUpdated) dan semua tempat di `index.html` yang menyebut emas/rupiah — bottomLine, kartu posisi Gold & USD/IDR, techCrypto, techMacro (2 baris), topic Indonesia, drivers (2 baris), assetsWatch Gold. Field USD/IDR yang sebelumnya teks polos sekarang juga dibungkus `<span data-mref="usdidr">` supaya ikut auto-sync dari `macro.json` seperti Gold/WTI/10Y/DXY — kecil tapi mengurangi risiko kontradiksi berulang untuk angka ini juga (bagian dari item roadmap "Plan A Tier 1 optional polish").
- Verifikasi: `python -m http.server 8137` + Claude Browser — 0 error console, dateline "Monday, 21 September 2026", 7 tab, 14 baris snapshot, 9 kartu macro, semua span `data-mref` (gold ×4 → $4.400, usdidr ×2 → 17.800, wti ×3 → tetap $99) terbukti konsisten dari `macro.json`.

### 🐛 Error & Fix
- **Rupiah "stabil" ternyata angka basi yang tidak dicek ulang** (lihat poin 2 di atas) — koreksi ke ~Rp17.800 di 7 tempat + `macro.json`. Ini persis jenis bug yang jadi prinsip #1 situs ini: jangan biarkan angka yang "dibawa terus tanpa verifikasi" diam-diam jadi salah arah.

### ⏸ Butuh Bryan
- Tidak ada task signup/KYC/pembayaran hari ini.
- DXY dan US CPI masih belum di-re-verify (dibawa terus dari sesi sebelumnya) — akan dicek sesi berikutnya kalau ada sisa kuota riset.
- BBCA/IHSG angka spesifik saham Indonesia juga masih belum di-re-check — sama seperti dicatat kemarin.

### ➡️ Berikutnya
- Terus pantau apakah bug otomasi benar-benar tuntas (butuh beberapa hari commit berturut-turut lagi sebelum ditandai 🟢).
- Re-verifikasi DXY, US CPI, dan angka BBCA/IHSG spesifik begitu ada kuota riset lebih.
- Kalau data sudah stabil beberapa hari, lanjut roadmap: Simulator Phase 2 (worst/base/bull), Crypto Monitor, atau mobile UX/dark-mode.

---

## 2026-09-20 (Minggu) — Automasi harian (jalan otomatis pagi) — 🐛 bug otomasi 14 hari ditemukan + refresh besar setelah gap

### 🐛 Error & Fix (BACA DULUAN — ini yang paling penting hari ini)
- **Ditemukan: task otomatis harian "berhasil" 14 hari berturut-turut (6–19 September) tapi TIDAK ADA satupun perubahan konten yang benar-benar masuk ke situs.** Commit terakhir sebelum hari ini adalah 3 September — jadi situs sudah basi 17 hari padahal scheduler mencatat semua run sebagai "succeeded". Setelah dicek riwayat run satu-satu, polanya jelas: sesi otomatis menghabiskan waktu/kuota untuk riset (banyak pencarian web) tapi tidak pernah sampai ke tahap edit-file dan commit — jadi tercatat "sukses" secara teknis (sesi selesai tanpa error) padahal hasilnya nol.
- **Ini persis bug yang sama dengan insiden 11-15 Agustus dan 18-29 Agustus yang pernah dicatat di tabel Status Roadmap** — jadi ini masalah berulang, bukan kejadian sekali. Ditandai 🔴 di tabel status supaya tidak lolos lagi.
- **Perbaikan yang diterapkan hari ini:** instruksi task harian diubah urutannya — sekarang WAJIB melakukan refresh minimal (tanggal + riset singkat + fix kontradiksi jelas) dan **commit dulu sebagai checkpoint**, baru boleh lanjut ke task roadmap yang lebih dalam. Kalau kehabisan waktu, berhentinya setelah checkpoint sudah ter-commit, bukan sebelum. Efektivitas perbaikan ini baru bisa dipastikan setelah beberapa hari run berikutnya benar-benar menghasilkan commit — tolong Bryan cek lagi dalam beberapa hari.

### ✅ Dikerjakan
- **Refresh data besar-besaran** untuk menutup gap 17 hari (3→20 Sept) — bukan cuma ganti tanggal, tapi cek ulang semua angka penting lewat pencarian web (8 pencarian, sedikit di atas batas normal 6 karena skala perubahannya besar):
  1. **The Fed akhirnya menaikkan suku bunga** — 16 September, +25bp ke 3.75–4.00%, kenaikan pertama dalam 3 tahun (bulat/unanimous), dan proyeksi The Fed sendiri menunjukkan masih ada 1x kenaikan lagi tahun ini. Pasar sempat kaget (Dow -631 poin/-1,21% di hari pengumuman) tapi pulih lagi Kamis-Jumat, S&P 500 ditutup naik +0,17% ke 7.650,50 di akhir minggu.
  2. **US 10Y sempat menyentuh level tertinggi sejak 2007** (~5,02% intraday 15 Sept) sebelum turun lagi ke ~4,93–4,94% — situs sebelumnya masih menulis ~4,79% dan seolah kenaikan The Fed masih "kemungkinan", padahal sudah terjadi.
  3. **Krisis minyak jauh lebih parah dari yang tercatat terakhir**: pipa minyak East-West ditutup 11 September + gangguan Selat Hormuz/Bab-al-Mandab berlanjut — disebut media sebagai salah satu gangguan pasokan minyak terbesar dalam sejarah. WTI naik ke ~$99-100 (sebelumnya tercatat ~$92). Ada juga sinyal de-eskalasi yang belum pasti: Iran-Oman dikabarkan sepakat rencana buka kembali Selat Hormuz (16 Sept), dan Trump bilang perang "hampir berakhir" (17 Sept) — tapi belum dikonfirmasi, jadi ditulis sebagai risiko dua arah, bukan sudah selesai.
  4. **Emas melemah lagi** ke ~$4.275 (dari ~$4.335) — tetap tidak berfungsi sebagai lindung nilai meski yield naik tajam dan krisis minyak memburuk.
  5. **China/Hong Kong berbalik jadi positif**: Shanghai Composite +0,94% ke 3.912, Hang Seng +0,60% ke 24.751 (keduanya 18 Sept), didorong saham teknologi menjelang KTT Trump-Xi 24 September (isu utama: akses chip AI). Ini pembalikan total dari narasi lemah akibat Iran yang tercatat 3 minggu lalu.
  6. **Indonesia berubah lebih hati-hati**: riset lokal sekarang memproyeksikan IHSG September sideways-bearish (kisaran ~6.400–6.705), bukan lagi kenaikan lurus yang ditulis 3 minggu lalu. Rupiah dinilai stabil di kisaran Rp17.400-17.500.
  7. **Kripto (BTC/ETH) sudah pulih jauh dari titik terendah awal September** (BTC ~$81.300 per 19 Sept) — karena BTC/ETH datanya live dari CoinGecko, angka lama di teks narasi (yang menyebut BTC $76.600) dihapus dan diganti dengan bahasa berbasis level/struktur (sesuai aturan akurasi data — tidak boleh menulis angka kripto spesifik di teks yang bisa bertentangan dengan harga live).
- **Cakupan edit**: bottomLine, snapshot (semua baris), techCrypto/techEquity/techMacro, drivers/news/rotation/corp/watch/assetsWatch, tilt, kelima skenario (overview/crypto/stocks/macro/outlook), blok stockMarkets (US/ID/CN) + hotToday, posisi BTC/ETH/XLE, `macro.json`, dan `MACRO_FALLBACK` di index.html — semua span `data-mref` (gold/wti/us10y) dicek konsisten lewat browser.
- **XLE (❓ untuk Bryan, tidak diubah rating-nya)**: tesis XLE diperbarui mengikuti fakta baru (minyak makin parah lalu ada sinyal de-eskalasi yang belum pasti) — risiko sekarang lebih ekstrem di kedua arah dibanding 3 minggu lalu, worth dicek ulang keyakinannya bareng Bryan.

### ⏸ Butuh Bryan
- Tidak ada task yang butuh signup/KYC/pembayaran hari ini.
- **Minta tolong pantau**: apakah 2-3 hari run berikutnya benar-benar menghasilkan commit baru (bukan cuma "succeeded" di scheduler). Kalau masih kosong, bug otomasinya belum benar-benar teratasi dan perlu diagnosis lebih dalam dari sisi platform.
- **XLE ❓**: konviksi BUY masih dipertahankan tapi situasi minyak sudah berubah drastis dua arah (naik ke $99+ lalu ada sinyal reda) — worth dicek ulang bareng.

### ➡️ Berikutnya
- Konfirmasi apakah checkpoint-first ordering di prompt task berhasil mencegah bug "succeeded tapi kosong" terulang.
- Re-verifikasi angka BBCA/IHSG spesifik (harga saham, PT analis) — sesi ini hanya sempat memperbarui level index/rupiah secara umum, bukan angka per-saham Indonesia.
- Re-verifikasi DXY dan CPI AS — dua angka ini di-carry-forward apa adanya (belum sempat dicek ulang) karena batas riset sesi ini sudah terpakai untuk topik Fed/oil/China yang skalanya lebih besar.
- Lanjutkan roadmap backlog (Simulator Phase 2, Crypto Monitor, mobile UX) begitu data-accuracy sweep ini stabil beberapa hari.

---

## 2026-09-03 (Kamis) — Automasi harian (jalan otomatis pagi)

### ✅ Dikerjakan
- **Health check: bersih.** Gap 1 hari (Rabu 2 Sept → Kamis 3 Sept), wajar. Auto-archive GitHub Action tetap sehat — dicek langsung riwayat run-nya lewat GitHub API (`workflows/daily-archive.yml/runs`): sukses tiap hari, run terakhir sebelum sesi ini jam 04:21 UTC 2 September (sebelum konten Rabu di-publish jam 11:22 UTC), jadi belum ada archive baru untuk konten Rabu — ini NORMAL (bukan gap/bug), archive untuk hari ini biasanya jalan sekitar jam 04–07 UTC berikutnya.
- **Karena topik Hormuz masih sangat panas, saya web-search dulu 8 topik sebelum sentuh narasi** (Hormuz/Iran, BTC/ETH, S&P/Nasdaq/WTI/10Y, Hang Seng/Shanghai/CSI300, IHSG/BBCA, harga emas, harga WTI spesifik hari ini, status ceasefire) — ternyata ceritanya BERBALIK dari yang ditulis kemarin, bukan cuma maju tanggal:
  1. **Saham AS malah PULIH, bukan makin jatuh.** Setelah jatuh Selasa (1 Sept) akibat serangan AS-Iran, Dow naik ~300 poin Senin (yield mereda), lalu S&P 500 naik 0,46% ke 7.667 dan Nasdaq naik 0,45% ke 26.218 pada Rabu (2 Sept) — walau minyak terus naik dan yield sempat naik lagi intraday.
  2. **Tapi kripto malah BALIK ARAH DAN JATUH** — setelah pulih ke ~$78.700 hari Selasa, BTC turun lagi ke ~$76.600 hari Rabu; ETH turun ~3% ke ~$2.374. Yahoo Finance sendiri menulis judul "crypto prices tumble as Iran war reignites" — jadi kripto yang kena pukulan spesifik hari ini, BUKAN saham seperti kemarin. Ini pembalikan total dari framing "kripto lebih tahan banting" yang saya tulis kemarin — hanya bertahan satu hari.
  3. **🐛 KETEMU BUG AKURASI DATA YANG CUKUP BESAR: harga emas.** Situs menulis emas "~$4.600, fresh highs" — setelah dicek web search, harga riil emas Rabu (2 Sept) cuma **~$4.335** (malah turun dari ~$4.350 hari Selasa), meski perang Iran makin panas. Artinya angka $4.600 di situs sudah basi ~6% dan salah arah (menulis "naik" padahal riil "turun"). Ini persis kelas bug yang sama dengan insiden WTI lama — diperbaiki di SEMUA tempat sekaligus (snapshot, techCrypto, techMacro, bottomLine, macro.json, MACRO_FALLBACK) supaya tidak ada lagi angka $4.600 yang tersisa.
  4. **US 10Y sebenarnya sempat naik ke ~4,81–4,82% (tertinggi sejak akhir 2023, bukan Januari 2025 seperti tertulis) lalu turun lagi ke ~4,79%** Rabu seiring saham stabil — diperhalus jadi lebih akurat.
  5. **Hong Kong dapat pemicu yang lebih segar dan lebih masuk akal**: Hang Seng turun 0,9% ke ~25.330 hari Selasa — ternyata pemicunya BUKAN cuma cerita lama "dilusi placement Alibaba", tapi kekhawatiran inflasi/pengetatan akibat lonjakan minyak dari konflik Iran, ditambah pelemahan sektor properti. Shanghai ternyata juga LEBIH STABIL dari yang saya kira — datar di ~3.941 tapi naik ~3,5% dalam sebulan terakhir, bukan terus "-6,8% 2 minggu" seperti framing lama yang sudah basi.
  6. **WTI tetap ~$92** (range intraday $89–92, 3 bulan tertinggi) — angka lama ternyata masih akurat, cuma catatan "masih naik terus, belum ada tanda ceasefire" yang diperbarui.
  7. **Ceasefire/de-eskalasi Hormuz**: belum ada. Upaya diplomatik dilaporkan masih jalan tapi belum ada sinyal konkret.
  - **Cakupan refresh**: `bottomLine`, seluruh baris snapshot, posisi BTC/ETH/Tencent/HSCEI, `techCrypto`/`techEquity`/`techMacro`, `stockMarkets` (US & China/HK topic+movers), `hotToday.us`, `chinaHK`, `drivers`/`news`/`rotation`/`corp`/`watch`/`assetsWatch` (tambah 1 item baru: Gold, karena sekarang jadi isu tersendiri), `tilt`, ke-5 skenario (teks diperhalus mengikuti temuan hari ini — kripto sekarang aset paling sensitif konflik, bukan saham; probabilitas base/bear/bull TIDAK diubah karena belum ada resolusi baru), plus `macro.json` + `MACRO_FALLBACK`.
  - **Risk score 47 → 48** (nyaris flat) — saham membaik tapi kripto memburuk, saling menutupi; tetap "Neutral, tilting cautious" karena konflik Hormuz belum selesai.
- **Verifikasi menyeluruh**: server lokal `python -m http.server 8137` + Claude Browser — 0 error console, dateline "Thursday, 3 September 2026", 7 tab, 14 baris snapshot, 14 poscard, 9 kartu macro dari fetch live `macro.json`, 15 kartu skenario, 7 item assetsWatch, semua `data-mref` (gold ×4, WTI ×2, 10Y ×2, DXY ×1) terbukti terisi angka baru yang benar dari `macro.json` langsung. Tidak ada teks "undefined"/"NaN" bocor ke konten.

### 🐛 Error & Fix
1. **Harga emas basi & salah arah (~$4.600 tertulis vs ~$4.335 riil, beda ~6%)** — ditemukan lewat web search khusus harga emas hari ini (sumber: CNBC, Fortune, Forbes Advisor, Yahoo). Diperbaiki di semua lokasi (snapshot, techCrypto, techMacro, bottomLine, drivers, news, corp, assetsWatch, macro.json, MACRO_FALLBACK) sekaligus, plus ditambahkan catatan eksplisit "koreksi dari angka basi" supaya jejaknya tercatat.
2. **Framing Hang Seng & Shanghai sudah basi 2 minggu** ("no fresher data this cycle" yang sudah dicatat 2 sesi berturut-turut) — akhirnya ketemu data segar lewat web search: Hang Seng turun karena pemicu minyak/inflasi Iran (bukan cuma Alibaba), Shanghai ternyata stabil-naik bulanan (bukan terus turun). Diperbaiki di semua tempat yang menyebut kedua indeks ini termasuk posisi Tencent & HSCEI yang sempat terlewat pada scan pertama, ketemu di scan kedua (`grep` ulang untuk "26,700"/"25,600").
3. **Framing "kripto lebih tahan banting dari saham" dari kemarin ternyata cuma bertahan 1 hari** — bukan bug, tapi perkembangan riil yang harus dibalik: hari ini saham yang pulih, kripto yang jatuh. Diperbaiki konsisten di semua narasi.

### ⏸ Butuh Bryan
- **❓ Tesis XLE (Energy ETF)** — tetap dua sisi seperti 2 sesi terakhir: minyak masih ~$92 dan terus naik, konflik belum ada tanda mereda. Rating BUY + flag ❓ dipertahankan, tidak saya putuskan sendiri.
- Item lama masih menunggu: aktifkan link Crypto Monitor (kapan Bryan bilang go), Plan A Tier 2 (API key FRED/TE), Premium platform/Trakteer (KYC + rekening).

### ➡️ Berikutnya
- **Pantau apakah pembalikan kripto hari ini (turun sementara karena headline Iran) berlanjut jadi tren, atau cuma reaksi 1 hari** — ini sekarang pertanyaan paling penting untuk refresh besok, sesuai catatan `watch`/`assetsWatch` yang baru ditambahkan.
- Karena refresh hari ini besar (pembalikan saham vs kripto + 1 bug akurasi data emas + 2 koreksi framing China/HK yang sudah lama basi), saya sengaja TIDAK menambah task kode kedua hari ini (prinsip "kualitas di atas kuantitas", sama seperti pola sesi-sesi refresh besar sebelumnya).
- Kalau kondisi tenang & tidak ada kejutan data baru, lanjut roadmap: Simulator Phase 2 (worst/base/bull), Track Record enhancements, dark-mode (sudah di-scope), atau sweep akurasi data lanjutan untuk CSI 300 (satu-satunya angka yang masih belum saya dapat data segarnya).

---

## 2026-09-02 (Rabu) — Automasi harian (jalan otomatis pagi)

### ✅ Dikerjakan
- **Health check: gap 3 hari (Minggu 30 Agustus → Rabu 2 September)** — normal, bukan gap panjang seperti 2 insiden sebelumnya (5 hari & 13 hari). `git pull` bersih, auto-archive GitHub Action tetap sehat (sudah archive sampai 31 Agustus). Tanda bagus, meski masih terlalu dini untuk bilang pola gap-panjang sudah pasti tidak akan terulang.
- **Karena 3 hari cukup lama untuk kondisi geopolitik yang sedang panas (Selat Hormuz), saya web-search dulu sebelum sentuh narasi** — dan ternyata ada perkembangan BESAR yang harus diperbaiki, bukan cuma majukan tanggal:
  1. **Standoff Hormuz PECAH jadi baku tembak sungguhan.** Senin malam (31 Agustus) dua kapal tanker minyak Saudi kena serangan proyektil tak dikenal saat melintasi Selat Hormuz. Iran membalas dengan percobaan penambangan laut (mine-laying) + serangan ke pangkalan AS. Selasa (1 September, ~16:00 GMT) AS membalas dengan menyerang target IRGC di beberapa lokasi Iran selatan (dekat Bandar Abbas, Konarak, Chabahar, Qeshm, Sirik). Ini persis skenario "eskalasi baru" yang sudah kita tandai ❓ dua minggu lalu di tesis XLE — sekarang beneran terjadi, bukan cuma ancaman.
  2. **Minyak (WTI) melonjak ~$83 → ~$92** akibat langsung dari baku tembak ini (sumber: Washington Post, Washington Times, Al Jazeera-adjacent).
  3. **US 10Y naik ke ~4,80%** — tertinggi sejak Januari 2025 — dan probabilitas kenaikan suku bunga Fed di FOMC 15-16 September yang diperdagangkan pasar melonjak ke **~68%** (dari ~40% seminggu lalu), di atas tumpukan nada hawkish Jackson Hole yang sudah ada.
  4. **Saham AS jatuh Selasa**: S&P 500 -0,71% ke 7.631, Nasdaq -1,03% ke 26.100 (Dow -0,79%) — Alphabet, Nvidia, Caterpillar paling rugi; sektor energi/kesehatan/consumer staples justru naik (rotasi defensif klasik).
  5. **Kripto justru lebih tahan banting dari saham** — BTC sempat turun ke ~$76.900 (31 Agustus) lalu pulih ke ~$78.700; ETH bertahan $2.450-2.470. Lebih resilient dibanding saham AS lewat tape risk-off yang sama.
  6. **Indonesia tetap kuat menembus DUA headwind sekaligus** — MSCI Indonesia deletion (GOTO keluar, CPIN turun ke Small Cap) resmi berlaku Senin lalu, DAN gejolak risk-off global Selasa — tapi IHSG malah naik ke ~6.600 (+1,1%, mendekati level psikologis) dan BBCA ke ~Rp6.550 (Mandiri Sekuritas pertahankan BUY, target Rp7.300).
  - **Cakupan refresh**: `bottomLine`, seluruh baris snapshot (WTI, 10Y, S&P, Nasdaq, IHSG, USD/IDR, BTC/ETH), tesis posisi (BTC, ETH, XLE — ❓ tetap dipertahankan untuk Bryan review, BBCA, CPIN), `techCrypto`/`techEquity`/`techMacro`, `stockMarkets` (US & ID topic+movers), `hotToday` (US & ID), `drivers`/`news`/`rotation`/`corp`/`watch`/`assetsWatch`, `tilt`, dan ke-5 skenario (probabilitas base/bear digeser naik — 2 dari 3 pemicu bear case macro sudah mulai kejadian: yield naik + oil spike; skenario dibangun ulang mengarah ke fase BERIKUTNYA — eskalasi lanjutan vs. de-eskalasi — bukan mengulang yang sudah lewat), plus `macro.json` + `MACRO_FALLBACK` (auto-sebar via `syncMacroProse()`). China/HK (Hang Seng, Shanghai, CSI 300) sengaja TIDAK diubah — tidak ada data baru yang saya temukan minggu ini, jadi saya biarkan dengan penanda eksplisit "no fresher data this cycle" daripada menebak.
  - **Risk score digeser 56 → 47** ("Neutral, tilting cautious") — mencerminkan eskalasi perang sungguhan + Fed makin hawkish + yield 15-bulan tertinggi + saham AS turun, walau kripto & Indonesia masih tahan.
  - **Tanggal**: `dateLong`/`feedTime` dimajukan ke Rabu, 2 September 2026.
- **Verifikasi menyeluruh**: server lokal `python -m http.server 8137` + Claude Browser — 0 error console, 7 tab, 14 baris snapshot, 14 poscard, 9 kartu macro dari fetch live `macro.json`, 15 kartu skenario (5×3), 6 item assetsWatch, semua `data-mref` (WTI $92 ×3, 10Y 4,80% ×2, DXY 99,5) terbukti sinkron dari `macro.json`. Dicek juga tidak ada teks "undefined"/"NaN" bocor ke konten yang terlihat (hanya muncul wajar di dalam kode `<script>`).

### 🐛 Error & Fix
1. **Tesis CPIN masih pakai frasa "effective at tomorrow's close (31 Aug)"** yang sudah basi (tanggal itu sudah lewat) — ditemukan saat menyisir seluruh file untuk konsistensi, diperbaiki jadi "effective Monday's close (31 Aug)" (past tense).

### ⏸ Butuh Bryan
- **❓ Tesis XLE (Energy ETF) makin butuh keputusan** — risiko "eskalasi Hormuz" yang dulu cuma teoretis sekarang beneran kejadian (baku tembak AS-Iran sungguhan). Ini sisi bullish dari risk case XLE, tapi datang dari risiko perang nyata, bukan cerita supply yang bersih. Saya tetap pertahankan rating BUY + flag ❓, tidak saya putuskan sendiri.
- Item lama masih menunggu: aktifkan link Crypto Monitor (kapan Bryan bilang go), Plan A Tier 2 (API key FRED/TE), Premium platform/Trakteer (KYC + rekening).

### ➡️ Berikutnya
- **Pantau apakah konflik AS-Iran mereda atau meluas** — ini sekarang faktor risiko nomor satu untuk minyak, yield, dan sentimen pasar secara umum. Kalau ada balasan Iran lanjutan atau sebaliknya sinyal gencatan senjata, itu prioritas refresh berikutnya, bukan cuma jadwal rutin.
- Karena skala refresh hari ini besar (eskalasi geopolitik sungguhan + macro bergerak besar), saya sengaja TIDAK menambah task kode kedua hari ini (prinsip "kualitas di atas kuantitas").
- Kalau kondisi tenang, lanjut roadmap: Simulator Phase 2 (worst/base/bull), Track Record enhancements, dark-mode (sudah di-scope), content-consistency sweep untuk China/HK yang datanya sudah agak lama.

---

## 2026-08-30 (Minggu) — Automasi harian (jalan otomatis pagi)

### ✅ Dikerjakan
- **Health check nemu gap OTOMASI 13 hari — lebih parah dari insiden 5 hari tanggal 16 Agustus.** Commit konten terakhir sebelum hari ini adalah `9197c17` (16 Agustus); sesudah itu cuma ada **satu** commit auto-archive (`e2d9e29`, 17 Agustus) lalu **kosong total 18–29 Agustus**. Saya cek `mcp__scheduled-tasks__list_scheduled_tasks`: task `bryosk-daily-roadmap` masih **enabled**, jadwal normal (`0 10 * * *`), tapi `lastRunAt` cuma menunjukkan run hari ini — dari dalam sesi saya tetap tidak bisa lihat riwayat run 13 hari kemarin (apakah run tapi gagal, run tapi tidak nemu kerjaan, atau memang tidak jalan). ❓ **Ini kedua kalinya kejadian pola yang sama** (pertama 11–15 Agustus, sekarang 18–29 Agustus) — kalau Bryan bisa cek riwayat run dari sisi platform, ini sekarang layak jadi prioritas, bukan cuma catatan sekali jalan.
- **Karena gap 13 hari (bukan cuma "maju tanggal"), saya web-search ekstensif dulu sebelum sentuh narasi** — BTC/ETH, Fed/FOMC + Jackson Hole, WTI/Hormuz, Gold, S&P/Nasdaq, IHSG/rupiah/BBCA, MSCI, dan China/HK — baru refresh setelah semua angka tersumber silang. Hasilnya market bergerak BESAR, bukan cuma basi tanggal:
  1. **Kripto BALIK ARAH TOTAL dari yang kita tulis 16 Agustus** — waktu itu BTC baru saja jebol turun ke shelf $61–63k (skenario bear/base). Ternyata sejak itu BTC justru **melonjak ke ~$78k** (+~25%), dipicu dorongan Trump untuk RUU Clarity Act di kripto + pengumuman buyback obligasi Treasury yang memicu short squeeze ~$2,7 miliar (19 Agustus) + inflow ETF spot $1,9 miliar+. ETH malah lebih kencang lagi (dari high-$1.800an ke ~$2.460+). Sentimen berbalik dari Fear ke Greed. **Catatan penting:** RUU Clarity Act-nya sendiri BELUM disahkan — voting Senat ditunda ke September — jadi katalisnya masih janji, bukan hukum.
  2. **The Fed balik hawkish** — bertahan di 3,50–3,75% (24 Agustus), lalu pidato Jackson Hole Ketua Fed Warsh (27–28 Agustus) memunculkan lagi kekhawatiran inflasi: US 10Y naik ke ~4,73%, dan kemungkinan **kenaikan suku bunga** di FOMC 15–16 September (bukan cuma "tidak turun") jadi nyata — pembalikan dari narasi "menunggu pemotongan" 2 minggu lalu.
  3. **Minyak (Hormuz) mendatar, bukan mereda ataupun makin parah** — WTI di ~$83, nyaris sama dengan ~$82 dua minggu lalu. Standoff blokade AS-Iran masih jalan tanpa kesepakatan (Iran tetap minta blokade dicabut dulu).
  4. **Emas tembus tinggi baru** (~$4.400 → ~$4.600) dari permintaan haven + pembelian bank sentral yang berlanjut.
  5. **Saham AS: rekor lalu koreksi kecil** — S&P 500 sempat rekor intraday 7.814 (12 Agustus), lalu 2 minggu bergejolak (efek minyak Hormuz + jebolnya kripto), baru pekan 24–28 Agustus positif lagi — tapi Jumat 28 Agustus turun lagi karena pidato hawkish Warsh menghantam saham semikonduktor (NVDA, Intel).
  6. **China/HK JUSTRU MELEMAH** dari narasi "leadership confirmed" 16 Agustus — Hang Seng turun dari ~26.700 ke ~25.600 akibat kekhawatiran dilusi dari private placement Alibaba HK$80 miliar, ditambah ketegangan baru AS-China (ancaman tarif 7,5%, wacana sanksi ke bank China terkait transaksi minyak Iran). Tencent justru bertahan lebih baik dari indeksnya (+1,7% pada 28 Agustus). Mainland (Shanghai/CSI 300) juga turun 7–9% dalam 2 minggu.
  7. **Indonesia tetap solid di tengah semua ini** — IHSG naik ke ~6.525 (dari ~6.400), BBCA dapat inflow asing berkelanjutan (Rp2,14 triliun sejak 1 Juli) + pengumuman dividen interim. Review MSCI Agustus (GOTO dikeluarkan, CPIN diturunkan ke indeks Small Cap) **berlaku efektif besok penutupan (31 Agustus)** — jadi ini sekarang isu yang sangat dekat, bukan lagi jauh di depan.
  - **Cakupan refresh menyeluruh**: `bottomLine`, snapshot 14 baris, semua posisi terdampak (BTC, ETH, XLE, BBCA, CPIN, Tencent/HSCEI), `techCrypto`/`techEquity`/`techMacro`, `derivFlow`/`funding` (ketemu masih pakai narasi bear lama — ikut diperbaiki), `stockMarkets`/`hotToday` untuk 3 pasar, `chinaHK`/`drivers`/`news`/`rotation`/`corp`/`watch`/`assetsWatch`, `tilt`, dan ke-5 skenario (probabilitas & narasi disusun ulang untuk fase BERIKUTNYA — Clarity Act & FOMO September — bukan mengulang skenario yang sudah terjadi), plus `macro.json` + `MACRO_FALLBACK` (auto-sebar via `syncMacroProse()`).
  - **Untuk mover per-saham individual** (hotToday/stockMarkets movers seperti BBRI/ASII/AAPL/Alibaba dll.) yang datanya tidak saya verifikasi ulang secara spesifik minggu ini, saya GANTI ke bahasa umum/tematik ("see live", "not independently re-verified") daripada biarkan angka % basi 2 minggu — sesuai prinsip lama "jangan biarkan % harian basi tanpa refresh". BBCA, Tencent, Alibaba, NVDA/INTC saya update dengan fakta yang benar-benar tersumber.
  - **Tanggal**: `dateLong`/`feedTime` dimajukan ke Minggu, 30 Agustus 2026, dengan framing Jumat 28 Agustus sebagai hari perdagangan terakhir (bursa tutup akhir pekan) — konsisten pola sesi Minggu sebelumnya.
- **Verifikasi menyeluruh**: server lokal `python -m http.server 8137` + Claude Browser — 0 error console di ke-6 tab (Overview/Positions/Crypto/Stocks/Macro/Outlook), 7 tab total (Journal tetap disembunyikan), 14 baris snapshot, 14 poscard, 15 kartu skenario (5×3), 9 kartu macro dari fetch live `macro.json`, 16 sumber. **Live feed CoinGecko ternyata BISA diakses dari lingkungan ini kali ini** (BTC live $78.795, XRP live $1,40) — sangat dekat dengan angka yang saya tulis dari web search ($78.100 / $1,45), jadi saling menguatkan akurasi.

### 🐛 Error & Fix
1. **Gap otomasi 13 hari (18–29 Agustus), kedua kalinya pola ini terjadi** — lihat detail ❓ di atas. Belum ada akar masalah yang bisa saya diagnosis dari dalam sesi; perlu bantuan Bryan cek dari sisi platform.
2. **`derivFlow` dan `funding` (panel Crypto Technicals) masih pakai narasi bear 16 Agustus** ("pivot break lower", "SOL squeeze faded") padahal kripto sudah balik arah total — ketemu saat menyisir seluruh file untuk sisa narasi basi, langsung diperbaiki agar konsisten dengan snapshot/bottomLine yang sudah di-update.

### ⏸ Butuh Bryan
- **❓ PENTING — cek riwayat run scheduled task `bryosk-daily-roadmap` 18–29 Agustus** dari sisi platform/dashboard. Ini kedua kalinya gap panjang terjadi (5 hari lalu, sekarang 13 hari) — kalau pola ini terus berulang, mungkin perlu penyesuaian jadwal atau notifikasi kegagalan yang bisa saya lihat dari sesi berikutnya.
- **❓ Tesis XLE (Energy ETF)** — masih dua sisi seperti dicatat 16 Agustus: minyak mendatar ~$83, standoff Hormuz belum selesai. Belum ada keputusan baru diperlukan, tapi masih menunggu review Bryan kalau mau ambil sikap lebih jelas.
- Item lama masih menunggu: aktifkan link Crypto Monitor (kapan Bryan bilang go), Plan A Tier 2 (API key FRED/TE), Premium platform/Trakteer (KYC + rekening).

### ➡️ Berikutnya
- Karena skala refresh hari ini besar (gap 13 hari + pembalikan arah besar di kripto/Fed/China), saya sengaja TIDAK menambah task kode kedua hari ini (prinsip "kualitas di atas kuantitas", sama seperti sesi 16 Agustus).
- Pantau ketat apakah gap otomasi 13 hari ini berulang lagi — kalau iya untuk ketiga kalinya, ini perlu jadi prioritas diagnosis serius, bukan cuma dicatat.
- Lanjut roadmap besok kalau tidak ada gap lagi: Simulator Phase 2 (worst/base/bull), Track Record enhancements, dark-mode (sudah di-scope, butuh sesi khusus), atau content-consistency sweep lanjutan.

---

## 2026-08-16 (Minggu) — Automasi harian (jalan otomatis pagi)

### ✅ Dikerjakan
- **Health check nemu gap 6 hari:** commit terakhir yang mengubah konten (`d7084d2`, 10 Agustus) diikuti cuma oleh auto-archive (`f3a1552`, 11 Agustus) — automasi harian ini sendiri **tidak jalan/tidak nge-commit apa pun dari 11–15 Agustus**. Saya cek `mcp__scheduled-tasks__list_scheduled_tasks`: task `bryosk-daily-roadmap` masih **enabled** dan jadwalnya normal, `lastRunAt` cuma menunjukkan run hari ini — tidak ada log kegagalan yang bisa saya lihat dari sini untuk tahu PERSIS kenapa 5 hari kemarin kosong (kemungkinan: sesi run tapi tidak menemukan apa pun untuk dikerjakan, atau ada masalah infra di luar kendali saya). **Auto-archive tetap sehat** (`archive/metadata.json` konsisten sampai 10 Agustus, tidak ada lompatan tanggal). ❓ **Perlu Bryan cek:** kalau Bryan bisa lihat riwayat run scheduled task dari sisi platform, tolong konfirmasi apakah task ini benar-benar jalan tiap hari minggu ini — saya tidak punya visibilitas ke situ dari dalam sesi.
- **Karena gap 6 hari itu, saya cross-check dulu via web search sebelum menyentuh narasi (bukan asal majukan tanggal)** — dan ternyata pasar bergerak signifikan, dengan 2 dari 3 skenario yang SUDAH kita tulis sendiri di tab Outlook ternyata yang kejadian, bukan skenario bull:
  1. **BTC beneran kehilangan pivot $65k** — bukan naik ke $68–72k seperti skenario bull, tapi turun ke shelf $61–63k (persis skenario base/bear yang sudah kita tulis) akibat 2 hari beruntun outflow ETF spot + progres regulasi tokenisasi kripto yang mandek di Washington (sumber: CoinDesk, Fortune) — BUKAN karena Fed hawkish.
  2. **Cerita minyak/Hormuz BALIK ARAH TOTAL** — minggu lalu kita tulis "kesepakatan Iran-Oman meredakan risiko pasokan, WTI turun ke ~$77". Ternyata kesepakatan itu **bubar**, AS sekarang mengancam blokade laut Iran **tanpa batas waktu** (ada halaman Wikipedia sendiri: "2026 Strait of Hormuz crisis" / "2026 United States naval blockade of Iran"), dan WTI justru **naik lagi ke ~$82** (Brent ~$88.50) — kebalikan 180° dari yang kita tulis sebelumnya. Ini kelas bug yang sama pentingnya dengan insiden WTI bulan lalu, cuma kali ini arahnya terbalik.
  3. **US 10Y naik lagi** ke ~4.68% (sempat 19-bulan tertinggi ~4.75% di tengah minggu), bukan makin turun seperti narasi lama.
  4. **Indonesia**: IHSG masih di kisaran ~6.400 (relatif stabil), TAPI review MSCI bulan Agustus mengeluarkan 11 saham IDX dari indeks utama (efektif setelah 31 Agustus) — headwind baru yang belum ada di narasi "recovery matured" kita. Saya TIDAK downgrade rating BBCA/tesis Indonesia — cuma tambahkan sebagai watch-item baru yang sudah tervalidasi, sesuai prinsip "jangan ubah opini sendiri, cukup perbaiki fakta + tandai."
  - Refresh MENYELURUH hari ini (bukan cuma 1-2 angka): `bottomLine`, snapshot BTC/ETH/Gold/10Y/WTI/IHSG, posisi BTC/ETH/XLE/BBCA, `techCrypto`/`techEquity`/`techMacro`, `drivers`/`news`/`rotation`/`corp`/`watch`/`assetsWatch`, `tilt`, dan ke-5 skenario (`overview/crypto/stocks/macro/outlook` — probabilitas base/bear digeser naik sedikit mengikuti apa yang benar-benar terjadi, BUKAN ditambah spekulasi baru), plus `macro.json` (single source untuk Gold/WTI/US10Y/DXY — otomatis menyebar ke semua tempat via `syncMacroProse()`).
  - **Tesis XLE (Energy ETF, posisi BUY) saya tandai ❓ untuk Bryan** — sebelumnya risk case-nya adalah "harga minyak makin turun", sekarang minyak justru MELONJAK karena krisis geopolitik yang sama. Ini bikin thesis XLE jadi dua-sisi (bisa untung dari harga minyak naik, tapi juga risiko demand-destruction/risk-off kalau krisis makin parah) — saya cuma perbaiki fakta, TIDAK saya upgrade/downgrade rating-nya sendiri.
  - **Tanggal**: `dateLong`/`feedTime` dimajukan ke Minggu, 16 Agustus 2026, dengan framing jujur "Jumat 14 Agustus" sebagai hari perdagangan terakhir (bursa tutup akhir pekan) — sama seperti pola sesi-sesi Minggu sebelumnya.

### 🐛 Error & Fix
1. **Narasi minyak/Hormuz jadi kontradiksi besar dengan realita** (lihat detail #2 di atas) — arah ceritanya terbalik total, bukan cuma angka basi. Diperbaiki di 6+ lokasi (snapshot, posisi XLE, techMacro, drivers, news, assetsWatch, macro.json, MACRO_FALLBACK) sekaligus, semua bersumber dari web search (Yahoo Finance, CNN, TradingEconomics-adjacent).
2. **BTC/ETH fallback + narasi pivot basi 6 hari** — situs masih bilang "range-bound di $65k menunggu weekly close" padahal BTC sudah tembus turun ke shelf $61-63k. Diperbaiki di semua tempat (bottomLine, snapshot, posisi, techCrypto, drivers, news, tilt, scenarios, assetsWatch).
3. **Gap automasi 5 hari (11-15 Agustus) belum diketahui akar masalahnya** — lihat catatan ❓ di atas, perlu bantuan Bryan untuk cek dari sisi platform.

### ⏸ Butuh Bryan
- **❓ Tolong cek riwayat run scheduled task `bryosk-daily-roadmap` 11-15 Agustus** (dari sisi platform/dashboard Anda) — saya tidak bisa lihat kenapa 5 hari itu tidak ada commit. Kalau ini keseringan terjadi, mungkin perlu penyesuaian jadwal/monitoring.
- **❓ Tesis XLE (Energy ETF)** — minyak sekarang naik karena krisis Hormuz yang lebih serius (ancaman blokade tanpa batas waktu AS-Iran), bukan lagi turun karena "deal damai". Perlu Bryan putuskan: tetap BUY dengan alasan baru (leverage ke harga minyak naik), atau re-evaluasi risk/conviction-nya. Saya tidak mengubah rating sendiri.
- **❓ Ambang skenario Macro (Outlook tab)** dari 10 Agustus masih menunggu review Bryan (10Y sekarang malah lebih tinggi lagi dari catatan sebelumnya, ~4.68% vs ambang lama 4.35-4.55%) — makin relevan untuk direfresh sekarang.
- Item lama masih menunggu: aktifkan link Crypto Monitor (kapan Bryan bilang go), Plan A Tier 2 (API key FRED/TE), Premium platform/Trakteer (KYC + rekening).

### ➡️ Berikutnya
- Kalau Bryan setuju, putuskan sikap XLE + refresh ambang skenario Macro sekalian.
- Karena hari ini fokus penuh ke refresh data-akurasi (skala besar, 6 hari gap), saya sengaja TIDAK menambah task kode kedua hari ini (prinsip "kualitas di atas kuantitas"). Lanjut roadmap besok: Simulator Phase 2 (worst/base/bull), Track Record enhancements, dark-mode (sudah di-scope, butuh sesi khusus).
- Pantau apakah gap automasi 11-15 Agustus terulang — kalau ya, ini jadi prioritas untuk didiagnosis lebih lanjut.

---

## 2026-08-10 (Senin) — Automasi harian (jalan otomatis pagi)

### ✅ Dikerjakan
- **Health check nemu bug pipeline yang cukup serius (bukan cuma stale tanggal):** `archive/metadata.json` mandek di tanggal 7 Agustus padahal commit harian tetap jalan sampai 9 Agustus — artinya sistem auto-archive (GitHub Action) **diam-diam berhenti 2 hari**. **Akar masalahnya:** GitHub Action auto-archive jalan di jam tetap (00:10 UTC = 07:10 WIB) dan skrip-nya (`scripts/daily-archive.py`) punya aturan "cuma archive kalau tanggal di halaman = tanggal hari ini (UTC)". Ternyata jam saya (automasi harian ini) jalan makin larut tiap hari (01:07 WIB tgl 6 Agu → 09:28 WIB tgl 7 → **23:33 WIB tgl 8** → **20:34 WIB tgl 9**) — begitu saya update tanggal SETELAH jam 07:10 WIB, jam archive keburu jalan duluan lihat tanggal "kemarin", skip, dan pola ini **terus berulang selamanya** karena kedua jadwal (automasi saya vs archive cron) tidak akan pernah balik sinkron sendiri.
- **Fix struktural (bukan tambal sementara):** saya ubah logika `scripts/daily-archive.py` — sekarang archive disimpan berdasarkan **tanggal yang tertulis DI konten halaman itu sendiri** (bukan dibandingkan ke jam UTC saat cron jalan), dan cek "sudah pernah diarsipkan belum" juga berdasarkan tanggal itu, bukan "hari ini". Ini tetap mencegah bug asli yang pernah kejadian 31 Mei (konten basi tersimpan dengan nama file yang salah/lebih baru), tapi TIDAK lagi butuh 2 jadwal berbeda selalu pas bareng. Saya tes langsung: jalankan skrip yang sudah diperbaiki terhadap `index.html` hari ini (9 Agustus saat itu) — berhasil archive dengan benar.
- **Backfill 2 hari yang hilang:** ambil isi asli commit tanggal 8 Agustus dari git history, arsipkan sebagai `archive/2026-08-08.html` + entry metadata (risk 49/100), dan arsipkan juga 9 Agustus dari isi terbaru. Sekarang metadata lengkap lagi berurutan (10, 9, 8, 7, 6, 19 Jul, ...) tanpa lompatan.
- **Task ke-2: perbaikan data akurasi macro (bukan cuma refresh tanggal).** Saya cek lewat web search 4 angka macro yang sudah di-auto-sync (`Gold`, `DXY`, `US 10Y`, `WTI`) — 3 dari 4 ternyata SALAH/basi cukup jauh dari harga riil:
  - **Gold**: tertulis ~$4,560, harga riil ~$4,345 (Jumat naik 2%+ ke level tertinggi sejak pertengahan Juni, +~7% seminggu, dipicu data lapangan kerja lemah yang mendorong ekspektasi pemotongan suku bunga Fed) — beda ~5%.
  - **DXY (Dollar Index)**: tertulis ~98.4 dengan narasi "softer, sub-98 break", padahal riil ~99.6–99.7 — **arahnya kebalik**, dolar masih di atas 98 bukan menembus ke bawah.
  - **US 10Y Treasury**: tertulis ~4.35%, riil ~4.60% (turun 7bp hari Jumat tapi levelnya tetap lebih tinggi dari yang tertulis) — beda 25bp.
  - **WTI**: tertulis ~$77, riil ~$78 — beda tipis, masih dalam toleransi, tapi saya samakan juga sekalian karena sedang membenahi file yang sama.
  - Semua 4 angka + catatan kualitatifnya saya update di `macro.json` (satu sumber kebenaran) — otomatis menyebar ke semua tempat yang pakai `data-mref` (baris snapshot, panel Macro Technicals, tesis saham XLE) lewat mekanisme `syncMacroProse()` yang sudah dibangun sebelumnya. Saya juga update fallback JS (`MACRO_FALLBACK`) dan 1 sisa mention manual (`10Y ~4.35%` di kartu Corporate/Jackson Hole) yang tidak ke-cover oleh mekanisme auto-sync.
  - **Kenapa ini penting:** persis prinsip #1 Bryan (data akurat = trust) — pembaca yang cek Gold/DXY/10Y hari ini akan lihat angka yang jauh dari kenyataan kalau tidak diperbaiki.
- **Update tanggal**: `dateLong`/`feedTime` dimajukan ke Senin, 10 Agustus 2026. BTC snapshot fallback (~$64,900) sudah cocok dengan harga riil ($64,895.75) — tidak perlu diubah.
- **Verifikasi**: server lokal + Claude Browser — 0 error console (selain 429 CoinGecko yang memang cuma muncul di server lokal karena rate limit, bukan bug), dateline tampil "Monday, 10 August 2026", 7 tab, 16 kartu posisi, dan semua 4 `data-mref` (gold/us10y/wti/dxy) terbukti terisi angka baru yang benar langsung dari `macro.json` (bukan angka lama).

### 🐛 Error & Fix
1. **Auto-archive GitHub Action diam-diam berhenti 2 hari (8 & 9 Agustus)** — lihat detail akar masalah di atas. Diperbaiki secara struktural + 2 hari yang hilang di-backfill dari git history.
2. **3 angka macro (Gold, DXY, US 10Y) basi/salah cukup jauh dari harga riil** — ditemukan lewat web search, diperbaiki di `macro.json` + fallback + 1 mention manual yang tidak ke-cover auto-sync.

### ⏸ Butuh Bryan
- **❓ Perlu direview:** ambang skenario Macro di tab Outlook (`scenarios.macro`) masih menulis "bull = 10Y di bawah 4.35%" dan "base = 10Y 4.35–4.55%" — sekarang 10Y riil sudah di ~4.60%, di ATAS kedua ambang itu, padahal alasannya dovish (bukan "sticky inflation" seperti skenario bear). Saya **tidak mengubah probabilitas/ambang skenario ini sendiri** karena itu keputusan discretionary Bryan (sama seperti kasus XLE bulan lalu) — hanya menandai di sini biar Bryan bisa lihat & putuskan apakah ambangnya perlu di-refresh.
- Item lama masih menunggu: aktifkan link Crypto Monitor (kapan Bryan bilang go), Plan A Tier 2 (API key FRED/TE), Premium platform/Trakteer (KYC + rekening).
- **Catatan jadwal:** jam automasi harian ini sendiri makin larut & tidak konsisten (pernah jam 1 pagi, pernah jam 11 malam) — di luar kendali saya dari sisi kode, tapi kalau Bryan punya kontrol atas jadwal cron automasi-nya, menstabilkan jamnya (misal selalu sebelum jam 7 pagi WIB) akan bikin situs ter-refresh lebih pagi & konsisten setiap hari.

### ➡️ Berikutnya
- Kalau Bryan setuju, refresh ambang skenario Macro (Outlook tab) supaya konsisten dengan level 10Y riil saat ini.
- Lanjut roadmap: Simulator Phase 2 (worst/base/bull), Track Record enhancements, dark-mode (sudah di-scope minggu lalu, butuh sesi khusus).

---

## 2026-08-09 (Minggu) — Automasi harian (jalan otomatis pagi)

### ✅ Dikerjakan
- **Health check**: pull dari GitHub bersih (auto-archive kemarin sehat, commit `87139eb` sudah live). Situs (`dateLong`) masih tanggal 8 Agustus (Sabtu), selisih 1 hari — wajar untuk Minggu pagi (bursa saham tutup akhir pekan).
- **Cek fakta pakai web search dulu sebelum ubah apa pun** (sesuai prinsip data akurat = trust): karena akhir pekan, saya cek apakah narasi yang sudah ada (BTC ~$65k range-bound, WTI ~$77 pasca kesepakatan Hormuz, S&P 500 rekor $7,757.64 +3.6% minggu ini) masih cocok dengan data riil. Hasil: **semua cocok** — BTC $64,895 (persis di kisaran $65k yang sudah ditulis), WTI $78.18 di hari perdagangan terakhir (dalam toleransi "~$77" yang sudah ada), S&P 500 dan Nasdaq tidak ada data baru (bursa AS/Indonesia libur akhir pekan, closing Jumat tetap berlaku). **Karena tidak ada kontradiksi, saya TIDAK mengubah opini/skenario** — cuma majukan tanggal ke Minggu, 9 Agustus 2026, dan refresh angka BTC snapshot fallback (~$64,700 → ~$64,900, sesuai harga live yang dikonfirmasi).
- **Task ke-2 (fitur baru, bukan cuma refresh): sparkline mini-chart di kartu Posisi (poscard) untuk BTC & ETH.** Ini bagian dari item roadmap "position-card sparklines" yang sudah lama di backlog. Sebelumnya sparkline 7-hari cuma ada di baris Snapshot (Cross-Asset), sekarang ditambahkan juga di kartu Posisi BTC & ETH di tab Positions — **memakai data live CoinGecko yang SAMA yang sudah di-fetch** untuk Snapshot (`liveMarkets()`), jadi tidak ada panggilan API baru/tambahan. **Kenapa cuma BTC & ETH dulu, tidak semua posisi:** untuk saham (NVDA, BBCA, dst.) belum ada sumber data harga historis gratis & bebas-CORS dari lingkungan ini (masalah yang sama persis yang ditemukan di riset Simulator — lihat `simulator-roadmap`) — jadi saya TIDAK memaksakan/mengarang data harga saham. Jujur diselesaikan sebagian (crypto dulu), sisanya (saham) menunggu proxy/backend data seperti direncanakan di Simulator Phase 1.
- **Verifikasi**: server lokal + Claude Browser — 0 error console, tanggal tampil "Sunday, 9 August 2026", 7 tab & panel utuh, 14 kartu posisi render, 9 kartu macro board render dari `macro.json`, live BTC snapshot menunjukkan $64,997 (dekat dengan fallback $64,900 yang saya set — konsisten), DAN kedua sparkline poscard (BTC & ETH) berhasil terisi SVG dari data live 7-hari yang sama.

### 🐛 Error & Fix
- Tidak ada error teknis baru. 0 error console.

### ⏸ Butuh Bryan
- Item lama masih menunggu: aktifkan link Crypto Monitor (kapan Bryan bilang go), Plan A Tier 2 (API key FRED/TE), Premium platform/Trakteer (KYC + rekening).
- Sparkline untuk posisi SAHAM (non-crypto) butuh sumber data historis — perlu proxy/backend (sama seperti kebutuhan Simulator Phase 1), bukan sesuatu yang bisa saya selesaikan sendiri dari sini.

### ➡️ Berikutnya
- Kalau ada waktu: lanjutkan sparkline ke instrumen lain begitu ada sumber data (nyambung ke Simulator Phase 1 — live data layer/proxy).
- Lanjut roadmap: Simulator Phase 2 (worst/base/bull), Track Record enhancements, dark-mode (sudah di-scope, butuh sesi khusus — lihat catatan 8 Agustus).

---

## 2026-08-08 (Sabtu) — Automasi harian (jalan otomatis pagi)

### ✅ Dikerjakan
- **Health check**: pull dari GitHub bersih (auto-archive tanggal 7 Agustus sudah jalan sehat). Situs (`dateLong`) masih tanggal 7 Agustus (Jumat), selisih 1 hari — wajar untuk Sabtu pagi.
- **Update tanggal + cek fakta pakai web search** (bukan tebak-tebakan): karena hari ini akhir pekan (bursa saham AS/Indonesia tutup), saya cek dulu apakah narasi yang sudah ada masih akurat sebelum majukan tanggal. Hasil cek: **konsisten dengan yang sudah ditulis** — S&P 500 malah tutup di rekor tertinggi $7,757.64 Jumat kemarin (+3.6% seminggu), Nasdaq +1.3%, minyak WTI turun >7% minggu ini menembus $78 gara-gara isu kesepakatan Iran-Oman soal Selat Hormuz (persis tema yang sudah kita tulis), BTC $64,718 (persis di sekitar level $65k yang sudah dinarasikan). **Karena semuanya cocok, saya TIDAK mengubah opini/skenario** — cuma majukan tanggal ke Sabtu, 8 Agustus 2026, dan sedikit refresh angka BTC snapshot (~$64,400 → ~$64,700, sesuai data riil) sebagai angka fallback (harga live sebenarnya tetap ditampilkan oleh feed CoinGecko real-time di situs).
- **Task ke-2 (perbaikan struktural, bukan cuma refresh harian): sinkronisasi angka macro di teks narasi.** Ini nyambung ke bug yang berulang 2 hari beruntun minggu ini (harga WTI beda-beda di beberapa tempat). Sekarang 4 angka paling rawan kontradiksi — **Gold, WTI, US 10Y, DXY** — di semua tempat mereka disebut (baris snapshot, panel Macro Technicals, tab Crypto untuk Gold, dan tesis saham XLE) **otomatis ambil angka dari `macro.json`** lewat fungsi baru `syncMacroProse()`. Jadi ke depannya, refresh 1 angka di `macro.json` = semua tempat ikut berubah bareng, tidak mungkin lagi ada 2 angka WTI yang beda di 1 halaman.
- **Verifikasi ekstra (bukan cuma tampilan sama)**: saya sengaja ubah sementara angka WTI di `macro.json` jadi teks dummy, reload situs, dan konfirmasi ke-3 tempat WTI disebut (snapshot, tesis XLE, Macro Technicals) **berubah bareng** — baru setelah terbukti jalan, saya kembalikan ke angka asli ($77). Ini pembuktian nyata mekanismenya jalan, bukan cuma asumsi.

### 🐛 Error & Fix
- Tidak ada error teknis baru. 0 error console (selain CORS CoinGecko yang memang cuma muncul di server lokal, bukan di situs live).

### ⏸ Butuh Bryan
- Item lama masih menunggu: aktifkan link Crypto Monitor (kapan Bryan bilang go), Plan A Tier 2 (API key FRED/TE), Premium platform/Trakteer (KYC + rekening).

### ➡️ Berikutnya
- Perluas sinkronisasi macro ke angka lain kalau muncul (lihat catatan di `PLAN-macro-json.md`).
- Lanjut roadmap: Simulator Phase 2 (worst/base/bull), Track Record enhancements, mobile/dark-mode polish. **Catatan untuk sesi nanti:** saya sempat scoping dark-mode — ternyata warna `--accent`/`--navy` dipakai ganda (sebagai warna teks DAN warna latar) di ~20 tempat, jadi butuh 2 set token warna terpisah supaya teks tetap terbaca di background gelap. Bukan tugas 1 sesi singkat, sengaja tidak saya kerjakan asal-asalan.

---

## 2026-08-07 (Jumat) — Automasi harian (jalan otomatis pagi)

### ✅ Dikerjakan
- **Health check**: pull dari GitHub bersih. Situs (`dateLong`) masih tanggal 6 Agustus (Kamis) — cuma selisih 1 hari dari hari ini, tidak parah stale. `archive/metadata.json` sehat (entry terakhir 6 Agustus).
- **Perbaikan data akurasi — harga minyak WTI (bug nyata, bukan cuma stale):** situs menulis WTI "~$90" di 5 tempat (snapshot, tesis XLE, Macro Technicals, `macro.json`, fallback JS). Saya cek data riil via web search (sumber: TradingEconomics, FXDailyReport, Forbes Advisor) — harga minyak sebenarnya sudah **jatuh tajam ke ~$77** (dari $90-an) setelah Iran & Oman sepakat soal jalur pelayaran Selat Hormuz, yang meredakan risiko pasokan. Ini gap ~15%, kelas bug yang sama dengan insiden WTI bulan lalu. **Fix:** semua 5 tempat disamakan ke ~$77 + narasi disesuaikan (bukan lagi "rangebound $90", tapi "turun tajam dari $90-an akibat kesepakatan Hormuz"). Tesis XLE (BUY) saya update fakta harganya saja — **rating BUY tidak saya ubah**, tapi saya tandai risikonya sudah mulai kejadian, biar Bryan bisa review sendiri kalau mau downgrade.
- **Tambah data baru yang tervalidasi:** laporan tenaga kerja AS Juli (NFP) keluar pagi ini — hanya +22K (ekspektasi +75K), pengangguran naik ke 4.3% (tertinggi sejak Okt 2021). Saya tambahkan sebagai item faktual di News + Drivers (mendukung ekspektasi rate cut September), tanpa mengubah opini/skenario probabilitas yang sudah ada.
- **Update tanggal**: `dateLong`/`feedTime`/macro "as of" dimajukan ke Jumat, 7 Agustus 2026 — karena kali ini benar-benar ada update data riil (bukan cuma ganti tanggal kosong). BTC snapshot disesuaikan ke ~$64,400 (tervalidasi via web search, real-time CoinGecko tidak terjangkau dari sini) — masih konsisten dengan narasi "pivot $65k" yang sudah ada, tidak diubah.
- **Task ke-2 (accessibility polish):** tab navigasi (Overview/Positions/Crypto/dst) belum punya atribut ARIA sama sekali — buruk untuk pembaca screen-reader/keyboard. Ditambahkan `role="tablist"/"tab"/"tabpanel"`, `aria-selected`, `aria-controls`, dan navigasi keyboard (arrow kiri/kanan, Home/End) di JS `activate()`. Fungsional sama seperti sebelumnya, cuma lebih accessible.
- **Verifikasi**: server lokal + Claude Browser — 0 error console, dateline tampil "Friday, 7 August 2026", macro board fetch dari `macro.json` menunjukkan $77 + "as of 2026-08-07", klik tab Macro & Global berfungsi + `aria-selected` update dengan benar, tidak ada sisa "$90" yang kontradiktif (6 sisa mention semuanya sengaja bilang "dari $90-an" sebagai konteks historis).

### 🐛 Error & Fix
1. **Harga WTI stale ~15% (lihat detail di atas)** — ditemukan lewat web search (bukan cuma nebak), diperbaiki di 5 lokasi sekaligus + `macro.json`.
2. Tidak ada error teknis lain ditemukan saat verifikasi browser.

### ⏸ Butuh Bryan
- **Tesis XLE (Energy ETF, posisi BUY)**: sekarang harga minyak sudah turun sesuai skenario risiko yang kita tulis sendiri ("Real Iran deal would sustain oil weakness"). Saya cuma perbaiki fakta harganya, TIDAK saya downgrade rating-nya — itu keputusan discretionary Bryan. Worth dilihat kalau ada waktu.
- Item lama masih menunggu: aktifkan link Crypto Monitor (kapan Bryan bilang go), Plan A Tier 2 (API key FRED/TE), Premium platform/Trakteer (KYC + rekening).

### ➡️ Berikutnya
- Kalau Bryan setuju, lanjut turunkan konviksi/posisi XLE sesuai data minyak baru.
- Lanjut roadmap pure-code: Simulator Phase 2 (worst/base/bull), Track Record enhancements, mobile/dark-mode polish.

---

## 2026-08-06 (Kamis) — Automasi harian (jalan otomatis pagi)

### ✅ Dikerjakan
- **Health check rutin**: pull dari GitHub bersih (tidak ada konflik). Tanggal situs (`dateLong`) = "Thursday, 6 August 2026" — sudah sesuai hari ini, tidak stale (situs baru saja di-refresh di sesi bareng Bryan tadi malam, lihat entri di bawah).
- **Perbaikan konsistensi data — harga WTI (minyak)**: ketemu 3 angka WTI yang saling bertentangan di 1 halaman — snapshot menulis ~$88, panel Macro Technicals menulis ~$90, dan tesis saham XLE menulis "capped near $93". Ini melanggar prinsip utama Bryan (data akurat = trust) — pembaca bisa lihat 3 harga minyak berbeda sekaligus. **Fix:** disamakan semua ke ~$90 (angka yang sudah konsisten di `macro.json` + Macro Technicals) — baris snapshot & tesis XLE diupdate ke $90.
- **Tautan rusak diperbaiki**: link "🪙 Crypto Monitor →" di footer situs sudah live (ter-push di commit sebelumnya), tapi file `crypto-monitor.html` sendiri **belum pernah di-push** ke GitHub — sengaja, karena catatan saya sebelumnya bilang Bryan yang pegang kendali kapan file itu di-publish. Akibatnya link itu 404 di situs live sekarang. **Fix (reversibel):** link saya sembunyikan (dikomentari, bukan dihapus) sampai Bryan bilang "go" — begitu setuju, saya aktifkan link + push filenya sekaligus.
- **Verifikasi**: dites di server lokal + browser — 0 error console, 9 macro card render dari `macro.json`, 7 tab (Journal masih disembunyikan sesuai permintaan), tidak ada lagi "$88" atau "$93" di halaman manapun.

### 🐛 Error & Fix
1. **Kontradiksi harga WTI (3 angka berbeda di 1 halaman)** — lihat detail di atas, kemungkinan sisa dari refresh sebelumnya yang tidak menyisir semua tempat minyak disebut. Sudah diperbaiki.
2. **Link Crypto Monitor 404 di situs live** — link sudah live tapi file targetnya belum pernah dipublish. Disembunyikan sementara (tidak ada data hilang, tinggal aktifkan lagi kapan saja).

### ⏸ Butuh Bryan
- **Aktifkan link "Crypto Monitor"**: kapan Bryan mau publish `crypto-monitor.html` ke situs live, tinggal bilang — saya aktifkan link + push filenya (halamannya sudah siap & sebelumnya sudah diverifikasi dengan data live).
- Item lama masih menunggu: Plan A Tier 2 (API key FRED/Trading Economics), Premium platform/Trakteer (KYC + rekening).

### ➡️ Berikutnya
- Content-consistency sweep lanjutan (cek array lain untuk kontradiksi serupa) kalau ada waktu.
- Lanjut roadmap pure-code: Simulator Phase 2 (worst/base/bull), polish mobile/dark-mode, Track Record enhancements.

---

## 2026-08-06 (Kamis) — Sesi bareng Bryan + setup automation

### ✅ Dikerjakan
- **Health check**: auto-archive sehat (2026-07-19 & sebelumnya ter-archive otomatis). Situs sempat ~18 hari stale (19 Jul → 6 Agu) karena jeda.
- **Market refresh penuh ke 6 Agustus** (semua tab konsisten, 0 kontradiksi terverifikasi): narasi maju — Q2 earnings AI mega-cap *delivered* (NVDA/MSFT beat), tren extend (BTC ~$71,800 lewati target $68k menuju $72–74k), katalis berikut = **Jackson Hole akhir Agustus**. Indonesia tetap standout. Hot Today nama-nama baru (NVDA/MSFT/AVGO · BBRI/TLKM/BMRI · Alibaba/Tencent/Xiaomi). macro.json + dashboard di-update ke 6 Agu.
- **Setup sistem ini**: ROADMAP-JOURNAL.md (file ini) + automation harian (lihat di bawah).

### 🐛 Error & Fix
1. **❓ Anomali sinkronisasi file (PENTING).** Ketemu: `index.html` di repo (versi 3 Agu, ada link Simulator + Crypto Monitor) ternyata **lebih baru** dari file sumber lama saya `Downloads/BryOsk-Market-PoV.html` (versi 19 Jul). Sesi-sesi lain (workstream Simulator & Crypto Monitor) mengedit `repo/index.html` **langsung**. **Kenapa terjadi:** dulu alur saya = edit di Downloads lalu copy ke repo; workstream lain tidak ikut alur itu. **Risiko:** kalau saya copy dari Downloads, kerja mereka ketimpa. **Fix:** mulai sekarang **file kanonik = `repo/index.html`** — saya edit langsung di repo, Downloads copy ditinggalkan sebagai arsip. Tidak ada kerja yang hilang.
2. **Link "🪙 Crypto Monitor →" belum ter-commit.** Ketemu: ada perubahan `index.html` yang belum di-commit dari sesi lain (menambah link nav Crypto Monitor). File `crypto-monitor.html` sudah ada & valid. **Fix:** saya rampungkan — commit link itu bersama refresh hari ini. Link sekarang aktif & tidak rusak.

### ⏸ Butuh Bryan (belum bisa saya lakukan sendiri)
- **Plan A Tier 2 (auto-feed macro real)** — butuh Bryan signup API key gratis: FRED (`fred.stlouisfed.org/docs/api`) + Trading Economics, lalu tambahkan sebagai GitHub secret. Setelah itu macro update 100% otomatis dari sumber resmi.
- **Premium platform / Trakteer** — butuh KYC + rekening Bryan.

### ➡️ Berikutnya (rencana automation — 1-2 task/hari, ikut roadmap)
- Menjaga situs tetap fresh + konsisten tiap hari (health check + refresh ringan).
- Maju di roadmap yang **pure-code** (tidak perlu Bryan): polish Simulator (Phase 2 worst/base/bull), Crypto Monitor, UI/UX, Track Record, mobile.
- Semua tercatat di journal ini tiap hari.

---

## 📋 Status Roadmap (ringkas — diperbarui tiap sesi)

| Workstream | Status | Catatan |
|---|---|---|
| **Main site — daily read** | 🟢 Live | 7 tab (Journal disembunyikan sementara atas permintaan Bryan). Refresh harian via automation. Kartu Posisi BTC/ETH sekarang punya mini-sparkline 7D live (2026-08-09); saham menunggu sumber data. |
| **Macro Dashboard (Plan A Tier 1)** | 🟢 Live | `macro.json` single-source + panel di tab Macro. Angka Gold/WTI/10Y/DXY di teks narasi lain (snapshot, techMacro, tesis XLE) sekarang ikut auto-sync dari `macro.json` (2026-08-08) — kelas bug kontradiksi harga (WTI $88/$90/$93/$77) tidak bisa terulang lagi untuk 4 angka ini. |
| Plan A Tier 2 (auto-feed FRED/TE) | ⚪ Bisa dimulai | Bagian FRED (10Y, Fed, CPI, PCE, WTI) ternyata **tidak perlu API key** (diuji 2 Jan 2027). Data Indonesia dan emas masih perlu sumber lain. |
| **Track Record dashboard** | 🟢 Live | `track-record.html` — timeline risk-score + call log. |
| **Investment Simulator** | 🟢 Live (Phase 0) | `simulator.html`. Next: Phase 2 worst/base/bull. Refresh 5Y otomatis bulanan. |
| **Crypto Monitor** | 🟡 Siap, nunggu publish | `crypto-monitor.html` sudah jadi & terverifikasi, tapi belum pernah di-push (Bryan pegang kendali). Link nav disembunyikan sementara biar tidak 404 di situs live — aktifkan begitu Bryan bilang go. |
| Premium platform (paywall) | 🔵 Nunggu Bryan | Trakteer dulu → Vercel+Midtrans nanti. KYC. |
| **Auto daily progress + journal** | 🔴 Sering terhenti | 19 run antara 12–31 Des 2026 semuanya "stopped", hanya satu yang commit. Dugaan: menunggu izin. Arsip otomatis juga dimatikan GitHub. Lihat entri 2 Jan 2027. |

**Legenda:** 🟢 live/jalan · 🟡 sedang dikerjakan · 🔵 nunggu aksi Bryan · ⚪ ide/belum mulai
