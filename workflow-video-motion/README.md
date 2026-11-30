# Workflow Produksi Konten Video Motion Graphic

Workflow untuk membuat video motion graphic pendek (Reels / TikTok / Shorts) yang edukatif,
dengan satu "mesin" produksi yang sama dan satu gaya visual tetap per akun.

```
Riset ide → Pilih style → Naskah → Scene plan → Voice over → Timestamp kata
   → Aset visual → Animasi (Remotion) → Audio mix → Render → QA → Publikasi → Evaluasi
```

| Tahap | Output | Estimasi waktu |
|---|---|---|
| 1. Riset ide & fakta | `ide.md` + sumber | 30–60 mnt |
| 2. Pilih style & brand | `brand.json` (sekali per akun) | 15 mnt |
| 3. Naskah | `script.md` | 30 mnt |
| 4. Scene plan | `scene-plan.md` | 30 mnt |
| 5. Voice over | `vo.mp3` | 15 mnt |
| 6. Timestamp kata | `captions.json` | 5 mnt |
| 7. Aset visual | komponen SVG / three.js / canvas | 1–3 jam |
| 8. Animasi | komposisi Remotion | 2–4 jam |
| 9. Audio mix | BGM + SFX + ambience | 30 mnt |
| 10. Render | `out/<slug>.mp4` | 5–15 mnt |
| 11. QA | checklist terisi | 15 mnt |
| 12. Publikasi | caption, hashtag, jadwal | 15 mnt |
| 13. Evaluasi | catatan performa | 15 mnt / minggu |

---

## Spesifikasi teknis

| | Reels / TikTok / Shorts | YouTube panjang |
|---|---|---|
| Resolusi | 1080×1920 (9:16) | 1920×1080 (16:9) |
| FPS | 30 | 30 (60 opsional) |
| Durasi | 32–46 dtk (ideal 38–42) | 60–110 dtk |
| Safe zone | Atas 8% dan bawah 22% bebas elemen penting. Judul di 6–25% tinggi layar, subtitle di 70–80% | Judul kiri atas |
| Loudness | −15 LUFS, true peak −1 dB | sama |

---

## Tahap 1 — Riset ide & fakta

1. Kumpulkan 10 ide per minggu dari niche akun (sains, sejarah, alam, misteri, dll.).
2. Saring dengan 3 pertanyaan:
   - Ada **hook** yang bisa diucapkan ≤ 1,5 detik? ("Kalau ___, ___?")
   - Ada **twist** yang membantah asumsi umum?
   - Ada **angka payoff** yang bisa dibandingkan?
3. Verifikasi setiap klaim angka dari minimal 1 sumber tepercaya. Catat sumbernya, karena nanti wajib tampil di layar.

Template: [`template/ide.md`](template/ide.md)

## Tahap 2 — Pilih style & kunci brand

- **Satu akun = satu style.** Jangan campur style di satu akun.
- Pilih dari katalog style:

| Style | Rasa visual | Cocok untuk |
|---|---|---|
| Kartun pop | Kartun outline tebal, stiker "MITOS?" | Hewan, sains anak, fakta lucu |
| Poster vintage | Poster travel retro bertekstur | Geografi, alam Indonesia, wisata |
| 3D low-poly | 3D mainan, warna cerah | Sains sehari-hari, astronomi ringan |
| Dokumenter sinematik | Flat gelap, grain, teal | Laut, evolusi, lingkungan |
| Peta kuno | Perkamen, serif klasik | Sejarah kolonial, jalur, perang |
| Papercut berlapis | Paper-cut, jam & roda gigi | Skala waktu, kosmologi |
| Cat air storybook | Cat air pastel | Hewan aneh, biologi santai |
| Rekonstruksi berita | 3D + HUD bola dunia | Berita viral, investigasi |
| HUD simulasi | Hologram sci-fi cyan/oranye | What-if, fisika, teknologi |
| Misteri noir | Ilustrasi gelap, cahaya bulan | Misteri, kasus tak terpecahkan |
| Karakter flat cerita | Karakter vektor flat | Kasus hukum, kisah nyata |
| Fresko kuno | Fresko Romawi, plester retak | Peradaban kuno, mitologi |
| Tenun Nusantara | Songket, emas foil | Kerajaan Nusantara, budaya |
| Kolase kertas | Kertas sobek, huruf "surat kaleng" | Dinosaurus, mitos vs fakta |
| Explainer kertas flat | Flat lembut, label selotip | Astronomi, ukuran & jarak |

- Simpan palet, font, wadah subtitle, warna aksen, intro/outro di `brand.json`.
  Semua video di akun itu **wajib** membaca file yang sama.

Template: [`template/brand.json`](template/brand.json)

