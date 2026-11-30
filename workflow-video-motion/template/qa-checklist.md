# QA Checklist: <slug>

## Isi
- [ ] Hook + judul muncul dalam 3 detik pertama
- [ ] Struktur beat lengkap: hook → identitas → twist → mekanisme → payoff → loop
- [ ] Semua angka diformat Indonesia (`1.000`, `±74.000`) dan ada sumber di layar
- [ ] Ending kembali ke title card / frame pembuka

## Visual
- [ ] Tidak ada frame diam > 1,5 detik (`freezedetect` kosong)
- [ ] Hard cut ≤ 1 (cek `scene` ffmpeg)
- [ ] Tiap frame punya ≥ 3 lapis kedalaman + partikel/ambient
- [ ] Subtitle sinkron dengan VO (selisih < 2 frame)
- [ ] Subtitle & judul tidak menabrak safe zone (atas 8%, bawah 22%)
- [ ] Warna, font, wadah subtitle sesuai `brand.json`

## Audio
- [ ] BGM/ambience tidak pernah hilang (tidak ada hening)
- [ ] Tiap transisi, label, counter, stiker punya SFX
- [ ] BGM ducking saat VO bicara
- [ ] Master −15 LUFS, true peak ≤ −1 dB

## Publikasi
- [ ] Caption: hook + pertanyaan + sumber
- [ ] 3–5 hashtag
- [ ] Cover = title card
- [ ] Lisensi semua aset (musik, SFX, gambar) aman untuk komersial
