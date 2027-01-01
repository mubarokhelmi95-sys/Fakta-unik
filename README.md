# Fakta-unik: Panduan Editing Shorts

Berlaku untuk semua video. Editannya cuma tiga hal: sambung klip sesuai narasi, subtitle curve, dan logo. klip asli di cari moment terbaik di cut aja cut aja gpp biar menarik per 2 detik cut video atau visual sumber atau ganti angle kamernya.

## Aturan wajib

- Font: **hanya** font di folder `Font/`. Dilarang mengganti dengan font lain.
- Logo: **hanya** logo channel di folder `Assets/`. Jangan diubah warna atau bentuknya.
- Gaya: ikuti contoh di folder `Video referesi/`.
- Jika font atau logo tidak ditemukan, berhenti dan laporkan. Jangan pakai pengganti.

## Bahan per video

1. Narasi VO (audio TTS)
2. Naskah narasi (teks)
3. Klip footage yang sudah berizin, urut sesuai narasi

## Format ekspor

- 1080 x 1920 (9:16), 30 fps, MP4 (H.264), audio AAC
- Durasi mengikuti VO (sekitar 15–25 detik)

## Langkah editing

### 1. Audio
- Pasang VO dulu sebagai patokan waktu.
- Buang jeda kosong di awal, tengah, dan akhir.
- Musik latar (opsional) jauh lebih pelan dari VO.

### 2. Sambung klip
- Ganti shot tiap 1–2 detik.
- Visual harus sesuai kata yang sedang diucapkan.
- Potongan langsung (cut), tanpa efek transisi.
- Klip memenuhi layar, tanpa bar hitam.
- Suara asli klip dimatikan.

### 3. Subtitle
- **Satu kata per tampilan**, huruf KAPITAL, muncul tepat saat diucapkan.
- Posisi: tengah horizontal, sekitar 78% dari atas (y ≈ 1500 px).
- Ukuran: tinggi huruf sekitar 70–80 px. Kata panjang maksimal 60% lebar layar.
- Warna: putih `#FFFFFF`.
- Pinggiran dan bayangan: hijau toska `#1F8A7A`, bayangan sedikit ke bawah.
- **Curve:** melengkung tipis ke atas (bagian tengah lebih tinggi). Nilainya sama untuk semua kata.
- Tanpa animasi tambahan.

### 4. Logo
- Posisi: tengah horizontal, sekitar 20% dari atas.
- Lebar sekitar 90 px, opasitas 50%.
- Tampil dari awal sampai akhir.

### 5. Penutup (ikon like dan pesawat)
Semua ikon wajib dari folder `Assets/`, versi **putih** dan **merah**.

1. Saat VO mengucapkan "pesawat", ikon pesawat **putih** muncul dengan efek pop.
2. Saat VO mengucapkan "like", ikon like **putih** muncul dengan efek pop.
3. Sekitar 0,3 detik setelah muncul, tiap ikon "ditekan" lalu berubah **merah**.

- **Pop:** skala 0% → 120% → 100% dalam 0,25 detik.
- **Tekan:** skala 100% → 80% → 100% dalam 0,2 detik. Ganti putih ke merah tepat di titik 80%.
- Posisi: tengah layar, sekitar 50% dari atas, lebar sekitar 220 px. Kalau tampil bersamaan, jejerkan kiri-kanan.
- Tetap merah sampai video selesai. Jangan menutupi subtitle.
- Urutan mengikuti urutan kata di VO.

### 6. Ikon tambahan (opsional)
Pakai hanya kalau cocok dengan narasi, maksimal satu ikon sekaligus, dengan efek pop.

- **Panah:** menunjuk objek yang sedang dibahas, tampil 1–1,5 detik.
- **Love:** saat narasi menyebut hal yang indah atau mengharukan.
- **Kucing:** untuk momen lucu atau mengejutkan.

## Cek sebelum ekspor

- [ ] Font dari `Font/`
- [ ] Logo dari `Assets/`
- [ ] Subtitle sama dengan naskah, tanpa typo
- [ ] Subtitle pas dengan suara
- [ ] Tidak ada layar hitam atau jeda kosong
- [ ] Tidak ada watermark kreator lain yang dihapus atau ditutupi
