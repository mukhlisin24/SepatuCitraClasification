# 👁️ Citra Vision: Klasifikasi Kerapian Sandal (Rapi vs Berantakan)
### Sistem Klasifikasi Citra Real-Time Berbasis Deep Learning YOLOv8

**Citra Vision** adalah aplikasi Computer Vision cerdas untuk mendeteksi dan mengklasifikasikan kondisi penataan sandal (**Rapi** vs **Berantakan**) secara otomatis menggunakan model deep learning mutakhir **YOLOv8** (`yolov8n-cls`). Sistem ini dilengkapi dengan antarmuka web interaktif yang mendukung **Input Gambar** serta pemindaian **Kamera Real-Time (Live Webcam)**.

---

## 📊 Hasil Evaluasi Model YOLOv8 (Data Uji Independen)

Pengujian dilakukan pada 62 citra uji independen (*test set*):

| Metrik Evaluasi | Nilai Performa | Keterangan |
| :--- | :---: | :--- |
| **Akurasi (Accuracy)** | **96.77%** | 60 dari 62 citra terklasifikasi dengan tepat |
| **Presisi (Precision)** | **96.77%** | Tingkat ketepatan deteksi kelas target |
| **Recall (Sensitivitas)**| **96.77%** | Keseimbangan deteksi pada kedua kelas (30/31 Berantakan & 30/31 Rapi) |
| **F1-Score** | **96.77%** | Keseimbangan optimal antara presisi dan sensitivitas |
| **Kecepatan Inferensi** | **~2.8 ms** | Ringan dan responsif dijalankan pada CPU standar |

---

## 📂 Struktur Direktori Proyek

```text
SepatuCitraClasification/
├── data/                             # Dataset Citra Asli (403 citra)
│   ├── Berantakan/                   # 201 citra sandal berantakan
│   └── Rapi/                         # 202 citra sandal rapi
├── dataset_yolo/                     # Dataset Format YOLO (70:15:15)
│   ├── train/ (Berantakan, Rapi)     # 281 citra latih (140 Berantakan, 141 Rapi)
│   ├── val/   (Berantakan, Rapi)     # 60 citra validasi (30 Berantakan, 30 Rapi)
│   └── test/  (Berantakan, Rapi)     # 62 citra uji (31 Berantakan, 31 Rapi)
├── hasil_ekstraksi/                  # Hasil Ekstraksi Fitur Klasik (403 baris)
│   └── fitur_rgb_std.csv             # Fitur warna RGB, Laplacian, Canny, dan GLCM
├── models/                           # Bobot Model
│   ├── best_yolo_sandal.pt           # Model terbaik YOLOv8 (Akurasi 96.77%)
│   └── yolov8n-cls.pt                # Base pre-trained weights
├── code/                             # Notebook & Skrip
│   ├── main.ipynb                    # Notebook Ekstraksi Fitur Klasik (RGB, Tepi, GLCM)
│   ├── yolo.ipynb                    # Notebook Pipeline YOLOv8 (CRISP-DM)
│   └── rename_gambar.py              # Utilitas standarisasi nama berkas
├── web/                              # Aplikasi Web "Citra Vision"
│   ├── app.py                        # Server Flask REST API (/predict, /status)
│   ├── templates/
│   │   └── index.html                # Antarmuka Web (Input Gambar & Kamera)
│   └── static/
│       ├── css/style.css             # Desain Glassmorphism & Cyberpunk Reticle HUD
│       ├── js/app.js                 # Logika Kamera Webcam & AJAX
│       └── samples/                  # Sampel gambar untuk uji cepat 1-klik
└── README.md                         # Dokumentasi Lengkap Proyek
```

---

## 🚀 Panduan Menjalankan Sistem

### 1. Menjalankan Jupyter Notebook
Buka file [`code/main.ipynb`](file:///D:/KULIAH/SEMESTER%205/psd/uas/SepatuCitraClasification/code/main.ipynb) atau [`code/yolo.ipynb`](file:///D:/KULIAH/SEMESTER%205/psd/uas/SepatuCitraClasification/code/yolo.ipynb) pada VS Code / Jupyter Lab dan jalankan seluruh sel untuk melihat alur kerja lengkap dari eksplorasi data, evaluasi model, hingga inferensi.

### 2. Menjalankan Aplikasi Web "Citra Vision"

1. Buka terminal pada folder `web`:
   ```bash
   cd "D:\KULIAH\SEMESTER 5\psd\uas\SepatuCitraClasification\web"
   ```
2. Jalankan server aplikasi:
   ```bash
   python app.py
   ```
3. Buka peramban di: **`http://127.0.0.1:5000`**

### 3. Fitur Utama Web Citra Vision:
1. **Mode 1: Input Gambar**:
   - Tarik & lepas (*drag and drop*) gambar sandal atau gunakan penjelajah berkas.
   - Tombol uji cepat (*Quick Sample Buttons*) untuk langsung menguji sampel sandal Rapi & Berantakan.
   - Menampilkan badge hasil status `RAPI` / `BERANTAKAN`, persentase keyakinan (*confidence*), dan rincian probabilitas.
2. **Mode 2: Kamera Real-Time**:
   - Aliran video langsung dari webcam dengan *Futuristic AI Scanner Reticle HUD*.
   - Pilihan: **Ambil Snapshot** atau aktifkan **Deteksi Real-Time Otomatis** (looping inferensi setiap ~350ms).
   - Dilengkapi tabel riwayat deteksi (*Detection Log History*) dengan stempel waktu dan latensi inferensi.
