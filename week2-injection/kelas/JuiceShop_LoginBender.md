# Juice Shop

## Challenge Login Bender

Pada challenge ini, saya harus bisa untuk login ke akun Bender.

Untuk bisa login ke akun Bender, kita harus mendapatkan email Bender. Sebenarnya cara ini sama saja seperti di challenge Login Bender. Saya mencoba untuk mencari-cari pada produk review dan saya berhasil mendapatkan emailnya yaitu bender@juice-sh.op. 
![alt text](bender/image.png)

Saya mencoba untuk memasukkan emailnya dengan password acak ke login page, disini kita mendapatkan response bahwa email dan password invalid. 
![alt text](bender/image-1.png)

Disini saya mencoba untuk memasukkan ' setelah email untuk mendapat responsenya. Hasilnya SQLLite error yang artinya command SQL berhasil dijalankan namun error dengan command yaitu "SELECT * FROM Users WHERE email = 'bender@juice-sh.op'' AND password..." yang artinya command membutuhkan password namun password salah.
![alt text](bender/image-2.png)

![alt text](bender/image-3.png)
Karena kita tidak mengetahui password Bender, saya memasukkan -- setelah tanda petik untuk comment command untuk memasukkan password.

Hasilnya saya berhasil login ke akun Bender. 
![alt text](bender/image-4.png)
![alt text](bender/image-5.png)
![alt text](bender/image-6.png)