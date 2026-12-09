# MYBOOAM Labs — mybooam.github.io

Rumah eksperimen mybooam, ala [labs.google](https://labs.google/) — strukturnya
terinspirasi dari sana (hero besar, kartu eksperimen, filter, bagian "lulus dari
lab"), isinya sepenuhnya karya MYBOOAM. Bukan salinan Google: tanpa teks, logo,
atau aset Google.

Live: **https://mybooam.github.io**

## Isi

- `index.html` — satu halaman statis, tanpa build step. HTML + CSS + JS seperlunya.
- Filter eksperimen (Semua / Web / AI / Pembayaran / Game) dan tombol
  salin untuk perintah starter kit.
- Switcher bahasa ID / EN di header: seluruh teks halaman punya terjemahan
  Inggris (kamus `STRINGS` di `<script>`), pilihan tersimpan di
  `localStorage`, dan default mengikuti bahasa browser bila belum pernah
  dipilih.
- Saklar lampu di header (ikon bulan/matahari): mode gelap (default) dan mode
  terang krem `#F4EFE6` + merah, pilihan tersimpan di `localStorage`, default
  mengikuti `prefers-color-scheme` bila belum pernah dipilih.
- Gaya agency ala situs MINT di reel Instagram (gelap + aksen hijau, tanpa
  menyalin teks/logo/aset MINT): aksen utama mode gelap hijau mint `#4ADE80`
  (mode terang tetap merah MYBOOAM), ticker teknologi berjalan di bawah hero,
  pita pernyataan "Coba. Bangun. Luncurkan.", seksi FAQ (5 pertanyaan), dan
  pita kontak di akhir halaman.
- Animasi: hero masuk bertahap saat halaman dimuat, kartu dan seksi muncul
  halus (fade + naik) saat di-scroll dengan IntersectionObserver dan jeda
  berurutan per kolom, huruf besar kartu membesar sedikit saat hover, ticker
  berhenti saat diarahkan kursor. Ganti filter kini memutar ulang animasi
  masuk kartu yang tampil.
- Animasi mouse (hanya pointer halus, bukan sentuhan): kursor kustom berupa
  titik + cincin yang mengikuti mouse dan membesar di atas tautan/tombol/
  kartu, tombol magnetik yang tertarik sedikit ke arah kursor, parallax
  halus isi hero, dan tilt 3D kartu eksperimen mengikuti posisi mouse.
  Semua animasi mati bila `prefers-reduced-motion` aktif, dan konten tetap
  terlihat penuh tanpa JS.
- Palet MYBOOAM: krem `#F4EFE6`, merah `#E8381C`, di atas latar gelap ala Labs.

## Menambah eksperimen baru

Salin satu blok `<article class="card" …>` di dalam `#grid`, lalu isi:

- `data-cat` — salah satu: `web`, `ai`, `pembayaran`, `game`
  (tambahkan tombol filter baru di `.filters` bila kategorinya baru).
- `visual v-*` — varian warna: `v-red`, `v-moss`, `v-olive`, `v-sage`,
  `v-sand`, `v-clay`, `v-ochre`, `v-ink`, `v-plum`.
- Tag status: `live` (● Live), `soon` (Segera hadir / Produksi), `lab` (Di lab).
- CTA: tautan asli bila sudah live; kalau belum, pakai
  `<span class="card-cta disabled">…</span>` — jangan tautkan ke halaman yang
  belum ada.
- Perbarui angka di `.hero-meta` (eksperimen aktif / lulus / starter kit).

## Deploy

GitHub Pages, dari branch `main`, folder root (`/`). Setiap push ke `main`
terbit otomatis dalam 1–2 menit.

## Lisensi

Konten halaman ini © 2026 MYBOOAM.
