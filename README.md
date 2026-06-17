# Panduan Setup — Bot Build APK Flutter

## Update v2.0.0 — Peningkatan Reliabilitas Build

Versi ini fokus memperbaiki satu masalah utama: **build sering gagal padahal source code ZIP-nya benar**, karena tidak ada retry/timeout di komunikasi bot ↔ GitHub. Perubahan:

**`github.js`** (ditulis ulang total):
- Semua request ke GitHub API sekarang punya **retry otomatis** dengan exponential backoff (default 5x percobaan) untuk error sementara (network blip, 429 rate limit, 500/502/503/504).
- Setiap request punya **timeout** eksplisit (30 detik untuk API biasa, 120 detik untuk upload/download file besar) — sebelumnya request bisa hang tanpa batas waktu.
- Upload ZIP ke GitHub Release dan download artifact APK kini retry otomatis jika gagal di tengah jalan.
- Polling `workflow_dispatch` → run ID lebih toleran (interval lebih pendek, lebih banyak percobaan, pesan error lebih jelas kalau run tidak ketemu).
- `deleteRelease` sekarang idempotent — tidak error kalau release sudah terhapus duluan.
- Log error kegagalan build kini lebih pintar: mencari baris yang benar-benar mengandung kata kunci error (bukan cuma 60 baris terakhir mentah-mentah).

**`index.js`**:
- ZIP yang dikirim user **divalidasi dulu** sebelum diupload ke GitHub: cek file tidak corrupt, tidak kosong, dan ada `pubspec.yaml` di dalamnya. Ini mencegah upload sia-sia untuk ZIP yang jelas-jelas tidak akan bisa dibuild.
- Validasi ukuran file (maks 2GB, sesuai batas asset GitHub Release) dilakukan di awal sebelum proses download dari Telegram.
- `monitorBuild` sekarang **tahan terhadap error sementara** saat polling status — sebelumnya satu kegagalan `getRunStatus()` langsung membatalkan seluruh proses monitoring (build dianggap gagal padahal sebenarnya masih berjalan normal di GitHub). Sekarang ada toleransi hingga 6 kali kegagalan beruntun sebelum benar-benar menyerah.
- Pengambilan artifact APK dan unzip-nya dibungkus try-catch terpisah dengan pesan error yang jelas, plus retry sekali untuk `getArtifacts`.
- Validasi konfigurasi (`BOT_TOKEN`, `GITHUB_TOKEN`, dll) saat startup — bot akan langsung kasih tahu di log kalau ada yang belum diisi, daripada baru ketahuan saat user pertama kali coba build.
- Bot mengecek koneksi ke repo GitHub saat startup untuk mendeteksi token invalid lebih awal.
- Ditambahkan `unhandledRejection`/`uncaughtException` handler global supaya satu error tak terduga di salah satu handler tidak mematikan seluruh bot.

**`.github/workflows/build-apk.yml`** (ditulis ulang):
- Validasi ZIP (`unzip -t`) sebelum diekstrak, dengan pesan error jelas kalau corrupt.
- Caching Flutter SDK dan pub dependencies (`actions/cache`) — build jadi lebih cepat di run berikutnya.
- Download ZIP pakai `curl --retry 3` agar tahan network blip di sisi runner GitHub.
- `--no-pub` saat `flutter build apk` (karena `pub get` sudah dijalankan terpisah) agar tidak ada double-fetch dependency yang bisa gagal.
- Tambahan patch otomatis untuk `kotlin_version` di `android/build.gradle` kalau project lama belum mendefinisikannya (penyebab umum build gagal di Flutter project lawas).
- Step verifikasi eksplisit bahwa file `.apk` benar-benar ada sebelum upload artifact, dengan `if-no-files-found: error` supaya kegagalan terdeteksi cepat dan jelas, bukan artifact kosong yang membingungkan.
- `timeout-minutes: 30` di level job supaya runner tidak menggantung tanpa batas kalau ada step yang stuck.

**Catatan penting**: peningkatan ini menangani kegagalan yang disebabkan oleh *infrastruktur* (jaringan, timeout, API GitHub, konfigurasi project lawas). Jika ZIP project Flutter kamu sendiri memang punya error kode (misalnya dependency Dart yang salah versi, atau native code Android/iOS yang error), build tetap akan gagal — itu memang seharusnya, dan sekarang pesan error yang dikirim ke Telegram akan jauh lebih jelas menunjukkan baris mana yang bermasalah.

## Apa yang berubah (versi sebelumnya)

