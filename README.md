# HIMA IPAI Pocket — Public Demo

Prototype website statis untuk demonstrasi konsep HIMA IPAI Pocket.

## Menjalankan secara lokal
Buka `index.html` di browser.

## Deploy ke Vercel
1. Ekstrak ZIP ini.
2. Buat repository GitHub baru dan unggah `index.html` ke root repository.
3. Login ke Vercel menggunakan akun GitHub.
4. Pilih **Add New → Project**, lalu impor repository tersebut.
5. Untuk website statis ini, framework preset dapat dipilih **Other**. Build command dan output directory tidak diperlukan.
6. Klik Deploy. Vercel akan memberikan URL publik.

Alternatif: deploy melalui Vercel CLI dari folder project dengan `vercel --prod`.

## Catatan
- Website ini merupakan prototype frontend interaktif.
- Data, angka dashboard, SOP, dan jawaban AI adalah simulasi.
- Belum ada database, autentikasi, penyimpanan dokumen, AI produksi, atau backend.
- Jangan masukkan dokumen internal/rahasia ke demo publik.
- Untuk produksi, implementasikan backend, Supabase, RBAC/RLS, private storage, dan RAG sesuai PRD.
