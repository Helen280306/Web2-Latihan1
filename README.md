**Eksperimen 1: Session Cookie vs Persistent Cookie** <br>

sessionTest : ada <br>
persistentTest: ada <br>

**Eksperimen 2: Path Restriction** <br>

| **Halaman**                   | **cookieRoot** | **cookieAdmin** | <br>
| `/index.html`                 | **muncul**     | **tidak muncul**| <br>
| `/admin/index.html`           | **muncul**     | **muncul**      | <br>
| `/admin/dashboard/index.html` | **muncul**     | **muncul**      | <br>

Cookie dengan Path=/admin akan dikirim ke:
- /admin ✓ atau ✗? ✓ 
- /admin/dashboard ✓ atau ✗? ✓ 
- /profile ✓ atau ✗? ✗
- / ✓ atau ✗? ✗


**Eksperimen 3: Secure Flag**

Cookie Secure tersimpan di localhost HTTP? Ya <br>

Mengapa tidak bisa tersimpan? Karena browser mengizinkan localhost sebagai secure context untuk development, sehingga cookie Secure masih bisa disimpan meskipun menggunakan HTTP.

**Pertanyaan Refleksi** <br>
**1. Mengapa session cookie (tanpa Max-Age) berguna untuk login?** <br>
     Karena session cookie hanya berlaku selama browser masih terbuka, sehingga status login otomatis berakhir ketika browser ditutup. Ini membuat login lebih aman, terutama di komputer bersama atau publik, karena akun tidak tetap login setelah sesi selesai. <br>
**2. Jika kamu membuat aplikasi e-commerce, atribut apa yang akan kamu gunakan untuk cookie session ID? Jelaskan alasannya.** <br>
     Secure. Alasan: Memastikan cookie hanya dikirim melalui HTTPS, melindungi session ID dari penyadapan (sniffing) di jaringan. <br>
**3. Apa risiko keamanan jika cookie session TIDAK menggunakan HttpOnly?** <br>
     Jika cookie session tidak memakai atribut HttpOnly, maka JavaScript dapat membaca dan mencuri cookie tersebut, sehingga membuka celah Session Hijacking. <br>
**4. Kapan sebaiknya menggunakan Expires vs Max-Age?** <br>
     Max-Age sebaiknya digunakan pada aplikasi modern karena menentukan masa berlaku cookie berdasarkan durasi waktu dalam detik sejak cookie dibuat, sehingga lebih akurat dan tidak dipengaruhi oleh perbedaan atau kesalahan pengaturan jam pada perangkat pengguna. Sementara itu, Expires digunakan ketika diperlukan kompatibilitas dengan browser lama karena menentukan waktu kedaluwarsa cookie menggunakan tanggal dan waktu absolut. Dalam praktik terbaik, Max-Age lebih direkomendasikan untuk keandalan dan keamanan, sedangkan Expires dapat ditambahkan sebagai pelengkap jika aplikasi harus mendukung sistem atau browser lama. <br>
**5. Apa yang terjadi jika Domain cookie di-set ke .example.com?** <br>
     Jika Domain cookie di-set ke .example.com, maka cookie tersebut akan dikirim ke semua subdomain dari example.com, seperti www.example.com, shop.example.com, dan admin.example.com, selain juga ke domain utama example.com itu sendiri. Dengan pengaturan ini, cookie dapat digunakan bersama antar subdomain, misalnya untuk single sign-on (SSO) atau berbagi status login. Namun, risikonya adalah jika salah satu subdomain kurang aman, maka cookie tersebut berpotensi disalahgunakan, sehingga pengaturan domain luas seperti ini harus digunakan dengan hati-hati. <br>