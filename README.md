# SIPK AHP - Versi GitHub Pages

Aplikasi SIPK AHP telah diubah dari Flask/Python menjadi HTML, CSS, dan JavaScript murni. Tidak membutuhkan server Python atau database.

## Cara menjalankan
- Buka `index.html` di browser, atau unggah seluruh isi folder ini ke repository GitHub.
- Di GitHub buka **Settings → Pages**.
- Pada **Build and deployment**, pilih **Deploy from a branch**.
- Pilih branch `main` dan folder `/ (root)`, lalu Save.
- Buka URL GitHub Pages yang diberikan.

## Fitur
- Dashboard, Data Alternatif, Kriteria, Perbandingan AHP, Hasil Perankingan, Tentang.
- Perhitungan AHP dijalankan di JavaScript: matriks, eigen/bobot prioritas, WSV, CV, lambda maks, CI, CR, dan ranking global.
- Mode perhitungan `dokumen` dan `konvergen`.
- Data tersimpan di LocalStorage browser yang digunakan.
- Tombol reset mengembalikan data awal dari dokumen tugas.

## Catatan penyimpanan
LocalStorage tersimpan per browser/perangkat. Perubahan tidak otomatis tersinkron ke perangkat lain dan akan berbeda jika membuka website dari browser lain.
