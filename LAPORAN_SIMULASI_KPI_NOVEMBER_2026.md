# DOKUMEN PRESENTASI EKSEKUTIF MANAJEMEN
## SIMULASI PERHITUNGAN KPI TOTAL DEPARTEMEN & INDIVIDU
### PT SOLO MURNI — PREPRESS DEPARTMENT
**Periode Evaluasi Penuh:** 01 November 2026 – 30 November 2026 (30 Hari Kalender = **25 Hari Kerja Efektif** + 5 Hari Minggu `OFF`)  
**Sistem Engine:** PRISM (Production & Resource Integrated Scheduling Management) — Engine Branch `versi-12`  
**Ditujukan Kepada:**
1. **Plant Manager:** Yoh. Sriyana
2. **HRBP Production & Warehouse:** Sugeng Kurniawan Djati
3. **Manager Prepress:** Yohanes Agung Jaka P.

---

## DAFTAR ISI
1. [Bagian 1: Audit Kelengkapan Data & Kalender Periode 01–30 November 2026](#bagian-1-audit-kelengkapan-data--kalender-periode-0130-november-2026)
2. [Bagian 2: Ringkasan Eksekutif (Executive Summary — November 2026)](#bagian-2-ringkasan-eksekutif-executive-summary--november-2026)
3. [Bagian 3: Formula Baku PRISM, Peran Jabatan & Cascading Accountability](#bagian-3-formula-baku-prism-peran-jabatan--cascading-accountability)
4. [Bagian 4: Simulasi Perhitungan Langkah-demi-Langkah (5 Contoh Lintas Peran)](#bagian-4-simulasi-perhitungan-langkah-demi-langkah-5-contoh-lintas-peran)
5. [Bagian 5: Rekapitulasi Lengkap KPI 25 Personil Aktif (01–30 November 2026)](#bagian-5-rekapitulasi-lengkap-kpi-25-personil-aktif-0130-november-2026)
6. [Bagian 6: Rencana Tindak Lanjut & Rekomendasi Manajemen (Action Plan)](#bagian-6-rencana-tindak-lanjut--rekomendasi-manajemen-action-plan)
7. [Lembar Pengesahan Resmi](#lembar-pengesahan-resmi)

---

## Bagian 1: Audit Kelengkapan Data & Kalender Periode 01–30 November 2026

### 1.1 Verifikasi Kalender Kerja Efektif November 2026
* **Rentang Evaluasi:** `2026-11-01` s/d `2026-11-30` (**30 Hari Kalender Penuh**).
* **Hari Minggu (`OFF` Kalender Resmi):** 5 Hari (`1, 8, 15, 22, dan 29 November 2026`).
* **Hari Kerja Efektif (Senin–Sabtu):** **25 Hari Kerja Efektif** yang terbaca penuh pada sistem presensi PRISM.
* **Kepadatan Kehadiran Personil:** Seluruh **25 personil aktif** memiliki log presensi lengkap 30 hari kalender (hari hadir kerja aktual berkisar antara **21 hingga 25 hari**, tidak ada personil berstatus 0 hari hadir).

### 1.2 Audit Pengambilan Data Supabase (`fetchAllRows` Pagination Check)
Fungsi penarikan data `fetchAllRows(tableName)` pada [`src/services/supabase.js`](file:///D:/03.%20PRISM/ANTIGRAVITY/prism-ac-versi-6/src/services/supabase.js#L11-L46) yang dipanggil oleh [`src/hooks/useProductionData.js`](file:///D:/03.%20PRISM/ANTIGRAVITY/prism-ac-versi-6/src/hooks/useProductionData.js#L144-L178) menggunakan perulangan pagination `.range(from, from + 999)` (`step = 1000` per batch) hingga seluruh baris tabel selesai ditarik tanpa pernah terpotong batas default 1.000 baris Supabase.

Berikut hasil audit jumlah baris aktual pada database dan jumlah baris terfilter untuk periode **`2026-11-01` s/d `2026-11-30`**:

| Tabel Supabase | Total Baris di Database | Baris Periode Nov 2026 | Output Baik (`qty_good`) | Defect Internal (`qty_defect`) | Replace Eksternal (`qty_replace`) | Status Verifikasi |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`rec_personil`** | 27 | **25 Aktif** *(2 Inactive)* | - | - | - | 100% Terbaca Utuh |
| **`rec_absensi`** | 3.036 | **750** *(25 × 30 hari)* | - | - | - | 100% Terbaca Utuh |
| **`rec_ctcp`** | 36.673 | **2.536** | 8.229 Pcs | 4 Pcs | 1.558 Pcs | 100% Terbaca Utuh |
| **`rec_ctp`** | 602 | **46** | 129 Pcs | 1 Pcs | 53 Pcs | 100% Terbaca Utuh |
| **`rec_screen`** | 3.563 | **130** | 111 Pcs | 1 Pcs | 26 Pcs | 100% Terbaca Utuh |
| **`rec_flexo`** | 4.794 | **194** | 720 Pcs | 0 Pcs | 0 Pcs | 100% Terbaca Utuh |
| **`rec_etching`** | 5.877 | **374** | 734 Pcs | 8 Pcs | 0 Pcs | 100% Terbaca Utuh |
| **Total Produksi 5 Lini** | **51.509** | **3.280 Transaksi** | **9.923 Pcs** | **14 Pcs** | **1.637 Pcs** | **0 Baris Unmatched** |

> [!NOTE]
> **Audit Master Personil (`rec_personil`):**
> Dari 27 personil di master database, sistem PRISM secara otomatis mengeksklusi 2 personil berstatus `inactive` (`DWI ISWAHYUDI` dan `STEVEN VILAN ARDATIO MALMICHAEL`) dan mengevaluasi **25 personil aktif** (termasuk penambahan PO aktif `AKBAR DWI PRASETYAWAN` di lini Flexo & Etching, serta penetapan `AGUS WIBOWO` pada peran `SUPERVISOR` dan `CRISSANIA DHIKA` pada peran `KOORDINATOR`). Seluruh nama operator dan helper pada 3.280 transaksi produksi serta 750 catatan absensi cocok **100%** dengan master personil (`0` data yatim/*unmatched*).

---

## Bagian 2: Ringkasan Eksekutif (Executive Summary — November 2026)

### 2.1 KPI Agregat Departemen Prepress
Seluruh 25 personil berstatus `active` memiliki hari hadir kerja aktif pada bulan November 2026, sehingga metrik keseluruhan personil aktif dan metrik personil yang hadir kerja bernilai identik:

| Indikator Kinerja Departemen | Realisasi Keseluruhan (25 Personil) | Realisasi Aktif Bertugas (25 Personil) | Target Standar PRISM | Status Pencapaian |
| :--- | :---: | :---: | :---: | :---: |
| **Rata-rata Skor Final KPI Departemen** | **93,57 / 100,00** *(UI: **93,6**)* | **93,57 / 100,00** *(UI: **93,6**)* | $\ge 90,00$ | **Grade B (Baik — Melampaui Target)** |
| **Rata-rata Skor Disiplin (Bobot 40%)** | **91,40 / 100,00** *(UI: **91,4**)* | **91,40 / 100,00** *(UI: **91,4**)* | $\ge 90,00$ | **Memenuhi Standar Disiplin** |
| **Rata-rata Skor Kualitas (Bobot 60%)** | **95,02 / 100,00** *(UI: **95,0**)* | **95,02 / 100,00** *(UI: **95,0**)* | $\ge 95,00$ | **Istimewa (Excellence)** |
| **Total Output Fisik Unik (5 Lini)** | **9.937 Pcs** *(9.923 Good + 14 Defect)* | **9.937 Pcs** | Sesuai Order | Kapasitas Produksi Terpenuhi |
| **Internal Defect Rate (Loss Prepress)** | **0,14%** *(14 / 9.937 Pcs)* | **0,14%** | $\le 0,50\%$ | **Lolos Toleransi Mutu** |
| **Total Replace Eksternal (`qty_replace`)** | **1.637 Pcs** | **1.637 Pcs** | - | Dipisahkan dari Kesalahan OP/PO |

*(Catatan: Pada tabel UI perorangan PRISM, total atribut output per personil berjumlah 19.599 Pcs Good dan 26 Pcs Defect karena pada pekerjaan berpasangan OP + PO, masing-masing anggota tim mendapatkan kredit output yang dikerjakan bersama.)*

### 2.2 Distribusi Predikat / Grade Karyawan (25 Personil Aktif)

```
Distribusi Predikat KPI November 2026 (Total 25 Personil Aktif):
========================================================================================
[Grade A - Istimewa]     (95,00 – 100,00) : ############### 15 Orang (60,00%)
[Grade B - Baik]         (90,00 –  94,99) : ###              3 Orang (12,00%)
[Grade C - Cukup]        (85,00 –  89,99) : ####             4 Orang (16,00%)
[Grade D - Kurang]       (80,00 –  84,99) : ##               2 Orang ( 8,00%)
[Grade E - Sangat Kurang](     <   80,00) : #                1 Orang ( 4,00%)
========================================================================================
Total Personil Memenuhi Target (Grade A & B) : 18 dari 25 Orang (72,00%)
```

### 2.3 Distribusi Komposisi Personil per Hierarki & Lini
* **Struktural & Kepemimpinan (3 Orang):** 1 Manager Divisi (`YOHANES AGUNG JAKA P`), 1 Supervisor Prepress (`AGUS WIBOWO`), 1 Koordinator Lini (`CRISSANIA DHIKA`).
* **Administrasi & Support Non-Mesin (4 Orang):** 2 Admin Prepress (`WIWIK SRI W`, `YUDHI YAN P`), 2 Operator Plate WIP (`FAJAR JUNIANTO`, `SUTARWO`).
* **Lini Produksi Fisik (18 Orang):** 12 Operator Mesin (`OP`) + 6 Helper Produksi (`PO`) yang tersebar pada CTCP Offset (6), CTP Thermal (3), Flexo & Etching (6), dan Screen Printing (3).

### 2.4 Sorotan Utama (Key Highlights)
> [!TIP]
> **Peningkatan Signifikan Kedisiplinan & Stabilitas Tim (Rata-rata KPI Naik ke 93,57):**
> Seluruh 25 personil aktif bekerja penuh sepanjang periode November 2026. Rata-rata skor disiplin meningkat dari `85,83` (Okt) menjadi **`91,40`**, mendorong rata-rata KPI departemen mencapai **`93,57`** (60% personil meraih **Grade A** dan **6 personil meraih Skor Sempurna 100,00**: `Wiwik Sri W`, `Mellenio Tri Novanto`, `Feri Apriyanto`, `Widodo`, `M. Faisal F`, `Rofik Setiawan`, dan `Akbar Dwi Prasetyawan` — total 7 orang dengan skor 100,0).

> [!WARNING]
> **Temuan Operasional & Catatan Perhatian Manajemen:**
> 1. **Lonjakan Defect Lini Etching (16 Nov 2026):** Terjadi 1 insiden cacat internal sejumlah **8 pcs** pada pekerjaan *EMBZ DOS PIE SUSU LEMBANG* (OP `GALIH SARWOKO`, PO `ANDRIYANTO`). Akibatnya, skor kualitas Galih Sarwoko turun tajam ke `70,8` (KPI **`82,5` / Grade D**) sekaligus menarik rata-rata kualitas lini (`avgKualitasLini`) dari `~97,3` turun ke **`95,74`**.
> 2. **Akumulasi Izin Resmi & Cuti pada Operator Screen (`UUNG DWI PRADIPTA`):** Mencatat mutu fisik sempurna `100,0`, namun mengambil 3x `CUTI` (-30) dan 1x `IZRS` (-25), total penalti **-55 poin** sehingga skor disiplin turun ke `45,0` dan total KPI menjadi **`78,0` (Grade E)**.
> 3. **Dampak Cascading Accountability pada Pimpinan:** Turunnya `avgKualitasLini` ke `95,74` akibat 14 defect internal di lantai produksi serta keterlambatan Supervisor (`3x HDTL` = `-15` pts) dan Jam Kurang Manager (`1x JKKR` = `-5` pts) berdampak langsung pada skor KPI pimpinan (`Koordinator 97,4`, `Supervisor 91,9`, `Manager 95,0`).

---

## Bagian 3: Formula Baku PRISM, Peran Jabatan & Cascading Accountability

Seluruh kalkulasi pada [`TeamKpiView.jsx`](file:///D:/03.%20PRISM/ANTIGRAVITY/prism-ac-versi-6/src/components/views/TeamKpiView.jsx#L45-L804) dan [`KpiPrintDocument.jsx`](file:///D:/03.%20PRISM/ANTIGRAVITY/prism-ac-versi-6/src/components/views/KpiPrintDocument.jsx#L206-L390) mengikuti alur matematis berjenjang 5 tahap (*5-Pass Cascading Engine*):

```mermaid
flowchart TD
    A["rec_absensi (750 Baris Nov 2026)"] --> B["Hitung Hari Hadir & Penalti Presensi"]
    B --> C["Skor Disiplin (Bobot 40%)"]
    
    D["Transaksi 5 Lini (3.280 Baris Nov 2026)"] --> E["Pisahkan qty_defect Internal vs qty_replace Eksternal"]
    E --> F["Base Yield - Penalti Defect (OP -3.5/-5.0 | PO -1.5)"]
    F --> G["Kualitas Individu Level 2 (18 Personil OP/PO)"]
    
    G --> H["Pass 2: Avg Kualitas Lini = 95,74"]
    H --> I["Pass 3: Koordinator (Level 3) -> 60% Avg Kualitas Lini + 40% Disiplin"]
    I --> J["Pass 4: Supervisor (Level 4) -> 60% (Lini + KPI Kord)/2 + 40% Disiplin"]
    J --> K["Pass 5: Manager (Level 5) -> 60% (Lini + Kord + SPV)/3 + 40% Disiplin"]
    
    C --> L["Pass 3: Admin & Plate WIP (Level 1) -> 100% Disiplin & Kepatuhan SOP"]
    C --> M["Pass 3: OP & PO (Level 2) -> 60% Kualitas + 40% Disiplin"]
    
    L --> N["SKOR AKHIR KPI & PREDIKAT (Grade A s/d E)"]
    M --> N
    I --> N
    J --> N
    K --> N
```

### 3.1 Formula Utama Individu
$$\text{Total KPI} = (\text{Skor Disiplin} \times 40\%) + (\text{Skor Kualitas \& Produktivitas} \times 60\%)$$
*(Khusus Level 1 Non-Output Mesin — Admin & Plate WIP — nilai pilar kualitas/kepatuhan ditetapkan setara dengan Skor Disiplin sehingga Total KPI mencerminkan 100% kepatuhan presensi, SOP, dan administrasi jika hari hadir $> 0$).*

### 3.2 Komponen Disiplin & Kehadiran (Bobot 40%)
* **Basis Awal:** `100,00` Poin.
* **Definisi Hari Hadir Fisik:**
  $$\text{Hari Hadir} = \text{HDOK} + \text{HDTL} + \text{JKKR} + \text{IZSK} + \text{IZRS} + \text{ALPA} + \text{LMBR}$$
* **Matriks Penalti Presensi Baku PRISM:**
  | Kode Status | Keterangan Status Kehadiran | Penalti Poin | Status Hari Hadir |
  | :---: | :--- | :---: | :---: |
  | **`HDOK`** | Hadir Tepat Waktu | **0** | Dihitung Hadir |
  | **`OFF`** | Hari Libur Mingguan / Tanggal Merah | **0** | Tidak Dihitung Hadir |
  | **`LMBR`** | Lembur Kerja Resmi | **0** | Dihitung Hadir |
  | **`HDTL`** | Hadir Terlambat ($> 3$ menit) | **-5** | Dihitung Hadir |
  | **`JKKR`** | Jam Kerja Kurang / Pulang Cepat / Telat $> 1$ jam | **-5** | Dihitung Hadir |
  | **`IZSK`** | Izin Sakit (dengan Surat Dokter) | **-5** | Dihitung Hadir |
  | **`CUTI`** | Cuti Tahunan / Cuti Resmi | **-10** | Tidak Dihitung Hadir |
  | **`IZRS`** | Izin Resmi / Dispensasi | **-25** | Dihitung Hadir |
  | **`ALPA`** | Mangkir / Tanpa Keterangan | **-75** | Dihitung Hadir |
* **Rumus Skor Disiplin:**
  $$\text{Skor Disiplin} = \begin{cases} 0,00, & \text{jika Hari Hadir} = 0 \\ \max\Big(0,\; 100 - \sum \text{Penalti Presensi}\Big), & \text{jika Hari Hadir} > 0 \end{cases}$$

### 3.3 Komponen Kualitas & Produktivitas per Peran (Bobot 60%) & Pemisahan Faktor Eksternal

#### A. Pemisahan Internal Defect (`qty_defect`) vs Faktor Eksternal (`qty_replace`)
Pada periode November 2026 terdapat **1.637 Pcs** plat ganti (`qty_replace`), yang mayoritas dipicu faktor eksternal Prepress:
* **Keausan Plat di Pressroom (`AUS`):** `AUS < 50 RIBU` (772 pcs), `AUS 50 - 100 RIBU` (309 pcs), `AUS > 100 RIBU` (23 pcs) $\rightarrow$ **1.104 pcs** atau **67,4%** dari total replace.
* **Faktor Eksternal Lainnya:** Permintaan revisi file/desain/PPIC, perbedaan bahan kertas, pindah mesin cetak, atau kerusakan plat saat pemasangan di pressroom (`BLARUT`, `PLATE BEKAS RUSAK`, `REVISI FILE`, `BEDA BAHAN`, dll.).
* **Aturan Objektivitas PRISM:** `qty_replace` **TIDAK** mengurangi skor kualitas operator/PO Prepress. Operator hanya bertanggung jawab atas **14 Pcs `qty_defect`** (internal loss seperti *blarut*, *klem lepas*, *plate nyangkut*, *plate cacat*, dan *defect etching*).

#### B. Perhitungan Mutu per Tingkat Jabatan (*Role-Based & Cascading Accountability*)
1. **Operator Mesin (`OP`) & `PO Helper` (Level 2 — Produksi Langsung):**
   $$\text{Total Output} = \text{qty\_good} + \text{qty\_defect}$$
   $$\text{Base Yield (\%)} = \left(\frac{\text{qty\_good}}{\text{Total Output}}\right) \times 100\%$$
   * **Aturan Penalti Defect Internal:**
     - **OP Mandiri** (bekerja tanpa `PO`): **$-5,0$ poin** per lembar defect.
     - **Transaksi Berpasangan (`OP` + `PO` pada baris pekerjaan yang sama):**
       - Operator Utama (`OP Shared`): **$-3,5$ poin** per lembar defect (tanggung jawab parameter mesin & eksposur).
       - Helper Produksi (`PO Shared`): **$-1,5$ poin** per lembar defect (tanggung jawab *handling* & persiapan material).
   * **Skor Kualitas Individu (Level 2):**
     $$\text{Skor Kualitas}_{\text{OP/PO}} = \max\Big(0,\; \min\big(100,\; \text{Base Yield (\%)} - \text{Penalti Defect}\big)\Big)$$

2. **Operator Non-Mesin (`Plate WIP`) & `Admin Prepress` (Level 1 — Support Non-Output Mesin):**
   * Diukur dari kelancaran stok/penyiapan plate WIP, ketepatan input administrasi JOP, serta kepatuhan SOP & jam kerja.
   * Dalam engine PRISM, karena tidak ada output cacat mesin fisik (`N/A`), pilar mutu dipetakan 100% mengikuti **Skor Disiplin**:
     $$\text{Skor Kualitas}_{\text{Level 1}} = \text{Skor Disiplin}, \qquad \text{Total KPI}_{\text{Level 1}} = \begin{cases} \text{Skor Disiplin}, & \text{Hari Hadir} > 0 \\ 0,00, & \text{Hari Hadir} = 0 \end{cases}$$

3. **Koordinator Lini, Supervisor & Manager Prepress (Level 3, 4, 5 — *Cascading Accountability*):**
   Untuk memastikan pimpinan ikut bertanggung jawab penuh atas kualitas kerja tim yang dipimpinnya, skor kualitas `60%` atasan diturunkan secara berjenjang (*cascading*) dari bawah ke atas:
   * **Level 3 — Koordinator Lini (`CRISSANIA DHIKA`):**
     $$\text{Skor Kualitas}_{\text{Kord}} = \text{Avg Kualitas Lini (Level 2)} = \frac{\sum_{i=1}^{18} \text{Skor Kualitas}_i}{18} = \frac{1.723,30}{18} = \mathbf{95,74} \text{ (UI: } \mathbf{95,7}\text{)}$$
   * **Level 4 — Supervisor Prepress (`AGUS WIBOWO`):**
     $$\text{Skor Kualitas}_{\text{SPV}} = \frac{\text{Avg Kualitas Lini} + \text{Avg KPI Koordinator Aktif}}{2} = \frac{95,7389 + 97,40}{2} = \mathbf{96,57} \text{ (UI: } \mathbf{96,6}\text{)}$$
   * **Level 5 — Manager Prepress (`YOHANES AGUNG JAKA P.`):**
     $$\text{Skor Kualitas}_{\text{Manager}} = \frac{\text{Avg Kualitas Lini} + \text{Avg KPI Koordinator Aktif} + \text{Avg KPI Supervisor Aktif}}{3} = \frac{95,7389 + 97,40 + 91,90}{3} = \mathbf{95,01} \text{ (UI: } \mathbf{95,0}\text{)}$$
   * **Makna Manajerial:** Apabila mutu operator lini turun (misal insiden defect Etching atau CTCP) atau kedisiplinan koordinator/supervisor terganggu, skor `60%` kualitas Manager akan ikut tertekan. Sebaliknya, keberhasilan membina tim menuju *zero defect* secara langsung mengangkat KPI pimpinan.

### 3.4 Skala Konversi Predikat / Grade Resmi PRISM
| Rentang Skor Akhir | Predikat / Grade | Kategori Kinerja | Implikasi Manajerial |
| :---: | :---: | :---: | :--- |
| **95,00 – 100,00** | **Grade A** | **Istimewa** | Performa puncak, prioritas apresiasi & insentif |
| **90,00 – 94,99** | **Grade B** | **Baik** | Memenuhi standar ekspektasi perusahaan |
| **85,00 – 89,99** | **Grade C** | **Cukup** | Evaluasi & pendampingan pimpinan lini |
| **80,00 – 84,99** | **Grade D** | **Kurang** | Pembinaan intensif & evaluasi teknis/disiplin |
| **< 80,00** | **Grade E** | **Sangat Kurang** | Konseling khusus HRBP & peringatan resmi |

---

## Bagian 4: Simulasi Perhitungan Langkah-demi-Langkah (5 Contoh Lintas Peran)

### Simulasi 1 — Level Manager Prepress (Cascading Tertinggi — Level 5)
* **Personil:** `YOHANES AGUNG JAKA P.` (`NIK 102200207` | Jabatan: `MANAGER`)
* **Data Aktual Presensi (30 Hari):** `24 HDOK`, `1 JKKR` (tgl `07 Nov 2026`), `5 OFF` $\rightarrow$ **Hadir = 25 Hari**.
* **Langkah 1 — Skor Disiplin (40%):**
  $$\text{Penalti} = 1 \times \text{JKKR}(-5) = -5\text{ poin} \implies \text{Skor Disiplin} = 100 - 5 = \mathbf{95,0}$$
* **Langkah 2 — Skor Kualitas Konsolidasian (60%):**
  $$\text{Skor Kualitas} = \frac{\text{Avg Kualitas Lini}(95,7389) + \text{Avg KPI Kord}(97,40) + \text{Avg KPI SPV}(91,90)}{3} = \mathbf{95,0130} \text{ (UI: } \mathbf{95,0}\text{)}$$
* **Langkah 3 — Skor Final KPI:**
  $$\text{Total KPI} = (95,0 \times 40\%) + (95,0130 \times 60\%) = 38,00 + 57,0078 = \mathbf{95,01} \rightarrow \text{UI: }\mathbf{95,0} \quad \mathbf{[Grade\ A\ -\ Istimewa]}$$

---

### Simulasi 2 — Level Koordinator & Supervisor (Cascading Level 3 & Level 4)
* **2A. Koordinator Lini (Level 3):** `CRISSANIA DHIKA` (`NIK HS` | Jabatan: `KOORDINATOR` — `STAFF`)
  - **Presensi:** `21 HDOK`, `9 OFF` (`1–5 Nov` dan 4 hari Minggu lainnya) $\rightarrow$ **Hadir = 21 Hari**, Penalti = `0`.
  - **Skor Disiplin (40%):** $100 - 0 = \mathbf{100,0}$.
  - **Skor Kualitas (60%):** Diturunkan langsung dari `Avg Kualitas Lini` = $\mathbf{95,7389}$ (UI: **`95,7`**).
  - **Total KPI:** $(100,0 \times 40\%) + (95,7389 \times 60\%) = 40,00 + 57,4433 = \mathbf{97,44} \rightarrow \text{UI: }\mathbf{97,4}$ (**Grade A — Istimewa**).
* **2B. Supervisor Prepress (Level 4):** `AGUS WIBOWO` (`NIK 101400005` | Jabatan: `SUPERVISOR`)
  - **Presensi:** `22 HDOK`, `3 HDTL` (`05, 27, 30 Nov`), `5 OFF` $\rightarrow$ **Hadir = 25 Hari**, Penalti = $3 \times 5 = \mathbf{15\text{ poin}}$.
  - **Skor Disiplin (40%):** $100 - 15 = \mathbf{85,0}$.
  - **Skor Kualitas (60%):** $\frac{95,7389 + 97,40}{2} = \mathbf{96,5694}$ (UI: **`96,6`**).
  - **Total KPI:** $(85,0 \times 40\%) + (96,5694 \times 60\%) = 34,00 + 57,9417 = \mathbf{91,94} \rightarrow \text{UI: }\mathbf{91,9}$ (**Grade B — Baik**).

---

### Simulasi 3 — Operator & PO Helper Lini Output Tinggi (CTCP Offset)
Membandingkan operator *zero defect* bervolume tertinggi vs pasangan `OP + PO` yang mengalami 3 defect internal shared:
* **3A. Operator Tanpa Defect:** `MELLENIO TRI NOVANTO` (`NIK 102200283` | `OP` CTCP)
  - **Presensi:** `25 HDOK`, `5 OFF` $\rightarrow$ Hadir 25 Hari, Disiplin = **`100,0`**.
  - **Produksi:** `qty_good = 3.188`, `qty_defect = 0`, `qty_replace = 551` (eksternal, tidak dipenalti).
  - **Kualitas (60%):** $\text{Base Yield} = \frac{3.188}{3.188} \times 100\% = 100,0\%$, Penalti = `0` $\rightarrow$ **`100,0`**.
  - **Total KPI:** $(100,0 \times 40\%) + (100,0 \times 60\%) = \mathbf{100,0}$ (**Grade A — Istimewa**).
* **3B. Operator Utama dengan 3 Defect Shared + 1 Cuti:** `DEVA SETYA NUGROHO` (`NIK 102200282` | `OP` CTCP)
  - **Presensi:** `24 HDOK`, `1 CUTI` (`12 Nov`), `5 OFF` $\rightarrow$ Hadir 24 Hari, Penalti Disiplin = `-10`, Disiplin = **`90,0`**.
  - **Produksi:** `qty_good = 2.374`, `qty_defect = 3` (tgl `03, 13, 16 Nov` bersama PO `Ahmad Syaefudin`), `qty_replace = 382`.
  - **Kualitas (60%):** $\text{Base Yield} = \frac{2.374}{2.374 + 3} \times 100\% = 99,8738\%$. Penalti OP Shared = $3 \times 3,5 = 10,5$.
    $$\text{Skor Kualitas} = 99,8738 - 10,5 = 89,3738 \rightarrow \text{UI: }\mathbf{89,4}$$
  - **Total KPI:** $(90,0 \times 40\%) + (89,4 \times 60\%) = 36,00 + 53,64 = \mathbf{89,64} \rightarrow \text{UI: }\mathbf{89,6}$ (**Grade C — Cukup**).
* **3C. PO Helper Pasangan Kerja:** `AHMAD SYAEFUDIN` (`NIK 102000033` | `PO` CTCP)
  - **Presensi:** `25 HDOK`, `5 OFF` $\rightarrow$ Disiplin = **`100,0`**.
  - **Produksi:** `qty_good = 2.567`, `qty_defect = 3` (shared), `qty_replace = 419`.
  - **Kualitas (60%):** $\text{Base Yield} = \frac{2.567}{2.570} \times 100\% = 99,8833\%$. Penalti PO Shared = $3 \times 1,5 = 4,5$.
    $$\text{Skor Kualitas} = 99,8833 - 4,5 = 95,3833 \rightarrow \text{UI: }\mathbf{95,4}$$
  - **Total KPI:** $(100,0 \times 40\%) + (95,4 \times 60\%) = 40,00 + 57,24 = \mathbf{97,24} \rightarrow \text{UI: }\mathbf{97,2}$ (**Grade A — Istimewa**).

---

### Simulasi 4 — Operator dengan Catatan Defect Internal vs Penalti Disiplin
* **4A. Catatan Defect Internal Lini Etching:** `GALIH SARWOKO` (`NIK 102400437` | `OP` Flexo & Etching)
  - **Presensi:** `25 HDOK`, `5 OFF` $\rightarrow$ Hadir 25 Hari, Disiplin = **`100,0`**.
  - **Produksi:** `qty_good = 659`, `qty_defect = 8` (insiden tgl `16 Nov 2026` *EMBZ DOS PIE SUSU LEMBANG*, shared bersama PO `Andriyanto`), `qty_replace = 0`.
  - **Kualitas (60%):** $\text{Base Yield} = \frac{659}{659 + 8} \times 100\% = 98,8006\%$. Penalti OP Shared = $8 \times 3,5 = 28,0$.
    $$\text{Skor Kualitas} = 98,8006 - 28,0 = 70,8006 \rightarrow \text{UI: }\mathbf{70,8}$$
  - **Total KPI:** $(100,0 \times 40\%) + (70,8 \times 60\%) = 40,00 + 42,48 = \mathbf{82,48} \rightarrow \text{UI: }\mathbf{82,5}$ (**Grade D — Kurang**).
* **4B. Catatan Penalti Disiplin Lini Screen:** `UUNG DWI PRADIPTA` (`NIK 102500912` | `OP` Screen)
  - **Produksi:** `qty_good = 41`, `qty_defect = 0`, `qty_replace = 16` $\rightarrow$ Kualitas = **`100,0`**.
  - **Presensi:** `21 HDOK`, `3 CUTI` (`14, 16, 30 Nov` @`-10` = `-30`), `1 IZRS` (`17 Nov` = `-25`), `5 OFF` $\rightarrow$ Hadir = **22 Hari**, Penalti = **-55 poin**.
  - **Skor Disiplin (40%):** $100 - 55 = \mathbf{45,0}$.
  - **Total KPI:** $(45,0 \times 40\%) + (100,0 \times 60\%) = 18,00 + 60,00 = \mathbf{78,0}$ (**Grade E — Sangat Kurang**).

---

### Simulasi 5 — Level Administrasi (`WIWIK SRI W.` vs `YUDHI YAN P.`)
| Parameter Evaluasi | WIWIK SRI W. (`NIK 101100050`) | YUDHI YAN P. (`NIK 101900141`) |
| :--- | :---: | :---: |
| **Jabatan / Level Hierarki** | Admin Prepress (Level 1) | Admin Prepress (Level 1) |
| **Log Presensi (30 Hari)** | `25 HDOK`, `5 OFF` | `24 HDOK`, `1 JKKR` (`09 Nov`), `5 OFF` |
| **Total Hari Hadir** | **25 Hari** | **25 Hari** |
| **Penalti Presensi** | `0 Poin` | $1 \times \text{JKKR}(-5) = \mathbf{-5\text{ Poin}}$ |
| **Skor Disiplin (40%)** | $100 - 0 = \mathbf{100,0}$ | $100 - 5 = \mathbf{95,0}$ |
| **Kualitas / Kepatuhan SOP (Level 1)** | $\mathbf{100,0}$ *(setara Disiplin)* | $\mathbf{95,0}$ *(setara Disiplin)* |
| **Total Final KPI** | **100,0** | **95,0** |
| **Predikat / Grade** | **Grade A (Istimewa)** | **Grade A (Istimewa)** |

---

## Bagian 5: Rekapitulasi Lengkap KPI 25 Personil Aktif (01–30 November 2026)

Tabel berikut menyajikan hasil perhitungan **25 personil aktif** Prepress periode `01–30 November 2026` yang **100% sinkron** dengan tampilan aplikasi PRISM (`TeamKpiView.jsx` dan `KpiPrintDocument.jsx`), diurutkan sesuai susunan master karyawan aktif:

| No | NIK | Nama Karyawan | Divisi & Lini | Jabatan | Hadir | Disiplin (40%) | Output (Pcs) | Kualitas (60%) | Penalti | Total KPI | Predikat / Grade |
| :-: | :---: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :---: |
| 1 | `102200207` | **YOHANES AGUNG JAKA P** | PREPRESS | MANAGER | 25 | 95,0 | - | 95,0 | -5 | **95,0** | **Grade A (Istimewa)** |
| 2 | `101400005` | **AGUS WIBOWO** | PREPRESS | SUPERVISOR | 25 | 85,0 | - | 96,6 | -15 | **91,9** | **Grade B (Baik)** |
| 3 | `HS` | **CRISSANIA DHIKA** | PREPRESS (STAFF) | KOORDINATOR | 21 | 100,0 | - | 95,7 | 0 | **97,4** | **Grade A (Istimewa)** |
| 4 | `101100050` | **WIWIK SRI W** | PREPRESS | ADMIN | 25 | 100,0 | - | 100,0 | 0 | **100,0** | **Grade A (Istimewa)** |
| 5 | `101900141` | **YUDHI YAN P** | PREPRESS | ADMIN | 25 | 95,0 | - | 95,0 | -5 | **95,0** | **Grade A (Istimewa)** |
| 6 | `100500009` | **FAJAR JUNIANTO** | PREPRESS (PLATE WIP) | OP | 23 | 80,0 | - | 80,0 | -20 | **80,0** | **Grade D (Kurang)** |
| 7 | `101400007` | **SUTARWO** | PREPRESS (PLATE WIP) | OP | 24 | 90,0 | - | 90,0 | -10 | **90,0** | **Grade B (Baik)** |
| 8 | `102200283` | **MELLENIO TRI NOVANTO** | PREPRESS (CTCP) | OP | 25 | 100,0 | 3.188 | 100,0 | 0 | **100,0** | **Grade A (Istimewa)** |
| 9 | `102600047` | **BAGAS ALDI SAPUTRA** | PREPRESS (CTCP) | PO | 25 | 95,0 | 3.096 | 100,0 | -5 | **98,0** | **Grade A (Istimewa)** |
| 10 | `102500421` | **ROSYID RIDHO NURWANTO** | PREPRESS (CTCP) | OP | 25 | 100,0 | 2.659 | 96,5 | -3,5 | **97,9** | **Grade A (Istimewa)** |
| 11 | `102200133` | **MUCHLISIN LAHUDDIN** | PREPRESS (CTCP) | PO | 25 | 75,0 | 2.497 | 98,5 | -26,5 | **89,1** | **Grade C (Cukup)** |
| 12 | `102000033` | **AHMAD SYAEFUDIN** | PREPRESS (CTCP) | PO | 25 | 100,0 | 2.567 | 95,4 | -4,5 | **97,2** | **Grade A (Istimewa)** |
| 13 | `102200282` | **DEVA SETYA NUGROHO** | PREPRESS (CTCP) | OP | 24 | 90,0 | 2.374 | 89,4 | -20,5 | **89,6** | **Grade C (Cukup)** |
| 14 | `102500337` | **KHOIRUL UMAM** | PREPRESS (CTP) | OP | 24 | 90,0 | 49 | 100,0 | -10 | **96,0** | **Grade A (Istimewa)** |
| 15 | `102400199` | **GALIH CAHYO WOJO S.** | PREPRESS (CTP) | OP | 23 | 80,0 | 83 | 93,8 | -25 | **88,3** | **Grade C (Cukup)** |
| 16 | `102600062` | **ROFIK SETIAWAN** | PREPRESS (CTP) | OP | 25 | 100,0 | 56 | 100,0 | 0 | **100,0** | **Grade A (Istimewa)** |
| 17 | `109300045` | **WIDODO** | PREPRESS (FLEXO & ETCHING) | OP | 25 | 100,0 | 408 | 100,0 | 0 | **100,0** | **Grade A (Istimewa)** |
| 18 | `102400437` | **GALIH SARWOKO** | PREPRESS (FLEXO & ETCHING) | OP | 25 | 100,0 | 659 | 70,8 | -28 | **82,5** | **Grade D (Kurang)** |
| 19 | `102400438` | **ANDRIYANTO** | PREPRESS (FLEXO & ETCHING) | PO | 25 | 100,0 | 648 | 86,8 | -12 | **92,1** | **Grade B (Baik)** |
| 20 | `102300271` | **NUR ROCHMAN** | PREPRESS (FLEXO & ETCHING) | OP | 24 | 90,0 | 392 | 100,0 | -10 | **96,0** | **Grade A (Istimewa)** |
| 21 | `102400096` | **M. FAISAL F** | PREPRESS (FLEXO & ETCHING) | PO | 25 | 100,0 | 403 | 100,0 | 0 | **100,0** | **Grade A (Istimewa)** |
| 22 | `HS` | **AKBAR DWI PRASETYAWAN** | PREPRESS (FLEXO & ETCHING) | PO | 25 | 100,0 | 408 | 100,0 | 0 | **100,0** | **Grade A (Istimewa)** |
| 23 | `102400577` | **FERI APRIYANTO** | PREPRESS (SCREEEN) | OP | 25 | 100,0 | 37 | 100,0 | 0 | **100,0** | **Grade A (Istimewa)** |
| 24 | `102500912` | **UUNG DWI PRADIPTA** | PREPRESS (SCREEN) | OP | 22 | 45,0 | 41 | 100,0 | -55 | **78,0** | **Grade E (Sangat Kurang)** |
| 25 | `102400439` | **LUHUR ANUGRAH P** | PREPRESS (SCREEN) | OP | 23 | 75,0 | 34 | 92,1 | -30 | **85,3** | **Grade C (Cukup)** |

*(Catatan: Kolom `Output (Pcs)` menampilkan `qty_good` yang ditangani masing-masing personil produksi. Kolom `Penalti` merupakan total gabungan penalti presensi dan penalti defect internal sesuai ekspor resmi PDF PRISM.)*

---

## Bagian 6: Rencana Tindak Lanjut & Rekomendasi Manajemen (Action Plan)

Matriks tindak lanjut operasional dan pembinaan SDM untuk periode berikutnya:

### 6.1 Matriks Tindak Lanjut Personil Grade C, D, dan E

| NIK | Nama Karyawan | Jabatan & Lini | Skor & Grade | Akar Penyebab (Root Cause) | Rencana Tindakan Korektif | Target | PIC |
| :---: | :--- | :--- | :---: | :--- | :--- | :---: | :---: |
| `102500912` | **Uung Dwi Pradipta** | OP Screen | **78,0 (Grade E)** | Kualitas teknis `100,0`, namun terpotong 3x `CUTI` (-30) dan 1x `IZRS` (-25) = penalti `-55` poin. | Konseling 1-on-1 bersama HRBP & Manager terkait perencanaan jadwal cuti dan pembatasan izin mendadak. | Minggu I Des 2026 | HRBP & Manager Prepress |
| `100500009` | **Fajar Junianto** | OP Plate WIP | **80,0 (Grade D)** | Mengambil 2x `CUTI` (12–13 Nov) sehingga disiplin turun ke `80,0` (Level 1). | Review perencanaan cuti bergilir antar personil Plate WIP (`Fajar` & `Sutarwo`) agar alur distribusi plate tetap terjaga. | Minggu I Des 2026 | Koordinator & HRBP |
| `102400437` | **Galih Sarwoko** | OP Flexo & Etching | **82,5 (Grade D)** | 1 kejadian defect massal `8 Pcs` pada pekerjaan Etching tgl 16 Nov (-28,0 pts kualitas). | Audit SOP proses etsa & *exposure* film Etching; terapkan *first-piece check* sebelum proses batch pelat emboss. | Minggu I Des 2026 | Supervisor & OP Etching |
| `102400439` | **Luhur Anugrah P** | OP Screen | **85,3 (Grade C)** | Kombinasi 2x `CUTI` (-20), 1x `IZSK` (-5), dan 1 defect screen tgl 24 Nov (-5,0 kualitas). | Pendampingan teknis *stretching/coating* screen serta pemantauan kesehatan kerja. | Minggu II Des 2026 | Koordinator / Supervisor |
| `102400199` | **Galih Cahyo Wojo S.** | OP CTP | **88,3 (Grade C)** | 2x `CUTI` (-20) dan 1 defect *plate cacat* tgl 05 Nov (-5,0 kualitas). | Pengecekan kondisi fisik pelat CTP sebelum *loading* ke mesin thermal. | Minggu II Des 2026 | Supervisor Prepress |
| `102200133` | **Muchlisin Lahuddin** | PO CTCP | **89,1 (Grade C)** | 1x `IZRS` tgl 21 Nov (-25) dan 1 defect *klem lepas* shared (-1,5). | Evaluasi ketelitian penguncian klem mesin expose bersama OP (`Rosyid`) dan disiplin kehadiran. | Minggu II Des 2026 | Supervisor Prepress |
| `102200282` | **Deva Setya Nugroho** | OP CTCP | **89,6 (Grade C)** | 3 defect CTCP (`blarut` 2x, `plate nyangkut` 1x) dengan penalti shared `-10,5` dan 1x `CUTI` (-10). | Kalibrasi gripper/penjepit plate CTCP & pemeriksaan kondisi cairan developer untuk mencegah cacat *blarut*. | Minggu I Des 2026 | Supervisor & Teknisi CTCP |

### 6.2 Pencegahan Defect Internal & Pengendalian Replace Eksternal
1. **Mitigasi Defect Etching & CTCP:** Fokus perbaikan teknis diarahkan pada dua sumber utama defect bulan November (`8 pcs` di Etching dan `4 pcs` di CTCP akibat *blarut*, *klem lepas*, dan *plate nyangkut*).
2. **Koordinasi Pressroom Terkait `AUS` (1.104 Pcs):** Dari `1.637` plat replace, `67,4%` terjadi karena pelat aus di mesin cetak offset (*AUS < 50 ribu* sebanyak 772 pcs dan *50–100 ribu* sebanyak 309 pcs). Disarankan koordinasi gabungan Prepress–Pressroom terkait standar tekanan rol cetak (*ink/dampening roller pressure*) dan rekomendasi *baking plate* untuk order beroplah besar.

### 6.3 Apresiasi Top Performer (Grade A)
Sebanyak **15 personil (60,00%)** meraih **Grade A (Istimewa)**, dengan **7 personil mencapai Skor Sempurna 100,0**:
* `Wiwik Sri W` (Admin), `Mellenio Tri Novanto` (OP CTCP), `Rofik Setiawan` (OP CTP), `Widodo` (OP Flexo & Etching), `M. Faisal F` (PO Flexo & Etching), `Akbar Dwi Prasetyawan` (PO Flexo & Etching), dan `Feri Apriyanto` (OP Screen).
* Performa 100% tepat waktu dan *zero defect* tersebut menjadi tolok ukur (*benchmark*) utama untuk skema apresiasi dan evaluasi kinerja akhir tahun 2026.

---

## Lembar Pengesahan Resmi

Dokumen simulasi, audit data, dan rekapitulasi KPI ini telah diverifikasi sesuai data transaksi aktual mesin dan catatan presensi PRISM periode **01 November 2026 – 30 November 2026 (25 Hari Kerja Efektif)**.

Dibuat & Ditetapkan di **Surakarta**, pada tanggal **04 Desember 2026**.

<br>

| Diajukan Oleh: | Mengetahui & Menyetujui: | Diverifikasi Oleh: |
| :---: | :---: | :---: |
| <br><br><br><br>**<u>YOHANES AGUNG JAKA P.</u>**<br>Manager Prepress Department<br>NIK: `102200207` | <br><br><br><br>**<u>YOH. SRIYANA</u>**<br>Plant Manager PT Solo Murni<br>&nbsp; | <br><br><br><br>**<u>SUGENG KURNIAWAN DJATI</u>**<br>HRBP Production & Warehouse<br>&nbsp; |

---
*Dokumen disusun berbasis logika resmi codebase PRISM branch `versi-12` (`TeamKpiView.jsx`, `KpiPrintDocument.jsx`, `kpiExport.js`, `supabase.js`).*
