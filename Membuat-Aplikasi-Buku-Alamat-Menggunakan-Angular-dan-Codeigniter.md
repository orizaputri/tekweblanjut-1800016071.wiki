1.	Langkah pertama yaitu membuat projek baru angular dengan perintah **ng new buku-alamat**. Lalu setelah itu gunakan perintah **cd /path/to/folder** untuk masuk ke dalam projek yang sudah dibuat. Lalu tuliskan perintah **ng serve** untuk membuka pada localhost:4200. 
![tekweb3 1](https://user-images.githubusercontent.com/62321065/79868514-36abf580-840a-11ea-9d60-31bde77526ad.png)
![tekweb3 2](https://user-images.githubusercontent.com/62321065/79868521-390e4f80-840a-11ea-81fa-9e1eb4893174.png)

2.	Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah **ng add @angular/material** lalu pilih tema yang sudah di siapkan. Apabila sudah maka masukkan komponen material desain ke dalam **app.module.ts** dan masukkan komponen desain pada **app.component.html**
![tekweb3 3](https://user-images.githubusercontent.com/62321065/79868528-3ad81300-840a-11ea-97c2-f15352462a9c.png)

3.	Lalu untuk menambahkan tombol Buku Alamat kita dapat menambahkan CSS ke **app.component.scss**, modul komponen Button pada **app.module.ts** dan tambahkan button pada **app.component.html** di dalam toolbar.

4.	Untuk membuat Card Daftar Alamat dapat memasukkan komponen Card, List, dan Icon ke dalam **app.module.ts**, membuat desain card pada **app.component.html** dengan meletakkan gambar dengan nama Avatar.png pada src/assets lalu menambahkan CSS pada **app.component.scss**  CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah. Lalu membuat List Menu dapat menambahkan pada **app.module.ts** dan **app.component.html**
![tekweb3 18](https://user-images.githubusercontent.com/62321065/79870284-f437e800-840c-11ea-9d69-710d32cf1996.png)


5.	Untuk dialog Penambahan Alamat dapat menambahkan modul MatDialog, MatFormField, dan MatInput pada **app.module.ts**, membuat Component baru untuk membuat desain dialog dengan perintah **ng generate component tambah-alamat**, lalu sistem anular dapat menambahkan secara otomatis kode baru pada **app.module.ts** dan pada bagian EntryComponents tambahkan TambahAlamatComponent, membuat desain HTML untuk menambahkan alamat baru pada file **tambah-alamat/tambah-alamat.component.html**, menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts**
![tekweb3 19](https://user-images.githubusercontent.com/62321065/79870666-8213d300-840d-11ea-90dc-6d6223037ee1.png)
![tekweb3 4](https://user-images.githubusercontent.com/62321065/79870686-8a6c0e00-840d-11ea-9fd9-e630b9cb6374.png)

6.	Membuat Dialog Detail Alamat dapat emmbuat komponennya terlebih dahulu dengan perintah **ng generate component detail-alamat** lalu tambahkan kode HTML pada **detail-alamat.component.html**. Untuk membuat Dialog Konfirmasi Hapus Data dengan membuat komponen dialog-konfirmasi dengan perintah **ng g c dialog-konfirmasi**, menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file **app.module.ts**, import komponen DialogKonfirmasiComponent pada **app.component.ts** dan tambahkan fungsi untuk menampilkan dialog, lalu tambahkan kode HTML pada file **dialog-konfirmasi/dialog-konfirmasi.html**, dan menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
![tekweb3 20](https://user-images.githubusercontent.com/62321065/79871239-44fc1080-840e-11ea-90fc-91f46cc919dd.png)
![tekweb3 5](https://user-images.githubusercontent.com/62321065/79871812-24808600-840f-11ea-8c04-5d739830daff.png)

7.	Membuat API menggunakan Codeigniter dengan menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api. Mengatur Koneksi HTTP Angular sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular. Pertama, kita perlu untuk memasang modul HTTP pada **app.module.ts**, membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal dengan perintah **ng g service api** selanjutnya membuat fungsi pada **api.service.ts** dan **app.component.ts**. Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network.

8.	Menampilkan Data Server, langkah pertama yaitu menyediakan data pada API dengan membuka localhost/phpmyadmin lalu membuat database baru dengan nama buku_alamat. Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada **application/config/database.php** dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama. Berikutnya buka file **application/controllers/Api.php** yang ada pada aplikasi API Codeigniter. Untuk Menampilkan Data pada Aplikasi Angular pertama update file **api.service.ts**, **app.component.ts** lalu jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser, dan update file **app.component.html**.
![tekweb3 7](https://user-images.githubusercontent.com/62321065/79873514-67435d80-8411-11ea-83f3-5a80be177b64.png)

9.	Menambahkan Data Baru, buka kembali file **api.service.ts** dan sesuaikan kode, buka file **tambah-alamat.component.ts**, **tambah-alamat.component.html**, lalu tambahkan modul Form pada **app.module.ts**. Membuat List Daftar Alamat Otomatis Diperbarui, setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file **app.component.ts**.

10.	Menampilkan Data, pertama sesuaiakan trigger pada tombol yang membuka dialog detail data pada file **app.component.html**, kedua buka file **app.component.ts**, **detail-alamat.component.ts** dan **detail-alamat.component.html**.


11.	Memperbarui Data, untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut: Pertama, buka file **app.component.html** dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)). Kedua, sesuaikan kode pada **app.component.ts**. Ketiga, sesuaikan file **tambah-alamat.component.ts**.

12.	Menghapus Data, Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada **app.component.ts**. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.


13.	Mendistribusikan Aplikasi ke Website, semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini: **ng build –base-href ./**. Perintah tersebut akan menciptakan folder dist pada proyek Angular. File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
![tekweb3 16](https://user-images.githubusercontent.com/62321065/79875220-8a6f0c80-8413-11ea-9836-0d94db8fba5f.png)
![tekweb3 17](https://user-images.githubusercontent.com/62321065/79875223-8b07a300-8413-11ea-9c6b-39a1ee14072e.png)




***

**Isi Dari File**
1. app.module.ts
![image](https://user-images.githubusercontent.com/62321065/79876702-91971a00-8415-11ea-86bc-c9606d78d76a.png)
![image](https://user-images.githubusercontent.com/62321065/79876726-99ef5500-8415-11ea-9381-4fba079f1a33.png)
2. app.component.html 
![image](https://user-images.githubusercontent.com/62321065/79876951-dcb12d00-8415-11ea-862b-6301f6417713.png)
![image](https://user-images.githubusercontent.com/62321065/79877002-e76bc200-8415-11ea-9738-6ac12d18d239.png)
3. tambah-alamat.component.html
![image](https://user-images.githubusercontent.com/62321065/79877143-1124e900-8416-11ea-9a5e-8887a4534a7b.png)
![image](https://user-images.githubusercontent.com/62321065/79877161-17b36080-8416-11ea-805a-ae25073c1196.png)
4. app.component.scss
![image](https://user-images.githubusercontent.com/62321065/79877271-3f0a2d80-8416-11ea-98fb-5dbfca2849fd.png)
5. app.component.ts
![image](https://user-images.githubusercontent.com/62321065/79877375-5b0dcf00-8416-11ea-818f-a359d0e9a2b5.png)
![image](https://user-images.githubusercontent.com/62321065/79877403-64973700-8416-11ea-879e-2d9cd7c93a13.png)
![image](https://user-images.githubusercontent.com/62321065/79877427-695beb00-8416-11ea-97b3-0384742ad313.png)
6. detail-alamat.component.html
![image](https://user-images.githubusercontent.com/62321065/79877535-898baa00-8416-11ea-98c0-53d496b7f590.png)
7. dialog-konfirmassi.component.html
![image](https://user-images.githubusercontent.com/62321065/79877615-a3c58800-8416-11ea-8806-f1dcda1bf52d.png)
8. dialog-konfirmasi.component.ts
![image](https://user-images.githubusercontent.com/62321065/79877702-c5bf0a80-8416-11ea-8774-fedec2d1fde0.png)
9. api.service.ts
![image](https://user-images.githubusercontent.com/62321065/79877790-e25b4280-8416-11ea-83d1-39760eb13481.png)
10. database.php
![image](https://user-images.githubusercontent.com/62321065/79877950-0dde2d00-8417-11ea-8833-4292afb67c9e.png)
11. Api.php
![image](https://user-images.githubusercontent.com/62321065/79878054-2cdcbf00-8417-11ea-96b2-75fa932b3f85.png)
![image](https://user-images.githubusercontent.com/62321065/79878069-31a17300-8417-11ea-876f-f42aa2239787.png)
12. tambah-alamat.component.ts
![image](https://user-images.githubusercontent.com/62321065/79878153-50076e80-8417-11ea-9491-f657c8b16635.png)
13. detail-alamat.component.ts
![image](https://user-images.githubusercontent.com/62321065/79878247-6b727980-8417-11ea-9c99-1d2fb77b4655.png)