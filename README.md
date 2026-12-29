# Cermin Ajaib Diriku

Game edukasi interaktif bertema **Diriku** (identitas diri, bagian tubuh, panca indra, emosi, kebiasaan sehat, dan kesiapan diri) untuk anak **Usia 4 Tahun** dan **Usia 6 Tahun (Transisi SD)**.

## Cara Menjalankan
1. **Langsung di Browser**: Klik ganda file `index.html` untuk membukanya langsung di Chrome, Edge, atau Firefox.
2. **Atau lewat Server Lokal** (opsional):
   ```powershell
   python -m http.server 8080
   ```
   lalu buka `http://localhost:8080`.

> **Tip Audio**: Pastikan volume perangkat aktif agar narasi suara (Bahasa Indonesia `id-ID`), musik latar lembut, dan **Skor Suara 3 Lapisan** terdengar optimal.

## Struktur File
- `index.html` — Kerangka layar, HUD Skor Suara, banner narator, dan modal Menu Guru/Orang Tua.
- `css/style.css` — Palet warna pastel ramah mata (tanpa neon menyilaukan), tombol sentuh minimal `64×64 px`, dan animasi lembut.
- `js/audio.js` — Mesin Web Audio API + Web Speech API (`id-ID`):
  - **BGM Ducking**: Volume musik latar otomatis mengecil saat narator berbicara, dengan tombol mute BGM terpisah dari SFX/VO.
  - **Skor Mikro**: *Harmonic Tap* pentatonik (Usia 4) & *Melody Streak* berlapis *Marimba → Xylophone → Glockenspiel* (Usia 6).
  - **Skor Korektif**: *Soft Boing* rendah & pelan + petunjuk suara 1 kalimat.
  - **Skor Akhir**: 3 Lencana Audio (*Suara Hangat*, *Melodi Ceria*, *Simfoni Hebat*) + tombol **Putar Ulang Cerita Skorku**.
- `js/illustrations.js` — Ilustrasi SVG kustom (cermin ajaib, ekspresi wajah, bagian wajah, siluet anggota tubuh, benda panca indra, perlengkapan sekolah).
- `js/track4.js` — Jalur 4 Tahun (*Eksplorasi Diriku*):
  - Pemanasan: **Intip & Tiru Wajah**
  - Tahap 1: **Susun Wajahku** (drag-and-drop magnetis & ketuk-tempel)
  - Tahap 2: **Suara Panca Indra**
  - Tahap 3: **Aku Bisa Merawat Diri**
- `js/track6.js` — Jalur 6 Tahun (*Misi Diriku Siap SD*):
  - Pemanasan: **Detektif Cermin Cepat**
  - Tahap 1: **Kartu Identitas & Kata**
  - Tahap 2: **Hitung Perlengkapan Diriku** (4 kancing baju, 6 pensil warna, 2 sepatu)
  - Tahap 3: **Rantai Kebiasaan & Emosi** + refleksi metakognisi singkat
- `js/app.js` — State machine (`home_age_select → warmup_4 / warmup_6 → stage_1..3 → voice_score_summary`), timer opsional usia 6, dan catatan observasi guru/orang tua.
