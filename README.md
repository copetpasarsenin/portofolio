# Portfolio - Richard

Website portfolio pribadi dengan desain modern, tema gelap, dan animasi yang halus.

## Fitur

- Tema gelap dengan efek glassmorphism
- Animasi typing otomatis
- Particle background interaktif
- Responsif (mobile, tablet, desktop)
- Filter proyek
- Animasi skill bar dan counter
- Scroll reveal animation
- Form kontak (siap untuk Formspree)

## Teknologi

- HTML5
- CSS3 (custom properties, glassmorphism, gradients)
- Vanilla JavaScript (IntersectionObserver, Canvas API)
- Boxicons
- Google Fonts (Inter)

## Deploy ke GitHub Pages

### 1. Buat Repository Baru
- Buka https://github.com/new
- Nama repository: portfolio
- Set ke Public
- Klik Create repository

### 2. Push Kode
```
cd portfolio
git init
git add .
git commit -m "Initial commit: Portfolio website"
git branch -M main
git remote add origin https://github.com/USERNAME/portfolio.git
git push -u origin main
```

### 3. Aktifkan GitHub Pages
1. Buka Settings pada repository
2. Scroll ke bagian Pages (sidebar kiri)
3. Di Source, pilih Deploy from a branch
4. Pilih branch main dan folder / (root)
5. Klik Save

### 4. Akses Website
```
https://USERNAME.github.io/portfolio
```

Ganti USERNAME dengan username GitHub kamu.

## Kustomisasi

- Nama dan Bio: Edit di index.html
- Proyek: Tambahkan project card baru di section proyek
- Keahlian: Edit skill cards di section keahlian
- Warna: Ubah CSS custom properties di :root pada style.css
- Kontak: Ganti link sosial media dan email
- Foto: Ganti div image-placeholder dengan tag img di section tentang
