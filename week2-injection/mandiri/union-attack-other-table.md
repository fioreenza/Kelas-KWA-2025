# PortSwigger

## SQL injection UNION attack, retrieving data from other tables

![alt text](image-13.png)

Lab ini memiliki kerentanan SQL Injection pada filter kategori produk, di mana hasil query ditampilkan langsung di halaman web sehingga memungkinkan serangan UNION untuk mengambil data dari tabel lain. Database memiliki tabel users dengan kolom username dan password. Untuk menyelesaikan lab, kita melakukan UNION SQL Injection untuk mengekstrak semua username dan password dari tabel users, lalu menggunakan informasi tersebut untuk login sebagai administrator.

Yang pertama ketika saya mengakses kategori, terdapat parameter. Disini bisa jadi sesuatu yang vulnerable.
![alt text](image-15.png)

Ketika kita menambahkan ', yang muncul internal server error. Yang artinya injection terjadi namun query error.
![alt text](image-14.png)

Ketika menambahkan UNION SELECT NULL, NULL--. Response tidak menghasilkan error, yang mana artinya terdapat 2 kolom.
![alt text](image-16.png)

Saya langsung mencoba dengan mengganti NULL dengan username dan password sehingga commandnya menjadi UNION SELECT username, password from users--
![alt text](image-17.png)

Hasilnya disini kita berhasil meretrieve username dan password dari administrator dan 2 kredensial lain.
![alt text](image-19.png)

Karena kita telah mendapatkan kredensial, kita bisa langsung login dan lab berhasil terselesaikan.
![alt text](image-20.png)