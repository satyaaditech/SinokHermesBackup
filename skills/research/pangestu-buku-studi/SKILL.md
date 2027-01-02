---
name: pangestu-buku-studi
description: Use when studying Pangestu books, verifying verbatim Sang Guru Sejati quotes, or checking Javanese/Indonesian Pangestu terminology against Satya's SNBPerpus canonical library.
---

# Studi Buku Pangestu (SNBPerpus)

User (Satya Adi Dharma) sedang digitalisasi & mempelajari pustaka Paguyuban Ngesti Tunggal (Pangestu). Koleksi kanonikal utama kini tersimpan lokal satu server di **SNBPerpus** (selalu versi terbaru hasil kurasi Pak Satya). Tugas recurring: baca buku, pahami ajaran, verifikasi kutipan *verbatim* (termasuk hasil OCR foto), cek istilah Jawa–Indonesia, serta buat catatan studi + ringkasan untuk konten (thread TG 1096 Pangestu).

## Sumber Primer (WAJIB Read-Only)

- **19 buku Markdown kanonikal SNBPerpus:**
  `/home/satyaaditech/shorts_factory/NVMe_Disk/snbperpus/storage/books/<slug>/book.md` (metadata di `meta.yaml`)
- **Kamus Leksikon Pangestu (~15.000 kata Jawa–Indonesia):**
  `/home/satyaaditech/shorts_factory/NVMe_Disk/snbperpus/storage/lexicon/snb_lexicon.json` dan `custom_lexicon.json`
- **Web SNBPerpus:** `https://perpus.satyaaditech.web.id`
- **ATURAN KERAS KEAMANAN DATA:** Parjo hanya boleh **MEMBACA (read-only)** file di `/home/satyaaditech/shorts_factory/NVMe_Disk/snbperpus/storage/`. **DILARANG** mengedit, menulis, memindah, atau menghapus file apa pun di folder `snbperpus/` (perubahan naskah hanya dilakukan lewat Panel Admin SNBPerpus).
- **Sumber cadangan legacy (hanya jika diminta):** `https://satyaaditech.github.io/perpustakaan/`

## Katalog 19 Buku Kanonikal SNBPerpus (`<slug>/book.md`)

| Slug | Judul |
|---|---|
| `arsip-sbs` | Arsip Sarjana Budi Santosa |
| `bawa-raos` | Bawa Raos ing Salebeting Raos |
| `bayu-sejati` | BAYU SEJATI |
| `buku-pangesti` | Buku Pangesti |
| `kidung-gendhing-jawa` | Kumpulan Kidung dan Gendhing Jawa |
| `olah-rasa-di-dalam-rasa` | Olah Rasa di Dalam Rasa (Bisikan Suksma) |
| `olahrasa` | Olahrasa |
| `riwayat-hidup-paranpara-pangestu` | Riwayat Hidup Bapak Paranpara Pangestu |
| `sabda-khusus` | Sabda Khusus |
| `sabda-pratama-id` | Sabda Pratama (Bahasa Indonesia) |
| `sabda-pratama-jv` | Sabda Pratama (Basa Jawi) |
| `sasangka-jati-id` | Sasangka Jati (Bahasa Indonesia) |
| `sasangka-jati-jv` | Sasangka Jati (Basa Jawi) |
| `taman-kamulyan-langgeng` | Taman Kamulyan Langgeng |
| `the-long-and-winding-road` | The Long and Winding Road (Biografi Roesmiati Soepandji) |
| `ular-ular-juru-mengeti` | Ular-Ular Juru Mengeti |
| `ulasan-kang-kelana` | Ulasan Kang Kelana |
| `wahyu-sasangka-jati` | Wahyu Sasangka Jati |
| `warisan-langgeng` | Warisan Langgeng |

Cek selalu isi folder `/home/satyaaditech/shorts_factory/NVMe_Disk/snbperpus/storage/books/` dengan `ls` untuk buku baru yang mungkin bertambah.

## Cara Membaca, OCR & Verifikasi Verbatim

- Baca langsung file `book.md` dengan `read_file` atau pencarian teks (`grep -ni` / skrip Python read-only) tanpa perlu `curl` atau scraping HTML.
- Saat memeriksa hasil OCR foto buku atau menjawab pertanyaan ajaran, **wajib** verifikasi kutipan sabda secara *verbatim* terhadap `book.md` dan cek ejaan istilah Jawa–Indonesia di `snb_lexicon.json` / `custom_lexicon.json` jika ragu.
- Jangan mengarang, menambahi, atau mengubah isi sabda. Jika kutipan atau kata belum ditemukan di naskah lokal, nyatakan apa adanya.

## Delegasi untuk buku tebal (pelajaran penting)

