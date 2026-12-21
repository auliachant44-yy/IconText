# IconText

Ubah foto menjadi seni braille, setengah blok, ASCII, simbol kustom, atau mosaik emoji.
Rasio dan ukuran foto asli dijaga. Semua proses berjalan di browser, tanpa server dan tanpa unggah foto.

## Fitur
- 5 mode: Braille (2×4 titik per karakter), Blok, ASCII, Simbol kustom, Emoji
- Rasio hasil dihitung dari foto asli, dengan pengaturan rasio sel dan panel selisih rasio
- Kepadatan simbol dan warna emoji diukur dari font di perangkat Anda, jadi pemetaan mengikuti glyph yang benar-benar tampil
- Kecerahan, kontras, gamma, ambang titik, dithering Floyd–Steinberg, balik terang-gelap, mode berwarna, latar terang
- Unduh PNG dengan ukuran piksel sama dengan foto asli (maksimal 8192 px), unduh TXT, salin teks
- Seret foto, tempel (Ctrl+V), atau pilih dari galeri

## Deploy ke GitHub Pages
1. Push semua file ini ke repo GitHub (branch `main`).
2. Di repo: Settings → Pages → Source: pilih **GitHub Actions**.
3. Workflow `.github/workflows/pages.yml` berjalan otomatis. Alamatnya muncul di tab Actions dan di Settings → Pages.

Tidak ada langkah build. Situs ini hanya `index.html`.
