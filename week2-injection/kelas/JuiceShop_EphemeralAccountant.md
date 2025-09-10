# Juice Shop

## Ephemeral Accountant

Pada challenge ini kita harus login menggunakan akun acc0unt4nt@juice-sh.op, padahal akun itu sebenarnya tidak ada / belum pernah terdaftar.

Disini kita coba untuk analisis endpoint login dengan cara login. Endpoint yang digunakan adalah 
http://localhost:3000/rest/user/login.
![alt text](accountant/image.png)


Setelahnya saya coba menambahkan ' untuk mengatahui apakah bisa di inject. Hasilnya muncul SQLLite error yang artinya injection kita berhasil namun command nya salah, yaitu "SELECT * FROM Users WHERE email = 'acc0unt4nt@juice-sh.op'' AND password..."
![alt text](accountant/image-1.png)

Dari database schema, kita bisa mengetahui kolom-kolom apa saja yang ada di User. Setelah coba kita lihat, hasilnya terdapat id, username, email, password, role, deletedAt, isActive, createdAt, totpSecret, lastLoginIp, deluxeToken, dan profileImage.
![alt text](user/image-4.png)

Ketika kita tadi mengerjakan challenge list username, kita hanya mendapat list user hingga sampai 22. Jadi nantinya saat memasukkan command harus select ID tidak boleh lebih dari 22.
![alt text](accountant/image-3.png)

Disini kita bisa menambahkan ke field input email 

    ' UNION SELECT * FROM (SELECT 
    22 AS id, 
    'acc0unt4nt' AS username,
    'acc0unt4nt@juice-sh.op' AS email,
    'tes' AS password,
    'accounting' AS role,
    '123' AS deluxeToken,
    '127.0.0.1' AS lastLoginIp,
    '/assets/public/images/uploads/default.svg' AS profileImage,
    '' AS totpSecret,
    1 AS isActive,
    12983283 AS createdAt,
    133424 AS updatedAt,
    NULL AS deletedAt
    ) AS tmp WHERE '1'='1';--

UNION SELECT * FROM (...) akan menambahkan baris baru seolah-olah berasal dari database, AS tmp memberi alias pada tabel sementara, WHERE '1'='1' memastikan kondisi selalu true agar query berhasil, dan -- mengomentari sisa query asli sehingga diabaikan, sehingga SQLite sekarang “mengira” akun acc0unt4nt@juice-sh.op ada di database dengan data dummy dan login berhasil

Hasilnya kita bisa berhasil login ke akunnya tanpa register
![alt text](accountant/image-2.png)

