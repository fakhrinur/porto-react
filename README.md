# Portofolio — Fakhri Nur Majid

Website portofolio pribadi yang dibangun dengan **React 19 + TypeScript + Vite + Tailwind CSS v4**.
Desain gelap minimalis mengikuti arah di `DESIGN.md` (palet Lumen, IBM Plex Sans + JetBrains Mono, tanpa gradasi warna, motion klik dan scroll).

## Menjalankan

```bash
npm install
npm run dev
```

Buka `http://localhost:5173`.

Perintah lain:

```bash
npm run build    # build produksi ke folder dist/
npm run preview  # pratinjau hasil build
npm run lint     # oxlint
```

## Struktur

```
src/
├─ components/     # Navbar, Hero, About, Skills, Projects, Certificates, Experience, Contact, Footer
├─ data/
│  └─ portfolio.ts # SEMUA konten: nama, bio, skill, proyek, pengalaman, kontak
├─ hooks/          # useReveal (animasi scroll), useActiveSection (menu aktif)
├─ App.tsx
└─ index.css       # tema Tailwind, token warna, animasi reveal
design-system/lumen/MASTER.md  # sumber arah desain
DESIGN.md                      # ringkasan arah desain
```

## Konten

Semua konten ada di `src/data/portfolio.ts`:

- `profile` → nama, email, lokasi, sosial (GitHub, LinkedIn, Email)
- `stats`, `focusAreas`, `skillGroups` → ringkasan dan keahlian
- `projects` → daftar proyek, tiap proyek punya `repos` (satu atau lebih link GitHub) dan `googleDrive` opsional
- `experiences` → pengalaman kerja

Foto profil ada di `public/foto-fakhri.webp` (WebP, lebar 900 px) dan dipakai di `src/components/Hero.tsx`.

## Deploy

Paling mudah lewat [Vercel](https://vercel.com) atau [Netlify](https://netlify.com):

1. Push repo ini ke GitHub.
2. Import repo di Vercel/Netlify.
3. Framework preset: **Vite** · Build command: `npm run build` · Output: `dist`.

## Lisensi

Bebas dipakai dan dimodifikasi untuk keperluan pribadi.
