# Juice Shop

## NoSQL Manipulation

Pada challenge ini kita harus melakukan update multiple review secara sekaligus ke semua review.

Langkah pertama adalah saya mencoba analisis endpoint API apa yang digunakan untuk edit review, yaitu PATCH localhost:3000/rest/products/review
![alt text](nosql/image-5.png)

Disini payload yang digunakan adalah id product dan message yang baru.
![alt text](nosql/image.png)

Di backend, field id langsung dipakai di query MongoDB. Kalau kita ganti jadi operator MongoDB ($ne = not equal), query jadi:

    db.reviews.updateMany(
    { id: { $ne: null } }, 
    { $set: { message: "updated_review_text" } }
    );

Karena semua id pasti tidak sama dengan null, semua review bakal kena update.

Saya mencoba untuk mengirim request melalui repeater burpsuite dengan payload

    {
    "id": { "$ne": null },
    "message": "UPDATEEE"
    }

agar terauthenticate dan akhirnya berhasil.
![alt text](nosql/image-1.png)
![alt text](nosql/image-2.png)
![alt text](nosql/image-3.png)
![alt text](nosql/image-4.png)
