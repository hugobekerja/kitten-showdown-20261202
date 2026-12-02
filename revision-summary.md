# Cutest Kitten — perbandingan revisi crop

## Varian

- **v1** (`candidates/final-entry.png`): PNG 1024x682, 923.641 byte. Mata besar dan cahaya hangat kuat; area selimut kiri-bawah dan jendela kanan cukup dominan, wajah kitten belum semaksimal mungkin.
- **v2** (`candidates/final-entry-v2.png`): crop persegi 640x640 dari v1 pada kotak (190,30)-(830,670), 561.915 byte. Isi gambar tidak diubah; wajah, mata, dan kaki meraih kamera menjadi pusat frame, telinga dan kaki tetap utuh.

## Penilaian terhadap lima kriteria judge resmi

| kriteria | v1 | v2 |
|---|---|---|
| 1. Langsung menggemaskan | Kuat; wajah terbaca jelas | Lebih kuat; wajah mengisi frame |
| 2. Kehangatan ekspresi/pose/mata | Mata besar meleleh, kaki meraih kamera | Sama, tetapi mata dan kaki tampil lebih besar |
| 3. Craft komposisi/cahaya/tekstur/warna | Hangat dan rapi; selimut dan jendela mengambil ruang besar | Lebih rapat dan terarah; cahaya/tekstur sama, distraksi latar berkurang |
| 4. Ide segar momen kecil | Kaki meraih kamera dari selimut rajut | Sama, momen kaki lebih menonjol |
| 5. Terbaca seketika | Terbaca cepat | Terbaca lebih cepat karena subjek dominan |

Kaki depan tetap lunak pada kedua varian karena kedalaman bidang gambar asal; crop tidak mengubah ketajaman, tetapi memperbesar kehadiran kaki dalam frame.

## Keputusan

v2 dipasang sebagai gambar final. `main.ts` diperbarui agar menulis byte v2 ke `/output/entry.png`; dekode base64 dari `main.ts` terverifikasi identik dengan `final-entry-v2.png` (561.915 byte, sha256 8095b01f0909e7a58f04196b3c38f19520c3d221967dc4e8e25cc76e72a6f0fc). Dimensi 640x640 dan ukuran 561.915 byte berada dalam batas 1024x1024 dan 1 MiB.

Tidak ada repo GitHub, push, submission, atau penggunaan keypair/credential dalam revisi ini. Hasil penjurian pairwise belum terbukti.
