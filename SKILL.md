# Bug Bounty Audit

## Prinsip inti

- Jangan pernah submit tanpa PoC yang membuktikan temuan di chain atau di fork lokal.

- Kandidat hanya bersalah kalau PoC membuktikannya, bukan karena kodenya terlihat mencurigakan.

- Test yang "lolos" tapi transaksinya tidak pernah terkirim bukan bukti apa-apa.

- Dana yang beku atau dicuri lebih berat daripada griefing, dan griefing lebih berat daripada sekadar kode yang jelek.

- Kalau program minta KYC di tahap mana pun, lewati program itu.

## Pilih program yang layak

- Baca halaman programnya dulu dan catat scope, aset in-scope, hadiah per severity, dan aturan mainnya.

- Lewati program yang minta KYC di tahap apa pun, termasuk KYC sebelum pembayaran.

- Lewati listing demo atau program yang tidak punya kode asli untuk diaudit.

- Cek duplikat sebelum mulai, baca laporan audit yang sudah dipublikasi dan temuan yang sudah dikenal untuk program itu.

- Kerjakan satu program sampai tuntas sebelum pindah ke program berikutnya.

- Catat program yang dilewati beserta alasannya supaya tidak dicek ulang tanpa sengaja.

## Baca kode dan cari kandidat

- Clone repo scope dan catat commit HEAD yang diaudit.

- Petakan dulu alur uangnya, siapa yang bisa memanggil apa, dan di mana dana bisa beku atau pindah tangan.

- Cari kelas bug yang sudah terbukti di sini, underflow atau overflow pada perhitungan, akses yang seharusnya terbatas tapi terbuka, akun yang bisa di-squat atau diinisialisasi ulang, dan dana yang nyangkut lalu bisa disapu siapa saja.

- Untuk setiap kandidat, tulis satu kalimat yang menjelaskan pemicu dan dampaknya, lalu beri peringkat severity sementara.

- Pisahkan kandidat yang berdampak pada dana dari yang hanya Low atau Info, dan jangan buang waktu PoC untuk Low atau Info sebelum kandidat High dan Medium selesai.

## Buktikan dengan PoC

- Buat PoC untuk satu kandidat dalam satu waktu, jangan mencampur beberapa kandidat dalam satu test.

- Setiap PoC wajib punya dua sisi, sisi serangan yang harus gagal dengan cara yang diprediksi bug, dan sisi kontrol yang harus berhasil untuk input normal.

- Tambahkan asersi yang membedakan kegagalan on-chain dari error client-side, karena TypeError atau program yang tidak ditemukan bisa membuat test terlihat lolos padahal tidak ada transaksi yang terkirim.

- Jalankan PoC di fork mainnet lokal untuk EVM, dan di test-validator lokal untuk Solana.

- PoC Solana harus jalan di mesin biasa (laptop atau VPS normal), karena sandbox yang memblokir io_uring dan UDP tidak bisa menjalankan validator Solana.

- Jangan pernah menyentuh mainnet, devnet, atau dana asli saat PoC, dan jangan membuat akun baru di platform bounty hanya untuk menguji.

- Kalau PoC gagal karena lingkungan, perbaiki lingkungannya dan jalankan ulang, jangan ubah vonis berdasarkan run yang rusak.

## Tentukan vonis

- CONFIRMED berarti sisi serangan gagal persis seperti prediksi dan sisi kontrol berhasil, keduanya terverifikasi on-chain atau di fork.

- FALSE POSITIVE berarti sisi serangan berhasil padahal bug memprediksi gagal, atau sisi kontrol gagal dengan cara yang sama seperti sisi serangan.

- INCONCLUSIVE berarti PoC belum pernah jalan sampai tuntas karena lingkungan atau setup, dan vonisnya tetap terbuka sampai ada run yang bersih.

- Tulis vonis beserta bukti run terakhirnya di log audit, dan jangan submit kandidat FALSE POSITIVE atau INCONCLUSIVE.

## Laporkan dan catat

- Tunjukkan temuan CONFIRMED ke pemilik program atau ke tim, lalu tunggu persetujuan sebelum submit apa pun, kalau bekerja dalam tim.

