# Tofu-Production-Integer-Linear-Programming
Integer Linear Programming (ILP) model with Branch and Bound for tofu production optimization.
# (Optimasi Produksi Tahu UMKM dengan Integer Linear Programming (Branch and Bound))

Mini journal review untuk UAS Teknik Optimasi, Program Studi Sains Data, Universitas Negeri Surabaya (Kelompok 1).

Proyek ini mengkaji dan menghitung ulang artikel Khairani dkk. (2026) tentang penentuan jumlah produksi tahu putih dan tahu magel yang memberi keuntungan harian terbesar.

## Model

Maksimumkan `Z = 95.000 x1 + 110.000 x2`, dengan `x1` = ember tahu putih, `x2` = ember tahu magel, keduanya bulat dan tidak negatif.

| Kendala | Batas |
|---|---|
| Kedelai (kg) | `4 x1 + 3 x2 <= 300` |
| Waktu kerja (menit) | `120 x1 + 70 x2 <= 2160` |
| Garam (gram) | `16 x2 <= 100` |

## Hasil

| Metode | x1 | x2 | Z |
|---|---|---|---|
| Relaksasi LP | 14,354 | 6,25 | Rp2.051.146 |
| **Branch and Bound (ILP)** | **14** | **6** | **Rp1.990.000** |

- Solusi akhir artikel terbukti benar.
- Nilai relaksasi LP di artikel (Rp2.176.146) keliru; hasil hitung ulang Rp2.051.146, sehingga *integrality gap* hanya 3,0%.
- Hasil sangat bergantung pada persediaan garam: dari 100 gram menjadi 1 kg, keuntungan naik 66%.

## Isi repositori

| File | Isi |
|---|---|
| `UAS_TO_Kelompok01.ipynb` | Model, relaksasi LP, Branch and Bound, simpleks, PuLP, analisis sensitivitas, dan visualisasi |
| `UAS_TO_Kelompok01.pdf` | Laporan |
| `requirements.txt` | Pustaka Python yang dibutuhkan |

## Cara menjalankan

```bash
python -m pip install -r requirements.txt
```

Buka `UAS_TO_Kelompok01.ipynb` di VS Code atau Jupyter, lalu pilih **Run All**. Notebook juga bisa dibuka di Google Colab.

## Anggota

- Aghasi Yanda Wafa Azizah
- Tanti Ayu Hardiningtyas
- Shellomitha Sulvana Dewi
- Saira Nashwa Ramadhani

## Referensi utama

1. N. Khairani dkk., "Pengembangan Model Integer Linier Programming pada Optimasi Produksi Tahu UMKM Menggunakan Metode Branch dan Bound dengan Validasi LINGO," *Pendas*, vol. 11, no. 2, 2026. https://doi.org/10.23969/jp.v11i02.50706
2. A. R. Anugerah dkk., "Optimalisasi Produksi pada UMKM Industri Tahu dengan Linear Programming," *JUTIN*, vol. 8, no. 3, 2025. https://doi.org/10.31004/jutin.v8i3.47978
