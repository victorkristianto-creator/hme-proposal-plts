# Template Penawaran PLTS — standar v2

Ditetapkan 22 Oktober 2026. Contoh input: `projects/contoh-industri` (dengan tagihan PLN),
`projects/contoh-rumah` (rumah tinggal, tanpa tagihan per blok), dan `projects/contoh-developer` (BOS ke developer). Template lama (`print`, `slides`, `slides_v1`, `portrait`) hanya arsip.

```
py build.py projects/<id>              # = v2, lalu otomatis check_pdf.py (PNG di output/.check + tanda OVERFLOW?)
py build.py projects/<id> v2           # sama
py build.py projects/<id> --no-check   # tanpa check_pdf
```

Sebelum render, `build.py` mencetak peringatan validasi (`  ! …`): termin ≠ 100%, jumlah inverter atau modul tidak cocok kapasitas,
`{kota}` tersisa di syarat, payback di luar 2–15 tahun atau tidak kembali, layout tidak ditemukan, harga inverter/baterai kosong,
dan `performance_ratio` dipakai tetapi iradiasi masih default 4,5. Selesaikan semuanya sebelum PDF dikirim.

## Urutan halaman (tetap)

| # | Halaman | Muncul jika | Sumber data |
|---|---|---|---|
| 1 | Cover | selalu | `meta`, `client`, `system`; foto tetap (`hero-roof.webp`, Residential `res-1.webp`) |
| 2 | Profil Perusahaan | selalu | tetap (company profile HME), `company` |
| 3 | Ringkasan Eksekutif | selalu | hasil hitung `finance()`: sistem, investasi, hemat tahun 1, balik modal, IRR, produksi kWh/bulan, CO₂ (keuntungan bersih dan biaya listrik surya/LCOE tidak ditampilkan) |
| 4 | Profil Beban dan Energi | ada `pln_bills` | tagihan PLN + simulasi surya |
| 4 | Analisis Profil Energi | ada `load`, tanpa `pln_bills` | `load` (tagihan bulanan saja) |
| 5 | Spesifikasi Sistem | selalu | `system`, `images.layout` (tanpa layout: foto rumah dalam heksagon untuk Residential, kotak 35 mm untuk lainnya) |
| 6 | Analisis Penghematan | selalu | `financial`; dua donut tahun pertama: Rupiah (tagihan dihemat) dan kWh (dipasok PLTS) |
| 7 | Proyeksi Arus Kas 25 Tahun | selalu | `financial` |
| 8 | Penawaran Harga | selalu | `price`, `id.terms`, termin |
| 9 | Lingkup Pekerjaan | selalu | `scope` |
| 10+ | Daftar Material (BOQ) | selalu, dipecah menurut tinggi halaman sebenarnya (baris yang membungkus dihitung; halaman pertama punya judul) | `id.boq` / `boq` |
| … | Garansi dan Jadwal | selalu | `warranty`, `id.schedule` |
| … | Lampiran Datasheet | per file di `datasheets` | PDF di `datasheet/` (root repo) |
| akhir | Terima Kasih | selalu | tetap |

## Desain Cover dan Terima Kasih (standar sejak 30 Oktober 2026)

Dibuat hemat tinta saat dicetak: tidak ada latar navy satu halaman, warna hanya di sekitar foto. Berlaku untuk semua proposal, termasuk Residential.
Satu sumber: macro `glasshex` di `templates/v2/proposal.html.j2` dan blok `.cover, .closing` di `proposal.css`. Ubah di sana, jangan per proyek.

