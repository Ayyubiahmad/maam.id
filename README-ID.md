# 叠号 (MAAM) — Versi Bahasa Indonesia

Fork terjemahan Bahasa Indonesia dari proyek asli
**ldjx7/multi-agent-account-manager** (v0.5.0, commit `567e763`).
Kredit penuh atas aplikasi ini untuk penulis asli (ldjx7).
Lisensi: Apache-2.0 (lihat `LICENSE`).

Yang diubah di fork ini **hanya bahasa** — tidak ada fitur yang
dihapus atau ditambah.

## Yang diubah

| File | Perubahan |
|---|---|
| `src/locales/id.ts` (baru) | Kamus Bahasa Indonesia: **996 string UI** diterjemahkan dari Inggris/Mandarin. Semua kunci dan placeholder `{0}`, `{1}` sama persis dengan `en.ts`. |
| `src/i18n.ts` | Bahasa `id` ditambahkan (`AppLanguage = "zh-CN" \| "en" \| "id"`). Bahasa default saat pertama dibuka adalah **Bahasa Indonesia**. Kalau ada kunci yang belum ada di kamus Indonesia, tampilannya memakai bahasa Inggris (bukan Mandarin). |
| `src/main.ts` | Pilihan "Bahasa Indonesia" ditambahkan di Pengaturan → Bahasa. Sebutan `@semua` memakai kata "semua" saat bahasa Indonesia aktif. |
| `src-tauri/src/lib.rs` | Perintah `set_app_language` menerima `"id"` (label native/tray memakai bahasa Inggris sebagai pengganti Mandarin). |

Bahasa Mandarin (`zh-CN`) dan Inggris (`en`) tetap ada dan tetap bisa
dipilih di Pengaturan → Bahasa.

## Cara build APK Android (GitHub Actions — cara yang disarankan)

Repo ini sudah punya workflow `.github/workflows/release.yml`
yang bisa build APK Android. Tidak perlu install Rust/JDK/NDK
di komputer sendiri.

1. Push repo ini ke GitHub (fork atau repo baru).
2. Buka tab **Actions** → workflow **Build installers** →
   **Run workflow**.
3. Pilih `android_variant: debug` (atau `release` kalau sudah
   punya keystore di Secrets).
4. Tunggu sampai selesai (±30–60 menit), lalu unduh artifact
   **`android-universal-debug`** — di dalamnya ada file `.apk`.

## Cara build lokal (opsional)

Butuh: Node.js 22+, Rust 1.85+, JDK 17, Android SDK
(platform 36/37, build-tools 37.0.0) + NDK 28.2.13676358.

```bash
npm ci
npm run build        # cek frontend (TypeScript + Vite)
npm run tauri -- android init --ci --skip-targets-install
npm run tauri -- android build --debug --apk --ci
```

APK hasil build ada di
`src-tauri/gen/android/app/build/outputs/apk/universal/debug/`.

Catatan: build Android lokal di VM kecil (RAM 8 GB) tidak disarankan —
kompilasi Rust untuk 4 ABI Android berat dan rawan kehabisan memori.
Pakai GitHub Actions saja.

## Cek terjemahan

```bash
npm ci
npx tsc --noEmit   # harus lolos tanpa error
npm run build      # bundle di dist/ harus mengandung teks Indonesia
```
