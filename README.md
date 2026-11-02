
# AI Career Assistant CDA — Prototype

Prototype pengembangan AI Job Matching untuk sistem Career Development and Alumni (CDA) menggunakan Python dan Google Gemini API.

Proyek ini merupakan eksplorasi penerapan AI untuk memberikan rekomendasi pekerjaan berdasarkan kompetensi mahasiswa.

Pengujian menggunakan dua pendekatan:
1. Gemini Job Matching
2. Hybrid Job Matching

**Status:** Experimental Prototype — Not Production Ready.

## 1. Overview

### A. Gemini Job Matching

Pada pendekatan ini, Gemini API digunakan untuk:

- Menganalisis profil mahasiswa dan lowongan pekerjaan.
- Menghasilkan skor kecocokan pekerjaan.
- Memberikan alasan rekomendasi.
- Mengidentifikasi keterampilan yang cocok.
- Mengidentifikasi skill gap.

Program menggunakan profil mahasiswa fiktif dan membaca lowongan dari file `jobs.json`.

Pengujian awal dibatasi pada tiga lowongan pekerjaan untuk menghemat penggunaan Gemini API.

### B. Hybrid Job Matching

Pendekatan hybrid memisahkan proses perhitungan skor dan penjelasan AI.

**Python Backend:**
- Membaca dataset mahasiswa dan lowongan.
- Mencocokkan keterampilan mahasiswa dengan skill wajib pekerjaan.
- Menghitung skor berdasarkan aturan tetap.
- Menyusun ranking pekerjaan.
- Mengidentifikasi keterampilan yang sesuai dan skill gap.

**Gemini API:**
- Menjelaskan hasil perhitungan kecocokan.
- Memberikan alasan rekomendasi.
- Menjelaskan keterampilan yang perlu dikembangkan.

Pada pendekatan hybrid, skor dihitung oleh Python, bukan Gemini.

Rumus scoring awal:

`Skor (%) = (Jumlah skill wajib yang cocok / Total skill wajib) × 100`

Perhitungan ini hanya mengukur kecocokan skill wajib, bukan keseluruhan kelayakan kandidat.

## 2. Technologies

- Python
- Google Gemini API
- Google AI Studio
- Requests
- Pandas
- OpenPyXL
- JSON
- CSV
- Microsoft Excel

## 3. Project Structure

```text
AI-Career-Assistant-CDA/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── gemini_matching/
│   ├── cda_gemini_matching_vscode.py
│   ├── jobs.json
│   └── hasil_gemini_cda_vscode.csv
│
└── hybrid_matching/
    ├── hybrid_matching_cda.py
    ├── Dataset_AI_Career_Assistant_CDA (1).xlsx
    └── hasil_hybrid_cda_*.csv
```

File CSV merupakan hasil pengujian yang dibuat ketika program dijalankan. Nama file hasil Hybrid Matching menggunakan timestamp sehingga dapat berbeda setiap kali dijalankan.

## 4. Installation

### Step 1 — Clone Repository

```bash
git clone https://github.com/tiskawalida/AI-Career-Assistant-CDA.git
cd AI-Career-Assistant-CDA
```

Repository harus sudah dibuat dan pengguna harus memiliki izin akses jika repository bersifat private.

### Step 2 — Install Dependencies

Pastikan Python sudah terinstal.

```bash
python -m pip install -r requirements.txt
```

Isi `requirements.txt`:

```text
requests
pandas
openpyxl
```

### Step 3 — Prepare Gemini API Key

Buat API key melalui Google AI Studio:

https://aistudio.google.com/api-keys

Gunakan API key milik sendiri. Program akan meminta API key melalui terminal saat diperlukan.

Jangan memasukkan API key langsung ke source code atau mengunggahnya ke GitHub.

## 5. How to Run

Semua perintah berikut dijalankan melalui terminal VS Code.

### A. Gemini Job Matching

Dari folder utama proyek:

```bash
cd gemini_matching
python cda_gemini_matching_vscode.py
```

Masukkan Gemini API key saat diminta.

Program akan:
1. Membaca data lowongan dari `jobs.json`.
2. Mengirim profil mahasiswa fiktif dan informasi lowongan ke Gemini.
3. Menghasilkan skor kecocokan, alasan, skill cocok, dan skill gap.
4. Menyimpan hasil ke `hasil_gemini_cda_vscode.csv`.

Untuk kembali ke folder utama:

```bash
cd ..
```

### B. Hybrid Job Matching

Dari folder utama proyek:

```bash
cd hybrid_matching
python hybrid_matching_cda.py
```

Program akan membaca dataset Excel, menghitung skor menggunakan Python, dan menyimpan hasil CSV.

Untuk menambahkan penjelasan Gemini:

```bash
python hybrid_matching_cda.py --gemini
```

Masukkan Gemini API key saat diminta.

Pada mode ini, skor tetap dihitung oleh Python. Gemini hanya digunakan untuk memberikan penjelasan terhadap tiga rekomendasi teratas mahasiswa M001 pada pengujian awal.

Hasil disimpan dengan pola nama:

`hasil_hybrid_cda_YYYYMMDD_HHMMSS.csv`

**Catatan:** Pastikan file `Dataset_AI_Career_Assistant_CDA (1).xlsx` berada di folder `hybrid_matching`.

## 6. Dataset

### A. jobs.json

Berisi hasil pencarian lowongan menggunakan Freehire Search CLI dari repository AI Job Search.

Data tersebut digunakan sebagai bahan pengujian pendekatan Gemini Job Matching.

