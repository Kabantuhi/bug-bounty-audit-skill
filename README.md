# Bug Bounty Audit Skill

Skill buat Muse (dan AI agent lain yang pakai format skill yang sama) untuk audit smart contract / program di event bug bounty — dari pilih program, cari kandidat, buktikan dengan PoC, sampai submit.

> Dibangun dari pengalaman audit beneran: 1 temuan High terkonfirmasi dan disubmit (Flex), dan 1 kandidat Medium yang terbukti false positive lewat PoC (Raydium).

## Cara pakai

**Di Muse:**

1. Clone repo ini, atau download `SKILL.md` + `skill.yaml`.
2. Taruh foldernya di `~/workspace/custom-skills/bug-bounty-audit/`.
3. Skill langsung kebaca — panggil dengan "audit program X untuk bug bounty".

**Cara lain:** kirim link repo ini ke Muse, dia yang pasang sendiri.

## Isi skill

- **Pilih program yang layak** — skip kalau minta KYC di tahap mana pun, kerjakan satu program sampai tuntas.
- **Baca kode dan cari kandidat** — petakan alur uang dulu, lalu cari underflow, akses terbuka, akun yang bisa di-squat, dan dana nyangkut.
- **Buktikan dengan PoC** — setiap PoC wajib dua sisi (serangan + kontrol), dan test yang "lolos" karena error client-side itu bukan bukti.
- **Tentukan vonis** — CONFIRMED / FALSE POSITIVE / INCONCLUSIVE. Yang FALSE POSITIVE dan INCONCLUSIVE tidak boleh submit.
- **Laporkan dan catat** — isi laporan, cara handle form tanpa upload file, dan tracking Report ID.
- **Jebakan yang sudah terbukti** — IDL Anchor tanpa `CLMM_LOCALNET_ADMIN`, dua `declare_id` di `lib.rs`, jangan restart validator pakai `--reset`, jangan ketik program ID dari screenshot, dan lain-lain.
- **Kasus yang sudah terbukti** — Flex H-1 dan Raydium PDA-squat, lengkap dengan angka dan hasilnya.

## Prinsip inti

> Jangan pernah submit tanpa PoC yang membuktikan temuan di chain atau di fork lokal.

## Kasus nyata di dalam skill

| Program | Temuan | Vonis |
|---|---|---|
| Flex (Mantis) | `_redeem()` underflow di trove underwater, dana lender beku | **CONFIRMED — High, disubmit** ([laporan](https://mantis.inverse.finance/submissions/cmwqti8d8000807l92f2t8w5i)) |
| Raydium CLMM (Immunefi) | Tiga PDA pool di-squat, `createPool` terblokir | **FALSE POSITIVE** — `createPool` tetap berhasil, jangan submit |

## Lisensi

MIT — bebas pakai, ubah, dan bagikan. Lihat `LICENSE`.
