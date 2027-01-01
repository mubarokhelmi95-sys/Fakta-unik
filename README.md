# Fakta-unik: Panduan Editing Shorts

Berlaku untuk semua video. Editannya cuma tiga hal: sambung klip sesuai narasi, subtitle curve, dan logo. klip asli di cari moment terbaik di cut aja cut aja gpp biar menarik per 2–3 detik cut video atau visual sumber atau ganti angle kamernya.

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
- Ganti shot tiap 2–3 detik (video ±15 detik cukup sekitar 7 shot). Ganti saat narasi pindah ke tempat atau hal baru.
- Visual harus sesuai kata yang sedang diucapkan.
- Potongan langsung (cut), tanpa efek transisi.
- Klip memenuhi layar, tanpa bar hitam.
- Suara asli klip dimatikan.

### 3. Subtitle
- **Satu kata per tampilan**, huruf KAPITAL, muncul tepat saat diucapkan.
- Posisi: tengah horizontal, sekitar 78% dari atas (y ≈ 1500 px).
- Ukuran: tinggi huruf kapital sekitar 64 px. Kata panjang maksimal 60% lebar layar.
- Warna: putih `#FFFFFF`.
- Aturan ini yang berlaku jika berbeda dengan `Font/Readme.md`.
- Pinggiran dan bayangan: hijau toska `#1F8A7A`, bayangan sedikit ke bawah.
- **Curve:** melengkung jelas ke atas (bagian tengah lebih tinggi). Radius lingkaran sekitar 380 px, sama untuk semua kata, sehingga kata panjang mendekati seperempat lingkaran. Tiap huruf ikut miring mengikuti lengkungan.
- Tanpa animasi tambahan.

### 4. Logo
- File logo: `Assets/1798800225489.png` (kepala pink).
- Posisi: tengah horizontal, sekitar 20% dari atas.
- Lebar sekitar 120 px, opasitas 50%.
- Tampil dari awal sampai akhir.

### 5. Penutup (ikon like lalu pesawat)
Semua ikon wajib dari folder `Assets/`, versi **putih** dan **merah**.

1. Saat VO mengucapkan "like", ikon like **putih** muncul dengan efek pop.
2. Sekitar 0,3 detik kemudian ikon "ditekan" lalu berubah **merah**.
3. Saat VO mengucapkan "pesawat", ikon like **hilang** dan diganti ikon pesawat **putih** di posisi yang sama, dengan efek pop.
4. Pesawat ditekan dengan cara yang sama, berubah **merah**, dan tetap sampai video selesai.

- **Pop:** skala 0% → 120% → 100% dalam 0,25 detik.
- **Tekan:** skala 100% → 80% → 100% dalam 0,2 detik. Ganti putih ke merah tepat di titik 80%.
- Posisi: tengah layar, sekitar 50% dari atas, lebar sekitar 220 px. Hanya satu ikon tampil sekaligus. Jangan menutupi subtitle.
- Urutan mengikuti urutan kata di VO.

### 6. Ikon tambahan
Panah **wajib** di konten utama, ikon lain opsional. Pakai hanya kalau cocok dengan narasi, maksimal satu ikon sekaligus, dengan efek pop.

- **Panah:** menunjuk objek utama tiap tempat atau fakta (contoh: pohon berbentuk payung, pantulan cermin, kolam asam). Lebar sekitar 230 px, efek pop, tampil 1–1,4 detik, ujung panah dekat objek.
- **Love:** saat narasi menyebut hal yang indah atau mengharukan.
- **Kucing:** untuk momen lucu atau mengejutkan.

### 7. Sound efek
Semua dari folder `Sound efek/`.

- `quick-ting.mp3` **wajib** berbunyi tepat saat tiap ikon muncul (panah, like, pesawat).
- `whoosh-clean.mp3` saat pindah ke tempat atau fakta baru.
- Sound efek lain hanya kalau cocok dengan isi konten.
- Volume di bawah VO, narasi harus tetap jelas.

## Cek sebelum ekspor

- [ ] Font dari `Font/`
- [ ] Logo dari `Assets/`
- [ ] Subtitle sama dengan naskah, tanpa typo
- [ ] Subtitle pas dengan suara
- [ ] Quick ting berbunyi saat ikon muncul
- [ ] Panah muncul di objek utama tiap bagian
- [ ] Tidak ada layar hitam atau jeda kosong
- [ ] Tidak ada watermark kreator lain yang dihapus atau ditutupi
