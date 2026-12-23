---
name: buat-proposal-residensial
description: Buat penawaran PLTS rumah tinggal format residensial lengkap — Cover, Ringkasan Eksekutif (hemat, balik modal, IRR, grafik kas 25 tahun), Spesifikasi + layout, Penawaran Harga, Daftar Material, Garansi dan Jadwal, datasheet, Terima Kasih — dari BOQ Excel/gambar atau tabel paket, plus pemakaian listrik rumah dan golongan tarif. Mode penawaran awal (preliminary, tanpa hemat/harga/BOQ) hanya bila diminta. Pakai saat user minta "proposal residensial", "penawaran rumah", "preliminary", "penawaran awal", atau memberi paket hybrid/off-grid untuk rumah.
argument-hint: "<BOQ.xlsx | gambar BOQ/paket> [nama klien] [kota] [nomor] [golongan tarif / kWh atau tagihan per bulan]"
---

# /buat-proposal-residensial — penawaran PLTS rumah tinggal

Varian dari `/buat-proposal-cni` dengan `client.segment = "Residential"`. Generator, template v2, dan script sama;
aturan lengkap di `proposal-generator/TEMPLATE.md` bagian "Versi Residensial" dan "Penawaran Awal (preliminary)".
Script ada di `.claude/skills/buat-proposal-cni/scripts/`. Jalankan Python dengan `py -I -X utf8` (Windows) atau `python3 -I -X utf8` (Mac/Linux).

Tujuan: PDF siap kirim dalam satu kali jalan. Tanya user **sekali**, dalam satu daftar (AskUserQuestion), hanya untuk yang tidak ada di input.

## Dua mode

| Mode | Kapan | Halaman |
|---|---|---|
| **Lengkap (default)** | selalu, kecuali user minta penawaran awal | Cover · Ringkasan Eksekutif + grafik kas 25 tahun · Spesifikasi Sistem · Penawaran Harga · Daftar Material · Garansi dan Jadwal · Datasheet · Terima Kasih (± 12–14 halaman) |
| Penawaran awal | user bilang "preliminary"/"penawaran awal", atau data pemakaian listrik tidak ada sama sekali | Cover · Ringkasan Penawaran Awal · Spesifikasi · Datasheet · Terima Kasih; tanpa hemat, balik modal, harga, BOQ, garansi |

Contoh input: lengkap → `proposal-generator/projects/contoh-rumah/inputs.json`; penawaran awal → `proposal-generator/projects/contoh-rumah-awal/inputs.json`.
Bila ada penawaran sebelumnya untuk klien yang sama di `proposal-generator/projects/`, salin `load`, `financial`, `id.warranty`, dan `id.schedule` dari sana.

## 1. Kumpulkan input

| Butuh | Dari mana |
|---|---|
| Sistem dan harga | BOQ Excel (`read_boq.py`), gambar BOQ, atau tabel paket (pilih nomor paket yang user sebut). Beberapa versi BOQ → pakai yang terbaru / yang namanya cocok dengan pesan user |
| Pemakaian listrik (mode lengkap) | pesan user / penawaran sebelumnya: kWh per bulan dan/atau tagihan Rp per bulan. Tidak ada → tanyakan |
| Golongan tarif | pesan user ("rumah R3"). Tidak ada → tanyakan; default R1 |
| Desain/layout atap | sheet lain di Excel BOQ, atau model 3D HTML dari survei (lihat bawah) |
| Nama klien | pesan user / penawaran sebelumnya; tulis apa adanya, tanpa menambah sapaan |
| Kota | pesan user. Tidak ada → tanyakan; bila tidak dijawab pakai Surabaya dan sebut di laporan (kota menentukan iradiasi) |
| Nomor penawaran | pesan user / catatan BOQ (mis. "no proposal: 210rev1" → nomor 210, revisi "01") → `<no>/Q.PLTS/HME/<bulan romawi>/<tahun>`. Tidak ada → tanyakan, sarankan nomor berikutnya dari `proposal-generator/projects/` |
| Garansi | catatan BOQ (mis. "garansi solax 5th") dan datasheet |
| Ketentuan tambahan | pesan user: franco, tanpa pengiriman, kenaikan harga, dll. |

