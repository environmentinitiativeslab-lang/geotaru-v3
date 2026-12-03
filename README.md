# GeoTARU v3 — Atlas Kesesuaian Pengembangan Wilayah

Peta interaktif satu-file (`index.html`) untuk hasil model **GeoTARU v3** di koridor IKN–Sepaku, Kabupaten Penajam Paser Utara (± 15 ribu ha). Halaman statis, tanpa server, tanpa Google Earth Engine.

**Situs:** https://environmentinitiativeslab-lang.github.io/geotaru-v3/

## Fungsi utama
Skor kesesuaian pengembangan = peluang Random Forest suatu piksel menyerupai permukiman BIG, dibatasi lereng < 30°, lalu dikalikan penalti banjir dan karhutla (InaRISK) dan dikelaskan menjadi 5 kelas.

## Isi halaman
- Peta dasar OSM / citra Esri / CARTO, opasitas per layer, legenda lipat, tampilan ramah ponsel.
- Hasil model: kelas dan skor 0–1 (dihitung langsung di browser).
- Faktor: lereng, ketinggian, bahaya banjir, risiko karhutla, jarak jalan, peluang lahan terbangun, permukiman BIG.
- Klik/ketuk peta untuk membaca skor, kelas, dan faktor di lokasi.
- **Skenario langsung:** bobot penalti banjir/karhutla, batas lereng, dan batas kelas, dengan grafik luas per kelas dan skrining permukiman eksisting.
- 552 titik survei sampling (R1–R6) dan 13 titik validasi lapangan awal.

## Sumber data
Raster ekspor notebook GeoTARU v3 (grid 30 m): skor, kelas, ketinggian, jarak jalan, permukiman eksisting. InaRISK BNPB (banjir, karhutla). Lereng dihitung dari ketinggian SRTM. Peluang lahan terbangun dari RF tahap 1 notebook.

## Catatan penting
- Skenario **bukan** melatih ulang RF. Skor dasar RF per piksel tidak disimpan di raster ekspor, jadi skenario menyesuaikan skor ekspor dengan rasio penalti. Hasilnya sama persis dengan ekspor hanya pada bobot asli (0,5 / 0,5).
- Kelas 5 (Very High) kosong pada batas notebook (kelas 4 < 1,00; skor maksimum 0,97). Nilai 5 pada raster kelas ekspor sebenarnya piksel tanpa skor, ditampilkan sebagai "Tanpa skor".
- Akurasi RF run terakhir 0,784 / kappa 0,569; dashboard lama menulis 0,708 / 0,416 secara hardcode. Validasi lapangan hanya 13 titik (akurasi 0,769).
- Hasil adalah penapisan awal, bukan pengganti survei lapangan atau dokumen tata ruang resmi.
