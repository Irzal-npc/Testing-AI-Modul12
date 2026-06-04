# AI Backend Engine - Prediksi Inventory UMKM Es Teh

Repository ini berisi *source code* Google Colab (Python) yang berfungsi sebagai mesin komputasi (Backend/AI) untuk Capstone Project **"Implementasi Algoritma Weighted Moving Average (WMA) untuk Prediksi Permintaan Multi-Varian Produk"**.

## 🔗 Arsitektur Sistem (Frontend & Backend)
Sistem ini dibangun dengan arsitektur modular yang memisahkan antarmuka pengguna dengan mesin logika:
- **Frontend (UI/UX Website):** Tampilan dashboard prototipe dapat diakses dan dioperasikan secara *live* melalui tautan berikut: [Es Teh Pintar - Lovable App](https://es-the.lovable.app/)
- **Backend (AI & Logic):** Berada di dalam repository ini. Skrip Python ini bertugas menarik data mentah, melakukan *Data Sanitization*, menjalankan peramalan tren menggunakan algoritma WMA, dan mengonversinya menjadi instruksi belanja *Bill of Materials* (BOM).

## 🧪 Pengujian Sistem (Modul 12: Testing & Robustness)
Sesuai dengan penugasan Praktikum Modul 12, kode algoritma di dalam repository ini telah melalui 4 tahap pengujian komprehensif:
1. **Functional Testing:** Pembersihan data (penghapusan karakter string/hari tutup) dan kalkulasi WMA berjalan 100% tanpa error (*Passed*).
2. **Evaluasi Model AI:** Tidak menggunakan akurasi klasifikasi, melainkan dievaluasi menggunakan metrik *Time-Series* yaitu **MAPE (Mean Absolute Percentage Error)**, dengan hasil yang sangat baik di angka **15.64%**.
3. **Robustness Testing:** Logika program terbukti tangguh (*robust*) menahan *noise injection* (anomali pesanan 800 cup & input minus) berkat perlindungan filter $\pm$ 2 Standar Deviasi.
4. **Stress Testing:** Algoritma komputasi dioptimasi dengan sangat ringan, mampu menangani eksekusi simultan dengan *throughput* mencapai **33.569 request/detik**.

## 📂 Cara Penggunaan
1. Buka file ekstensi `.ipynb` menggunakan layanan Google Colab atau Jupyter Notebook lokal.
2. Eksekusi *Cell* pertama, dan *upload* file dataset `Ringkasan_Harian_EsTehOriginal.xlsx` yang turut disertakan di dalam repository ini.
3. Jalankan *Cell* secara berurutan untuk melihat simulasi proses peramalan dan pengujian algoritma.
