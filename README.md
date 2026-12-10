# KAMAS - Koperasi Simpan Pinjam
MTsN 1 Ciamis, Jl. Panyingkiran No. 70, Ciamis

## 1. Buat proyek Supabase
1. Daftar di https://supabase.com, pilih **New project** (region Singapore).
2. Buka **SQL Editor**, tempel seluruh isi `supabase.sql`, klik **Run**. Jalankan sekali saja pada proyek baru.

## 2. Isi konfigurasi
Di **Project Settings > API Keys** salin Project URL dan **publishable key** ke bagian atas script `index.html`.
Publishable key boleh terlihat publik. **Jangan pernah** memasukkan secret / service_role key.

## 3. Upload ke GitHub Pages
1. Buat repository, misalnya `kamas`, lalu upload `index.html` dan `README.md`.
2. **Settings > Pages > Deploy from a branch**, pilih `main` dan `/ (root)`, lalu **Save**.
3. Alamat aplikasi: `https://NAMA-AKUN.github.io/kamas/`

## 4. Atur alamat di Supabase
Di **Authentication > URL Configuration** isi **Site URL** dan **Redirect URLs** dengan alamat GitHub Pages tersebut.

## 5. Email
Email bawaan Supabase sangat terbatas dan hanya untuk uji coba (umumnya hanya terkirim ke email anggota tim proyek).
Untuk dipakai sungguhan, pasang **Custom SMTP** di pengaturan Authentication.
Sementara belum ada SMTP, "Confirm email" boleh dimatikan; akun tetap tidak bisa melihat data sebelum diverifikasi admin.
Konsekuensinya, admin harus memastikan sendiri pemilik email sebelum memverifikasi.

## 6. Admin pertama
Daftar lewat aplikasi, lalu jalankan di SQL Editor (ganti emailnya):

```sql
update public.profiles set peran = 'admin' where email = 'email-anda@contoh.com';
```

Muat ulang aplikasi. Pengguna lain diverifikasi lewat menu **Verifikasi Pengguna**.
Bendahara dan ketua sebaiknya akun terpisah dari admin.

## 7. Daftar uji (pakai data contoh)
| Peran | Uji | Hasil yang benar |
|---|---|---|
| Belum diverifikasi | Daftar lalu masuk | Hanya pesan menunggu verifikasi |
| Admin | Verifikasi pengguna | Peran tersimpan; akun sendiri tidak bisa diubah |
| Anggota A | Masuk | Hanya simpanan dan pinjaman miliknya |
| Anggota A | Menu Verifikasi Pengguna | Menu tidak muncul |
| Bendahara / Ketua | Masuk | Ringkasan koperasi tampil |
| Admin | Data Anggota: tambah, ubah, cari | Nomor KMS-xxxx otomatis; NIP ganda ditolak |
| Bendahara / Ketua | Data Anggota | Hanya bisa melihat, tanpa tombol tambah/ubah |
| Anggota | Data Saya | Hanya data miliknya |
| Bendahara | Setor wajib dua kali untuk bulan yang sama | Yang kedua ditolak |
| Bendahara | Tarik sukarela melebihi saldo | Ditolak |
| Bendahara | Batalkan transaksi | Muncul transaksi pembalik, saldo kembali |
| Admin / Ketua | Simpanan > Buku | Hanya melihat, tanpa formulir |
| Anggota | Simpanan Saya | Hanya bukunya sendiri, bisa cetak |

Bukti anggota tidak bisa melihat data anggota lain: masuk sebagai anggota, tekan F12 > Console, jalankan
`await db.from('anggota').select('*')`. Hasilnya hanya satu baris, yaitu dirinya sendiri.

## Catatan sebelum dipakai sungguhan
- Nilai awal (pokok Rp100.000, wajib Rp50.000, jasa 1% per bulan, plafon Rp10 juta, pembagian SHU) hanya **contoh**.
  Ubah sesuai AD/ART lewat tabel `pengaturan` (layar pengaturan menyusul).
- Pengelompokan akun dan cara pengakuan jasa perlu diperiksa orang yang paham akuntansi koperasi (SAK EP).
- Pilihan `murabahah` hanya mengatur hitungan margin. Murabahah syariah mensyaratkan akad jual beli barang,
  jadi konsultasikan dengan pihak yang kompeten sebelum memakai label syariah.
- Paket gratis Supabase dapat dijeda bila lama tidak dipakai dan tidak menyediakan cadangan otomatis.
  Unduh cadangan data secara berkala.

## Tahap
1. Database, keamanan, login (selesai)
2. Data anggota (selesai; tidak perlu menjalankan ulang `supabase.sql`)
3. Simpanan, buku simpanan, kuitansi (selesai; tidak perlu menjalankan ulang `supabase.sql`)
4. Pinjaman dan potong gaji
5. Kas, jurnal, laporan, SHU (termasuk jurnal pembagian SHU), pengaturan

## Nama bendahara di kuitansi
Isi `nama_bendahara` pada tabel `pengaturan` (Supabase > Table Editor).
