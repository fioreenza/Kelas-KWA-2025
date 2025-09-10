# Juice Shop

## Challenge Database Schema 

Pada challenge ini kita harus mendapatkan List User dari website ini.

Dari challenge Database Schema, kita sudah mengetahui bahwa fitur search yang melakukan request ke API endpoint /rest/products/search?q= ini vulnerable.
![alt text](user/image.png)

Disini saya coba untuk melakukan request GET localhost:3000/rest/products/search?q=' dan muncul response seperti ini.
![alt text](database/image-2.png)

Saya mencoba untuk GET localhost:3000/rest/products/search?q=') di hoppscotch dan muncul SQLLite Error yang menunjukkan command sql saya salah, yaitu "SELECT * FROM Products WHERE ((name LIKE '%')%' OR description LIKE '%')%') AND deletedAt IS NULL) ORDER BY name". Disini artinya kita berhasil menginject API tersebut dan kita bisa menambahkan satu ) lagi untuk bisa mengeksekusi.
![alt text](database/image-3.png)

Kita coba GET http://localhost:3000/rest/products/search?q=')) UNION SELECT * FROM USERS--. Ternyata ini menghasilkan SQL Lite ERROR yang mana kita harus menyantumkan kolom dari query aslinya.
![alt text](user/image-1.png)

Di Juice Shop, query search di /rest/products/search select 9 kolom dari tabel Products. Oleh karena itu, setelah ini saat kita akan membuat query UNION SELECT, jumlah kolom yang dipakai harus sama persis (9 kolom) supaya query valid.
![alt text](database/image-4.png)

Kita coba GET http://localhost:3000/rest/products/search?q=apple')) UNION SELECT 1,2,3,4,5,6,7,8,9 FROM users--
![alt text](user/image.png)

Dari database schema, kita bisa mengetahui kolom-kolom apa saja yang ada di User. Setelah coba kita lihat, hasilnya terdapat id, username, email, password, role, deletedAt, isActive, createdAt, totpSecret, lastLoginIp, deluxeToken, dan profileImage.
![alt text](user/image-4.png)

Karena kita harus menampilkan, oleh karena itu kita harus mengganti kolom 1-9 tersebut dengan kolom yang ada di USERS. Kita coba GET http://localhost:3000/rest/products/search?q=apple'))UNION SELECT id, username, password, role, deletedAt, isActive, createdAt, email, profileImage FROM USERS--
![alt text](user/image-3.png)
![alt text](user/image-3.png)
