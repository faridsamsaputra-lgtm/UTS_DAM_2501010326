## Identitas Mahasiswa & Mata Kuliah
* *Nama:* Gabriela Arnaiz Lopita
* *NIM:* 2501010326
* *Email:* 2501010326@instiki.ac.id
* *Mata Kuliah:* Akuisisi dan Manajemen Data (BIFP-243)
* *Dosen Pengampu:* Dr. I Gede Totok Suryawan, S.Kom., M.T.
* *Sektor:* Pariwisata dan Kebudayaan (Labuan Bajo, Kabupaten Manggarai Barat, NTT)

Proyek ini disusun untuk memenuhi tugas UTS Data Analitik dan Manajemen (UTS_DAM). Proyek berfokus pada pengumpulan, pembersihan, penggabungan, dan eksplorasi data potensi wisata di wilayah Manggarai Raya, Nusa Tenggara Timur.

Wilayah penelitian meliputi:
- Kabupaten Manggarai Barat
- Kabupaten Manggarai
- Kabupaten Manggarai Timur
1. Mengumpulkan data objek atau tempat wisata di Manggarai Raya.
2. Membersihkan dan menyiapkan data agar dapat dianalisis.
3. Menggabungkan informasi dari beberapa sumber.
4. Mengidentifikasi persebaran dan karakteristik data wisata.
5. Mendokumentasikan sumber serta keterbatasan data.
Data diakses melalui Katalog Data Kementerian Pariwisata.
- Portal: https://katalogdata.kemenpar.go.id/
- API: https://katalogdata.kemenpar.go.id/api/3/action
- Resource ID: 0119776f-6fbd-4961-ac5d-5039d4336b1a
Pengambilan data dilakukan melalui CKAN API menggunakan resource_show dan datastore_search.

Catatan: Pada salah satu eksekusi, data nasional yang berhasil diperoleh berjumlah 10 baris dan belum ditemukan data yang cocok dengan wilayah Manggarai Raya. Hal ini tidak membuktikan bahwa wilayah tersebut tidak memiliki desa wisata.
Data objek wisata dikumpulkan melalui OpenStreetMap menggunakan Overpass API.
- OpenStreetMap: https://www.openstreetmap.org/
- Overpass API: https://overpass-api.de/
Data ini merupakan data pemetaan terbuka berbasis kontribusi pengguna dan tidak otomatis menunjukkan status resmi suatu desa wisata.
Wikipedia digunakan untuk memperoleh informasi administratif berupa daftar kecamatan dan desa/kelurahan.

Halaman yang digunakan:
- https://id.wikipedia.org/wiki/Kabupaten_Manggarai_Barat
- https://id.wikipedia.org/wiki/Kabupaten_Manggarai
- https://id.wikipedia.org/wiki/Kabupaten_Manggarai_Timur
Tahapan pengolahan data meliputi:
1. Pengumpulan data dari Kementerian Pariwisata, OpenStreetMap, dan Wikipedia.
2. Pemeriksaan struktur dan kelengkapan data.
3. Pembersihan data dan penyeragaman nama wilayah.
4. Ekstraksi informasi administratif.
5. Penggabungan data berdasarkan kesesuaian wilayah.
6. Pemeriksaan jumlah record dan data duplikat.
