# Website Resmi Taman Rasa Parepare

Paket siap deploy ke Vercel untuk **Taman Rasa** (Jl. Mattiro Tasi, Labukkang, Kec. Ujung, Kota Parepare, Sulawesi Selatan).

## Fitur Utama
- 68 menu asli lengkap dengan foto asli dari buku menu resmi Taman Rasa & logo resmi.
- Pemesanan langsung ke WhatsApp resmi `+62 813-5447-9000` dengan pilihan layanan **Diantar (Delivery + alamat & tombol GPS)**, **Ambil Sendiri (Take Away)**, dan **Makan di Tempat (Lantai 2 Indoor AC / Lantai 3 Rooftop)** serta **Catatan (Opsional)**.
- Kalkulasi otomatis Subtotal + Pajak Restoran 10% dari katalog harga `Object.freeze()` (anti-manipulasi harga).
- Formulir reservasi meja langsung ke WhatsApp resmi.
- Penguatan keamanan: sanitasi input anti-XSS, honeypot anti-spam, throttle pengiriman, dan HTTP security headers di `vercel.json` (CSP, HSTS, X-Frame-Options, nosniff, Permissions-Policy).

## Cara Deploy ke Vercel (10 Detik)
1. Ekstrak folder ini.
2. Jalankan `npx vercel --prod` di terminal dalam folder ini, **atau** drag-and-drop folder ini di dashboard [vercel.com/new](https://vercel.com/new).
