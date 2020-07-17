### Berikut adalah lanjutan dari project login form kemaren dengan menambahkan  CRUD (Create Read Update Delete)
Langsung saja kita ke langkah-langkahnya
1. Pertama kita buka Folder Controller untuk menampilkan viewnya dan kita tambahkan fungsi edit dan update di controller User. Fungsi edit
untuk menampilkan form untuk mengedit data, dan fungsi update untuk mengupdate dan 
data dari form ke database.
![image](https://user-images.githubusercontent.com/62327341/87768802-e85e9500-c846-11ea-8dcc-bec491fe3d29.png)
2. setelah itu tambahnkan juga tambah data, save, delete di user yang berguna untuk menghapus dan menambahkan data nantinya, langsung saja seperti scrip di bawah
![image](https://user-images.githubusercontent.com/62327341/87768980-222f9b80-c847-11ea-8643-cc76288101b5.png)
3. Selanjutnya kita akan membuat fungsi untuk menampilkan data yang ada di database, kita buka Folder Model dan kita tambahkan scrip di bawah di M_user
![Untitled](https://user-images.githubusercontent.com/62327341/87769467-e9dc8d00-c847-11ea-90ba-9f5904e10128.png)
4. setelah itu kita membuat halaman untuk menampilkan datanya, di folder Views buat file dengan nama user_view kemudian tambahkan kode berikut.
![Untitled](https://user-images.githubusercontent.com/62327341/87769969-8ef76580-c848-11ea-82de-59d57ff2e972.png)
5. Selanjutnya kita akan membuat view untuk menampilkan form tambah data  langsung saja di kita tulis scripnya seperti contoh di bawah, di sini saya menggunakan boostrap juga.
![Untitled](https://user-images.githubusercontent.com/62327341/87770501-4b512b80-c849-11ea-9470-ac0dfdd7e715.png)
6. selanjutnya kita buat halaman Edit, untuk menampilkan view di halaman Edit langsung saja kita tulis kode seperti di bawah.
![Untitled](https://user-images.githubusercontent.com/62327341/87770677-881d2280-c849-11ea-88a5-9d75805797eb.png)
7. dan kita membuat fungsi untuk menambah data pada model, Sekarang kita buka model yang sudah kita buat tadi yaitu M_user, kemudian disini kita akan membuat fungsi saveUser untuk menyimpan data user,fungsi untuk delete data, dan update data. Kita menggunakan query builder CI 4 seperti berikut.

![Untitled](https://user-images.githubusercontent.com/62327341/87771369-7720e100-c84a-11ea-9a0e-260058a44250.png)

8. dan terakhir kita lihat hasilnya 
* pertama kita login terlebih dahulu
![image](https://user-images.githubusercontent.com/62327341/87773286-22329a00-c84d-11ea-970a-065bd5547985.png)
* dan setelah login kita akan lihat hasil form dari database kita
![image](https://user-images.githubusercontent.com/62327341/87773443-59a14680-c84d-11ea-8adb-9eac0d51c140.png)



