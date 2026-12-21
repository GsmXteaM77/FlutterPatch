# Changelog — FlutterPatch

Semua perubahan penting FlutterPatch by GsmXteaM dicatat di file ini.
Kembali ke [README.md](README.md).

## v2.0.0

FINAL (2026-12-21).

Rilis final. Sebelas model deteksi terbukti di Samsung SM-X115, termasuk
aplikasi nyata Cashew Pro.

- **11 model deteksi tuntas**: boolean getter, purchaseID state-key,
  boolean-key, entitlement/expiry-key, plan/status string, enum/index,
  expiry date compare, containsKey/contains, field/collection, product ID,
  dan trial/kuota counter — semuanya terverifikasi dengan kontrol negatif
  yang tetap terkunci.
- **Mode aman/agresif final**: aman threshold 55 maks. 40 patch (kandidat
  ambigu dilewati), agresif threshold 40 maks. 120 patch; keduanya dapat
  ditimpa via `--threshold` / `--max-patches`.
- **Menu lengkap**: [1] Patch, [2] Scan dry-run, [3] Template keywords,
  [4] Setup tools, [5] Bersihkan ruang blutter (`.git`/source tidak
  disentuh), [6] Ganti bahasa ID/EN, [0] Keluar.
- **Input/output final**: APK/APKS/XAPK/APKM/`libapp.so`, merge split
  APKEditor tervalidasi, output terpisah tidak menimpa asli, kompresi entry
  asli dipertahankan.
- **Laporan JSON + HTML cyberpunk** dan **sign otomatis** `apksigner` +
  verifikasi tanpa `.idsig`.
- **Deteksi Shorebird** dengan peringatan sebelum blutter dijalankan.
- **Keyword custom** `flutterpatch_keywords.json`
  (`force_true`/`force_false`/`ignore`), template bawaan 105 keyword inti.
- Audit bug menyeluruh sebelum final: tidak ada bug tersisa yang
  terkonfirmasi pada jalur yang teruji.

## v1.9.x

- Model deteksi lanjutan menuju 11 model: enum/index, expiry date compare,
  containsKey/contains, field/collection, product ID, trial/kuota counter.
- Bahan uji gabungan semua model dan unit test model terbukti.
- Pengetatan skor kandidat dan penanganan kandidat ambigu.

## v1.8.x

- Model **plan/status string equality** (`plan=='premium'`, `tier=='pro'`,
  `subscriptionStatus=='active'`): pola load literal pp → String equality →
  `tbnz w0,#4` (mask tbz+tbnz), terbukti 3 kandidat/3 situs di
  FlutterPlanTest dengan dua kontrol tetap false.
- Kunci boolean generik wajib konteks subscription/plan/tier/status agar
  equality biasa tidak ikut terbalik.
- Audit bug lanjutan dan perbaikan beruntun (v1.8.1–v1.8.4-dev).

## v1.7.x

- Model **entitlement/expiry-key** gaya RevenueCat, terbukti 3 kandidat/5
  situs di FlutterEntitlementTest dengan dua kontrol tetap false.
- Perbaikan filter konteks, branch sentinel, dan merge dari hasil uji
  perangkat (v1.7.1–v1.7.2-dev).
- Pelajaran identical code folding Dart AOT: kontrol bahan uji wajib
  berstruktur beda dari target.

## v1.5.x – v1.6.x

- Menu **cleanup ruang blutter** [5] dan **ganti bahasa ID/EN** [6]
  (v1.6.1-dev); cache blutter ikut dibersihkan, `.git`/source tidak
  disentuh.
- **Deteksi Shorebird** (v1.6.3-dev) setelah Prism terbukti tidak bisa
  di-blutter karena snapshot hash custom.
- Model boolean-key (SharedPreferences/Hive/map) terbukti di
  FlutterBoolKeyTest.

## v1.4.x

- Model **purchaseID state-key** terbukti pada aplikasi nyata **Cashew
  v5.3.4**: tepat 5 patch, Cashew Pro aktif; pola asli `cmp w0, NULL`
  32-bit compressed-pointer.
- Perbaikan bengkak ukuran output (`libflutter.so`) dengan mempertahankan
  kompresi entry asli (v1.3.1-dev, dibawa ke v1.4).

## v1.0.x

- Rilis awal: patcher boolean Dart AOT arm64 berbasis blutter (sekali jalan
  + cache), parser/scanner ARM64 bawaan, skor kandidat + keyword custom,
  mode aman melewati ambigu, output terpisah, laporan JSON/HTML cyberpunk,
  sign `apksigner` + verifikasi tanpa idsig.
- Model **boolean getter** terbukti pertama kali di FlutterPremiumTest:
  tepat 6 patch, premium terbuka, kontrol tetap false.
- Basis desain dari `flutter_patcher_hide`; model Dart
  Lazy_Flutter_patcher ditinggalkan karena risiko crash tinggi.
