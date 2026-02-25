# Aplikasi - MONEZZ (Aplikasi Pemesanan Makanan)

## Deskripsi singkat Proyek
Aplikasi ini merupakan aplikasi pemesanan makanan sederhana berbasis desktop yang dibuat menggunakan bahasa Java dengan NetBeans IDE untuk mempermudah proses transaksi pemesanan makanan yang ada di restoran, cafe, maupun warung atau depot, mulai dari pemilihan menu, pencetakan struk, hingga metode pembayaran.

## Tujuan Aplikasi
1. Mempermudah proses pemesanan makanan dan minuman secara digital agar lebih cepat dan praktis.
2. Mengurangi kesalahan pencatatan yang sering terjadi pada sistem manual.
3. Meningkatkan efisiensi transaksi di kasir, mulai dari pemilihan menu hingga pembayaran.
4. Memberikan kemudahan bagi pemilik usaha dalam mengelola data penjualan dan laporan transaksi.
5. Meningkatkan kepuasan pelanggan melalui layanan yang lebih cepat, teratur, dan modern.
6. Mendukung digitalisasi usaha kuliner skala kecil hingga menengah agar lebih siap menghadapi perkembangan teknologi.

## Fitur Utama
1. Pemilihan Menu Makanan/Minuman.
2. Tampilan keranjang pembelian makanan/minuman.
3. Merefresh Tampilan aplikasi
4. Delet item untuk menu yang telah di pilih didalam table
5. Reset untuk menghapus seluruh item yang di pilih
6. Tombol Kembali untuk Kembali ke dashboard
7. Tambah menu untuk menambahkan tampilan menu yang ingin di jual
-Tampilan Informasi ID menu, Nama menu, Harga, Jumlah stok, dan Gambar
-Id Menununtuk memasukkan atau menampilkan ID menu
-Jumlah Stok untuk memasukkan atau mengubah jumlah stok menu
-Harga Menu untuk memasukkan atau mengubah harga menu
-Preview Gambar Area kecil yang menampilkan preview gambar menu yang sedang diinput atau dipilih.
-Upload Gambar Tombol untuk mengunggah file gambar dari komputer yang akan dikaitkan dengan menu.
-Kelola Stok digunakan untuk memperbarui atau menyimpan perubahan jumlah stok menu yang dipilih.
-Hapus Menu Tombol untuk menghapus menu yang sudah ada dari daftar berdasarkan 'Id Menu' yang diinput.
-Tambah Menu Tombol untuk menambahkan menu baru ke dalam daftar menu berdasarkan informasi yang diinput pada form (Nama Menu, Id Menu, Jumlah Stok, Harga Menu, dan Gambar).
8. Simpan untuk menyimpan menyimpan transaksi ke database
3. Tampilan Struk Pembelian.
4. Pilihan Metode Pembayaran:
   - Bayar Tunai
   - Bayar QRIS
5. Perhitungsn otomatis total pembayaran, termasuk PPN
6. Penampilan informasi kembalian setelah pembayaran
7. Print untuk print dan simpan nota pada divice
8. Menu deposit
- Tambah ID ini nanti berfungsi untuk memberi nomor pada yang akan dimasukan.
- Masukan nama barang pada kolom.
- Masukan jumlah barang yang sesuai.
- Masukan total harga pada keseluruhan pada batang yang telah di input (misal: Kursi dengan harga 100.000 @5 = 500.000. total nya adaalah 500.000 untuk 5 kursi).
- Kemudian klik simpan, maka ID, nama barang, jumlah barang, dan total harga akan muncul di tabel
setelah rekap uangyang terinput ke tabel maka deposit akan otomatis ter hitung, dan uang laba akan memprediksi berdasarkan bulan



## Software yang digunakan
- Java Swing (Bahasa pemrograman utama)
- Netbeans (Untuk membuat desain tampilan aplikasi dan menjalankan kode Java)
- MySQL (Menyimpan Database)
- Xampp (Mengelola Database MySQL)

---

### 🗂️ Struktur File Aplikasi

| File                         | Fungsi                                                                 |
|------------------------------|------------------------------------------------------------------------|
| `Menuuu.java`                | Tampilan awal pemilihan menu makanan dan minuman                      |
| `Dashboard.java`             | (Opsional) Tampilan dasbor utama aplikasi                             |
| `MetodePembayaranFrame_1.java` | Menampilkan pilihan metode pembayaran setelah melihat struk          |
| `BayarQris.java`             | Frame untuk proses pembayaran menggunakan QRIS                         |
| `BayarTunai.java`            | Frame untuk proses pembayaran tunai                                    |