**Tarif PLN rumah** (`financial.pln_tariff_rp_kwh` = tarif × 1,1 untuk PBJT 10%):
R1 (1.300–2.200 VA) Rp 1.444,70 → Rp 1.589,17 · R2 (3.500–5.500 VA) dan R3 (≥ 6.600 VA) Rp 1.699,53 → Rp 1.869,48.
`tariff_note` mis. "R3 Rp 1.699,53/kWh + PBJT 10%". `escalation_range_pct: [2, 5]`.

**Layout dari Excel.** `read_boq.py` mencantumkan semua `sheets` dan `images`; jalankan dengan `--images proposal-generator/projects/<id>/img` untuk menyimpan gambarnya, lihat dengan Read, lalu pakai sebagai `images.layout`.

**Layout dari model 3D HTML (Three.js)** di folder survei: salin HTML ke scratchpad, sajikan lewat server lokal kecil (`http.server` dengan handler POST yang menyimpan data URL base64 ke PNG), buka di browser pane, lalu lewat `javascript_tool` render `scene` dengan `THREE.PerspectiveCamera` sendiri (2088×1200, `scene.background` putih sementara, `renderer.setSize(...)` → `render` → `toDataURL` → POST, lalu kembalikan ukuran). Ambil sudut tinggi yang memperlihatkan **semua** modul (cek jumlahnya = BOQ). Matikan server dan reset viewport setelahnya.

Rapikan gambar layout: buang tepi putih, lalu beri latar putih sampai rasio 1,74 : 1 (halaman memotong ke rasio ini). Mode lengkap: caption di `id.layout_caption` (mis. "Layout awal 17 modul surya portrait di dua sisi atap rumah Pak X."); mode awal: `images.layout_caption`. Jangan pakai foto contoh bila ada desain.

Tanggal = hari ini (format Indonesia). Revisi "00" (naikkan bila versi sebelumnya sudah dikirim ke klien). Penyusun = `git config user.name`.

## 2. Hitung harga

- `price.total` = harga **sebelum PPN**, `vat_pct` 11. Template menghitung PPN dan total; cocokkan dengan total + PPN di BOQ bila ada.
- Tabel paket sering punya dua kolom harga: kolom kedua = kolom pertama × 1,11 berarti sudah termasuk PPN → pakai kolom pertama.
- "Exclude pengiriman" / franco: kurangi baris Delivery/Logistik dari total dan sebutkan franco di catatan (mode awal: `id.prelim_notes`).
- Kenaikan/diskon persen ("up 30%"): kalikan harga sebelum PPN, bulatkan ke rupiah. Sebut harga lama → baru di laporan.
- Ongkos kirim/asuransi ke lokasi: `price.breakdown: [["Material dan instalasi", <rp>, ""], ["Ongkos kirim & asuransi", <rp>, "Surabaya – <Kota>"]]`, `price.total` = jumlahnya.
- `system.inverter.price_rp` dan `system.battery_price_rp` dari BOQ (tetap diisi; dipakai hanya bila user minta biaya penggantian di proyeksi).
- Termin: `id.payment_terms` (4 baris `[langkah, "40%", kapan]`, jumlah 100%). Tanpa isian → termin standar _base (30/45/20/5).

## 3. Tulis inputs.json

`proposal-generator/projects/<id>/inputs.json` (id = `<nomor>-<nama-singkat>[-hybrid|-offgrid]`, huruf kecil; revisi → mis. `210rev1-…`). Folder proyek tidak masuk git (repo publik). Jangan menimpa folder proyek versi sebelumnya.

