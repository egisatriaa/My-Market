## Preview Website
https://egiisatriadyw.github.io/E-commerce_Project/


---
# 🛒 MyMarket – Grocery E-Commerce Website

Situs web e-commerce modern untuk toko bahan pangan dengan fokus pada **pengalaman pengguna intuitif**, **navigasi cepat**, dan **fungsi keranjang belanja real-time**.

---

## Fitur Utama

### 1️⃣ 🛍️ **Keranjang Belanja Real-Time dengan LocalStorage**
Sistem keranjang yang sepenuhnya berjalan di sisi klien dan disimpan di `localStorage`.

**Kemampuan:**
- Tambah/ubah jumlah produk langsung dari halaman produk.
- Badge angka otomatis di ikon keranjang (**termasuk di sticky & mobile header**).
- Sinkronisasi instan antara semua halaman: `index.html`, `product.html`, dan `cart.html`.
- Tidak memerlukan backend — semuanya disimpan di browser pengguna.

---

### 2️⃣ 🔍 **Preview Produk Interaktif**
Saat pengguna mengklik produk, detail lengkap langsung muncul di panel *preview* di sidebar.

**Fitur lengkap:**
- Update gambar, harga, diskon, rating, dan info penjual secara instan.
- Mendukung label **"New"** dan **diskon (30%, 40%, 50%)**.
- Tidak mengganggu alur belanja — tetap di halaman yang sama.

---

### 3️⃣ 🎚️ **Filter Produk Dinamis**
Filter berbasis JavaScript memungkinkan pengguna menyaring produk secara real-time **tanpa reload**.

**Kemampuan filter:**
- **Rentang harga**: Slider dari `$0 – $30` (nilai awal: `$21`).
- **Diskon**: Checkbox untuk 30%, dan 50% off.
- **Produk baru**: Filter khusus untuk item dengan label "New".
- **Reset otomatis**: Tombol "Reset" mengembalikan semua filter ke keadaan awal.

---

### 4️⃣ 🧠 **Add To Cart yang Cerdas & Reusable**
Tombol "Add To Cart" dapat digunakan di **semua halaman** (`index.html`, `product.html`, dll) tanpa duplikasi kode.

**Implementasi:**
- Menggunakan atribut `data-*` untuk menyimpan metadata produk.
- Listener dipasang sekali dan dapat digunakan berulang.
- Validasi harga otomatis untuk mencegah data `NaN`.
- Feedback visual: teks berubah menjadi "Added! 🛒" selama 1 detik.

---

### 5️⃣ 📱 **Desain Responsive Mobile-First**
Seluruh tampilan dibangun dengan prinsip **mobile-first** menggunakan TailwindCSS.

**Fitur responsif:**
- Header kompak dengan menu dropdown di layar kecil.
- Sidebar filter hanya muncul di tablet/desktop (`lg:`).
- Grid produk otomatis menyesuaikan: 1 kolom (mobile), 2 (tablet), 3 (desktop).
- Ikon cart & wishlist tetap aksesibel di semua ukuran layar.

---

### 6️⃣ 🎨 **UI Konsisten & Estetika Modern**
Desain bersih dengan palet warna hijau segar yang merepresentasikan kesegaran produk.

**Elemen visual:**
- Badges diskon (merah) dan "New" (kuning) yang mencolok.
- Hover effect pada kartu produk dan tombol.
- Font khas: **Merienda** untuk branding, **Cabin** untuk teks biasa.
- Shadow, rounded corners, dan spacing konsisten di seluruh komponen.

---

### 7️⃣ 🔒 **Kode JavaScript yang Aman & Modular**
Meskipun menggunakan vanilla JS, struktur kode dirancang agar **tidak bentrok** dan **mudah diperluas**.

## 🛠 Teknologi yang Digunakan

| Teknologi              | Fungsi                                      |
|------------------------|---------------------------------------------|
| **HTML5**              | Struktur dasar halaman                      |
| **TailwindCSS**        | Styling responsif & utility-first           |
| **Vanilla JavaScript** | Interaksi dinamis, keranjang, filter        |
| **Google Fonts**       | `Merienda` & `Cabin` untuk tipografi        |
| **LocalStorage**       | Penyimpanan sementara keranjang belanja     |
| **SVG Icons**          | Ikon cart, wishlist, lokasi, dll            |

---

## 💡 Catatan Pengembang

- Website masih dalam pengembangan
- Masih terdapat beberapa bug yang belum di fix
- fitur yang belum selesai:
- 1. About Us 
- 2. Return Police
- 3. Help Center
- 4. My Account
- 5. location
- 6. Wishlist/Favorite
- 7. Pages dan dropdownya
- 8.Contact Us
- 9. Footer belum ada hyperlink
---

> ✨ **MyMarket** dirancang untuk menjadi **starter template e-commerce sederhana**, cepat, dan mudah dikembangkan lebih lanjut.

