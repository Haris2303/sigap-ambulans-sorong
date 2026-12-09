Saya sudah mencocokkan daftar layar dengan peta layar di repositori Anda (`PETA_LAYAR.md`). Ini 12 tangkapan layar yang sebaiknya Anda ambil. Setiap baris dikaitkan dengan *use case* dan *activity diagram* sebelumnya, supaya tiap rancangan antarmuka punya dasar yang jelas.

| No | Layar | Alamat (route) | Masuk sebagai | Kondisi yang diambil |
|---|---|---|---|---|
| 1 | Info faskes | `/faskes` | tanpa login | peta dan daftar faskes tampil, dengan data ketersediaan dan penanda "Data lama" jika ada |
| 2 | Masuk | `/login` | tanpa login | halaman kosong |
| 3 | Daftar | `/register` | tanpa login | halaman kosong |
| 4 | Beranda masyarakat | `warga.beranda` | Masyarakat | sudah ada beberapa pesanan di riwayat |
| 5 | Buat pesanan | `warga.pesanan.buat` | Masyarakat | form beserta peta lokasi jemput (ambil seluruh halaman, termasuk bagian bawah) |
| 6 | Konfirmasi pesanan | `warga.pesanan.konfirmasi` | Masyarakat | setelah form diisi |
| 7 | Lacak pesanan | `warga.pesanan.show` | Masyarakat | pesanan berstatus *dalam perjalanan*, supaya linimasa dan posisi ambulans terlihat |
| 8 | Dasbor Dinas Sosial | `admin.dashboard` | Dinkes (admin) | kartu statistik, grafik, dan tabel pesanan terbaru terisi |
| 9 | Detail pesanan | `admin.pesanan.show` | Dinkes (admin) | pesanan berstatus *menunggu* (tombol verifikasi dan tolak), atau *terverifikasi* (form penugasan) |
| 10 | Master data | `admin.ambulans.index` dan form tambahnya | Dinkes (admin) | cukup satu jenis (ambulans) sebagai wakil, karena faskes, sopir, dan petugas memakai pola yang sama |
| 11 | Dasbor petugas dan form ketersediaan | `petugas.dashboard` dan `petugas.ketersediaan.edit` | Petugas Faskes | dua tangkapan |
| 12 | Dasbor sopir | `sopir.dashboard` | Sopir | ada satu penugasan aktif, dengan tombol terima, tolak, berangkat, atau selesai |

Beberapa catatan:
- **Laporan** (`admin.laporan.index`) dan **ketersediaan admin** tidak saya masukkan sebagai wajib, karena tidak ada di activity diagram. Jika ingin lengkap sesuai *use case*, tambahkan keduanya sebagai tangkapan 13 dan 14.
- **Ukuran layar:** ambil layar 1 sampai 3 dan 8 sampai 11 dalam tampilan desktop. Layar 4 sampai 7 dan 12 lebih baik dalam tampilan ponsel (lebar sekitar 390 px), karena itu pengguna lapangan. Cukup satu ukuran per layar.
- **Hasil screenshot tidak perlu rapi atau dipotong.** Ini hanya acuan agar susunan elemen di rancangan hitam putih mirip aplikasi Anda. Kirim langsung sebagai gambar di sini.
- **Istilah di web.** Karena di aplikasi peran admin masih bernama Dinkes, tangkapan layar 8 sampai 10 akan menampilkan tulisan "Dinkes". Di rancangan antarmuka saya akan menulisnya "Dinas Sosial" agar konsisten dengan naskah. Cocokkan juga nanti dengan tampilan akhir aplikasi.

Untuk rancangannya, saya akan meniru gaya contoh Anda: bilah samping dengan logo dan menu, tabel isi, kartu ringkasan, lencana status bergaris putus-putus, dan tombol hitam, semuanya hitam putih. Format keluarannya draw.io XML, satu kode per layar, seperti diagram sebelumnya. Jika Anda lebih suka format lain, katakan saja sebelum saya mulai.