## Tahap 3 — Naskah

- Bahasa Indonesia santai, sapaan "kamu".
- Kecepatan VO ±2,5 kata/detik → **95–110 kata untuk 40 detik**.
- Tulis per baris; **1 baris = 1 chunk subtitle (2–5 kata)**. Tandai 1 kata kunci per baris dengan `*kata*`.

Struktur beat (persentase durasi):

| Beat | Porsi | Isi |
|---|---|---|
| Hook | 0–8% | Pertanyaan/klaim mengejutkan ≤ 1,5 dtk. Judul muncul dalam 3 dtk |
| Identitas | 8–20% | Nama + konteks (tempat/tahun) dengan label |
| Twist | 20–30% | Bantah asumsi umum. Stiker `MITOS?` / `TIDAK!` / `FIKSI` |
| Mekanisme | 30–70% | "Kok bisa?" lewat zoom-in, penampang, diagram, peta, simulasi |
| Payoff angka | 70–85% | Angka besar yang bisa dibandingkan (count-up) |
| Relevansi + loop | 85–100% | Kaitkan ke penonton, kembali ke title card pembuka |

Kalimat terakhir sebaiknya nyambung ke kalimat pertama supaya penonton mengulang (loop replay).

Template: [`template/script.md`](template/script.md)

## Tahap 4 — Scene plan

Pecah naskah ke scene 4–8 detik. Tiap baris tabel berisi: waktu, baris naskah, visual,
gerakan kamera, teks layar, transisi keluar, SFX.

Aturan ritme:
- **Sesuatu baru setiap 1–1,5 dtk** (label, highlight, angka, gerak kamera).
- **Ganti setting setiap 4–8 dtk.**
- **Hard cut maksimal 1** per video. Gunakan transisi berbasis gerak:

| Transisi | Cara kerja |
|---|---|
| Object wipe | Objek besar melintas menutupi layar, scene berganti di baliknya |
| Dive-in zoom | Zoom masuk ke objek → objek jadi scene baru |
| Cross-section slide | Penampang naik dari bawah menggantikan scene |
| Time-lapse grade | Cahaya berputar siang-malam sambil angka tahun menghitung |
| Panel pull-back | Scene mengecil jadi kartu, geser ke kartu berikut |
| Page curl | Halaman tersibak memperlihatkan scene berikut |
| Map fly | Kamera terbang di atas peta ke lokasi berikut |
| Match morph | Bentuk A berubah jadi bentuk B |
| Dissolve tekstur | Crossfade dengan tekstur kertas/kabut di tengah |

Template: [`template/scene-plan.md`](template/scene-plan.md)

## Tahap 5 — Voice over

- Pilihan: rekam sendiri (mic + ruangan senyap), atau TTS (mis. ElevenLabs).
- Beri jeda ±180 ms antar baris naskah.
- Ekspor `public/<slug>/vo.mp3` (mono, 44,1/48 kHz).

## Tahap 6 — Timestamp kata

- Transkripsi VO dengan Whisper untuk mendapat waktu per kata, lalu kelompokkan sesuai baris naskah → `captions.json`.
- Jangan memotong hasil Whisper per jumlah kata (Whisper sering memecah per suku kata). Selaraskan dengan baris naskah.
- Tanpa Whisper: perkirakan dari panjang kata × durasi VO, lalu koreksi manual sambil mendengarkan.

## Tahap 7 — Aset visual

Semua aset dibuat dari kode, supaya konsisten dan mudah diubah:

| Teknik | Untuk style |
|---|---|
| three.js (`@remotion/three`) | Peta kuno, poster vintage, dokumenter, papercut, rekonstruksi berita, HUD, low-poly |
| Canvas 2D prosedural | Cat air, fresko, tenun, kolase |
| SVG | Explainer, kartun pop, misteri noir, karakter flat |

Aturan kualitas:
1. Tiap frame minimal **3 lapis kedalaman** (latar–tengah–depan) + tekstur + elemen kecil (partikel, riak, titik pohon).
2. Peta memakai data garis pantai nyata (Natural Earth / OpenStreetMap), bukan bentuk karangan.
3. Semua teks (judul, label, subtitle) dirender sebagai HTML di atas visual.
4. Gambar AI hanya pelengkap, dan pastikan lisensinya mengizinkan pemakaian komersial.

## Tahap 8 — Animasi (Remotion)

```bash
npx create-video@latest   # sekali saja, pilih template blank
npm i @remotion/three three
```

