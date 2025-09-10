# Juice Shop

## Challenge Database Schema 

Pada challenge ini kita harus mendapatkan Database Schema dari website ini.

Langkah pertama yang dilakukan adalah mencoba untuk mencari endpoint yang rawan oleh sql injection, seperti search.
![alt text](database/image.png)

Ketika kita buka network, fitur search melakukan request ke API /rest/products/search?q=
![alt text](database/image-1.png)

Disini saya coba untuk melakukan request GET localhost:3000/rest/products/search?q=' dan muncul response seperti ini.
![alt text](database/image-2.png)

Saya mencoba untuk GET localhost:3000/rest/products/search?q=') di hoppscotch dan muncul SQLLite Error yang menunjukkan command sql saya salah, yaitu "SELECT * FROM Products WHERE ((name LIKE '%')%' OR description LIKE '%')%') AND deletedAt IS NULL) ORDER BY name". Disini artinya kita berhasil menginject API tersebut dan kita bisa menambahkan satu ) lagi untuk bisa mengeksekusi.
![alt text](database/image-3.png)

Di Juice Shop, query search di /rest/products/search select 9 kolom dari tabel Products. Oleh karena itu, setelah ini saat kita akan membuat query UNION SELECT, jumlah kolom yang dipakai harus sama persis (9 kolom) supaya query valid.
![alt text](database/image-4.png)

Kita coba GET http://localhost:3000/rest/products/search?q=apple')) UNION SELECT 1,2,3,4,5,6,7,8,9 FROM sqlite_master--. Hasilnya seperti ini, berhasil tanpa error artinya injection valid.
![alt text](database/image-5.png)

Karena kita harus exfiltrate database schema, oleh karena itu kita harus mengganti salah satu kolom dengan sql. Seperti http://localhost:3000/rest/products/search?q=apple')) UNION SELECT 1,2,3,4,5,6,sql,8,9 FROM sqlite_master--. Disini kita berhasil mendapatkan database schemanya.
![alt text](database/image-6.png)
![alt text](database/image-7.png)
![alt text](database/image-8.png)