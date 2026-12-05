<div align="center">

<img src="resources/assets/logo_avenge.png" alt="Logo AVENGE" width="220" />

# AVENGE

### The Path of Ifaruz: From The Ashes

Website profil resmi game aksi fantasi pixel-art **AVENGE**, dilengkapi portal berita dan sistem manajemen konten (CMS) berbasis Laravel & React.

![Laravel](https://img.shields.io/badge/Laravel-13.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Inertia.js](https://img.shields.io/badge/Inertia.js-3.0-9553E9?style=for-the-badge&logo=inertia&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

[Mainkan Trial Demo](https://avenge.motrack.web.id/)

</div>

---

## Daftar Isi

- [Tentang AVENGE](#tentang-avenge)
- [Alur Website](#alur-website)
- [Tim Pengembang](#tim-pengembang)
- [Fitur](#fitur)
- [Tech Stack](#tech-stack)
- [Struktur Folder](#struktur-folder)
- [Instalasi & Menjalankan Proyek](#instalasi--menjalankan-proyek)
- [Catatan Pengembangan](#catatan-pengembangan)
- [Ucapan Terima Kasih](#ucapan-terima-kasih)

---

## Tentang AVENGE

⚔️ **AVENGE – The Path of Ifaruz: From The Ashes**

**AVENGE** adalah website landing page interaktif dan portal informasi untuk game aksi fantasi abad pertengahan bergaya *pixel art*. Website ini memperkenalkan kisah dunia game, karakter, cuplikan gameplay, trailer resmi, serta berita perkembangan game kepada para pemain, sekaligus menyediakan dashboard CMS untuk pengelolaan konten.

*Sorotan Utama:*

- Pengalaman visual bergaya *pixel art* dengan animasi GSAP & canvas interaktif
- Kisah dunia game (*Interactive Story Book Modal*)
- Showcase karakter beserta statistik & animasi aksi
- Portal Pusat Berita dengan filter kategori dan paginasi
- Dashboard Admin, Multi-Team, dan Keamanan Autentikasi Modern (2FA & Passkeys)

---

## Alur Website

1. **Pengunjung Publik**
   - Membuka `/` → disambut **Pixel Loading Screen** berbasis HTML5 Canvas + GSAP yang menyusun logo blok demi blok piksel, lalu menghilang dengan partikel api piksel.
   - Menjelajahi **Hero** (*parallax scroll* GSAP ScrollTrigger), **Story** (4 chapter modal buku 3D interaktif), **Trailer** (YouTube embed berbingkai pixel), **Character Showcase** (idle/action sprite & *pixel dust*), **Gameplay Preview** (video `.webm`), **Latest Articles**, **Meet The Team** (*3D flip card*), dan **Footer**.
   - Mengakses `/news` untuk melihat seluruh berita pada papan kayu pixel dengan filter kategori dan paginasi (3 item per halaman), atau `/news/{slug}` untuk membaca detail artikel beserta artikel terkait.
   - Perpindahan halaman Inertia dilengkapi transisi *pixel grid* (`RouteLoadingScreen`).
2. **Pengguna Terautentikasi & Tim**
   - Login / Registrasi melalui Laravel Fortify (mendukung verifikasi email, 2FA, dan Passkeys).
   - Mengelola tim, keanggotaan, undangan tim, serta pengaturan profil & keamanan melalui `/{current_team}/dashboard` dan `/settings/*`.
3. **SuperAdmin (CMS)**
   - Mengelola **Kategori** (`/superadmin/categories`) dan **Berita** (`/superadmin/news`) lengkap dengan upload gambar ke storage publik, pencarian judul, filter kategori, pembuatan `slug` unik otomatis, dan *soft delete*.

---

## Tim Pengembang

<div align="center">

<img src="resources/assets/logo_team.png" alt="Logo Tim Mie Ayam 4 Porsi" width="120" />

### Mie Ayam 4 Porsi

*"ngeluh boleh, capek boleh, tapi kalo laper ajak temen ke mie ayam pak suroso sebelah warung Bebek goreng haji Slamet(asli)"*

</div>

<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/hanNajib">
        <img src="https://github.com/hanNajib.png?size=100" width="90" alt="Ahmad Royhan Najib" /><br />
        <sub><b>Ahmad Royhan Najib</b></sub>
      </a><br />
      <sub>Frontend Developer & Mascot Artist</sub>
    </td>
    <td align="center">
      <a href="https://github.com/AsyamRafifAubinFawwaz">
        <img src="https://github.com/AsyamRafifAubinFawwaz.png?size=100" width="90" alt="Asyam Rafif Aubin Fawwaz" /><br />
        <sub><b>Asyam Rafif Aubin Fawwaz</b></sub>
      </a><br />
      <sub>Project Manager & Frontend Developer</sub>
    </td>
    <td align="center">
      <a href="https://github.com/Shevadzikra">
        <img src="https://github.com/Shevadzikra.png?size=100" width="90" alt="Shevadzikra Ihsan Aimanullah" /><br />
        <sub><b>Shevadzikra Ihsan Aimanullah</b></sub>
      </a><br />
      <sub>Technical Writer & Frontend Developer</sub>
    </td>
    <td align="center">
      <a href="https://github.com/ImGathan">
        <img src="https://github.com/ImGathan.png?size=100" width="90" alt="Gathan Fairuz Izzuddin" /><br />
        <sub><b>Gathan Fairuz Izzuddin</b></sub>
      </a><br />
      <sub>UI/UX Designer & Multimedia Designer</sub>
    </td>
  </tr>
</table>

---

## Fitur

| Fitur | Deskripsi |
| --- | --- |
| **Pixel Loading & Route Transition** | Animasi pembuka logo piksel dengan efek partikel api (`LoadingScreen`) serta transisi halaman Inertia berbasis kanvas grid (`RouteLoadingScreen`). |
| **Hero Parallax & Smooth Scroll** | Parallax scroll multi-layer (awan, gunung, siluet karakter, video `.webm`) dengan navigasi *smooth scroll* menggunakan Lenis. |
| **Interactive Story Chapters** | 4 kartu cerita yang membuka modal buku 3D di desktop (lengkap dengan animasi balik halaman) dan navigasi keyboard (`ArrowLeft`, `ArrowRight`, `Escape`). |
| **Trailer & Gameplay Showcase** | Embed trailer YouTube berbingkai pixel serta daftar fitur gameplay dengan preview video `.webm`. |
| **Character Showcase** | Profil 4 karakter (*Ifaruz*, *King Avhes*, *Yor Bijan*, *Zawwaf*) dengan animasi transisi GSAP, debu piksel, dan sprite GIF interaktif saat diklik. |
| **Pusat Berita & Detail Artikel** | Halaman daftar berita (`/news`) dengan papan kayu pixel, filter kategori, paginasi, serta halaman baca artikel (`/news/{slug}`) dengan artikel terkait. |
| **Meet The Team** | Kartu anggota tim interaktif dengan efek *3D flip* (avatar pixel di depan, foto & quote di belakang). |
| **Autentikasi Modern** | Login, registrasi, reset password, verifikasi email, 2FA (TOTP + recovery codes), dan Passkeys (WebAuthn). |
| **Multi-Team & Settings** | Pembuatan tim, perpindahan tim aktif, undangan anggota via email, serta pengaturan profil, keamanan, dan tema tampilan (`light`/`dark`/`system`). |
| **SuperAdmin CMS** | Manajemen CRUD Kategori dan Berita (upload gambar ke storage publik, pencarian, filter, auto-slug, dan *soft delete*). |

---

## Tech Stack

<div align="center">

<table>
  <tr>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/laravel/laravel-original.svg" width="60" height="60" alt="Laravel" />
      <br /><b>Laravel 13</b>
    </td>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/php/php-original.svg" width="60" height="60" alt="PHP" />
      <br /><b>PHP 8.3+</b>
    </td>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/react/react-original.svg" width="60" height="60" alt="React" />
      <br /><b>React 19</b>
    </td>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/typescript/typescript-original.svg" width="60" height="60" alt="TypeScript" />
      <br /><b>TypeScript</b>
    </td>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/tailwindcss/tailwindcss-original.svg" width="60" height="60" alt="Tailwind CSS" />
      <br /><b>Tailwind CSS v4</b>
    </td>
  </tr>
</table>

</div>

| Teknologi | Peran dalam proyek |
| --- | --- |
| **PHP `^8.3` & Laravel `^13.17`** | Backend utama, routing, validasi, ORM Eloquent, storage publik, dan arsitektur aplikasi. |
| **Inertia.js `^3.0`** | Penghubung monolith Laravel dengan React SPA tanpa perlu membuat REST API terpisah. |
| **React `^19.2` & TypeScript `^5.7`** | Pengembangan antarmuka halaman publik dan panel admin yang *type-safe* (dilengkapi React Compiler). |
| **Tailwind CSS `^4.0`** | Styling responsif dengan palet warna khas merah-gelap & amber (`#5A121B`, `#81081F`, `#8C1C2A`, `#270204`) serta utilitas animasi `tw-animate-css`. |
| **Laravel Fortify & Passkeys** | Sistem autentikasi lengkap termasuk 2FA dan login berbasis WebAuthn/Passkey. |
| **Laravel Wayfinder** | Generator otomatis fungsi route & controller Laravel bertipe TypeScript (`@/routes`, `@/actions`). |
| **GSAP `^3.15` & Lenis `^1.3`** | Animasi *timeline*, *ScrollTrigger parallax*, transisi kartu/modal, serta *smooth scrolling*. |
| **Radix UI, Lucide & Sonner** | Komponen aksesibel (Dialog, AlertDialog, Select, Dropdown, Sidebar), ikon, dan toast notifikasi. |
| **Lottie (`dotlottie-react`)** | Dukungan animasi vektor/sprite interaktif pada showcase karakter. |
| **Vite `^8.0`** | Bundler frontend super cepat untuk pengembangan dan build produksi. |

Font utama yang digunakan adalah **Kemco Pixel Bold** dan **DePixelKlein** (`resources/fonts/`), serta **Instrument Sans** (Bunny Fonts).

### Tools & Pengujian

<table>
  <tr>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/vitejs/vitejs-original.svg" width="48" height="48" alt="Vite" />
      <br /><b>Vite</b><br /><sub>Asset Bundler</sub>
    </td>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/sqlite/sqlite-original.svg" width="48" height="48" alt="SQLite / MySQL" />
      <br /><b>SQLite / MySQL</b><br /><sub>Database</sub>
    </td>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/docker/docker-original.svg" width="48" height="48" alt="Docker" />
      <br /><b>Docker</b><br /><sub>Containerization</sub>
    </td>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/git/git-original.svg" width="48" height="48" alt="Git" />
      <br /><b>Git</b><br /><sub>Version Control</sub>
    </td>
  </tr>
</table>

> Pengujian & kualitas kode didukung oleh **Pest**, **PHPStan (Larastan)**, **Laravel Pint**, **ESLint**, dan **Prettier**.

---

## Struktur Folder

```text
avenge/
├── app/
│   ├── Actions/                # Aksi Fortify & manajemen tim
│   ├── Http/
│   │   ├── Controllers/        # WelcomeController, NewsController, DashboardController, SuperAdmin/*
│   │   ├── Middleware/         # HandleInertiaRequests, EnsureTeamMembership, HandleAppearance
│   │   └── Requests/           # Form Request validation (settings & teams)
│   ├── Models/                 # User, Team, Category, News, Gameplay, Membership
│   └── Providers/              # AppServiceProvider & FortifyServiceProvider
├── database/
│   ├── migrations/             # Skema users, teams, passkeys, categories, news, gameplay
│   └── seeders/                # Seeder database awal
├── resources/
│   ├── assets/                 # Sprite GIF, video .webm, latar belakang, aset UI pixel, logo project & tim
│   ├── css/app.css             # Konfigurasi Tailwind v4, font kustom, & styling pixel
│   ├── fonts/                  # DePixelKlein.ttf & Kemco Pixel Bold.ttf
│   ├── js/
│   │   ├── components/avenge/  # Hero, Trailer, Character, Gameplay, News, Team, Navbar, Footer, LoadingScreen
│   │   ├── components/ui/      # Komponen UI berbasis Radix / shadcn
│   │   ├── contexts/           # SmoothScrollContext (Lenis)
│   │   ├── layouts/            # MainLayouts, app-layout, auth-layout, settings/layout
│   │   └── pages/              # welcome, section/world, News/*, SuperAdmin/*, dashboard, auth/*, teams/*, settings/*
│   └── views/app.blade.php     # Root Blade template untuk Inertia
├── routes/
│   ├── web.php                 # Route publik, dashboard tim, undangan, & superadmin
│   └── settings.php            # Route pengaturan profil, keamanan, passkeys, & tim
├── Dockerfile                  # Konfigurasi container PHP 8.3 + Bun
├── composer.json               # Dependensi PHP & script setup/lint/test
├── package.json                # Dependensi JS/TS & script Vite/lint/types
└── vite.config.ts              # Konfigurasi Vite, React Compiler, Tailwind, & Wayfinder
```

---

## Instalasi & Menjalankan Proyek

```bash
# 1. Clone repository
git clone <URL-REPO-KAMU>
cd avenge

# 2. Setup otomatis (install Composer & npm, copy .env, key generate, migrate, build)
composer setup

# 3. Buat symbolic link storage agar gambar berita dapat diakses publik
php artisan storage:link

# 4. Jalankan server pengembangan (Laravel + Vite)
composer dev
```

Untuk memeriksa kualitas kode dan menjalankan test suite:

```bash
composer ci:check
```

---

## Catatan Pengembangan

- Gambar berita pada modul SuperAdmin disimpan di disk `public` (`storage/app/public/news`), sehingga `php artisan storage:link` wajib dijalankan agar gambar tampil di `/storage/...`.
- Halaman **Gameplay** di landing page (`GameplaySection`) saat ini masih membaca data statis di frontend, sementara `SuperAdmin\GameplayController` dan tabel `gameplay` sudah disiapkan di backend.
- Pada `bootstrap/app.php`, terdapat pengecualian CSRF untuk `login` dan `superadmin/*` untuk kebutuhan pengujian lokal; pastikan ini ditinjau ulang sebelum deploy produksi.

---

## Ucapan Terima Kasih

- **Motrack**, **Saranbaca**, dan **gleverit** sebagai pihak pendukung (*Supported By*).
- [Laravel](https://laravel.com/), [Inertia.js](https://inertiajs.com/), [React](https://react.dev/), [Tailwind CSS](https://tailwindcss.com/), [GSAP](https://gsap.com/), [Devicon](https://devicon.dev/), dan [Shields.io](https://shields.io/).

<div align="center">

© 2026 AVENGE. All Rights Reserved.

</div>
