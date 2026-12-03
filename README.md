# jflumbansiantar.github.io

Portfolio sekaligus resume Julia Lumbansiantar. Live di **https://jflumbansiantar.github.io**.

Halaman utamanya adalah tangga. Seorang figur kecil berdiri di anak tangga teratas, dan
lima anak tangga membawa menu: Work, Skills, Experience, Side Projects, About. Klik satu
menu, figur berjalan turun atau naik ke sana, lalu layar bagian itu terbuka. Dicetak
(Print / Save as PDF), halaman yang sama menjadi resume utuh.

## Isi repo

| Path | Isi |
|---|---|
| `index.html` | Seluruh situs: HTML, CSS, dan JS dalam satu file, tanpa build step |
| `assets/work/*.png` | Still produk untuk kartu Systems That Shipped (wide 560×400, compact 358 lebar) |
| `illustrations/` | Sumber still produk (Stageshow kit), cara memfilmkan ulang, dan catatan review |

## Apa yang bergerak

- **Layar loading** (kunjungan pertama per sesi browser): figur berlari di ujung progres,
  berhenti kalau loading tertahan, melambai di bendera. Lalu layar loading **sobek di
  tengah** seperti kertas dan terbuka ke kiri-kanan, memperlihatkan tangga. Progresnya
  mengikuti loading yang nyata (HTML ter-parse, font, semua resource), tampil 1,7 sampai
  3 detik, bisa di-skip dengan klik/tap atau tombol apa pun. Tanpa JavaScript tidak pernah
  muncul. Untuk melihatnya lagi: buka `/?loader`.
- **Tangga**: figur yang sama (kode pose-nya dipakai bersama oleh loader dan tangga)
  berjalan ke anak tangga yang dipilih. Turun berarti melangkah lalu jatuh, naik berarti
  terangkat lalu menapak; arah hadapnya mengikuti arah jalan. Desktop: 11 anak tangga
  (menu diselingi anak tangga polos); HP: 6 anak tangga (menu saja). Posisi tangga
  dihitung dari tinggi kartu nama supaya kepala figur tidak pernah menabrak kartu.
- **Layar bagian**: terbuka sebagai layar penuh yang mekar dari posisi figur; tutup dengan
  ×, Esc, atau logo. Semua link ke sebuah bagian (nav, peta karier, "See it in the
  timeline", filter skill, `/#experience`) juga lewat tangga.
- **Work**: empat kartu dalam satu baris; tombol panah membuka dialog detail proyek (isinya
  diambil dari timeline, jadi satu sumber), kartu hamora-on membuka tautan luar. Di
  bawahnya ada peta karier yang menggambar dirinya saat terlihat; perhentiannya membuka
  perusahaan itu di Experience.
- **Skills**: klik chip menyorot proyek di Experience yang memakainya.
- **Experience**: akordeon per perusahaan, proyek di dalamnya.
- `prefers-reduced-motion`: figur tidak berjalan (langsung pindah) dan layar terbuka tanpa
  animasi.

## Mengubah isi

Semua teks ada di `index.html`:

- **Kartu nama di tangga**: `<section class="stairs">` → `<div class="st-card">` (label,
  nama, kalimat, petunjuk); plakat stack dan tahun di `<div class="st-tags">` (skrip
  memindahkannya ke dinding tangga, kiri bawah).
- **Menu di tangga**: link `<a class="st-label" href="#…">` di `<nav id="stSteps">`.
  Anak tangga dibuat oleh skrip dari array `plan` (cari `plan = wide ?`): angka = urutan
  menu, `null` = anak tangga polos. Bagian yang bisa dituju ada di array `SECTIONS`.
- **Bagian-bagiannya** tetap di `<main>`, urut seperti biasa; di layar mereka disembunyikan
  dan dipindahkan ke `<dialog id="screen">` saat dibuka, di cetak semuanya tampil.
  - **Work**: `<section id="work">`, satu `<article class="card">` per sistem. Tombol panah
    dengan `data-open="p-…"` membuka detail dari timeline; `<a class="circ" href="…">`
    membuka tautan luar.
  - **Peta karier** (di Work): perhentian di `<div class="journey">`
    (`<a class="stop" href="#job-…">`, posisi dalam persen; garisnya `<path>` di viewBox
    1000×420, satu ruas per perhentian agar tidak melintasi label).
  - **Skills**: chip di `<section id="skills">`, dicocokkan ke baris `.tech` tiap proyek;
    `data-match` untuk pola khusus, mis. `C#` → `.NET`.
  - **Experience**: `<details class="job" id="job-…">` per perusahaan, `<div class="proj"
    id="p-…">` per proyek.
  - **Side Projects** dan **About**: `<section id="side">` dan `<section id="about">`.
- Nama class `links` dipakai juga oleh baris link di kartu proyek; gaya menu nav sengaja
  ditulis sebagai `.nav .links` supaya tidak ikut mengenai kartu.

Setelah mengubah markup, buka halaman dan cek konsol browser: skrip di bagian bawah
mengandaikan elemen-elemen di atas ada; satu elemen yang dihapus bisa menghentikan skrip
sebelum sempat menyalakan bagian lain. Untuk mematikan layar loading: hapus blok
`<div class="ld">` beserta skrip di bawahnya dan bagian `ld-on` di skrip kecil `<head>`;
figur di tangga dibuat dari salinan figur loader, jadi markup SVG `ld-runner` tetap
dibutuhkan.

Still produk: lihat `illustrations/README.md`.

## Menjalankan lokal

Buka `index.html` langsung di browser, atau:

```bash
python3 -m http.server 8000
```

lalu buka http://localhost:8000. Font dimuat dari Google Fonts, jadi butuh internet
untuk tampilan yang sama dengan live; tanpa internet jatuh ke font sistem.

## Deploy

GitHub Pages dari branch `master`, folder root. Setiap merge ke `master` tayang
otomatis dalam 1–2 menit.

## Kredit

- Still produk dibuat dengan [Stageshow](https://github.com/benjitaylor/skills) (MIT).
- Font: Instrument Serif, Manrope, Caveat (Google Fonts); Onest dan Bricolage Grotesque
  untuk still hamora-on.
