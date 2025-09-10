# Juice Shop

## Challenge Login Jim

Pada challenge ini, saya harus bisa untuk login ke akun Jim.

Untuk bisa login ke akun Jim, kita harus mendapatkan email Jim. Saya mencoba untuk mencari-cari pada produk review dan saya berhasil mendapatkan emailnya yaitu jim@juice-sh.op. 
![alt text](jim/image.png)

Saya mencoba untuk memasukkan emailnya dengan password acak ke login page, disini kita mendapatkan response bahwa email dan password invalid. 
![alt text](jim/image-1.png)

Disini saya mencoba untuk memasukkan ' setelah email untuk mendapat responsenya. Hasilnya SQLLite error yang artinya command SQL berhasil dijalankan namun error dengan command yaitu "SELECT * FROM Users WHERE email = 'jim@juice-sh.op'' AND password..." yang artinya command membutuhkan password namun password salah.
![alt text](jim/image-3.png)

Karena kita tidak mengetahui password Jim, saya memasukkan -- setelah tanda petik untuk comment command untuk memasukkan password.
![alt text](jim/image-2.png)

Hasilnya saya berhasil login ke akun Jim. 
![alt text](jim/image.png)
![alt text](jim/image-4.png)
![alt text](jim/image-6.png)