- Ikat waktu tiap elemen ke awal chunk subtitle (`T(i)`), bukan ke detik tetap, supaya visual selalu sinkron dengan VO.
- Kamera selalu hidup: push-in pelan (scale 1,00 → 1,06 per shot), parallax 3–5 layer, drift halus.
- Ambient loop wajib: partikel, kedip, napas, ayunan daun, flicker lampu.
- Easing:
  - masuk: `Easing.bezier(0.33, 1, 0.68, 1)`
  - kamera: `Easing.inOut(Easing.cubic)`
  - label/stiker pop: `spring({ damping: 12–14 })`

**Subtitle karaoke 3 status** (ciri wajib):
- chunk 2–5 kata, maks 2 baris, rata tengah;
- kata **sudah diucap** = warna penuh, **sedang diucap** = warna aksen, **belum** = opacity 35–45%;
- chunk masuk: fade + naik 8–12 px selama 6–8 frame; keluar: fade 4–6 frame, langsung diganti chunk berikutnya.

**Elemen grafis berulang:**
- Judul topik besar + subjudul kapital renggang; muncul di awal dan kembali di akhir.
- Counter angka count-up, format Indonesia (`1.000`, `384.400`, `±74.000`).
- Label penunjuk dengan garis ke objek, satu label per konsep.
- Stiker twist miring 3–6°, pop scale 0 → 1,1 → 1.
- Teks sumber kecil (`Sumber: …`) untuk setiap klaim angka.

Cek layout di beberapa frame sebelum render penuh:

```bash
npx remotion still src/index.ts Main out/cek.png --frame=90 --scale=0.3
```

## Tahap 9 — Audio mix

Video **tidak pernah hening**. Empat lapisan:

| Lapisan | Level | Catatan |
|---|---|---|
| VO | acuan | paling jelas |
| BGM | −12 dB (explainer) / −6 dB (imersif) | ducking saat VO bicara |
| Ambience loop | −16 dB | suasana tempat |
| SFX | −6 dB | sesaat |

Satu kejadian visual = satu SFX:
label → `pop`, transisi → `whoosh`, counter → `tick` lalu `ding`, cap → `stamp`, payoff → `riser` lalu `impact`, kilau → `sparkle`.

Timing: benturan 1–2 frame sebelum visual penuh; whoosh mulai 8 frame sebelum puncak transisi; riser 1–1,5 dtk sebelum payoff.
BGM masuk langsung di hook, berhenti 0,3–0,5 dtk di twist, naik setelah payoff, fade out di ending.

## Tahap 10 — Render

```bash
npx remotion render Main out/<slug>.mp4 --codec h264 --crf 18
# normalisasi loudness ke -15 LUFS
ffmpeg -i out/<slug>.mp4 -af loudnorm=I=-15:TP=-1:LRA=4 -c:v copy out/<slug>-final.mp4
```

## Tahap 11 — QA

Checklist lengkap: [`template/qa-checklist.md`](template/qa-checklist.md)

Cek otomatis:

```bash
# jumlah hard cut (target 0–1)
ffmpeg -i out/<slug>-final.mp4 -vf "scale=320:-2,select='gt(scene,0.25)',showinfo" -an -f null - 2>&1 | grep -c pts_time
```

```bash
# frame diam > 1,5 dtk (target: tidak ada output)
ffmpeg -i out/<slug>-final.mp4 -vf "freezedetect=n=0.001:d=1.5" -an -f null - 2>&1 | grep freeze_start
```

## Tahap 12 — Publikasi

- **Caption**: kalimat hook + 1 pertanyaan untuk memancing komentar + sumber.
- **Hashtag**: 3–5 (1 niche besar, 2 niche spesifik, 1 merek akun).
- **Cover**: pakai title card pembuka (judul besar di area aman tengah).
- **Jadwal**: konsisten, mis. 4–5 video/minggu di jam yang sama.
- Unggah native per platform (bukan video ber-watermark platform lain).

## Tahap 13 — Evaluasi mingguan

Catat per video: views, rata-rata durasi tonton (%), retensi 3 detik pertama, share, save, komentar.

| Gejala | Kemungkinan perbaikan |
|---|---|
| Retensi 3 dtk rendah | Hook kurang tajam atau judul terlambat muncul |
| Penonton turun di tengah | Mekanisme terlalu panjang / frame terlalu statis |
| Durasi tonton > 100% jarang | Ending tidak nyambung ke pembuka (loop lemah) |
| Save rendah | Payoff angka kurang kuat / kurang berguna |

Ulangi pola dari 3 video terbaik bulan itu, buang pola dari 3 terburuk.

---

## Struktur folder proyek

```
akun-<nama>/
├── brand.json
├── ide.md
└── projects/
    └── <slug>/
        ├── script.md
        ├── scene-plan.md
        ├── qa-checklist.md
        ├── public/vo.mp3
        ├── captions.json
        └── out/<slug>-final.mp4
```
