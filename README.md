# Muse Skill: Marketplace Seller Shop Cleanup

Skill buat AI agent untuk membereskan toko seller marketplace (Shopee dan sejenisnya) dengan aman: baca dulu, ubah satu per satu, laporkan detail di setiap selesai.

## Yang dicakup skill ini
- Mulai read-only: cek pesanan, chat pembeli, kesehatan toko, poin penalti, rating, dan produk yang perlu tindakan sebelum mengubah apa pun
- Baca rincian poin penalti sebelum menyimpulkan penyebabnya, karena penyebab yang kelihatan belum tentu penyebab aslinya
- Izin bertahap dari pemilik toko: satu perubahan bernama dalam satu waktu, berhenti saat pemilik bilang cukup
- Balas penilaian buruk satu per satu dengan template sopan, tanpa janji refund/tukar yang tidak disetujui pemilik
- Balas penilaian baik bertahap, misalnya 50 per hari, dengan kata-kata bervariasi biar tidak kelihatan bot
- Aktifkan fitur resmi toko: asisten chat AI, saran balasan, FAQ pembeli, pesan sambutan otomatis
- Jangan sentuh saldo, penarikan, harga, dan stok tanpa perintah eksplisit; password verifikasi selalu dimasukkan pemilik sendiri
- Banding pelanggaran pakai alasan yang sebenarnya terjadi, diajukan sebelum tenggatnya lewat

## Cara pakai
Simpan file SKILL.md di folder skill agent kamu, lalu jalankan urutan beres-beresnya di browser pemilik toko yang sudah login.

## Catatan
Ditulis dari pengalaman membereskan toko fashion beneran yang kena hukuman: chat sepi bukan penyebab poin penalti, dan iklan sebelum hukuman selesai cuma buang modal.