```json
{"meta": {"number": "...", "date": "...", "date_id": "...", "revision": "00", "prepared_by": "...", "language": "id"},
 "client": {"name": "...", "short_name": "...", "location": "Surabaya, East Java", "location_id": "Surabaya, Jawa Timur", "city": "Surabaya", "segment": "Residential"},
 "system": {"type": "Hybrid | Off-Grid | On-Grid", "mounting": "Rooftop", "capacity_kwp": 12.24, "capacity_kva": 8,
            "panel": {"qty": 17, "brand": "Trina Solar", "model": "Vertex N TSM-NEG21C.20", "wp": 720},
            "inverter": {"qty": 1, "brand": "SolaX", "model": "X1-RENO-8.0-LV", "kva": 8, "price_rp": 0},
            "battery": "2 × SolaX LD16S (32 kWh)", "battery_kwh": 32, "battery_price_rp": 0, "monitoring": "..."},
 "price": {"total": 0, "vat_pct": 11, "items": ["EPC PLTS hybrid rumah tinggal", "Material PLTS hybrid + baterai", "Jasa instalasi"]},
 "load": {"monthly_kwh": 0, "monthly_bill_rp": 0, "work_hours": [0, 24], "saturday": true, "sunday": true, "base_load_pct": 100},
 "financial": {"pln_tariff_rp_kwh": 1869.48, "tariff_note": "R3 Rp 1.699,53/kWh + PBJT 10%", "escalation_range_pct": [2, 5]},
 "images": {"layout": "img/layout.png"},
 "datasheets": [{"title": "Inverter Hybrid · ...", "file": "../../../datasheet/..."}],
 "id": {"layout_caption": "...", "price_items": ["...sama dengan price.items"],
        "warranty": [{"item": "Modul surya", "value": "12 tahun", "detail": "..."}, {"item": "Inverter", ...}, {"item": "Baterai", ...}, {"item": "Instalasi", "value": "12 bulan", "detail": "..."}],
        "schedule": [{"task": "Perjanjian & uang muka", "start": 0, "end": 0.25}, {"task": "Pengadaan material", "start": 0.25, "end": 1.5},
                     {"task": "Instalasi", "start": 1.5, "end": 2.25}, {"task": "Pengujian & serah terima", "start": 2.25, "end": 2.5}]},
 "boq": [{"section": "...", "items": [["Item", 1, "pcs", "Spesifikasi"]]}]}
```

- `load`: isi `monthly_kwh` bila ada; hanya tagihan Rp → isi `monthly_bill_rp` dan biarkan template menghitung kWh. Rumah = `work_hours [0, 24]`, sabtu/minggu true, `base_load_pct` 100.
- `capacity_kwp` = qty modul × Wp / 1000; `capacity_kva` = daya inverter.
- `type`: dari BOQ/judul paket ("Offgrid ATS" → `Off-Grid`; inverter hybrid → `Hybrid`).
- Merek modul tulis seperti di BOQ; `model` = seri/varian dari BOQ.
- Model inverter tidak lengkap di BOQ: cocokkan dengan datasheet yang ada dan sebut di laporan sebagai perlu dikonfirmasi.
- Garansi: modul 12 tahun + daya linier (lihat datasheet), inverter/baterai sesuai catatan BOQ atau pabrikan, instalasi 12 bulan.
- `boq`: gaya `/buat-proposal-cni`, tanpa harga, bagian dan spesifikasi dari BOQ (Bahasa Indonesia, satuan mm²).
- Datasheet: cari di `datasheet/<merek>/` (juga subfolder, mis. `solax/x1`, `solax/x3`, `solax/off grid`, `solax/batrai`), cek model di isi PDF (PyMuPDF).
  Lampirkan modul (hanya bila tipe sama persis), inverter, dan baterai. Datasheet baru dari user → salin ke subfolder merek yang sesuai. Tidak ketemu → lewati dan sebut di laporan.
