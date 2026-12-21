# FlutterPatch

`v2.0.0` · `FINAL` · `Python 3` · `Termux` · `Flutter arm64 AOT` · `blutter` · `ID / EN`

**FlutterPatch by GsmXteaM** — script Python untuk Termux yang mem-patch gerbang
premium aplikasi Flutter **arm64 AOT** (`libapp.so`) berdasarkan bukti dari
[blutter](https://github.com/worawit/blutter): fungsi dan object-pool
(`pp.txt` + asm) diberi skor, bukan patch membabi buta. Boolean Dart
diverifikasi sebagai instruksi ARM64 asli sebelum diubah, file asli tidak
pernah ditimpa, dan setiap proses menghasilkan laporan JSON + HTML.

> **Rilis final v2.0.0.** Sebelas model deteksi terbukti di perangkat nyata
> Samsung SM-X115, termasuk satu aplikasi nyata (Cashew Pro). Riwayat versi
> ada di [CHANGELOG.md](CHANGELOG.md#v200).

---

## Fitur

- **11 model deteksi** gerbang premium (lihat tabel di bawah), semuanya
  terbukti membuka premium di Samsung SM-X115 tanpa membuka kontrol negatif.
- **Berbasis bukti blutter** — blutter dijalankan sekali lalu di-cache
  berdasarkan `libapp.so` + `libflutter.so` + versi blutter; parser/scanner
  ARM64 dan xref object-pool bawaan, tanpa radare2/pptool/Frida gadget.
- **Skor kandidat + keyword custom** — kandidat diberi skor; yang ambigu
  dilewati pada mode aman, bukan dipaksa.
- **Input fleksibel** — `.apk`, `.apks`, `.xapk`, `.apkm` (split di-merge
  otomatis dengan APKEditor tervalidasi), atau `libapp.so` langsung.
- **Output terpisah** — file asli tidak ditimpa dan tidak dihapus; hasil
  patch ditulis sebagai file baru.
- **Sign otomatis** — zipalign bawaan untuk stored `.so`, tanda tangan
  `apksigner` + verifikasi, tanpa menyisakan file `.idsig`. Kompresi entry
  asli dipertahankan sehingga ukuran APK tidak membengkak.
- **Laporan JSON + HTML cyberpunk** — daftar kandidat, skor, situs patch,
  byte sebelum/sesudah, dan status tanda tangan.
- **Deteksi Shorebird** — engine Shorebird (snapshot Dart custom) dikenali
  dan diperingatkan sebelum blutter dijalankan, karena blutter stok bisa
  crash (SIGSEGV) pada APK seperti itu.
- **Dua bahasa** — antarmuka Bahasa Indonesia dan English, bisa diganti dari
  menu atau `--lang`.
- **Hemat ruang** — menu pembersih ruang blutter menghapus cache dan output
  disassembly, tetapi **tidak menyentuh `.git` dan source blutter**.

## Syarat (Termux)

| Kebutuhan | Keterangan |
|---|---|
| Perangkat | Android **arm64** (AArch64); target aplikasi Flutter arm64 |
| Termux | Versi terbaru dari F-Droid/GitHub |
| Python 3 | `pkg install python` |
| Tools build + sign | Diinstal otomatis oleh menu **[4] Setup tools**: `git`, `cmake`, `ninja`, `build-essential`, `pkg-config`, `libicu`, `capstone`, `fmt`, `openjdk-17`, `apksigner`, `zipalign` |
| blutter | Di-clone otomatis oleh menu Setup ke `~/blutter-termux` |
| Ruang kosong | Cukup untuk checkout + compile Dart runtime/blutter pada pemakaian pertama untuk tiap versi Dart, plus APK target dan outputnya |
| Internet | Untuk setup pertama (paket + clone blutter) dan unduh APKEditor bila perlu merge split |

Catatan: pertama kali untuk suatu versi Dart, blutter dapat berjalan lama
karena checkout + compile Dart runtime/blutter. Jangan tutup Termux selama
proses itu; run berikutnya memakai cache.

## Cara pasang

```bash
pkg update && pkg install python
# salin FlutterPatch.py (dan flutterpatch_keywords.json bila ada) ke Termux, lalu:
python3 FlutterPatch.py
```

Lalu pilih menu **[4] Setup tools** sekali untuk memasang paket Termux dan
blutter. Setup otomatis hanya untuk Termux; di PC siapkan blutter, Java, dan
apksigner manual.

## Cara pakai — menu interaktif

Jalankan tanpa argumen:

```bash
python3 FlutterPatch.py
```

| Menu | Fungsi |
|---|---|
| **[1] Patch** | Patch APK/APKS/XAPK/APKM/`libapp.so`, hasil terpisah + laporan |
| **[2] Scan (dry-run)** | Pindai dan laporkan kandidat saja, tanpa mengubah file |
| **[3] Template keywords** | Buat `flutterpatch_keywords.json` untuk keyword custom |
| **[4] Setup tools** | Pasang/periksa blutter, Java, apksigner, dan paket pendukung |
| **[5] Bersihkan ruang blutter** | Hapus cache + output disassembly (`.git`/source blutter tidak disentuh) |
| **[6] Ganti bahasa** | Bahasa Indonesia ⇄ English |
| **[0] Keluar** | Keluar dari program |

Alur yang disarankan: **[2] Scan** dulu untuk melihat kandidat dan skornya,
baru **[1] Patch** bila hasilnya masuk akal.

## Cara pakai — CLI

```bash
# Patch (mode aman, sign otomatis)
python3 FlutterPatch.py target.apk

# Scan saja tanpa mengubah file
python3 FlutterPatch.py target.apk --dry-run

# Mode agresif + output tertentu
python3 FlutterPatch.py target.xapk --aggressive -o hasil.apk

# libapp.so langsung, tanpa sign
python3 FlutterPatch.py libapp.so --no-sign

# Bahasa Inggris
python3 FlutterPatch.py target.apk --lang en
```

| Opsi | Fungsi |
|---|---|
| `input` | File `.apk` / `.apks` / `.xapk` / `.apkm` / `libapp.so` |
| `-o, --output FILE` | Nama file output (default: nama terpisah dari file asli) |
| `--dry-run` | Scan dan laporkan kandidat saja |
| `--aggressive` | Mode agresif (threshold lebih rendah, batas patch lebih besar) |
| `--no-sign` | Lewati tanda tangan otomatis |
| `--manifest-license` | Sertakan penanganan lisensi di manifest |
| `--blutter-out DIR` | Pakai folder output blutter yang sudah ada (`pp.txt` + `asm/`) |
| `--blutter-home DIR` | Folder blutter-termux (default: `~/blutter-termux`) |
| `--force-blutter` | Abaikan cache blutter, jalankan ulang |
| `--keywords FILE` | File keyword custom (default: `flutterpatch_keywords.json`) |
| `--init-keywords` | Buat template `flutterpatch_keywords.json` lalu keluar |
| `--setup` | Setup tools Termux + blutter lalu keluar |
| `--cleanup` | Bersihkan ruang blutter lalu keluar |
| `--lang {id,en}` | Bahasa antarmuka |
| `--max-patches N` | Batas maksimum jumlah patch (1–10000) |
| `--threshold N` | Threshold skor minimum kandidat (0–100) |
| `--version` | Tampilkan versi |
| `-h, --help` | Bantuan |

## 11 model deteksi

Semua model di bawah terbukti di Samsung SM-X115 dengan bahan uji yang
memiliki kontrol negatif (kontrol tetap terkunci/false setelah patch).

| # | Model | Pola yang dikenali | Bukti |
|---|---|---|---|
| 1 | Boolean getter | Getter boolean Dart ARM64 (`add xD, x22/NULL, #0x20` true / `#0x30` false) | FlutterPremiumTest — tepat 6 patch, premium terbuka, kontrol tetap false |
| 2 | PurchaseID state-key | State-key pembelian (`purchaseID`) dengan pola `cmp w0, NULL` 32-bit compressed-pointer | **Cashew v5.3.4 (aplikasi nyata)** — tepat 5 patch, Cashew Pro aktif |
| 3 | Boolean-key | Kunci boolean SharedPreferences/Hive/map | FlutterBoolKeyTest — kunci premium true, iklan dan kontrol tetap false |
| 4 | Entitlement/expiry-key | Kunci entitlement gaya RevenueCat + expiry | FlutterEntitlementTest — 3 kandidat/5 situs, entitlement terbuka, dua kontrol false |
| 5 | Plan/status string | Kesetaraan string `plan=='premium'`, `tier=='pro'`, `subscriptionStatus=='active'` (load literal pp → String equality → `tbnz w0,#4`) | FlutterPlanTest — 3 kandidat/3 situs, plan terbuka, dua kontrol false |
| 6 | Enum/index | Perbandingan enum/index status langganan | Bahan uji gabungan semua model |
| 7 | Expiry date compare | Perbandingan tanggal kedaluwarsa terhadap waktu sekarang | Bahan uji gabungan semua model |
| 8 | containsKey/contains | Cek keberadaan kunci/elemen entitlement (`containsKey`/`contains`) | Bahan uji gabungan semua model |
| 9 | Field/collection | Field atau koleksi penanda premium/entitlement | Bahan uji gabungan semua model |
| 10 | Product ID | Pencocokan product ID pembelian | Bahan uji gabungan semua model |
| 11 | Trial/kuota counter | Counter masa trial/kuota pemakaian | Bahan uji gabungan semua model |

Pelajaran dari pengujian: identical code folding Dart AOT dapat menggabungkan
target dan kontrol yang berbadan identik, dan nilai bahan uji harus runtime
agar tidak ter-fold konstan — karena itu setiap model divalidasi dengan
kontrol berstruktur beda.

## Mode aman vs agresif

| Mode | Threshold skor | Maks. patch | Perilaku |
|---|---|---|---|
| **Aman** (default) | 55 | 40 | Kandidat ambigu **dilewati**; hanya patch berkeyakinan tinggi |
| **Agresif** (`--aggressive`) | 40 | 120 | Lebih banyak kandidat diambil; risiko false positive lebih besar |

Threshold dan batas dapat ditimpa manual dengan `--threshold` dan
`--max-patches`. Selalu mulai dari mode aman + `--dry-run`; naik ke agresif
hanya bila scan aman tidak menemukan gerbang premiumnya.

## Keyword custom

Buat template dari menu **[3]** atau `--init-keywords`, lalu edit
`flutterpatch_keywords.json` di folder kerja (template bawaan berisi 105
keyword inti; file yang disertakan saat ini berisi 112 entri — 62
`force_true`, 39 `force_false`, 11 `ignore`):

```json
{
  "force_true":  ["isPremiumUser", "hasActiveSubscription"],
  "force_false": ["shouldShowAds", "isFeatureLocked"],
  "ignore":      ["showPremiumBadge", "checkForUpdate"]
}
```

| Kategori | Arti |
|---|---|
| `force_true` | Boolean dipaksa `false → true` (premium/pro/vip, subscription/entitlement/purchase, bebas iklan) |
| `force_false` | Boolean dipaksa `true → false` (iklan tampil, terkunci/paywall, kedaluwarsa, kuota habis) |
| `ignore` | Tidak pernah di-patch (label/badge premium, cek update) |

Hanya bentuk gabungan (`isPremiumUser`, `hasActiveSubscription`) yang dipakai;
kata generik tunggal (`premium`, `pro`, `active`, `free`, `trial`, `ads`)
sengaja tidak ada agar tidak false positive luas. Bentuk `snake_case`
ternormalisasi sama dengan `camelCase`. Keyword yang muncul di `force_true`
dan `force_false` sekaligus dianggap konflik dan dibuang.

## Laporan

Setiap run menghasilkan dua laporan di samping output:

- **JSON** — data lengkap untuk diolah lagi: input, versi tool, bahasa,
  kandidat beserta skor dan alasannya, situs patch (offset, byte
  sebelum/sesudah), kandidat ambigu yang dilewati, dan status sign.
- **HTML cyberpunk** — tampilan ringkas yang enak dibaca di browser HP:
  ringkasan hasil, tabel patch, dan status tanda tangan.

Baca laporan dry-run sebelum patch: kandidat dengan skor tinggi dan alasan
yang spesifik adalah gerbang premium yang sebenarnya; kandidat generik
adalah tanda untuk menambah keyword custom atau tetap di mode aman.

## Batasan

- **Hanya arm64 AOT.** Aplikasi Flutter 32-bit (armeabi-v7a), x86_64, atau
  mode JIT/debug tidak didukung.
- **Premium server-side tidak bisa dibuka** dari client: entitlement yang
  diputuskan server, plan protobuf/server, dan validasi attestation tetap
  terkunci apa pun patch lokalnya.
- **Shorebird tidak didukung** — snapshot Dart custom-nya membuat blutter
  stok crash; FlutterPatch mendeteksinya dan memperingatkan lebih dulu.
- **Branch-flip adalah inversi**: membalik cabang juga membalik makna untuk
  pemanggil lain dari fungsi yang sama, jadi kandidat ambigu dilewati pada
  mode aman dan hasil patch tetap wajib diuji di perangkat.
- Tanda tangan hasil patch berbeda dari aslinya: aplikasi hasil patch tidak
  bisa menimpa instalasi resmi tanpa uninstall dulu, dan sebagian aplikasi
  memeriksa tanda tangannya sendiri.
- Hasil tidak dijamin untuk semua aplikasi; selalu simpan file asli (tidak
  ditimpa oleh tool ini) dan uji hasil patch sebelum dipakai harian.

## Kredit

- **GsmXteaM** — penulis FlutterPatch (desain, 11 model deteksi, pengujian
  perangkat Samsung SM-X115).
- Basis desain dari pendekatan `flutter_patcher_hide` (boolean benar via
  blutter `pp.txt`/asm).
- [blutter](https://github.com/worawit/blutter) dan
  [blutter-termux](https://github.com/AbhiTheModder/blutter-termux) — analisis
  Dart AOT.
- [APKEditor](https://github.com/REAndroid/APKEditor) — merge split APK.

---

*FlutterPatch v2.0.0 FINAL · by GsmXteaM · Lihat [CHANGELOG.md](CHANGELOG.md#v200)
untuk riwayat versi.*
