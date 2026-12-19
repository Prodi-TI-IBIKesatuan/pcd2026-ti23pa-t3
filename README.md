# Restorasi Citra Terdegradasi

Proyek kelompok **Pengolahan Citra Digital 2026** · kelas `ti23pa` · topik **T3**

[![Cek proyek](https://github.com/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t3/actions/workflows/cek-proyek.yml/badge.svg)](https://github.com/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t3/actions/workflows/cek-proyek.yml)

**Lingkup kelompok kami:** Restorasi citra yang terdegradasi *Gaussian Blur* dengan ukuran kernel 15×15.

Memulihkan citra yang rusak oleh noise, blur, atau artefak kompresi JPEG. Anggota dan perannya ada di [ANGGOTA.yml](ANGGOTA.yml); cara kerja kelompok ada di [PANDUAN.md](PANDUAN.md).

## Notebook

| Notebook | Tahap | Isi | Buka |
| --- | --- | --- | --- |
| `01_dataset_preprocessing.ipynb` | 1 | Statistik dataset, cek anotasi, preprocessing, gambar sebelum–sesudah | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t3/blob/main/notebooks/01_dataset_preprocessing.ipynb) |
| `02_metode_klasik.ipynb` | 2 | 2 metode klasik dan metriknya | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t3/blob/main/notebooks/02_metode_klasik.ipynb) |
| `03_metode_modern.ipynb` | 2 | Inferensi model pralatih dan metriknya | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t3/blob/main/notebooks/03_metode_modern.ipynb) |
| `04_evaluasi.ipynb` | 2 | Tabel perbandingan, uji ablasi, kasus gagal | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t3/blob/main/notebooks/04_evaluasi.ipynb) |

## Dataset (Tahap 1)

- Jumlah citra: 200 citra (140 citra dari Dataset Kaggle berformat `.png` + 60 foto sendiri berformat `.jpg`; `anotasi.csv` tercatat 212 baris termasuk 12 berkas `pra_*.png` di folder `figures/`)
- Foto sendiri: 60 (fadhil 15, charlos 15, firgi 15, utza 15, total 60)
- Sumber data tambahan dan lisensinya: Dataset Kaggle (140 citra; nama dataset, tautan, dan lisensi menyusul)
- Langkah preprocessing: (1) pengumpulan 200 citra ke Google Drive pada folder `PCD_T3_Data/citra/` dalam subfolder `Dataset Anggota` (60 `.jpg`) dan `Dataset Kaggle` (140 `.png`); (2) pendataan `anotasi.csv` (`berkas_bersih`, `berkas_rusak`, `jenis_degradasi`, `parameter`) dengan skema *Gaussian Blur* kernel 15×15 beserta 12 gambar pra-pemrosesan di `figures/`; (3) penyesuaian path pada notebook (menghapus awalan `Dataset Bersih/`), penyaringan berkas valid (200 baris), dan penyalinan folder `citra` ke penyimpanan lokal Colab (`/content/citra_lokal`) untuk mempercepat evaluasi.

Rincian dataset, format anotasi, dan tautan Drive: [data/README.md](data/README.md). Contoh sebelum–sesudah ada di [outputs/figures/](outputs/figures/).

## Hasil (Tahap 2)

Status saat ini: implementasi kode **Metode klasik 1 dan 2** pada `02_metode_klasik.ipynb` sudah selesai dan siap dievaluasi penuh; tahap selanjutnya belum dikerjakan.

| Metode | Jenis | PSNR | SSIM |
| --- | --- | --- | --- |
| Dekonvolusi Wiener (Gaussian 15x15) | klasik | Menunggu hasil | Menunggu hasil |
| Filter Bilateral + Unsharp Masking | klasik | Menunggu hasil | Menunggu hasil |
| Belum dikerjakan (`03_metode_modern.ipynb`) | modern | — | — |

- **Metode klasik 1 — Dekonvolusi Wiener (Gaussian 15x15):** Restorasi domain frekuensi menggunakan `np.fft.rfft2` dengan *Point Spread Function* (PSF) Gaussian 15×15 (`sigma = 2.6`), *padding* refleksi (`cv2.BORDER_REFLECT_101`, `pad = 30`), dan konstanta regulasi `K = 0.008` untuk membalikkan blur sekaligus menahan amplifikasi noise.
- **Metode klasik 2 — Filter Bilateral + Unsharp Masking:** Penghalusan penjaga tepi (*edge-preserving*) menggunakan `cv2.bilateralFilter` (`d = 5`, `sigmaColor = 50`, `sigmaSpace = 50`), diikuti *unsharp masking* dengan blur referensi Gaussian 15×15 (`sigma = 2.6`, `amount = 1.5`) untuk mengembalikan ketajaman tepi dan detail frekuensi tinggi.
- **Uji ablasi:** Belum dikerjakan (menunggu tahap `04_evaluasi.ipynb`).
- **Kasus gagal:** Belum dikerjakan (menunggu hasil evaluasi akhir pada `04_evaluasi.ipynb`).
- **Kesimpulan:** Belum ditetapkan; akan disimpulkan setelah metrik PSNR dan SSIM kedua metode klasik serta metode modern tersedia di `hasil_metode.json`.

## Demo

Aplikasi: Belum tersedia (tahap demo Hugging Face Spaces belum dikerjakan).

Unggah foto rusak, tampilkan hasil restorasi berdampingan dengan aslinya. Kode aplikasi ada di [app/](app/).

## Sumber dan atribusi

Tuliskan setiap kode, model, dataset, atau bantuan AI yang dipakai beserta sumbernya. Pemakaian tanpa sumber dihitung plagiarisme.

| Yang dipakai | Sumber | Dipakai untuk |
| --- | --- | --- |
| Template repositori dan modul `pcd_proyek` | https://github.com/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t3 | Struktur proyek, pembacaan anotasi, dan evaluasi metrik PSNR/SSIM |
| OpenCV (`cv2`) dan NumPy (`numpy`) | Dokumentasi resmi OpenCV dan NumPy | Implementasi Dekonvolusi Wiener (`rfft2`), Filter Bilateral, dan Unsharp Masking pada `02_metode_klasik.ipynb` |
| Foto pribadi anggota (60 citra `.jpg`) | Dokumentasi internal kelompok (Fadhil, Charlos, Firgi, Utza) | Data citra asli (masing-masing 15 foto) |
| Dataset Kaggle (140 citra `.png`) | Kaggle (nama dataset, tautan, dan lisensi menyusul) | Data tambahan citra pada dataset kelompok |
| Bantuan AI (Google Gemini) | Google Gemini | Penulisan dan optimasi kode metode klasik (`02_metode_klasik.ipynb`) serta penyusunan draf `README.md` |
