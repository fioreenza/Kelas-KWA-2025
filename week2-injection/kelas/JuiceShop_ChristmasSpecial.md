# Juice Shop

## Challenge Christmas Special

Pada challenge ini kita harus menemukan & memesan produk “Christmas Special” di Juice Shop, yaitu produk yang bisa jadi sudah dihapus/dihidden.

Dari challenge Database Schema, kita sudah mengetahui bahwa fitur search yang melakukan request ke API endpoint /rest/products/search?q= ini vulnerable.
![alt text](christmas/image.png)

Disini saya coba untuk melakukan request GET localhost:3000/rest/products/search?q=' dan muncul response seperti ini.
![alt text](database/image-2.png)

Saya mencoba untuk GET localhost:3000/rest/products/search?q=') di hoppscotch dan muncul SQLLite Error yang menunjukkan command sql saya salah, yaitu "SELECT * FROM Products WHERE ((name LIKE '%')%' OR description LIKE '%')%') AND deletedAt IS NULL) ORDER BY name". Disini artinya kita berhasil menginject API tersebut dan kita bisa menambahkan satu ) lagi untuk bisa mengeksekusi.
![alt text](database/image-3.png)

Karena sudah bisa menginject, kita langsung saja GET api http://localhost:3000/rest/products/search?q=')) UNION SELECT * FROM PRODUCTS--. Hasilnya berupa semua produk yang ada di JuiceShop, termasuk yang sudah di delete.
![alt text](christmas/image-9.png)
![alt text](christmas/image-1.png) 

Di id 10 terdapat produk Christmas Special.
![alt text](christmas/image-2.png)

Nah karena saat kita memasukkan barang ke keranjang menggunakan api ini. 
![alt text](christmas/image-3.png)

Kita juga hanya perlu memasukan payload yaitu  basketId, productId, dan quantity.
![alt text](christmas/image-4.png)

Sehingga kita hanya perlu memanipulasi ini dengan mengubah productIdnya. Saya menggunakan burp untuk melakukan post ke endpoint /api/BasketItems dengan payload. Saya menggunakan burp agar API bisa langsung diakses dengan authentication.

    {
    "ProductId": 10,
    "BasketId": "3",
    "quantity": 1
    }

![alt text](christmas/image-5.png)

Disini terlihat sudah masuk ke cart dan langsung checkout saja.
![alt text](christmas/image-6.png)
![alt text](christmas/image-7.png)
![alt text](christmas/image-8.png)
