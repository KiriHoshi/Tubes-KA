# Tubes KA · Kelompok 6

- Gevin Shinarsa Pratama (103072400080)
- Davin Ahmad Radita (103072400055)
- Nazrielirham Pratama Putra (103072400062)

## Klasifikasi gangguan tidur dengan Weighted K-NN

Model menggunakan karakteristik gaya hidup dan kesehatan untuk membedakan tiga label gangguan tidur. Evaluasi menggunakan validasi silang bertingkat dengan profil identik dalam satu kelompok.

- [Notebook dan hasil eksperimen](Kelompok_6.ipynb)
- [Dataset CSV](data/Sleep_health_and_lifestyle_dataset.csv)
- [Laporan Word](docs/Laporan_Kelompok_6.docx)
- [Spesifikasi tugas](docs/acuan/Spesifikasi%20Tubes%20KA%20IF-04-05.pdf) dan [judul kelompok](docs/acuan/Judul%20Kelompok%206.txt)
- [Paket pengerjaan lengkap](dist/Tubes_KA_Kelompok_6.zip)

## Menjalankan notebook

Dari direktori utama proyek, jalankan perintah berikut dengan Python 3.14 di PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Buka Kelompok_6.ipynb di Jupyter atau VS Code dengan folder data di sebelah notebook. Output sudah tersimpan. Pilih kernel .venv di VS Code dan tekan Run All.

## Urutan presentasi

1. Jelaskan perbedaan label pada durasi enam jam dan alasan memilih Weighted K-NN.
2. Tunjukkan distribusi kelas, pekerjaan, stres, serta IMT. Angka dalam kurung di grafik adalah jumlah baris.
3. Ikuti panah diagram dan jelaskan mengapa profil identik harus tetap bersama.
4. Bandingkan F1 makro empat skenario. Bahas hasil K tetap dan kesalahan insomnia.
5. Jalankan demo terakhir. Ubah fitur pada example dan amati perubahan suara tetangga. K final 11 dipilih dari seluruh data untuk demo.

Sumber data [Kaggle](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset). Simpan label None sebagai teks. Notebook membuat folder `outputs/` untuk menyimpan grafik distribusi (`distribusi.png`) dan matriks kebingungan (`matriks.png`). Kedua grafik juga tersedia di dalam notebook.

Sebelum pengumpulan, lengkapi afiliasi dan email korespondensi pada laporan dan cocokkan dengan templat resmi JASMINE. Notebook dan laporan merupakan dua berkas utama.
