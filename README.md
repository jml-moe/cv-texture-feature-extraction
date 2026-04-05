# Ekstraksi Fitur Tekstur Citra Batik

Proyek ini melakukan ekstraksi dan analisis fitur tekstur dari citra batik Indonesia menggunakan metode Gray Level Co-occurrence Matrix (GLCM).

## Deskripsi Proyek

Proyek ini menganalisis pola dan karakteristik tekstur dari berbagai motif batik tradisional Indonesia. Fitur tekstur yang diekstraksi dapat digunakan untuk klasifikasi otomatis citra batik, preservasi warisan budaya digital, atau keperluan penelitian computer vision lainnya.

## Metodologi

Proses ekstraksi fitur melibatkan beberapa tahap:

1. Preprocessing - Citra dikonversi ke grayscale dan di-resize ke ukuran 300x300 piksel
2. GLCM Calculation - Menghitung Gray Level Co-occurrence Matrix dengan parameter:
   - Jarak: 1 piksel
   - Sudut: 0°, 45°, 90°, 135°
   - Mode: Simetris dan normalisasi

3. Feature Extraction - Mengekstraksi 5 fitur tekstur dari GLCM:
   - Contrast: Mengukur perbedaan intensitas antar piksel
   - Dissimilarity: Mengukur ketidaksamaan level gray
   - Homogeneity: Mengukur keseragaman distribusi tekstur
   - Energy: Mengukur keteraturan dan keseragaman tekstur
   - Correlation: Mengukur korelasi antar piksel

## Library yang Digunakan

- opencv-python (cv2) - Pemrosesan citra
- scikit-image - Perhitungan GLCM dan fitur tekstur
- pandas - Manajemen dan analisis data
- numpy - Komputasi numerik
- matplotlib & seaborn - Visualisasi data

## Struktur File

```
cv-texture-feature-extraction/
├── Jamil2318069EkstraksiFiturTekstur.ipynb    - Notebook utama dengan seluruh proses
├── dataset/                                   - Folder dataset citra batik
├── result/                                    - Hasil Ekstraksi
└── README.md                                  - File dokumentasi
```

## Dataset

Dataset terdiri dari citra batik dengan motif:
- Batik Megamendung
- Batik Kawung

Setiap citra diproses dan diidentifikasi motifnya berdasarkan nama file.

## Output

Hasil ekstraksi fitur disimpan dalam format:
- Excel (.xlsx) - Hasil_Ekstraksi_Tekstur_Batik.xlsx
- CSV (.csv) - Hasil_Ekstraksi_Tekstur_Batik.csv

Tabel output berisi kolom:
- Nama File: Nama file citra asli
- Motif: Tipe batik (Megamendung, Kawung, atau Tidak Dikenal)
- Fitur Tekstur: Contrast, Dissimilarity, Homogeneity, Energy, Correlation

## Cara Menggunakan

1. Persiapkan dataset citra batik dalam folder yang sesuai
2. Buka notebook Jamil2318069EkstraksiFiturTekstur.ipynb
3. Sesuaikan path folder dataset pada cell "Mount Google Drive & Set Path"
4. Jalankan semua cell secara berurutan
5. Hasil akan disimpan dan divisualisasikan otomatis

### Catatan untuk Google Colab

Notebook ini dirancang untuk berjalan di Google Colab dengan Google Drive mounting. Untuk environment lokal, sesuaikan path file dan hapus bagian mount Google Drive.

## Visualisasi

Notebook menghasilkan beberapa visualisasi:

- Perbandingan citra asli (RGB) dan setelah konversi grayscale
- Diagram perbandingan nilai Energy antar motif
- Diagram perbandingan nilai Homogeneity antar motif
- Tabel ringkasan rata-rata fitur per motif