---

### ▶️ Cara Menggunakan Aplikasi
1. Persiapan Awal (XAMPP/WAMP/MAMP)
- Nyalakan Apache dan MySQL dari XAMPP Control Panel (atau control panel server lokal Anda, seperti WAMP/MAMP).
- Buka browser web Anda dan akses http://localhost/phpmyadmin.

2. Mengimpor Database Menggunakan Tab "Import"
- Pada halaman phpMyAdmin, di panel kiri, klik "New" (atau "Baru") untuk membuat database baru.
- Berikan nama database monezz (sesuai dengan nama database Anda).
- Pilih utf8mb4_general_ci pada dropdown "Collation".
- Klik tombol "Create" (atau "Buat").
- Setelah database monezz berhasil dibuat dan terpilih di panel kiri, klik pada tab "Import" di bagian atas (di samping tab "Structure", "SQL", dll.).
- Di bagian "File to import" (atau "Berkas untuk diimpor"), klik tombol "Choose File" (atau "Pilih Berkas").
- Cari dan pilih file database Anda (misalnya monezz.sql) dari komputer Anda.
- Gulir ke bawah dan biarkan pengaturan default lainnya (seperti "Format" yang harusnya otomatis terdeteksi sebagai SQL).
- Klik tombol "Go" atau "Kirim" di bagian kanan bawah halaman untuk memulai proses impor.

3. Verifikasi Database Anda
- Setelah proses impor selesai, Anda akan melihat pesan sukses di phpMyAdmin (biasanya di bagian atas halaman). 
- Untuk memverifikasi, pastikan tabel-tabel Anda (detail_transaksi, menu, transaksi) sudah muncul di bawah database monezz di panel kiri phpMyAdmin.
- Anda bisa mengklik masing-masing tabel untuk melihat strukturnya dan isinya.
- Tambahan Penting untuk Aplikasi Java Anda (Setelah Impor Database Berhasil):

4. Konfigurasi Koneksi Database di Proyek Java Anda
- Buka proyek Anda di NetBeans.
- Cari file konfigurasi koneksi database Anda (biasanya di metode koneksiDatabase()).
- Pastikan String url di kode Anda menunjuk ke database monezz.
Java

String url = "jdbc:mysql://localhost:3306/monezz"; // Pastikan ini 'monezz'
String user = "root";
String pass = "";

5. Instalasi Library (JAR Files)
- Jika Anda belum melakukannya, pastikan semua file JAR yang diperlukan (terutama mysql-connector-j-x.x.x.jar) sudah ditambahkan ke folder Libraries proyek NetBeans Anda.

6. Build dan Jalankan Aplikasi
- Di panel "Projects" NetBeans, klik kanan pada nama proyek Anda.
- Pilih "Clean and Build".
- Setelah proses build selesai, cari file Java utama Anda (misalnya, file yang berisi metode main() atau kelas JFrame yang Anda jalankan pertama kali).
- Klik kanan pada file tersebut dan pilih "Run File".

Setelah Langkah Langkah diatas sudah dilakukan maka slanjutnya:
1. **Buka proyek di IDE Java (misal NetBeans).**
2. **Jalankan `Menuuu.java` sebagai titik awal aplikasi.**
3. **Tambah menu untuk menambahkan tampilan menu yang ingin di jual.**
4. **Lakukan pemilihan menu makanan/minuman.**
5. **Di Keranjang Pemesanan bisa mengatur dengan menghapus atau mereset dari awal.**
6. **Masukan nama, nomor meja, dan nominal uang pelanggan.**
7. **Struk pembelian akan ditampilkan.**
8. **Pilih metode pembayaran melalui frame `MetodePembayaranFrame_1.java`.**
9. **Lanjutkan ke pembayaran sesuai pilihan:**
   - QRIS → akan diarahkan ke `BayarQris.java`
   - Tunai → akan diarahkan ke `BayarTunai.java`
10. **Print Struk dan simpan.**
11 Simpan untuk menyimpan ke database
12. Kembali untuk Kembali ke dashboard

---

## Kelompok 1
Proyek ini dikembangkan sebagai tugas UAS mata kuliah Pemrograman Berorientasi Objek oleh:
1. Helmi Rifqi Nasrullah Sukaton (24050974008)
2. Muhammad Helmi Hisyam Nizar (24050974011)
3. Ahmad Danang Hasani (24050974018)
