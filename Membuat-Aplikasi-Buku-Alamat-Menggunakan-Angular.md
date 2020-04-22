Pada kesempatan kali ini saya akan menuliskan langkah-langkah untuk membuat aplikasi buku alamat menggunakan angular dan codeigniter..

## 1. Membuat project baru
Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs. perintahnya adalah sebagai berikut 

> ng new buku-alamat

Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.

Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

Tampilannya akan seperti ini
![1](https://user-images.githubusercontent.com/62317084/79988214-91138780-84d8-11ea-9fbc-7c32b32e7ba4.JPG)

Setelah projek telah terbuat, tambahkan perintah 
> ng serve

![Capture](https://user-images.githubusercontent.com/62317084/79988419-d637b980-84d8-11ea-9d73-234cea97acbd.JPG)


## 2. Memasang template
Pada poject kali ini akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI.
jika sebelumnya masih menjalankan project tadi, maka ketik ctrl + c dan pilih y

untuk memasang template maka menggunakan perintah berikut:

> ng add @angular/material

MD memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih

![3](https://user-images.githubusercontent.com/62317084/79988238-98d32c00-84d8-11ea-9f33-f0b502a085c6.JPG)

setelah itu masukkan modul komponen pada app.module.ts

![4](https://user-images.githubusercontent.com/62317084/79988670-1b5beb80-84d9-11ea-979b-3800c696ec24.JPG)

Memasukkan komponen desain pada app.component.html

![5](https://user-images.githubusercontent.com/62317084/79988734-2b73cb00-84d9-11ea-840d-8e1fbc353c00.JPG)

## 3. Membuat Desain UI

1.Isi app.component.css seperti gambar berikut

![8](https://user-images.githubusercontent.com/62317084/79990210-f799a500-84da-11ea-82b2-133907a505d3.JPG)
 
2.Isi app.component.html seperti gambar berikut 

![10](https://user-images.githubusercontent.com/62317084/79990328-1ef07200-84db-11ea-8d43-cd1f380c9405.JPG)

3.Isi app.module.ts seperti gambar berikut 

![9](https://user-images.githubusercontent.com/62317084/79990044-c7520680-84da-11ea-9ff3-3c8e9ed7a311.JPG)

4.Untuk membuat component baru untuk mendesain dialog tambah alamat gunakan perintah ng generate component tambah-alamat. 

![13](https://user-images.githubusercontent.com/62317084/79990433-3c254080-84db-11ea-9b2a-1dc99b7a6ee2.JPG)

5.Isi app.component.ts seperti gambar berikut

![18](https://user-images.githubusercontent.com/62317084/79990566-6971ee80-84db-11ea-9e86-944a13a54092.JPG)

6. Isi app.component.html seperti gambar berikut

![17](https://user-images.githubusercontent.com/62317084/79990724-94f4d900-84db-11ea-992c-e1494a862cde.JPG)

7. Buat komponen detail-alamat. Caranya sama seperti membuat komponen tambah-alamat dengan perintah ng generate component detail-alamat. 

![20](https://user-images.githubusercontent.com/62317084/79990804-b1911100-84db-11ea-8243-d262bd33ee2d.JPG)

8.Kemudian pada detail-alamat.component.html tambahkan kode berikut. 

![21](https://user-images.githubusercontent.com/62317084/79990865-c5d50e00-84db-11ea-994b-4119bc7cf40d.JPG)

9.Import komponen detail-alamat pada app.component.ts dan tambahkan fungsi detailAlamat() seperti gambar dibawah. 

![22](https://user-images.githubusercontent.com/62317084/79991088-13517b00-84dc-11ea-9de1-daf635feed05.JPG)

10.Pada app.component.html tambahkan kode untuk memanggil fungsi detailAlamat() di list-menu.

![23](https://user-images.githubusercontent.com/62317084/79991094-151b3e80-84dc-11ea-8af8-a19b7889575f.JPG)

11.Buat komponen dialog-konfirmasi dengan perintah ng g c dialog-konfirmasi.

![24](https://user-images.githubusercontent.com/62317084/79991207-3714c100-84dc-11ea-8973-6a53df6987b2.JPG)

12.Masukkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.

![25](https://user-images.githubusercontent.com/62317084/79991286-53186280-84dc-11ea-92ee-783b743412ec.JPG)

13.Tambahkan fungsi konfirmasiHapus() pada app.component.ts dan jangan lupa import komponen DialogKonfirmasiComponent. 

![26](https://user-images.githubusercontent.com/62317084/79991293-56135300-84dc-11ea-8055-9d327e84e0be.JPG)

14.Terdapat error seperti ini pada DialogKonfirmasi.component.ts, cara memperbaikinya adalah sebagai berikut.

![27](https://user-images.githubusercontent.com/62317084/79991708-ce7a1400-84dc-11ea-8f89-86e22e95a352.JPG)

### Membuat Dialog Edit Data

1.Untuk membuat dialog edit data membutuhkan server untuk penyimpanan data. Untuk menghubungkan antara aplikasi angular dengan server akan menggunakan PHP. Sebagai media perantaranya menggunakan API. Jangan lupa untuk mengaktifkan xampp. Langkah pertama adalah install Codeigniter(framework php), lalu pindahkan folder pada htdocs xampp dan ubah nama folder tersebut menjadi rest-api.

![30](https://user-images.githubusercontent.com/62317084/79992024-2749ac80-84dd-11ea-8e9a-74f4931412ef.JPG)

2. pasang modul HTTP pada app.module.ts

![31](https://user-images.githubusercontent.com/62317084/79992030-287ad980-84dd-11ea-9b88-f41838493c26.JPG)

3.Lalu pada cmd ketikkan perintah ng g service api untuk membuat api.service.ts 

![32](https://user-images.githubusercontent.com/62317084/79992142-55c78780-84dd-11ea-85ca-3940cb5971a3.JPG)

4.Pada file api.service.ts ketikkan kode seperti gambar berikut

![34](https://user-images.githubusercontent.com/62317084/79992247-6d067500-84dd-11ea-9733-49026f4234cf.JPG)

5.Untuk memanggil data pada server tambahkan kode pada file app.component.ts

![35](https://user-images.githubusercontent.com/62317084/79992458-b3f46a80-84dd-11ea-9c36-b1729e92eb69.JPG)

6.Nyalakan apache dan mysql pada xampp, lalu Buka localhost pada browser, kemudian Buka console pada network status. Jika statusnya “OK” seperti gambar dibawah maka permintaan data dari aplikasi angular sudah berjalandan memperoleh respon dari server. 

![36](https://user-images.githubusercontent.com/62317084/79992564-dab2a100-84dd-11ea-9f02-fa2dee7ada44.JPG)

7.Kemudian buat database dengan nama buku_alamat pada phpmyadmin dengan caraa ketiikkan localhost/phpmyadmin pada browser, dilanjutkan membuat tabel alamat secara manual dengan atribut sebagai berikut.

![37](https://user-images.githubusercontent.com/62317084/79992635-f61dac00-84dd-11ea-90c1-4ce3dd9f1238.JPG)

8 .Langkah selanjutnya adala pada folder rest-api/application/config/database.php isikan buku_alamat (nama database yang telah kita buat) pada atribut database 

![38](https://user-images.githubusercontent.com/62317084/79992799-2cf3c200-84de-11ea-8a4b-7e91c9ede57c.JPG)

9.Pada api.service.ts tambahkan kode menjadi seperti berikut

![40](https://user-images.githubusercontent.com/62317084/79993276-c9b65f80-84de-11ea-9211-52ca9af87f48.JPG)

10.Ubah fungsi getData() pada file app.component.ts menjadi seperti berikut. 

![41](https://user-images.githubusercontent.com/62317084/79993387-e6eb2e00-84de-11ea-81b7-ddbc70bf41e3.JPG)
 
11.Periksa apakah data alamat yang disediakan oleh API Codeigniter telah tersedia dengan membuka console pada network

![42](https://user-images.githubusercontent.com/62317084/79993436-f66a7700-84de-11ea-8910-4463727e2094.JPG)

12.Ubah app.component.html menjadi seperti gambar berikut

![43](https://user-images.githubusercontent.com/62317084/79993573-1863f980-84df-11ea-819c-7dd04919c132.JPG)

13.Tambahkan fungsi simpan(data) pada api.service.ts 

![47](https://user-images.githubusercontent.com/62317084/79993698-3a5d7c00-84df-11ea-862d-40fd8ec2b91f.JPG)

14.Import dan tambahkan kode pada file tambah-alamat.component.ts 

![48](https://user-images.githubusercontent.com/62317084/79993785-55c88700-84df-11ea-8652-6410b5c71e2b.JPG)

15.Modifikasi tambah-alamat.component.html menjadi seperti berikut.

49](https://user-images.githubusercontent.com/62317084/79993868-6a0c8400-84df-11ea-92e2-555a5 

16.Import dan modifikasi file menjadi seperti berikut. 

![50](https://user-images.githubusercontent.com/62317084/79993990-94f6d800-84df-11ea-9798-81f4f8523e88.JPG)

17.Pada app.component.ts ubah fungsi buatAlamat(). This.dialogRef.close(true); ubah menjadi this.getData()

![51](https://user-images.githubusercontent.com/62317084/79994000-97f1c880-84df-11ea-8d02-ead96d000374.JPG)

18.Modifikasi file app.component.html untuk manampilkan detail data yang tersimpan.

![52](https://user-images.githubusercontent.com/62317084/79994106-beafff00-84df-11ea-8009-f6e572481ba1.JPG)

19.Tambahkan kode data:item pada fungsi detailAlamat(item) di file app.component.ts

![55](https://user-images.githubusercontent.com/62317084/79994481-3b42dd80-84e0-11ea-9155-6035c161d6e9.JPG) 

20.Pada detail-alamat.component.ts tambahkan kode menjadi seperti berikut. 

![56](https://user-images.githubusercontent.com/62317084/79994485-3ed66480-84e0-11ea-853e-9ab8adae766c.JPG)

21.Tambahkan kode pada detail-alamat.component.html menjadi seperti gambar berikut. 

![57](https://user-images.githubusercontent.com/62317084/79994773-92e14900-84e0-11ea-9f33-10d1e2ee27ae.JPG)

22.Tambahkan fungsi editAlamat(data) pada app.component.ts menjadi seperti gambar berikut. 

![58](https://user-images.githubusercontent.com/62317084/79994781-94ab0c80-84e0-11ea-8905-c82b1e532716.JPG)

23.Modifikasi tambah-alamat.component.ts menjadi seperti gambar berikut 

![59](https://user-images.githubusercontent.com/62317084/79994782-95dc3980-84e0-11ea-87dd-ea36625b6f80.JPG)

24.Tambahkan kode pada fungsi buatAlamat() pada app.component.ts menjadi seperti gambar berikut.

![60](https://user-images.githubusercontent.com/62317084/79995040-e5bb0080-84e0-11ea-874b-d81f0724bd68.JPG)

25.Tambahkan kode pada app.component.ts seperti gambar berikut

![61](https://user-images.githubusercontent.com/62317084/79995042-e6ec2d80-84e0-11ea-832b-806f8e886967.JPG)

26.Pastikan pada button delete telah ditambah parameter id

![62](https://user-images.githubusercontent.com/62317084/79995264-392d4e80-84e1-11ea-97ca-15e7fb8bacd6.JPG)

27.Pada api.service.ts tambahkan fungsi seperti gambar berikut.

![63](https://user-images.githubusercontent.com/62317084/79995272-3af71200-84e1-11ea-8103-10dd47c08cb8.JPG)

## 4. Mendistribusikan Aplikasi ke Website

1.Langkah terakhir adalah mendistribusikan aplikasi ke website. Jalankan perintah ng build –base-href ./ pada cmd .
kemudian pindahkan folder dist/buku-alamat ke dalam folder htdocs di xampp. Pastikan nama folder adalah buku-alamat.

![64](https://user-images.githubusercontent.com/62317084/79995277-3c283f00-84e1-11ea-98ce-6bcdd012bb78.JPG)

2.Kemudian cobalah membuka projek anda dengan alamat localhost/buku-alamat.

![65](https://user-images.githubusercontent.com/62317084/79995438-6c6fdd80-84e1-11ea-99e8-4014299ca503.JPG)