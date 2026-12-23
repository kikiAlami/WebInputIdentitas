# Web Form Identitas Pegawai PT SSI & JST

Formulir identitas pegawai bertahap: **Karyawan → Identitas Pasangan → Biodata Anak → Biodata Alamat**, lalu ringkasan dan pernyataan data valid. Data masuk ke Google Spreadsheet lewat Google Apps Script. Form bisa dibuka atau ditutup dari sebuah checkbox di spreadsheet.

| File | Fungsi |
|---|---|
| `index.html` | Halaman form (satu file, siap di-deploy di Vercel, Netlify, GitHub Pages, atau server sendiri) |
| `Code.gs` | Backend Google Apps Script: baca data master, simpan data identitas, status form Aktif / Tidak Aktif |

```
index.html ──GET master / status──▶ Apps Script ──▶ sheet "Master", checkbox Aktif di sheet "Identitas"
    └─────────POST cek / simpan────▶ Apps Script ──▶ sheet "Identitas"
```

## Fitur

**Alur pengisian**
1. **Karyawan:** ketik NPP. Nama, Departemen, dan Unit terisi otomatis dari sheet `Master`. Pilih jenis kelamin.
2. **Identitas Pasangan:** pilih status perkawinan (Kawin, Belum Kawin, Cerai). Jika **Kawin**, isi nama Istri (untuk Laki-laki) atau nama Suami (untuk Perempuan).
3. **Biodata Anak:** pilih jumlah anak 0 sampai 3, lalu isi nama dan status pekerjaan tiap anak (Belum Sekolah, Pelajar / Mahasiswa, Belum Bekerja, Bekerja). Langkah ini dilewati jika status **Belum Kawin**.
4. **Biodata Alamat:** isi alamat sesuai KTP. Setelah itu tampil ringkasan data dan pertanyaan "Apakah data sudah valid dan benar?". Data hanya bisa dikirim jika dijawab **Ya**.

**Aturan**
- Satu NPP satu baris. Jika NPP yang sama mengisi lagi, data sebelumnya diperbarui (tidak ada baris ganda) dan pegawai diberi pemberitahuan.
- Semua isian divalidasi lagi di server. Isian yang diawali `=`, `+`, `-`, atau `@` diberi tanda petik di depannya agar tidak terbaca sebagai rumus.

**Form Aktif / Tidak Aktif**
- Di sheet `Identitas`, sel **U1** berisi checkbox **Form Aktif?** (keterangan "Aktif" atau "Tidak Aktif" tampil di V1).
- **Dicentang (Aktif):** form tampil seperti biasa.
- **Tidak dicentang (Tidak Aktif):** form diganti tulisan bergerak **Form Ditutup**, dan server menolak pengiriman dengan pesan "Form sedang ditutup".
- Halaman yang sedang terbuka mengikuti perubahan dalam sekitar 10 detik. Pegawai yang sudah selesai mengirim tetap melihat layar "Data Identitas Terkirim".

## Yang dibutuhkan
- Akun Google (pemilik spreadsheet)
- Data pegawai (kolom: Nama, NPP, Departemen, Unit, Lokasi)
- Hosting untuk satu file HTML

## Langkah 1. Siapkan Spreadsheet dan sheet Master
1. Buat **Google Spreadsheet baru**.
2. Buat sheet bernama **`Master`** (atau biarkan `setup` membuatnya) dan tempel data pegawai mulai dari sel **A1**, termasuk baris judul. Urutan kolom: `Nama | NPP | Departemen | Unit | Lokasi`. Kolom Lokasi tidak dipakai.
3. Jika data master ada di spreadsheet lain, isi `MASTER_SS_ID` di bagian atas `Code.gs` dengan ID spreadsheet itu (bagian antara `/d/` dan `/edit` pada URL). Kosongkan untuk memakai sheet `Master` di spreadsheet ini.

## Langkah 2. Pasang backend
1. Di spreadsheet, klik **Extensions > Apps Script**.
2. Hapus kode bawaan, tempel seluruh isi `Code.gs`, lalu simpan.
3. Pilih fungsi **`setup`**, klik **Run**, lalu setujui izin (**Review permissions > Advanced > Go to ... > Allow**).

