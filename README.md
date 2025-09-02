# 🌐 Error Pages Template

Ini adalah kumpulan **custom error pages** dengan desain modern, responsif, dan konsisten.  
Dibuat hanya dengan HTML + CSS (tanpa framework), sehingga ringan, cepat dimuat, dan mudah dipasang di berbagai web server.

---

## 📌 Fitur
- Desain modern dengan background gradasi gelap dan container putih elegan.  
- Menggunakan font Quicksand dari Google Fonts agar tampilan lebih friendly.  
- Animasi lembut: efek fade-in dan ikon SVG melayang.  
- Setiap halaman memiliki ikon error bawaan berbasis SVG.  
- Struktur kodenya sederhana dan mudah disesuaikan.

---

## 📂 Struktur Folder
Semua file error tersedia dalam folder `error-pages/` dengan format berikut:

- `400.html` – Bad Request  
- `401.html` – Unauthorized  
- `403.html` – Forbidden  
- `404.html` – Not Found  
- `405.html` – Method Not Allowed  
- `408.html` – Request Timeout  
- `429.html` – Too Many Requests  
- `500.html` – Internal Server Error  
- `502.html` – Bad Gateway  
- `503.html` – Service Unavailable  
- `504.html` – Gateway Timeout  
- `507.html` – Insufficient Storage  

---

## ⚡ Daftar Error dan Pesan
- **400 Bad Request** → Permintaan tidak dapat dipahami. Silakan periksa kembali format atau data yang dikirim.  
- **401 Unauthorized** → Kamu harus login terlebih dahulu untuk melanjutkan.  
- **403 Forbidden** → Akses ditolak, kamu tidak memiliki izin untuk membuka halaman ini.  
- **404 Not Found** → Halaman yang kamu cari tidak tersedia atau sudah dipindahkan.  
- **405 Method Not Allowed** → Metode permintaan ini tidak diizinkan untuk halaman ini.  
- **408 Request Timeout** → Waktu permintaan habis, coba ulangi kembali.  
- **429 Too Many Requests** → Kamu terlalu sering mengakses, silakan tunggu sebelum mencoba lagi.  
- **500 Internal Server Error** → Terjadi kesalahan tak terduga di server. Tim teknis sedang memperbaikinya.  
- **502 Bad Gateway** → Server menerima balasan yang salah dari layanan lain.  
- **503 Service Unavailable** → Layanan sedang sibuk atau dalam perawatan. Coba beberapa saat lagi.  
- **504 Gateway Timeout** → Server tidak merespons tepat waktu. Silakan coba lagi nanti.  
- **507 Insufficient Storage** → Server kehabisan ruang untuk menyimpan data baru.  

---

## 🚀 Cara Menggunakan
1. Pilih file HTML sesuai dengan kode error yang ingin ditampilkan.  
2. Letakkan file di folder yang sesuai dengan konfigurasi web server (misalnya `/var/www/error-pages/`).  
3. Konfigurasikan web server (Apache, Nginx, atau lainnya) untuk menampilkan file HTML sesuai error code.  

Contoh konfigurasi untuk **Nginx**:
```nginx
error_page 400 /400.html;
error_page 401 /401.html;
error_page 403 /403.html;
error_page 404 /404.html;
error_page 500 /500.html;
error_page 502 /502.html;
error_page 503 /503.html;
error_page 504 /504.html;

location / {
    root /var/www/error-pages;
}