`github.js` lama berisi 5,2 MB kode yang diobfuscate sampai jadi satu baris tak terbaca, dan token GitHub yang ditanam di dalamnya sudah revoked/expired (itu sebabnya muncul `Bad credentials` saat "buat release"). File itu sudah saya tulis ulang jadi bersih dan bisa dibaca (`github.js` baru), memakai token GitHub **milikmu sendiri** lewat environment variable, bukan token siapa-siapa yang tertanam di kode.

`config.js` juga saya rapikan: `BOT_TOKEN`, `ADMIN_IDS`, dan `OWNER_ID` yang sebelumnya punya nilai default hardcoded (kemungkinan besar punya pembuat script aslinya) sekarang wajib diisi sendiri lewat `.env`.

`index.js` dan `queue.js` saya biarkan apa adanya — tidak ada bug di situ. Satu hal yang perlu kamu perhatikan: di `index.js` baris 46–47 masih ada `API_ID`/`API_HASH` default hardcoded. Itu kredensial GramJS (dipakai bot login sebagai akun Telegram biasa, bukan lewat Bot API). Sebaiknya jangan dipakai — bikin punya sendiri (langkah 5).

## Langkah 1 — Buat repo GitHub baru

1. Login ke github.com, klik **New repository**.
2. Beri nama, misal `flutter-apk-builder`.
3. Set **Public** (supaya file ZIP/APK yang diupload sementara bisa didownload langsung tanpa ribet token, dan supaya GitHub Actions gratis tanpa batas menit).
4. Buat repo (tidak perlu isi README/dll, kosong juga tidak masalah).

## Langkah 2 — Upload workflow

Folder `.github/workflows/build-apk.yml` yang saya sertakan tinggal di-upload ke repo itu (lewat web GitHub: **Add file → Upload files**, jaga strukturnya `.github/workflows/build-apk.yml`), atau lewat git:

```
git clone https://github.com/USERNAME/flutter-apk-builder.git
# copy folder .github ke dalamnya
cd flutter-apk-builder
git add .
git commit -m "add build workflow"
git push
```

## Langkah 3 — Buat Personal Access Token (PAT)

1. GitHub → foto profil → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Repository access: pilih **Only select repositories** → pilih `flutter-apk-builder`.
3. Permissions yang dicentang:
   - **Contents**: Read and write (untuk bikin release & upload asset)
   - **Actions**: Read and write (untuk trigger workflow & baca status/artifact)
4. Generate, lalu **copy token-nya sekarang** (cuma muncul sekali).

Kalau pakai **classic token** (Settings → Developer settings → Tokens classic), centang scope `repo` dan `workflow`.

## Langkah 4 — Isi environment variable

Salin `.env.example` jadi `.env`, isi:

```
GITHUB_TOKEN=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
GITHUB_OWNER=yunihasibuan028-jpg
GITHUB_REPO=BUILDAPKFREE
GITHUB_BRANCH=main
```

Kalau hosting bot di panel/VPS yang tidak baca file `.env` otomatis, masukkan variabel-variabel itu lewat menu Environment Variables di panel tersebut, atau pasang package `dotenv` dan tambahkan `require("dotenv").config();` di baris paling atas `index.js`.

## Langkah 5 — Kredensial Telegram milikmu sendiri

1. **BOT_TOKEN**: chat **@BotFather** di Telegram → `/newbot` → ikuti instruksi → copy token.
2. **API_ID** & **API_HASH**: login ke **my.telegram.org** → **API development tools** → buat aplikasi baru → copy `api_id` dan `api_hash`.
3. **OWNER_ID** / **ADMIN_IDS**: ID Telegram kamu sendiri (chat **@userinfobot** untuk lihat ID-nya).

Isi semua ke `.env`.

## Langkah 6 — Jalankan

```
npm install
npm start
```

Coba kirim ulang file ZIP project Flutter ke bot. Kalau masih error, cek pesannya:
- `Bad credentials` → token GitHub salah/belum punya akses ke repo itu.
- `404` → nama `GITHUB_OWNER`/`GITHUB_REPO`/nama file workflow tidak cocok dengan yang ada di repo.
- Workflow tidak jalan sama sekali → cek tab **Actions** di repo, pastikan Actions tidak didisable (repo baru kadang perlu klik "I understand my workflows, go ahead and enable them").

## Tentang fitur Web to APK

Fitur ini saya nonaktifkan sementara (`WEB2APK_MAINTENANCE: true`) karena butuh workflow + template project Flutter WebView terpisah yang belum ada di sini. Kalau nanti mau diaktifkan, bilang saja, saya bantu buatkan `web2apk.yml` dan template-nya.