`setup` membuat sheet **`Identitas`** dengan kolom: Waktu Isi, NPP, Nama, Departemen, Unit, Jenis Kelamin, Status Perkawinan, Nama Istri / Suami, Jumlah Anak, Anak 1 sampai 3 (Nama dan Status Pekerjaan), Alamat Sesuai KTP, Data Valid, Terakhir Diubah. `setup` juga memasang checkbox Form Aktif di U1 (awalnya tercentang) dan membuat sheet `Master` kosong bila belum ada. Menjalankan `setup` ulang aman: data dan pilihan checkbox tidak direset.

> Fungsi `doGet`, `doPost`, dan fungsi lain selain `setup` dipanggil otomatis oleh sistem. Jangan dijalankan lewat tombol Run.

## Langkah 3. Deploy sebagai Web App
1. Klik **Deploy > New deployment**, pilih jenis **Web app**.
2. Isi: Execute as **Me**, Who has access **Anyone**.
3. Klik **Deploy**, lalu salin **Web app URL** (berakhiran `/exec`).

## Langkah 4. Masukkan URL ke index.html
Cari baris ini di bagian `<script>` dan ganti isinya dengan URL dari Langkah 3:

```js
const API="https://script.google.com/macros/s/.../exec";
```

## Langkah 5. Hosting
Unggah `index.html` di root proyek (Vercel, Netlify, GitHub Pages, atau server perusahaan). Tidak perlu pengaturan khusus.

## Langkah 6. Uji coba
1. Buka alamat situs. Form tampil jika checkbox U1 tercentang.
2. Ketik NPP, pastikan Nama, Departemen, dan Unit terisi otomatis.
3. Isi semua langkah sampai ringkasan, jawab **Ya**, lalu **Kirim**. Cek sheet `Identitas`.
4. Hapus centang U1, tunggu sekitar 10 detik atau muat ulang: tampil tulisan bergerak **Form Ditutup**. Centang lagi untuk membuka form.

## Penggunaan harian (admin)
- Pantau data di sheet `Identitas`. Kolom **Terakhir Diubah** menunjukkan pembaruan terakhir.
- Buka atau tutup form dengan mencentang atau menghapus centang di **U1**.
- Perbarui data pegawai langsung di sheet `Master`. Form membaca data terbaru setiap kali halaman dibuka. Urutan kolom dan baris judul jangan diubah.

## Mengubah kode backend
Setelah mengedit `Code.gs`, perubahan tidak otomatis aktif:
1. **Deploy > Manage deployments**
2. Klik ikon pensil pada deployment yang ada
3. Pada Version pilih **New version**, lalu **Deploy**

URL tidak berubah. Jangan memakai "New deployment" karena URL akan berganti.

## Pemecahan masalah
| Gejala | Penyebab dan solusi |
|---|---|
| Tulisan "Memuat form…" lama atau form tidak muncul | URL `API` salah atau deployment belum "Anyone" |
| "NPP tidak ditemukan di data master" | NPP salah ketik atau belum ada di sheet `Master` |
| NPP tidak menyarankan nama / Nama tidak terisi | Sheet `Master` kosong, kolom tidak berurutan, atau backend belum di-deploy ulang |
| "Gagal: Form sedang ditutup." | Checkbox U1 tidak dicentang. Centang untuk membuka form |
| Form tetap tampil setelah U1 dihapus centangnya | Backend belum diperbarui: tempel `Code.gs` terbaru, jalankan `setup`, lalu **New version** |
| "Tidak dapat terhubung ke server" | Koneksi bermasalah, atau deployment belum diatur "Anyone" |
| Error `TypeError` saat menjalankan fungsi selain `setup` di editor | Fungsi itu hanya dipanggil otomatis oleh sistem |

## Catatan keamanan dan batasan
- Halaman tidak memakai login. Siapa pun yang tahu alamatnya bisa membuka form, dan form memuat daftar NPP, Nama, Departemen, dan Unit dari sheet `Master` agar nama bisa terisi otomatis. Jika perlu, taruh di jaringan internal atau di belakang login perusahaan.
- Siapa pun yang mengetik NPP orang lain dapat memperbarui data orang tersebut. Admin dapat memeriksa kolom **Terakhir Diubah**.
- Data pribadi (nama pasangan, anak, alamat) tersimpan di spreadsheet Anda. Batasi akses spreadsheet hanya untuk admin yang berwenang.
- Huruf Sora dan Plus Jakarta Sans dimuat dari Google Fonts. Tanpa internet, tampilan memakai huruf bawaan sistem.