- Beberapa opsi untuk satu klien dalam **satu** proposal ("1 proposal 2 opsi"): `options: [{label, system, price, boq, images, financial, id}, ...]`; tingkat atas diisi opsi pertama. Hasilnya: Cover · Perbandingan Opsi (`id.options_lead`, `id.options_notes`) · Ringkasan/Spesifikasi/Harga/BOQ per opsi · Garansi · Datasheet. Lihat TEMPLATE.md.
- Kantor buka setengah hari Sabtu: `load.saturday_hours: [7, 12]`. Harga disebut preliminary tapi hemat tetap dihitung: `price.preliminary: true`. Nama penerima di cover: `client.attention` (mis. "Pak Budi" → "u.p. Pak Budi").
- Proyeksi 25 tahun **tanpa biaya ganti inverter/baterai** (default semua skill proposal, dari `_base`). Hanya bila user minta ada penggantian: isi `financial.inverter_replacement_years` (mis. [12]) / `battery_replacement_years` (mis. [15]).
- Mode penawaran awal: tambah `meta.preliminary: true`, ganti `id` dengan `included`, `next_steps`, `prelim_notes`; tanpa `load` dan `financial`.

## 4. Rakit, build, cek

```
py -I -X utf8 .claude/skills/buat-proposal-cni/scripts/assemble.py proposal-generator <id> proposal-generator/projects/<id>/inputs.json
py proposal-generator/build.py projects/<id>
```

**Format dan ukuran file.** Default `build.py`: **setiap halaman jadi satu gambar JPEG 150 dpi** (tanpa font/vektor), supaya PDF terbuka mulus di Adobe Reader dan laptop lemah. Konsekuensinya teks tidak bisa dipilih atau dicari. `--teks` = versi teks ringan (datasheet JPEG 150 dpi, gambar dibatasi 140 dpi, font apa adanya dari Chrome; jangan di-subset ulang karena Adobe menolak font tanpa tabel cmap/post), hanya bila user minta teks bisa disalin. Foto/layout mentah dari user (PNG/JPG besar, tangkapan 3D) tidak perlu dikompres sendiri: salin ke `projects/<id>/img/`, generator memperkecilnya. Target ≤ 3–4 MB untuk ± 15–20 halaman; lebih besar → cari gambar atau datasheet yang berat. `--full` (datasheet vektor, gambar asli) hanya bila user minta untuk cetak. Sebut ukuran PDF di laporan.

Selesaikan peringatan (`! …`). Lalu **lihat** PNG di `proposal-generator/output/.check/<id>/` dengan Read, minimal halaman 1–4 dan Garansi:
- urutan halaman sesuai mode, tidak ada `OVERFLOW?`, tidak ada "None"/"{kota}";
- cover: nama klien, kota, kapasitas, modul/inverter/baterai;
- Ringkasan Eksekutif: tagihan sebelum → sesudah masuk akal, hemat/bulan, balik modal, IRR, produksi per bulan;
- Penawaran Harga: sebelum PPN, PPN 11%, total = BOQ;
- Spesifikasi: layout memperlihatkan semua modul;
- Garansi: sesuai catatan BOQ. Halaman ini memuat baris "SLO dan NIDI diurus HME" dari _base — biarkan kecuali user minta dihapus.

## 5. Simpan ke folder klien

Setelah PDF bersih, salin ke `D:\proposal\<nomor> <nama klien singkat>\<id>.pdf` (folder yang sudah ada dipakai, belum ada dibuat) tanpa menunggu diminta. Ikuti aturan lengkap di bagian "Simpan ke folder klien" pada `.claude/skills/buat-proposal-cni/SKILL.md`: pencocokan folder, penamaan, dan larangan menimpa. Mode penawaran awal tanpa folder klien → `D:\proposal\prelim`.

## 6. Lapor

Singkat, Bahasa Indonesia: path PDF di `D:\proposal\...` (dan kirim file ke user; sebut bila foldernya baru dibuat), sistem, harga sebelum PPN / PPN / total, hemat tahun pertama (± per bulan),
tagihan sebelum → sesudah, balik modal, IRR, produksi (kWh/tahun dan ± kWh/bulan), yang diasumsikan (kota, tarif, pemakaian, model inverter, nomor),
datasheet yang tidak ketemu, dan ukuran PDF. Beberapa paket untuk klien yang sama → satu proyek per paket, nomor berurutan, laporkan dalam satu tabel.
