# Portofolio — Mochammad Haidar Fahriansyah

Website portofolio satu halaman (single-page) dengan desain editorial gelap. Dibangun dengan **HTML + Tailwind CSS (CDN)**, Google Fonts, dan Lucide Icons — tanpa build step, jadi bisa langsung diunggah ke GitHub Pages.

![Preview OG](assets/img/og-image.jpg)

---

## 1. Menjalankan di komputer

Buka `index.html` langsung di browser (klik dua kali). Semua fitur berjalan tanpa instalasi.

Opsional, lewat server lokal:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

> Tailwind, Google Fonts, dan ikon Lucide dimuat dari internet, jadi perlu koneksi saat halaman dibuka.

---

## 2. Struktur folder

```
.
├─ index.html                 # seluruh halaman (HTML + CSS + JS)
├─ 404.html                   # halaman error (otomatis dipakai GitHub Pages)
├─ site.webmanifest           # info PWA (nama, ikon, warna)
├─ robots.txt                 # aturan crawler
├─ sitemap.xml                # peta situs untuk Google
├─ LICENSE                    # hak cipta karya & aset
├─ .nojekyll                  # agar GitHub Pages tidak memproses Jekyll
├─ .gitignore
├─ .github/workflows/pages.yml# auto-deploy ke GitHub Pages
├─ assets/
│  ├─ favicon.svg             # ikon tab browser
│  ├─ icon-192.png            # ikon PWA
│  ├─ icon-512.png            # ikon PWA
│  ├─ apple-touch-icon.png    # ikon iOS
│  ├─ img/                    # gambar yang dipakai di halaman
│  │  ├─ fotorian.jpeg        # foto hero
│  │  ├─ og-image.jpg         # gambar preview saat link dibagikan
│  │  ├─ 3d-pedang.png
│  │  ├─ doraemon.png
│  │  ├─ gerobak.png
│  │  ├─ figma-makanan.png
│  │  ├─ logo-kopi.png
│  │  ├─ opening.png
│  │  ├─ nirmana-buah.jpeg   # nirmana buah (pensil warna)
│  │  ├─ nirmana-titik.jpeg  # nirmana titik & garis
│  │  └─ nusantara-coffee-crop.png # logo Nusantara Coffee (crop)
│  └─ extra/                  # gambar cadangan (belum dipakai)
│     ├─ figma-menu.png
│     ├─ tugas-bumi.png
│     └─ nusantara-coffee-original.png
└─ _source/                   # file bantu, tidak dipakai situs
   ├─ compose.html            # desain poster fotorian + Takiya
   ├─ set-url.ps1             # ganti USERNAME/REPO otomatis
   ├─ _build-og.ps1           # generator og-image.jpg
   └─ _build-icons.ps1        # generator ikon PWA
```

---

## 3. ⚠️ Ganti URL sebelum publish (wajib)

Semua tempat yang masih bertuliskan `USERNAME` dan `REPO` harus diganti dengan akun GitHub Anda, misalnya `haidar` dan `portofolio`.

**Cara otomatis** (dari folder utama):

```powershell
powershell -ExecutionPolicy Bypass -File "_source\set-url.ps1" -User "USERNAME_ANDA" -Repo "NAMA_REPO"
```

**Cara manual** — ganti di file berikut:

| File | Yang diganti |
|---|---|
| `index.html` | `https://USERNAME.github.io/REPO/` (canonical, Open Graph, JSON-LD) dan `https://github.com/USERNAME` |
| `robots.txt` | baris `Sitemap:` |
| `sitemap.xml` | tag `<loc>` |

---

## 4. Deploy ke GitHub Pages

### Cara A — lewat website GitHub (tanpa install apa pun)