Saat buku >100K chars, jangan baca semua di parent context. Delegasikan tapi dengan aturan:
1. **Rentang kecil**: maks ~200 baris / ~25K chars per subagent (500 baris = timeout).
2. **Instruksi eksplisit**: HANYA read_file — JANGAN terminal/execute_code (butuh approval → hang).
3. **Peringatkan truncation**: read_file menampilkan ~8-12 baris/panggilan jika baris panjang; strategi: offset = baris terakhir tampil + 1, baca berlapis.
4. **Minta tulis ke /tmp/<nama>.md** via write_file, lalu parent verifikasi kutipan dengan grep terhadap `book.md` sumber + susun file final.
5. Maks 3 subagent paralel (konfigurasi); pakai 2 gelombang jika perlu.
6. Kutipan subagent bisa salah gabung antar baris — selalu verifikasi ke naskah sumber.

## Format catatan studi (wajib, simpan ke ~/share/pangestu_studi/bukuN_<slug>.md)

Folder utama: `~/share/pangestu_studi/` (disajikan HTTP :8000, jangan taruh di tempat lain).
Konvensi penamaan: `00_riset_organisasi.md` (dossier), `buku1_sabda_pratama.md`, `buku2_sasangka_jati.md` (ringkasan gabungan), per-kitab: `buku2_kitabN_<nama>.md`. README.md = index & progres — UPDATE setiap selesai buku/kitab.

Struktur isi tiap file:
1. INTISARI BUKU (2-4 kalimat)
2. KERANGKA ISI (bagian per bagian, kutip sabda penting verbatim)
3. POKOK AJARAN YANG DAPAT DIAMBIL (untuk renungan/konten — bullet)
4. ISTILAH KUNCI (glosarium istilah Jawa/Pangestu)
5. CATATAN KRONOLOGI (tanggal penting, termasuk kalender Jawa jika ada)

Untuk buku tebal (mis. Sasangka Jati): bagi per kitab dan kerjakan paralel via delegate_task (subagent membaca rentang baris file `book.md`, menulis `/tmp/studi_X.md`, lalu parent verifikasi kutipan dgn grep sebelum dipindah ke folder `~/share/pangestu_studi/`).

Setelah file: kirim ringkasan LENGKAP ke Telegram (preferensi user: konten lengkap, bukan ringkasan tipis) + link IP langsung `http://192.168.1.6:8000/pangestu_studi/<file>` (LAN) / `http://100.92.237.45:8000/...` (Tailscale). JANGAN pakai MagicDNS n8nserver.tailf595e8.ts.net (user tolak).

## Konteks ajaran (untuk pemahaman)

- Sang Guru Sejati = Suksma Sejati, Utusan Tuhan abadi; Suksma Kawekas = Tuhan Sejati (Allah Ta'ala); Tripurusa = keadaan satu bersifat tiga (Suksma Kawekas, Suksma Sejati, Roh Suci)
- Kitab utama: Sasangka Djati (sabda 1932-33); Sabda Khusus (1949-61); Sabda Pratama = catatan peristiwa wahyu pertama 14 Feb 1932, ditandatangani Soenarto 14 Feb 1957
- Term: Pepadang (terang), Tuntunan, Jalan Rahayu, panembah/pameleng (hening), alam luyut (tenang)
- Kronologi kunci: 14 Feb 1932 wahyu pertama (Widuran Solo); 19/20 Mei 1932 Hardjoprakoso datang; 27/28 Mei 1932 Soemodihardjo datang → mulai pencatatan Sasangka Djati
- Riset latar organisasi: lihat ~/share/pangestu_riset.md (dossier lengkap)

## Pitfall

- Halaman SPA resmi pangestu.or.id butuh r.jina.ai (render JS); GitHub Pages legacy statis (curl cukup), sedangkan SNBPerpus lokal langsung `read_file` / `grep` ke `book.md`.
- Web search tools kadang nonaktif → pakai skill web-research-fallback (Wikipedia API, Brave, DDG via r.jina.ai).
- Jika ditemukan typo di naskah SNBPerpus → jangan koreksi langsung ke file `book.md`; cukup catat dan laporkan ke Pak Satya agar dikoreksi lewat Panel Admin SNBPerpus.

## 🔒 DAFTAR BAKU & KUNCI SINGKATAN PUSTAKA KANONIKAL PANGESTU (LOCKED MASTER)
Setiap kutipan, rujukan, atau sitasi buku yang menggunakan singkatan WAJIB mengacu pada daftar baku ini:
- **[SSJ]**   : *Serat Sasangka Jati*
- **[SKH]**   : *Sabda Khusus*
- **[BRSR]**  : *Bawa Raos Ing Salebeting Raos*
- **[UUJM]**  : *Ular-Ular Juru Mengeti*
- **[TKL]**   : *Taman Kamulyan Langgeng*
- **[SPRA]**  : *Sabda Pratama*
- **[WSJ]**   : *Wahyu Sasangka Jati*
- **[ASBS]**  : *Arsip Sarjana Budi Santosa*
- **[UKK]**   : *Ulasan Kang Kelana*
- **[OLHR]**  : *Olahrasa (Buku Olahrasa)*
- **[CJI]**   : *Candrajiwa Indonesia sebagai Dasar Psikoterapi* (Disertasi Prof. Dr. dr. R. Soemantri Hardjoprakoso, Leiden 1956)
