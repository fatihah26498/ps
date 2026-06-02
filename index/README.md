# ELOQUENCE — Organisasi Public Speaking Intra Kampus

Website resmi organisasi ELOQUENCE, organisasi public speaking mahasiswa intra kampus.

## 🚀 Deploy ke GitHub Pages

### Cara Deploy:

1. **Buat repository baru** di GitHub (contoh: `eloquence-org`)
2. **Upload** file `index.html` ke repository
3. Buka **Settings** → **Pages**
4. Di bagian *Source*, pilih **Deploy from a branch**
5. Pilih branch `main` dan folder `/ (root)`
6. Klik **Save**
7. Website kamu akan live di: `https://username.github.io/eloquence-org`

### Atau via Git:

```bash
git init
git add .
git commit -m "Initial commit: ELOQUENCE website"
git branch -M main
git remote add origin https://github.com/USERNAME/eloquence-org.git
git push -u origin main
```

## ✏️ Kustomisasi

Edit file `index.html` untuk mengubah:
- **Nama organisasi** — cari `ELOQUENCE` dan ganti sesuai nama orgs kamu
- **Nama kampus** — cari `Kampus Universitas` 
- **Email** — cari `eloquence@univ.ac.id`
- **Nomor WhatsApp** — cari `6281234567890`
- **Nama pengurus** — di section `#pengurus`
- **Jadwal kegiatan** — di section `#kegiatan`
- **Statistik** (120+ anggota, dll) — di section `.hero-stats`

## 📁 Struktur File

```
eloquence-org/
└── index.html     ← Satu file sudah cukup!
```

Website ini adalah single-file HTML — tidak perlu framework, build tools, atau server. Langsung jalan di GitHub Pages.

---

*Dibuat untuk tugas Quiz Vibe Coding — Topik: Keorganisasian Intra Kampus*