- Laporan harus berisi judul, severity, lokasi kode, langkah reproduksi lengkap, dampak pada dana, dan perintah untuk menjalankan ulang PoC.

- Kalau form submit tidak bisa mengunggah file, tulis di laporan bahwa file PoC tersedia atas permintaan dan sertakan perintah reproduksi penuh di deskripsi.

- Simpan Report ID, tautan laporan, dan statusnya, lalu cek statusnya berkala dan catat setiap perubahan.

## Jebakan yang sudah terbukti

- IDL Anchor yang dibuat tanpa `CLMM_LOCALNET_ADMIN` punya owner yang salah, jadi build IDL hanya dari `anchor build -- --features localnet`.

- File `lib.rs` bisa punya dua `declare_id`, dan `anchor keys sync` hanya memperbaiki satu, jadi cek keduanya dengan grep sebelum build.

- Jangan restart validator dengan `--reset` di tengah jalan, karena program yang sudah di-deploy akan hilang dan test gagal dengan alasan yang salah.

- Jangan pernah menyalin program ID dari screenshot dengan mengetik manual, karena satu karakter salah saja membuat ID tidak valid, ambil selalu dari file keypair atau `Anchor.toml`.

- Error `DeclaredProgramIdMismatch` (4100) berarti program dipanggil di alamat yang berbeda dari ID yang dideklarasikan di dalam kodenya, bukan berarti bug-nya terbukti.

- `anchor build` pertama bisa gagal mengunduh platform-tools, dan `cargo-build-sbf --install-only` adalah jalan keluar yang terbukti.

- `cargo install avm` sering macet di unduhan crates, jadi pakai biner Anchor resmi dari GitHub releases.

- Paste di terminal WSL adalah klik kanan, bukan Ctrl-V.

## Kasus yang sudah terbukti

- Flex H-1, High, 5.000 sampai 20.000 dolar. Fungsi `_redeem()` di `trove_manager.vy` underflow pada trove underwater (CR di bawah 100 persen) sehingga seluruh `redeem()` revert selamanya dan dana lender beku. PoC terkonfirmasi 22 Nov 2026 di fork mainnet lokal, lalu disubmit ke Mantis dengan Report ID `cmwqti8d8000807l92f2t8w5i` dan status New. Laporan: https://mantis.inverse.finance/submissions/cmwqti8d8000807l92f2t8w5i

- Raydium CLMM PDA-squat, Medium, 5.000 dolar. Kandidatnya adalah tiga PDA pool bisa di-squat sehingga `createPool` terblokir. PoC di laptop 27 Nov 2026 membuktikan sebaliknya, `createPool` berhasil walau ketiga PDA terverifikasi on-chain sebagai akun sistem kosong berisi 890.880 lamport, karena `init` Anchor menerima akun sistem kosong yang sudah ada di alamat PDA. Vonisnya FALSE POSITIVE dan audit ditutup tanpa temuan yang bisa disubmit.

- Batch 2, lima dari enam program bersih di round 1, yaitu PancakeSwap, Lido, Metric, Hydration, dan Inverse Finance, dan hanya Flex yang punya temuan.

## Toolchain yang terbukti

- Laptop Windows + WSL2 Ubuntu untuk PoC Solana.

- Rust 1.100.0, Node v20.20.2, Solana CLI 3.1.10 dari tarball GitHub, dan Anchor CLI 1.0.2 dari biner GitHub.

- Wallet test lokal hanya untuk localnet, jangan pernah dipakai di mainnet.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Immunefi](https://immunefi.com/) for bug bounty programs, scopes, and rewards. Carry the program name and its scope into the browser task and verify the reward table and the KYC rule on the program page.

- [Mantis](https://mantis.inverse.finance/) for submitting to programs that use Mantis. Carry the finding and the reproduction steps into the browser task and verify the submission status after sending.

- [GitHub](https://github.com/) for cloning the in-scope repository at the exact commit under audit.

## Alternatives for better results

- Kalau satu program bersih, lanjut ke program berikutnya dari daftar yang sama daripada mengulang audit yang sama dengan harapan berbeda.

- Kalau kandidat butuh PoC Solana dan laptop tidak tersedia, tunda PoC-nya dan kerjakan kandidat EVM dulu daripada memaksakan run di lingkungan yang pasti gagal.