| Elemen | Standar |
|---|---|
| Latar | Putih, semburat krem tipis di kanan atas dan biru muda di kiri bawah |
| Judul | Baris 1 "Penawaran PLTS" navy; baris 2 (tipe + mounting) kuning `--sun` #FDB813 |
| Bingkai foto | Heksagon oranye HME `--amber` #F59A1B, pinggir kuning |
| Di belakang foto | Dua heksagon biru HME (#104674 ke #0A3055) bergeser ke kanan atas dan kiri bawah, dengan glow tipis |
| Hiasan latar | Heksagon garis tipis samar (#B9CDE0); tidak boleh di belakang teks |
| Aksen teks | `kWp` oranye `--amber`; angka hemat, balik modal, dan website `--accent-ink` |
| Bawah cover | Nomor, tanggal, revisi, penyusun, kontak di atas garis tipis, tanpa strip gelap |

Teks tidak boleh tertimpa bentuk biru: `.cover .verdict` dibatasi 102 mm, dan `client-block` tumbuh ke atas bila teksnya panjang.

## Input per proyek → `projects/<id>/project.json`

| Input dari sales | Mengisi | Catatan |
|---|---|---|
| **BOQ Excel** (sheet pertama, header `No · Item · Jumlah · Satuan · Spesifikasi · Price/Unit · Total Price`) | `system` (kWp, kVA, modul, inverter), `price.total`, `boq` (tanpa harga satuan) | baris tanpa nomor = judul seksi; baris 1–2 berisi Wp dan kVA |
| **Tagihan PLN** (rincian rekening, 1–12 bulan) | `pln_bills[]`, `load.monthly_kwh`, `load.monthly_bill_rp`, `financial.pln_tariff_rp_kwh` | kWh LWBP/WBP = selisih stand × faktor kali; tarif hemat = LWBP + PPJ. **Jangan** salin NIK/NPWP |
| **Lokasi** | `client.location_id`, `client.city`, `financial.peak_sun_hours` + `irradiance_source` (otomatis dari kota), `id.terms` (Franco …) | `assemble.py` mengisi iradiasi dari `data/irradiance.json` |
| Jam operasi, Sabtu/Minggu | `load.work_hours`, `load.saturday`, `load.sunday` | tanpa tagihan per blok, ini yang membentuk profil |
| Layout atap (gambar) | `images.layout`, `id.layout_caption` | |
| Nomor penawaran, tanggal, revisi | `meta` | |

Bagian yang tetap sama untuk semua proyek: profil perusahaan, logo klien/merek, kontak, lingkup standar, garansi standar.

## Perhitungan dan asumsi (`build.py`: `load_analysis`, `simulate`, `finance`)

**Produksi.** Tahun 1 = kWp × iradiasi (kWh/m²/hari) × `operating_days` × `performance_ratio` × (1 − degradasi tahun 1). Tahun berikutnya × (1 − degradasi tahunan).
`performance_ratio` yang tidak ada di project.json dianggap 1,0 dan `peak_sun_hours` dibaca sebagai jam matahari efektif lama
(4,5 × 360 hari): proyek lama menghasilkan angka yang sama persis. Halaman Penghematan menulis rumusnya, sumber iradiasi, dan PR.

**Terpakai di lokasi (SCR).** Simulasi per jam untuk tiap hari dalam seminggu × tiga tipe hari PV, dibobot menurut frekuensinya:
cerah 50% (1,25× hari rata-rata), berawan 35% (0,90×), hujan 15% (0,40×). Rata-rata terbobot tepat 1,0, jadi produksi tahunan tidak berubah.
Bentuk kurva hari cerah: sin(π(t−6)/12)^1,5 antara 06.00–18.00; daya dipotong di `system.capacity_kva`. Grafik "hari cerah" memakai kurva yang sama.
Baterai: tersimpan = min(surplus hari itu, 90% × `battery_kwh`), kembali × 90% (efisiensi bolak-balik), maksimal sebesar sisa beban hari itu.
Grafik profil harian (hari cerah) menggambar baterai dengan aturan yang sama per 10 menit (`battery_dispatch`): hijau muda = surplus siang yang mengisi baterai, hijau tua = baterai memasok beban saat surya turun; garis PLN = beban − surya − baterai.
Hemat = kWh terpakai × tarif; surplus tidak dikreditkan (tanpa ekspor). CO₂ dan jumlah pohon dihitung dari kWh terpakai.

**Biaya (arus kas bersih).** Tiap tahun: biaya = O&M (`om_pct_of_capex`% × investasi, datar) + penggantian pada tahun yang terdaftar. Hemat bersih = hemat − biaya.
Payback, IRR, NPV, ROI, sensitivitas, dan grafik kas memakai arus bersih; payback = persilangan nol TERAKHIR (cum tetap ≥ 0 sesudahnya), atau
"lebih dari 25 tahun" bila tidak kembali. LCOE = (investasi + Σ biaya) / Σ kWh terpakai. "Hemat per bulan" dan donat tagihan adalah pengurangan tagihan (bruto, sebelum O&M).

| Parameter (`financial`/`system`) | Default `_base` | Catatan |
|---|---|---|
| `peak_sun_hours` | 4,5 (diisi otomatis dari kota) | iradiasi GHI kWh/m²/hari; `irradiance_source` ikut tampil di proposal |
| `operating_days` | 365 | ketersediaan sudah masuk PR |
| `performance_ratio` | 0,80 | tidak ada = 1,0 (rumus lama) |
| `degradation_first_year_pct` / `degradation_pct` | 1 / 0,4 | sesuai datasheet modul N-type; berlaku mulai tahun 1 |
| `om_pct_of_capex` | 1 | % investasi per tahun |
| `om_rp_per_year` (+ `om_note`) | — | O&M tetap dalam Rupiah per tahun; bila diisi, menggantikan `om_pct_of_capex` dan ditulis sebagai Rupiah |
| `inverter_replacement_years` | [] | **default tanpa penggantian** (semua segmen, keputusan user 30-11-2026); isi daftar tahun (mis. [12]) hanya bila diminta |
| `battery_replacement_years` | [] | sama: default tanpa penggantian; isi (mis. [15]) hanya bila diminta, dan hanya berlaku bila `system.battery_kwh` |
| `system.inverter.price_rp` | dari BOQ | jumlah baris inverter; kosong → 10% investasi + peringatan |
| `system.battery_price_rp` | dari BOQ | baris baterai; kosong → 25% investasi + peringatan |

Biaya penggantian memakai harga hari ini (tanpa inflasi atau penurunan harga) dan ditulis begitu di halaman Penghematan.

**Tabel iradiasi.** `data/irradiance.json`: `{"<Kota>": {"ghi_kwh_m2_day", "lat", "lon", "source"}}` (GHI jangka panjang Global Solar Atlas ÷ 365; NASA POWER sebagai
pembanding). `assemble.py` mengisi `financial.peak_sun_hours` + `irradiance_source` dari `client.city` bila input tidak menyebut `peak_sun_hours`;
kota yang belum ada → peringatan. Menambah kota: ambil `https://api.globalsolaratlas.info/data/lta?loc=<lat>,<lon>` (`annual.data.GHI` ÷ 365), isi sumbernya.

**Gambar.** `build.py` mengecilkan foto ke ukuran cetak (JPEG q82; layout 2000 px q88; PNG hanya bila benar-benar transparan) dan menyimpan cache di
`output/.img/`; target PDF < 5 MB. Logo merek diambil dari `assets/img/compro/b-<merek>.webp` (huruf kecil tanpa spasi, dengan atau tanpa "solar"):
taruh file baru di folder itu dan logonya muncul; merek tanpa file tampil tanpa logo.

## Aturan isi (jangan dilanggar)

- Bahasa Indonesia. Penghematan hanya dari energi surya yang terpakai di lokasi, tanpa kredit ekspor.
- Halaman finansial selalu sebelum BOQ. KPI hanya diulang di Ringkasan.
- Grafik garis, label langsung, tanpa legenda kotak.
- Data pribadi di tagihan (NIK, NPWP, nama pribadi) tidak masuk penawaran.

## Agent: `/buat-proposal-cni`

Skill di `.claude/skills/buat-proposal-cni/` (buka Claude Code di root repo, folder yang berisi `proposal-generator/`).
Beri BOQ Excel + foto rincian rekening PLN + lokasi; agent membaca BOQ (`read_boq.py`), membaca tagihan,
merakit `projects/<id>/project.json` dari `projects/_base` (`assemble.py`, termasuk cek stand × faktor kali dan kWh × tarif = TTL),
build PDF, lalu mengecek tiap halaman (`check_pdf.py`). Bagian tetap untuk semua proyek ada di `projects/_base/project.json`.

## Versi Residensial (sederhana)

Otomatis bila `client.segment = "Residential"`. Halaman: Cover (foto rumah) · Ringkasan + grafik kas ·
Spesifikasi Sistem · Penawaran Harga · BOQ · Garansi dan Jadwal · Datasheet · Terima Kasih.
Tanpa profil perusahaan, profil beban, analisis penghematan, proyeksi 25 tahun, dan lingkup pekerjaan.

Input: `load.monthly_kwh` (atau tagihan Rp) + `work_hours [0, 24]`; tarif R1 + PBJT (mis. Rp 1.444,70 × 1,1 = Rp 1.589,17);
sistem hybrid isi `system.battery` (teks), `system.battery_kwh`, dan `system.battery_price_rp` — surplus siang yang masuk baterai ikut dihitung hemat
(maks. 90% kapasitas per hari, efisiensi bolak-balik 90%, simulasi per tipe hari). Tanpa gambar layout, halaman Spesifikasi menampilkan foto rumah.
Asumsi biaya rumah (default `assemble.py` untuk proyek baru bila input tidak menyebutnya): `om_pct_of_capex` 0,5 (O&M rumah lebih ringan dari pabrik).
Segmen lain memakai default `_base` (O&M 1%). Semua segmen: tanpa biaya penggantian inverter/baterai di proyeksi. Isi `financial.om_pct_of_capex` /
`inverter_replacement_years` / `battery_replacement_years` di inputs.json untuk menimpa.
Agent: `/buat-proposal-residensial` (mode lengkap = default). Contoh: `projects/contoh-rumah`.

## Penawaran Awal (preliminary)

`meta.preliminary: true`: hanya sistem dan harga, tanpa hemat, balik modal, halaman Harga, BOQ, dan Garansi.
Halaman: Cover · (Profil Perusahaan, kecuali Residential) · Ringkasan Penawaran Awal (sistem, perkiraan produksi, harga + PPN,
`id.included`, `id.next_steps`) · Spesifikasi · Datasheet · Terima Kasih. Tidak perlu `load` atau tagihan; `boq` tetap diisi untuk penawaran final.
`id.prelim_notes` menambah kalimat di catatan bawah (mis. "Harga franco Surabaya, belum termasuk biaya pengiriman ke lokasi.").
`price.breakdown: [[label, rp, catatan], ...]` merinci harga sebelum PPN (jumlahnya harus = `price.total`, dicek `build.py`), mis. material + ongkos kirim.
`id.price_scope` mengganti "material dan instalasi" di kalimat cover. Termin `id.payment_terms` tampil di Ringkasan Penawaran Awal.
Agent: `/buat-proposal-residensial` (mode penawaran awal, bila diminta). Contoh: `projects/contoh-rumah-awal`.

## Tanpa Rekening dan Tanpa Data Beban

Format standar lengkap (balik modal, BOQ tanpa harga) tetap bisa dibuat tanpa `pln_bills` dan `load` bila `financial.pln_tariff_rp_kwh` diisi:
seluruh produksi surya dianggap terpakai di lokasi (beban siang pabrik > produksi PLTS). Halaman Profil Beban tidak muncul, donat tagihan
di Analisis Penghematan diganti kalimat `id.load_note`. Pakai `price.preliminary: true` bila harga masih prelim.

## Paket O&M Opsional (`om`)

`om: {packages: [{label, price_rp, note}], groups: [{name, totals: [Rp per paket], items: [[item, qty, satuan, [frekuensi per paket], satuan frekuensi, [Rp per paket]]]}], lead?, notes?}`
= halaman "Layanan O&M": paket berdampingan dengan rincian per item. Muncul di penawaran awal (setelah Spesifikasi/BOQ) dan standar (setelah Garansi).
Biaya paket terpisah dari `price.total` dan tidak masuk perhitungan finansial (O&M di proyeksi tetap `om_pct_of_capex`/`om_rp_per_year`).

`om` boleh berupa daftar blok (satu halaman per blok, `title` tampil sebagai label), mis. O&M BESS 500 kWh dan 1.000 kWh. Di proposal multi-opsi halaman O&M muncul setelah Garansi.

## Baterai Diisi Surya, Dipakai di WBP (`financial.battery_wbp`)

`battery_wbp: {wbp_rp_kwh, dod_pct 95, rte_pct 90, deg_pct 1.4, cycles_per_year 365}` + `system.battery_kwh`: tiap hari baterai diisi dari
produksi surya siang (kWh itu tidak lagi dihemat pada tarif LWBP) lalu dilepas di WBP 18.00–22.00. Hemat tambahan per tahun =
kWh keluar × tarif WBP − kWh masuk × tarif LWBP; kapasitas turun linear `deg_pct`/tahun. Tampil di Ringkasan (baris Baterai), Asumsi,
Dasar Perhitungan, dan Perbandingan Opsi.

`price.separate: [{label, rp, note}]` = item yang ditawarkan terpisah (mis. sistem ballast): tabel sendiri di halaman Penawaran Harga, di luar `price.total` dan di luar balik modal. `id.separate_title` / `id.separate_note` mengganti judul dan catatannya.

`load.saturday_share` (0–1, dengan `load.hourly_kw`) = porsi Sabtu yang masuk penuh seperti Senin; sisanya dihitung seperti Minggu (mis. 0,5 = 26 Sabtu masuk, 26 libur). Isi `hourly_kw.Sat` dengan rata-rata keduanya agar total kWh benar.

`financial.show_full_use: true` = tampilkan skenario kedua "seluruh produksi terpakai" (balik modal, hemat/bulan, IRR) di Ringkasan dan Dasar Perhitungan, di samping hasil simulasi beban. Hanya muncul bila produksi terpakai < 99,5%.

`id.surveyed: true` = lokasi sudah disurvei: keterangan layout menjadi "Layout final dikonfirmasi pada desain detail." (tanpa "setelah survei").

`images.diagram` (+ `id.diagram_title`, `id.diagram_caption`) = skema sistem di bawah tabel Spesifikasi, menggantikan blok contoh dashboard; layout atap tetap di `images.layout`.

`price.breakdown` juga dipakai di halaman Penawaran Harga dan Perbandingan Opsi (mis. PLTS dan BESS terpisah, lalu total).

## Kesimpulan (`conclusion`, multi-opsi)

`conclusion: {lead, baseline: {label, note, price_rp, om_rp_per_year, backup}, points: [...]}` = halaman "Kesimpulan dan Perbandingan Sistem"
sebelum datasheet: tabel baseline (sistem yang sama tanpa baterai, dihitung ulang) + semua opsi (baterai, backup = `options[].id.backup`,
investasi, hemat, O&M, balik modal, IRR, posisi kas 25 tahun), lalu poin kesimpulan.

## Sebagian Material Disuplai Klien (tanpa balik modal)

Untuk penawaran yang modul surya, inverter, atau baterainya disuplai klien sendiri, sehingga harga HME bukan nilai investasi seluruh sistem.

| Input | Efek |
|---|---|
| `system.client_supplied: ["panel", "battery"]` (pilihan: `panel`, `inverter`, `battery`) | Cover dan Spesifikasi menulis "disuplai <klien>"; modul klien tidak diberi label Tier-1; catatan harga, BOQ, dan Lingkup menyebut barang yang tidak termasuk |
| `financial.show_payback: false` | Tanpa balik modal, IRR, ROI, dan LCOE. Ringkasan, grafik, dan Proyeksi memakai penghematan bersih kumulatif mulai dari nol; judul halaman "Proyeksi Penghematan"; O&M ditulis "% nilai penawaran HME" |
| `id.load_note` | Baris "Sumber data beban" di Analisis Profil Energi (mis. rata-rata PLN Mobile) |
| `load.estimated: true` | Belum ada rekening (mis. rumah baru): Ringkasan menulis `id.load_note` dan "Dengan estimasi itu, tagihan PLN bulanan turun dari …". Contoh: AC malam lewat `load.hourly_kw` |

Barang dari klien tidak ikut di BOQ.

## Versi Developer (BOS)

Otomatis bila `client.segment = "Developer"`: developer menyuplai modul surya dan inverter, HME menyuplai material lain dan memasang semuanya.
Agent: `/buat-proposal-developer`. Contoh: `projects/contoh-developer`.

Halaman: Cover · Profil Perusahaan · Ringkasan Penawaran · Spesifikasi Sistem · Penawaran Harga · Lingkup Pekerjaan · BOQ · Garansi dan Jadwal · Datasheet modul dan inverter · Terima Kasih.

| Dibanding standar | Perubahan |
|---|---|
| Dibuang | Ringkasan Eksekutif, Profil Beban/Energi, Analisis Penghematan, Proyeksi Arus Kas, semua angka hemat, balik modal, IRR, CO₂ |
| Cover | Judul "Penawaran BOS PLTS"; penerima = developer, baris lokasi = site; kalimat hemat diganti pembagian suplai |
| Ringkasan Penawaran (baru) | Developer, site, sistem, nilai, harga per Wp, jadwal, daftar Termasuk dan Tidak Termasuk |
| Spesifikasi | Modul dan inverter ditandai "disuplai <developer>"; rasio DC/AC dan kWh/kWp diganti baris `id.bos_specs` |
| Harga | Catatan tebal "Tidak termasuk modul surya dan inverter"; tanda tangan oleh developer |
| Lingkup | Kolom HME dan developer, juga untuk suplai material; survei, perizinan pemasangan, K3, dan QA/QC dikerjakan bersama |
| BOQ | Tanpa modul, modul cadangan, dan inverter |
| Garansi | Mounting dan instalasi; modul dan inverter mengikuti pabrikan, di luar garansi HME |

Bagian tetap ada di blok `developer` pada `projects/_base/project.json`, digabung oleh `assemble.py` hanya untuk segmen ini. Input tambahan: `site.name`, `site.short_name`,
`system.panel.spare`, `id.bos_specs`, `id.included`. `system.panel.model` boleh kosong. Tanpa `pln_bills`, `load`, dan harga penggantian: `build.py` memakai `finance_bos()` (harga, PPN, Rp/Wp saja)
dan memperingatkan bila BOQ masih memuat modul atau inverter.

## Beberapa Opsi dalam Satu Proposal (`options`)

`options: [{label, system?, price?, boq?, images?, financial?, datasheets?, id?}, ...]` di project.json. Tiap opsi = proyek dasar
digabung dengan isi opsinya (dict digabung, list diganti); isi `system`/`price`/`boq` tingkat atas dengan opsi pertama agar assemble lolos.
Halaman: Cover (rentang kapasitas, hemat, balik modal) · Perbandingan Opsi (`id.options_lead`, `id.options_notes`) · Profil Beban dan Produksi Surya (grafik beban hari kerja/Sabtu/libur + kurva surya tiap opsi, bila ada `load`) ·
per opsi: Ringkasan Eksekutif, Spesifikasi, Penawaran Harga, Daftar Material (berlabel "Opsi A/B") · Garansi dan Jadwal ·
datasheet semua opsi (tiap file sekali) · Terima Kasih. `load.saturday_hours: [7, 12]` = jam kerja Sabtu yang lebih pendek.
`price.preliminary: true` = harga disebut "preliminary" (cover, perbandingan, ringkasan, halaman harga) tanpa masuk mode penawaran awal.
`client.attention` = penerima di cover ("u.p. …").
`meta.preliminary: true` + `options` = penawaran awal multi-opsi: Cover · Perbandingan Opsi (tanpa hemat/balik modal) · per opsi Ringkasan Penawaran Awal + Spesifikasi · Datasheet · Terima Kasih.
`system.roof_area_m2` (+ `system.module_size`) = perkiraan luas atap, tampil di Perbandingan Opsi dan Ringkasan Penawaran Awal.

## Ukuran File

Default `build.py` = PDF ringan untuk Chrome/Edge: halaman datasheet sebagai JPEG (`DS_DPI` 150), gambar lain dibatasi `IMG_DPI` 140,
font apa adanya dari Chrome (tanpa subset_fonts PyMuPDF, yang membuang tabel cmap/post sehingga Adobe menolak font), `garbage=4`. Default sejak 30-11-2026: setelah itu setiap halaman dirender ulang jadi satu JPEG 150 dpi (`flatten_pages`) supaya Adobe tidak rewel; `--teks` = berhenti di versi teks ringan. `py build.py projects/<id> --full` = datasheet vektor dan gambar apa adanya (untuk percetakan).
