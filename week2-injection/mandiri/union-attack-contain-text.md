# PortSwigger

## SQL injection UNION attack, finding a column containing text


Lab ini memiliki kerentanan SQL Injection pada filter kategori produk, di mana hasil query ditampilkan langsung di halaman web, sehingga memungkinkan serangan UNION untuk mengambil data dari tabel lain. 

Yang pertama ketika syaya mengakses kategori, terdapat parameter. Disini bisa jadi sesuatu yang vulnerable.
![alt text](image-7.png)

Ketika kita menambahkan ', yang muncul internal server error. Yang artinya injection terjadi namun query error.
![alt text](image-8.png)

Karena disini kita tinggal mencari jumlah kolom dan meretrieve salah satu kolomnya dengan string oT7CRZ, saya berusaha untuk mencoba pakai 2 kolom dengan menambahkan ' UNION SELECT NULL, 'oT7CRZ'-- dan ' UNION SELECT 'oT7CRZ', NULL --. Namun hasil keduanya sama sama masih error.
![alt text](image-10.png)

Akhirnya disini saya mencoba untuk 3 kolom, yang pertama mencoba ' UNION SELECT 'oT7CRZ', NULL, NULL-- dan yang kedua ' UNION SELECT NULL, 'oT7CRZ', NULL--. Ternyata pada percobaan kedua saya berhasil solve.
![alt text](image-11.png)