1. Buat akun di [github.com](https://github.com) lalu klik **New repository**.
2. Nama repo: mis. `portofolio`. Pilih **Public**, jangan centang "Add a README file". Klik **Create repository**.
3. Di halaman repo kosong, klik **uploading an existing file**.
4. Buka folder project ini, lalu **seret semua isi folder** (bukan foldernya) ke area upload:
   `index.html`, `404.html`, `assets`, `.github`, dst.
   - Jika `.github` / `.nojekyll` tidak ikut terunggah (file titik sering disembunyikan Windows), tidak masalah — deploy masih bisa lewat branch.
5. Klik **Commit changes**.
6. Masuk **Settings → Pages**.
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` → folder `/ (root)` → **Save**
7. Tunggu 1–2 menit, situs aktif di:
   `https://USERNAME.github.io/NAMA_REPO/`

### Cara B — GitHub Desktop (disarankan untuk update rutin)

1. Install [GitHub Desktop](https://desktop.github.com/).
2. **File → Add local repository** → pilih folder project ini → **create a repository**.
3. Isi nama repo, klik **Publish repository** (hilangkan centang "Keep this code private").
4. Setelah ter-publish, buka **Settings → Pages** seperti langkah A6.

### Cara C — Git CLI

```bash
git init
git add .
git commit -m "Portfolio 2026"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA_REPO.git
git push -u origin main
```

Lalu aktifkan Pages di **Settings → Pages** (`main` / root).

> **Deploy otomatis:** workflow di `.github/workflows/pages.yml` sudah disiapkan. Jika memakainya, di **Settings → Pages → Source** pilih **GitHub Actions** (bukan branch). Setiap `push` ke `main` akan otomatis memperbarui situs.

### Alamat situs

- Repo bernama `USERNAME.github.io` → `https://USERNAME.github.io/`
- Repo nama lain → `https://USERNAME.github.io/NAMA_REPO/`

---

## 5. Yang perlu dikustomisasi

1. **Foto profil** — ganti `assets/img/fotorian.jpeg` (rasio potret). Bila nama file berubah, sesuaikan `src` di section `#hero`.
2. **Email** — cari `id="email-text"` dan tombol salin email; juga tautan di section `#contact`.
3. **Sosial media** — ganti `href` Instagram, LinkedIn, Behance, dan GitHub (ada di contact & footer). Saat ini masih `https://instagram.com` dll.
4. **Proyek** — tiap kartu punya `data-category` (`3d`, `uiux`, `motion`, `branding`, `sketch`) dan tombol dengan `data-title`, `data-category`, `data-tools`, `data-desc` untuk isi modal. Gambar preview modal otomatis memakai gambar kartu.
5. **Menambah / mengganti proyek** — duplikasi satu blok `<div class="project-card ...">`, lalu:
   - ganti `src` gambar dan `alt`,
   - sesuaikan `data-category` (`3d` / `uiux` / `motion` / `branding` / `sketch`),
   - isi judul, badge, dan deskripsi singkat,
   - isi `data-title`, `data-category`, `data-tools`, `data-desc` pada tombol `open-modal-btn`.
   Jika memakai kategori baru, tambahkan juga tombol filter dengan `data-filter` yang sama.
6. **Warna & font** — ubah `tailwind.config` di `<head>` (objek `colors.brand` dan `fontFamily`).
7. **Skill bar** — ubah persentase teks dan kelas lebar `w-[90%]` pada bagian *Visual Competency Matrix*.
8. **Gambar preview link** (`og-image.jpg`) — ganti dengan gambar 1200×630. Bisa dibuat ulang lewat `_source/_build-og.ps1`.
9. **Domain sendiri (opsional)** — beli domain, lalu di repo buat file `CNAME` berisi `domainanda.com`, dan arahkan DNS:
   - `A` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME www` → `USERNAME.github.io`
   Aktifkan **Enforce HTTPS** di Settings → Pages.

---

## 6. Form kontak

Form saat ini hanya menampilkan notifikasi (belum mengirim email). Agar pesan benar-benar terkirim, sambungkan ke layanan gratis seperti **Formspree**:

```html
<form action="https://formspree.io/f/XXXXXX" method="POST">
```

Atau gunakan **EmailJS** bila ingin tetap memakai JavaScript tanpa redirect.

---

## 7. Checklist sebelum dibagikan

- [ ] `USERNAME` / `REPO` sudah diganti (cek `index.html`, `robots.txt`, `sitemap.xml`)
- [ ] Link Instagram / LinkedIn / Behance / GitHub sudah benar
- [ ] Email di section contact sudah benar
- [ ] Semua kartu proyek sudah sesuai (9 proyek: 3D, UI/UX, motion, branding, sketsa)
- [ ] Sudah dicoba di HP (menu hamburger, filter, modal)
- [ ] Halaman `404.html` tampil saat membuka URL acak
- [ ] Setelah online, buka [PageSpeed Insights](https://pagespeed.web.dev/) untuk cek performa

---

## 8. Catatan teknis

- Halaman memakai **Tailwind CDN**, jadi CSS diproses di browser. Untuk performa maksimal, gunakan Tailwind CLI dan host font/ikon secara lokal.
- `prefers-reduced-motion` sudah didukung: animasi dimatikan bagi pengguna yang mengaktifkannya.
- Navigasi memakai anchor (`#hero`, `#about`, dst.) sehingga tidak perlu konfigurasi routing.
- Gambar kartu memakai `loading="lazy"`, foto hero memakai `loading="eager"` + `fetchpriority="high"`.
- Semua aset memakai path relatif, sehingga tetap jalan di subfolder GitHub Pages.

---

© 2026 Mochammad Haidar Fahriansyah. Seluruh hak cipta dilindungi. Lihat [LICENSE](LICENSE).
