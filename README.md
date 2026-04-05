# 👤 Update Profile Form

Komponen form update profil yang bersih dan interaktif, dilengkapi dengan indikator kelengkapan profil — dibuat dengan HTML, CSS, dan sedikit JavaScript tanpa framework apapun.

## 📸 Tampilan

Terdiri dari dua bagian utama:
- Form input di sisi kiri (nama, email, password)
- Indikator kelengkapan profil di sisi kanan dengan lingkaran progress dan checklist

## 🛠️ Dibuat Dengan

- HTML5
- CSS3 (Grid, Flexbox, SVG Animation)
- JavaScript Vanilla (untuk toggle show/hide password)

## 📁 Struktur Proyek


## 🚀 Cara Menjalankan

1. Clone atau unduh repositori ini
2. Buka `index.html` di browser
```bash
git clone https://github.com/username/update-profile-form.git
cd update-profile-form
open index.html
```

## ✨ Fitur

- ✅ HTML, CSS & JS murni — tanpa dependensi
- ✅ Input Full Name dengan placeholder
- ✅ Validasi error pada field Email (border merah + pesan error)
- ✅ Tombol 👁 show/hide password pada field password
- ✅ Lingkaran progress SVG untuk persentase kelengkapan profil
- ✅ Checklist item selesai (dicoret) dan belum selesai
- ✅ Desain responsif (mobile & desktop)

## 📋 Komponen Form

| Field | Tipe | Keterangan |
|-------|------|------------|
| Full Name | Text | Placeholder "What should we call you?" |
| Email | Email | Menampilkan state error jika email sudah dipakai |
| Enter Password | Password | Dilengkapi tombol show/hide |
| Confirm Password | Password | Dilengkapi tombol show/hide |

## 🔄 Profile Completeness

| Status | Item |
|--------|------|
| ✅ Selesai | Create Account |
| ✅ Selesai | Update Roadmap Progress |
| ✅ Selesai | Setup Public Profile |
| ⬜ Belum | Complete your first project |
| ⬜ Belum | Invite your Friends |

## 🎨 Kustomisasi

**Mengubah persentase lingkaran progress:**
```css
.circle-progress {
  stroke-dasharray: 314;
  stroke-dashoffset: 110; /* rumus: 314 × (1 - persentase/100) */
}
```

Contoh nilai `stroke-dashoffset` untuk berbagai persentase:

| Persentase | stroke-dashoffset |
|------------|------------------|
| 25% | 236 |
| 50% | 157 |
| 65% | 110 |
| 75% | 79 |
| 100% | 0 |

**Menambah item checklist:**
```html
<!-- Item selesai (dicoret) -->
<div class="check-item done">Nama Item</div>

<!-- Item belum selesai -->
<div class="check-item todo">Nama Item</div>
```


https://roadmap.sh/projects/accessible-form-ui

**Mengubah warna error pada email:**
```css
.field.error .input-wrap input { border-color: #e03e3e; }
.error-msg { color: #e03e3e; }
```

## 📄 Lisensi

Proyek ini bersifat open source dan tersedia di bawah [Lisensi MIT](LICENSE).

---

Dibuat sebagai bagian dari tantangan Frontend Projects di [roadmap.sh](https://roadmap.sh).