Data lowongan belum diverifikasi sebagai lowongan aktif dan tidak boleh dianggap sebagai informasi rekrutmen terkini.

### B. Dataset_AI_Career_Assistant_CDA (1).xlsx

Dataset simulasi yang digunakan untuk Hybrid Job Matching.

Dataset terdiri dari tujuh sheet:

1. `Master_Skills`
2. `Student_Profiles`
3. `Student_Skills`
4. `Job_Vacancies`
5. `Job_Requirements`
6. `Matching_Results`
7. `Petunjuk`

Dataset berisi:
- 8 profil mahasiswa fiktif.
- 10 lowongan pekerjaan fiktif.
- 80 pasangan mahasiswa dan lowongan untuk dianalisis.

Dataset digunakan untuk menguji proses perhitungan kecocokan dan ranking pekerjaan.

## 7. Testing Results

### A. Gemini Job Matching

Pengujian berhasil dilakukan terhadap tiga lowongan.

Contoh hasil pengujian:
- Python Engineer - ML Ops & Data Pipelines (Remote)
- Python developer for AI analytics
- Python GenAI Developer

Gemini menghasilkan skor kecocokan, alasan rekomendasi, dan skill gap.

Pada beberapa pengujian berulang, skor dan penjelasan Gemini dapat berubah meskipun profil dan data lowongan relatif sama.

### B. Hybrid Job Matching

Pengujian menggunakan 8 mahasiswa dan 10 lowongan sehingga menghasilkan 80 pasangan matching.

Contoh ranking mahasiswa M001:

| Pekerjaan | Skor |
|---|---:|
| Junior Data Analyst | 50% |
| Machine Learning Engineer | 50% |
| Staf Akuntansi dan Keuangan | 50% |
| Backend Developer (Python) | 40% |
| IT Project Coordinator | 33,33% |
| Data Engineer | 33,33% |
| AI Application Developer (LLM) | 25% |
| Frontend Developer | 0% |
| UI/UX Designer | 0% |
| Digital Marketing Specialist | 0% |

Skor backend tetap konsisten selama data dan aturan perhitungannya tidak berubah.

Pengujian Hybrid + Gemini juga berhasil memberikan penjelasan terhadap tiga rekomendasi teratas mahasiswa M001.

**Catatan:** Skor tersebut merupakan persentase skill wajib yang cocok, bukan probabilitas diterima kerja atau penilaian keseluruhan terhadap kandidat.

## 8. Limitations

- Prototipe belum terintegrasi dengan backend CDA sebenarnya.
- Profil mahasiswa dalam pengujian merupakan data fiktif.
- Metode scoring hybrid masih menggunakan kecocokan skill wajib.
- Pendidikan, pengalaman, dan tingkat kemampuan belum diperhitungkan secara menyeluruh.
- Lowongan dengan persentase skill yang sama dapat memperoleh skor yang sama meskipun relevansi pekerjaannya berbeda.
- Hasil Gemini dapat berubah pada pengujian berulang.
- Belum dilakukan validasi akurasi rekomendasi dengan penilaian ahli atau data rekrutmen nyata.
- Fitur AI CV Review belum diimplementasikan secara end-to-end.
- Belum tersedia antarmuka pengguna dan integrasi database CDA.
- Prototipe belum siap digunakan di lingkungan produksi.

## 9. Future Development

Pengembangan berikutnya dapat mencakup:

- AI CV Review.
- Ekstraksi keterampilan, pendidikan, dan pengalaman dari CV.
- Normalisasi nama keterampilan.
- Scoring berdasarkan skill, pendidikan, pengalaman, dan persyaratan pekerjaan.
- Pengembangan mekanisme pembobotan skill wajib dan opsional.
- Integrasi dengan database CDA.
- Candidate Matching untuk Admin CDA.
- Rekomendasi lowongan bagi mahasiswa dan alumni.
- Pengujian konsistensi dan akurasi rekomendasi.
- Evaluasi menggunakan data dan penilaian yang telah divalidasi.

## 10. References and Attribution

### AI Job Search — Original Repository

https://github.com/ai-job-search-dev/ai-job-search

Repository tersebut menjadi salah satu referensi eksplorasi AI Job Search.

Freehire Search CLI dari proyek tersebut digunakan dalam proses pengambilan data lowongan untuk pengujian awal.

Kode Gemini Matching dan Hybrid Matching dalam proyek CDA merupakan implementasi prototipe terpisah dan bukan bagian resmi dari AI Job Search.

Penggunaan ulang kode maupun data dari sumber pihak ketiga tetap harus mengikuti lisensi dan ketentuan sumber masing-masing.

### Google AI Studio

https://aistudio.google.com/

### Gemini API

https://ai.google.dev/gemini-api/docs

### Freehire

https://freehire.me/

## 11. Security Notes

- Jangan menyimpan API key secara langsung dalam source code.
- Jangan mengunggah file `.env` yang berisi kredensial.
- Gunakan API key masing-masing pengguna.
- Jangan mengunggah data pribadi mahasiswa atau alumni tanpa izin dan perlindungan yang memadai.
- Jangan mengirim CV asli ke layanan AI tanpa memastikan dasar penggunaan, keamanan, dan perlindungan datanya.
- Periksa dataset dan file hasil pengujian sebelum dibagikan.
- Prototipe digunakan untuk eksplorasi dan pengujian awal, bukan keputusan rekrutmen otomatis.

---

**Project Status:** Experimental Prototype — Not Production Ready.
