# Juice Shop

## Challenge Login Admin

Pada challenge ini, saya harus bisa untuk login ke akun admin.

![alt text](admin/image.png)
Langkah pertama, yang dilakukan adalah menuju ke login page. Saat di login page saya mencoba untuk mengetikkan tanda petik (') dan password acak. Di SQL injection, ini adalah cara basic pertama yang bisa dilakukan untuk mengatahui apakah input field ini bisa diinject atau tidak.

![alt text](admin/image-2.png)
Langkah kedua, adalah mencoba untuk lihat network untuk mengetahui respons apa yang dikeluarkan. Response menunjukkan SQLLITE error. Ini menunjukkan bahwa field input berhasil di inject dan memunculkan SQL "SELECT * From Users WHERE email ''' AND password..."

![alt text](admin/image-3.png)
Langkah ketiga, saya mencoba untuk menambahkan tanda petik (') dengan OR true. Hasilnya masih SQLLITE error namun command sql berubah sesuai input yaitu "SELECT * From Users WHERE email ''' OR true' AND password...". Hal ini menunjukkan bahwa password masih bisa diinput disini dan passwordnya salah.
![alt text](admin/image-4.png)


![alt text](admin/image-5.png)
Langkah keempat, saya mencoba untuk menambahkan -- pada ' OR true--. Hal ini akan membuat input password selanjutnya akan tercomment dan langsung menjalankan command "SELECT * From Users WHERE email ''' OR true--' AND password...". Sehingga input tidak membutuhkan password

Hasilnya saya berhasil login ke akun admin.
![alt text](admin/image-7.png)
![alt text](admin/image-8.png)
![alt text](admin/image-6.png)