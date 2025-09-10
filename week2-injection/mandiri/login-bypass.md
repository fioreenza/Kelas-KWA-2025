# PortSwigger

## SQL injection vulnerability allowing login bypass

![alt text](image-3.png)

Lab ini bertujuan untuk menemukan vulneribility di fungsi login. Untuk solvenya, kita harus melakukan SQL injection sebagai administrator.

Kita mencoba untuk login biasa dan menghasilkan response invalid.
![alt text](image-4.png)

Saya mencoba dengan cara menutup usernamenya dengan ' yang muncul internal server error. Yang artinya injection terjadi namun query error 
![alt text](image-12.png)

Lalu saya mencoba untuk comment sisanya agar command password tidak dijalankan.
![alt text](image-5.png)

Hasilnya saya berhasil solve lab login bypass
![alt text](image-6.png)