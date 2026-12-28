# Format final video Fakta Lucu (hasil iterasi Shannon, 27 Des 2026)

## Struktur
1. Cover sesuai konten hari itu, tampil di dalam video hanya 0,1 detik di paling awal.
2. Intro logo 1,8 detik, tagline "fakta aneh, tiap hari", whoosh + ding pelan.
3. Isi ±30 detik (atau sesuai brief; wombat pernah 62 detik).
4. Outro navy 2,2 detik: "Besok fakta apa lagi?" + faktalucu.tiaphari.
5. Scene CTA "Giliran kamu" jangan kosong: isi panel ilustrasi + tanda tanya pop-in.

## Narasi & suara
- Pembuka selalu: "Fakta lucu hari ini."
- Voice: cowok Indonesia energik `avocado_v2:vg_id_m41`, speed 105–108.
- TANPA backsound/musik latar (pernah dicoba, ditolak).
- SFX Remotion asli (remotion.media): whip, whoosh, ding, switch, record-scratch, vine-boom — volume asli, jangan dilembutkan berlebihan (terlalu sepi juga ditolak).
- Suara aliran udara pelan mengikuti motion path partikel + flow oksigen.
- Setiap stagger WAJIB ada bunyi pop kecil PAS di timing animasinya (ambil timing dari kode GSAP, bukan kira-kira). Mouse-click dipotong 0,12 detik.
- Slide-in card JANGAN dikasih suara geser (dicoba, jelek, dihapus).

## Visual
- Warna logo: navy #183969, mint #54D3AF, putih. Turunan: mint gelap #0B7A5C (teks aksen), panel #F4FCF9, garis #BFE9DB, muted #3D5A80.
- Watermark `faktalucu.tiaphari` kecil transparan navy, kanan atas, tanpa @.
- Background putih polos. Grid garis kotak pernah dicoba lalu DIBUANG.
- Satu font seragam semua scene (DejaVu Sans), judul seragam 88px/800, teks pendukung satu skala, ketebalan hanya 400/700/800.
- Card & panel dikasih shadow lembut navy: `box-shadow: 0 18px 40px rgba(24,57,105,.14)`.
- Cover: style panel shadow pernah ditolak ("jelek"); pakai cover asli sederhana.

## Subtitle
- Simpel, satu baris pendek, TANPA background, bold navy, di atas area caption platform (overlay y≈1520 dari 1920), jangan terlalu ke atas, jangan menimpa konten.
- Kata yang sedang diucapkan berubah accent color mint terang (#009E73) + sedikit membesar (115%).
- SEMUA kata narasi harus masuk, jangan ada yang miss. Cue panjang dipecah biar tidak keluar layar.
- Timing dari Whisper lokal lalu dikoreksi manual terhadap naskah.

## Cara kerja dengan Shannon
- Bahasa Indonesia santai, panggil "bang" dibalas santai juga.
- Brief pendek = instruksi penuh. Kerjakan sampai jadi, kirim file final di pesan yang sama.
- Koreksi = ubah hanya yang disebut, pertahankan sisanya. Jangan buka lagi pilihan yang sudah settle.
- Selera Shannon menang atas aturan skill kalau konflik.
- Revisi visual pakai nama file baru (cache bisa bikin terlihat tidak berubah).
- Verifikasi sebelum kirim: durasi, decode penuh, frame tiap scene, subtitle tidak overlap.
- Fakta harus terverifikasi sumber tepercaya; dugaan disebut dugaan. Jangan mengarang angka/sumber.
- Hook/punchline/CTA dari brief dipertahankan persis.

## Update layout & upload (27 Des 2026 malam, sudah tayang TikTok + IG)
- Layout semua scene rata tengah vertikal, jangan gantung di atas, margin lega, jangan mepet tepi.
- Versi upload TikTok/IG: konten diskala ±940x1671 di kanvas 1080x1920 (safe zone dari search bar, tombol kanan, caption), H.264 CRF 23 maxrate 6M, AAC 128k, faststart, target ±2 MB.
- Watermark jangan di pojok paling atas (ketutup search bar TikTok), turunkan ke area aman.
- Cover ditanam sebagai attached picture di file + gambar cover dikirim terpisah, karena thumbnail grid IG bisa mengambil frame outro navy sehingga terlihat gelap/hitam.

## Episode yang sudah jadi
- Semut spirakel: tayang TikTok + IG 27 Des 2026. Caption: "Fakta lucu: semut bernapas lewat lubang kecil di tubuhnya" + hashtag.
- Pisang berry (28 Des 2026): hook "Pisang itu berry, stroberi bukan." punchline "Alam bikin definisi buah yang bikin kita mikir ulang hidup." CTA Save & share. Caption: Fakta lucu: pisang termasuk berry, tapi stroberi bukan berry. 🍌🍓 Save & share ke teman yang baru tahu! #FaktaLucu #FaktaUnik #Pisang #Stroberi #BelajarSantai
- Avatar Muse Shannon: navy-mint sesuai logo Fakta Lucu.
