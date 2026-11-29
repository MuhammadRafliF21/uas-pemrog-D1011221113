# UAS Pemrograman Komputer - Analisis Kinerja Ruas Jalan Perkotaan 

- **Nama:** Muhammad Rafli Fadillah
- **NIM:** D1011221113
- **Prodi:** Teknik Sipil, Universitas Tanjungpura
- **Repo:** [uas-pemrog-d1011221113](https://github.com/[username-github-anda]/uas-pemrog-d1011221113)

## Ringkasan Proyek

Proyek ini merupakan implementasi pengolahan dan analisis kinerja lalu lintas ruas jalan perkotaan selama 12 jam pengamatan (06:00–18:00) menggunakan pendekatan kapasitas dan kecepatan arus bebas (PKJI 2023).

Data yang digunakan merupakan volume lalu lintas per jam untuk tiga klasifikasi kendaraan (MC, LV, dan HV) yang dikalibrasi menggunakan parameter digit akhir NIM (`N1 = 3`, `N2 = 1`, `N12 = 13`, serta lebar jalur efektif `Wc = 6,30 m`). Notebook menghitung parameter kinerja lalu lintas utama, antara lain:

- Arus total lalu lintas (`Q`) dalam satuan smp/jam
- Faktor penyesuaian lebar jalur (`FCw`) dan penyesuaian kecepatan (`VBL`) melalui interpolasi linear
- Kapasitas riil ruas jalan (`C`) dan kecepatan arus bebas (`VB`)
- Derajat kejenuhan (`DS`)
- Kecepatan tempuh aktual (`VT`)
- Klasifikasi Tingkat Pelayanan (*Level of Service* / `LOS`)

Selain itu, proyek ini menyajikan visualisasi grafik 3 panel (fluktuasi arus `Q`, profil derajat kejenuhan `DS`, dan profil kecepatan tempuh `VT`) serta mengekspor tabel rekapitulasi kinerja ke format CSV.

## Struktur Repository

- `data/` – berisi dataset volume lalu lintas mentah selama 12 jam pengamatan.
- `notebooks/` – berisi notebook Jupyter analisis kinerja ruas jalan perkotaan.
- `output/` – berisi file CSV hasil perhitungan kinerja dan grafik visualisasi 3 panel.

## Cara Menjalankan

1. Pastikan Python dan Jupyter Notebook telah tersedia.
2. Instal pustaka yang diperlukan:
   ```bash
   pip install pandas numpy matplotlib
3. Jalankan notebook:
   ```bash
   jupyter notebook notebooks/analisis_D1_D1011221113(1).ipynb
