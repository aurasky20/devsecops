# LAPORAN PRAKTIKUM BAB 4
## Nginx, Apache, Flask, dan TLS dengan Docker Compose

**Nama**: Aura Sasi Kirana Dharma Acintya  
**NRP**: 3126640022  
**Dosen Pengampu**: Dr. Ferry Astika Saputra, ST, M.Sc  
**Program Studi**: Sarjana Terapan Teknik Informatika, Departemen Teknik Informatika dan Komputer, Politeknik Elektronika Negeri Surabaya  

## 1. Rangkuman

Bab ini membahas reverse proxy, komunikasi antara Nginx dan backend, TLS, isolasi service, serta logging dalam lingkungan Docker. Reverse proxy seperti Nginx berfungsi sebagai pintu masuk aplikasi yang menerima request dari client kemudian meneruskannya ke backend Flask. Pemisahan ini membuat Nginx fokus pada web server, proxy, dan keamanan koneksi, sedangkan logic aplikasi tetap ditangani oleh backend.

Bab ini juga membahas TLS termination dan end-to-end TLS. Pada TLS termination, enkripsi HTTPS berakhir di reverse proxy, sedangkan pada end-to-end TLS komunikasi dari client hingga backend tetap menggunakan TLS. Backend juga sebaiknya diisolasi menggunakan network Docker internal dan tidak mengekspos port langsung ke host, sehingga akses aplikasi harus melalui reverse proxy.

Selain itu, dibahas keamanan private key TLS dan logging. Private key yang disimpan melalui bind mount harus dilindungi dengan permission yang ketat karena merupakan informasi sensitif. Log Nginx maupun Apache digunakan untuk membantu debugging dengan mencatat request dan error, tetapi pada arsitektur reverse proxy, log Nginx juga penting untuk melihat request client, status HTTP, dan komunikasi dengan backend. Dengan demikian, penerapan reverse proxy tidak hanya mengatur lalu lintas aplikasi, tetapi juga membantu isolasi, keamanan, dan monitoring sistem.

## 2. Evaluasi dan Latihan Mandiri

**1. Mengapa reverse proxy tidak seharusnya menjalankan semua logic aplikasi?**

Reverse proxy seperti Nginx sebaiknya fokus pada menerima request, meneruskan request ke backend, TLS, dan pengaturan traffic. Logic aplikasi tetap ditangani oleh Flask/backend agar arsitektur lebih terpisah, mudah dipelihara, dan lebih aman.

**2. Apa perbedaan TLS termination dan end-to-end TLS?**

- **TLS termination**: koneksi HTTPS berhenti di reverse proxy. Dari Nginx ke backend dapat menggunakan HTTP.
- **End-to-end TLS**: komunikasi tetap menggunakan TLS dari client sampai ke backend.

Jadi, perbedaannya terletak pada apakah komunikasi reverse proxy → backend juga dienkripsi atau tidak.

**3. Bagaimana cara mengisolasi backend agar tidak langsung diakses dari host?**

Backend dapat ditempatkan pada network internal Docker dan tidak melakukan publishing port ke host. Dalam konfigurasi Bab 4, client hanya mengakses Nginx, sedangkan Nginx meneruskan request ke `app:5000` melalui network Docker. Dengan demikian, backend tidak perlu membuka port 5000 ke host.

**4. Apa konsekuensi menyimpan private key TLS di bind mount?**

Private key berada langsung pada filesystem host dan dipasang ke container. Jika permission atau konfigurasi akses tidak tepat, private key dapat terbaca atau tersalin oleh pihak/proses yang tidak seharusnya. Karena private key merupakan kredensial sensitif, penyimpanannya perlu dibatasi dengan permission yang ketat dan pengelolaan secret yang aman.

**5. Bandingkan log Nginx dan log Apache dari sisi format dan kegunaan debugging.**

| Aspek | Nginx | Apache |
|---|---|---|
| Access log | Umumnya format combined | Umumnya Common/Combined Log Format |
| Error log | Mencatat error terkait request, koneksi, proxy, dan konfigurasi | Mencatat error aplikasi web, modul, konfigurasi, dan request |
| Debugging | Berguna untuk melihat request, status HTTP, upstream/proxy, dan masalah koneksi backend | Berguna untuk melihat request, error server, modul, dan konfigurasi |
| Pada arsitektur ini | Sangat berguna untuk mengetahui apakah request berhasil diteruskan dari Nginx → Flask | Berguna jika Apache digunakan sebagai web server/reverse proxy |

## 3. Praktikum dan Analisis

### 3.1 Membuat direktori praktikum

![Membuat struktur direktori bab-4](images/bab-04/p04-1.png)

- `mkdir` → untuk membuat direktori/folder.
- `-p` → untuk membuat direktori beserta direktori induknya jika belum ada, dan tidak menghasilkan error jika direktori sudah ada.
- `~/docker-lab/bab-4` → lokasi/nama direktori yang dibuat.
- `{…}` → membuat beberapa folder sekaligus.
- `cd` → untuk berpindah atau masuk ke direktori tertentu.

### 3.2 Sertifikat TLS laboratorium

![Pembuatan sertifikat self-signed dengan openssl](images/bab-04/p04-2.png)

- `openssl` → tools untuk membuat dan mengelola sertifikat/kriptografi.
- `req` → membuat certificate request/sertifikat.
- `-x509` → menghasilkan sertifikat self-signed.
- `-nodes` → private key tidak dienkripsi dengan password.
- `-days 365` → sertifikat berlaku selama 365 hari.
- `-newkey rsa:2048` → membuat private key RSA dengan ukuran 2048 bit.
- `-keyout certs/lab.key` → menyimpan private key ke `certs/lab.key`.
- `-out certs/lab.crt` → menyimpan sertifikat ke `certs/lab.crt`.
- `-subj` → menentukan informasi identitas sertifikat, yaitu `localhost`.
- `-addext "subjectAltName=..."` → menentukan nama/alamat yang dianggap valid, yaitu `localhost` dan `127.0.0.1`.
- `\` → melanjutkan perintah ke baris berikutnya.
- `chmod` → mengubah permission file.
- `600` → hanya pemilik file yang dapat membaca dan menulis private key.
- `644` → pemilik dapat membaca dan menulis, sedangkan pengguna lain hanya dapat membaca sertifikat.

### 3.3 File `compose.yaml`

![nano compose.yaml](images/bab-04/p05-1.png)

![Isi compose.yaml](images/bab-04/p05-2.png)

- `nano`: editor teks di terminal. Jika file belum ada, Nano akan membuat file baru saat disimpan.
- File `compose.yaml` digunakan untuk mengorkestrasi Nginx, Apache, dan Flask dalam satu jaringan Docker, sekaligus mengatur HTTPS/TLS, port, konfigurasi, logging, healthcheck, dan dependency antar-service.

### 3.4 File `nginx/conf/default.conf`

![nano nginx/conf/default.conf](images/bab-04/p06-1.png)

![Isi default.conf](images/bab-04/p06-2.png)

- File `default.conf` digunakan untuk mengatur perilaku Nginx sebagai reverse proxy, termasuk routing request ke Apache/Flask dan pengaturan HTTPS/TLS.
- `upstream apache_backend` → menentukan backend Apache pada `apache-web:80`.
- `upstream flask_backend` → menentukan backend Flask pada `flask-app:5000`.
- `listen 80` → menerima koneksi HTTP.
- `listen 443 ssl` → menerima koneksi HTTPS.
- `return 301 https://...` → mengarahkan HTTP ke HTTPS.
- `ssl_certificate` → menentukan lokasi sertifikat TLS.
- `ssl_certificate_key` → menentukan lokasi private key TLS.
- `ssl_protocols TLSv1.2 TLSv1.3` → menentukan versi TLS yang digunakan.
- `add_header` → menambahkan security headers seperti `X-Frame-Options` dan `X-Content-Type-Options`.
- `location /` → request biasa diteruskan ke Apache (`proxy_pass http://apache_backend`).
- `location /api/` → request API diteruskan ke Flask (`proxy_pass http://flask_backend/`).
- `proxy_set_header` → meneruskan informasi seperti host dan IP client ke backend.

### 3.5 File `apache/sites/index.html`

![nano apache/sites/index.html](images/bab-04/p07-1.png)

![Isi index.html](images/bab-04/p07-2.png)

- File `index.html` digunakan sebagai halaman website untuk menguji koneksi Nginx → Apache serta menyediakan akses ke Flask API.

### 3.6 File `app/requirements.txt`

![nano app/requirements.txt](images/bab-04/p07-3.png)

![Isi requirements.txt](images/bab-04/p07-4.png)

- File `requirements.txt` digunakan untuk mencantumkan library Python yang dibutuhkan oleh aplikasi Flask.
- `Flask==3.1.2` → framework untuk membuat aplikasi/API.
- `gunicorn==23.0.0` → server untuk menjalankan aplikasi Flask.

### 3.7 File `app/app.py`

![nano app/app.py](images/bab-04/p07-5.png)

![Isi app.py](images/bab-04/p08-1.png)

- File `app.py` digunakan sebagai program utama Flask API yang menerima request dari Nginx dan memberikan response dalam format JSON.
- `Flask` → membuat aplikasi web/API.
- `jsonify` → menghasilkan response JSON.
- `request` → mengambil informasi dari request, seperti header.
- `@app.get("/")` → endpoint utama untuk menguji apakah Flask dapat diakses melalui Nginx.
- `X-Forwarded-Proto` → mengecek protokol yang digunakan client saat melewati Nginx, misalnya `https`.
- `@app.get("/health")` → endpoint untuk mengecek kesehatan Flask.

### 3.8 File `app/Dockerfile`

![nano app/Dockerfile](images/bab-04/p08-2.png)

![Isi Dockerfile](images/bab-04/p08-3.png)

- File `Dockerfile` digunakan sebagai instruksi untuk membangun Docker image aplikasi Flask, termasuk menyiapkan Python, meng-install dependency, menyalin kode aplikasi, dan menentukan cara aplikasi dijalankan.
- `FROM python:3.12-slim` → menggunakan Python 3.12 dengan image yang lebih ringan.
- `WORKDIR /app` → menentukan `/app` sebagai direktori kerja.
- `COPY requirements.txt .` → menyalin file dependency ke container.
- `RUN pip install ...` → meng-install library Flask dan Gunicorn.
- `COPY app.py .` → menyalin kode aplikasi ke container.
- `RUN useradd ...` → membuat user khusus `appuser`.
- `USER appuser` → menjalankan aplikasi sebagai non-root user untuk meningkatkan keamanan.
- `EXPOSE 5000` → mendokumentasikan port aplikasi Flask.
- `CMD [...]` → menjalankan Flask menggunakan Gunicorn pada port 5000.

### 3.9 Validasi

![find dan docker compose config](images/bab-04/p09-1.png)

![docker compose config --services](images/bab-04/p09-2.png)

- `find . -maxdepth 3 -type f | sort` → menampilkan daftar file dalam folder saat ini beserta subfolder maksimal 3 tingkat, kemudian mengurutkannya secara alfabetis.
  - `find .` → mencari mulai dari direktori saat ini.
  - `-maxdepth 3` → maksimal 3 tingkat folder.
  - `-type f` → hanya menampilkan file.
  - `| sort` → mengurutkan hasil.
- `docker compose config` → memeriksa dan menampilkan konfigurasi `compose.yaml` yang telah diproses Docker Compose, sekaligus membantu memastikan konfigurasi valid.
- `docker compose config --services` → menampilkan daftar service yang didefinisikan dalam `compose.yaml`.

### 3.10 Build dan menjalankan stack

![docker compose up -d](images/bab-04/p10-1.png)

![docker compose ps](images/bab-04/p10-2.png)

- `docker compose up -d --build` → membangun image dan menjalankan semua service dari `compose.yaml` di background.
  - `up` → menjalankan service.
  - `-d` → menjalankan di background (detached mode).
  - `--build` → membangun ulang image sebelum dijalankan.
- `docker compose ps` → melihat status container/service yang sedang dijalankan oleh Docker Compose, seperti `proxy`, `apache-web`, dan `flask-app`.

### 3.11 Pengujian cepat

![curl -I http://localhost:8080/ (redirect 301)](images/bab-04/p10-3.png)

![curl -k -i https://localhost:8443/ (halaman Apache)](images/bab-04/p10-4.png)

![curl -k https://localhost:8443/api/ (JSON Flask)](images/bab-04/p10-5.png)

![curl /api/health dan openssl s_client](images/bab-04/p11-1.png)

- `curl -I http://localhost:8080/` → mengecek apakah HTTP mengarahkan client ke HTTPS. Opsi `-I` hanya menampilkan HTTP header.
- `curl -k -i https://localhost:8443/` → menguji halaman Apache melalui Nginx menggunakan HTTPS.
  - `-k` → mengabaikan verifikasi sertifikat karena menggunakan self-signed certificate.
  - `-i` → menampilkan header dan isi response.
- `curl -k https://localhost:8443/api/` → menguji Flask API melalui Nginx menggunakan HTTPS.
- `curl -k -i https://localhost:8443/api/health` → mengecek kondisi Flask melalui endpoint `/health` dan melihat HTTP status serta response.
- `openssl s_client -connect localhost:8443 -servername localhost -brief </dev/null` → memeriksa koneksi dan informasi TLS pada HTTPS Nginx.
  - `-connect localhost:8443` → menghubungkan ke server HTTPS.
  - `-servername localhost` → mengirim nama server melalui SNI.
  - `-brief` → menampilkan informasi TLS secara ringkas.
  - `</dev/null` → membuat OpenSSL tidak menunggu input dari terminal.

### 3.12 Pemeriksaan isolasi

![docker network inspect bab-4_web-net](images/bab-04/p11-2.png)

![Nginx mengakses Apache dan Flask lewat network Docker](images/bab-04/p12-1.png)

- `docker network inspect bab-4_web-net` → melihat detail jaringan Docker `web-net`, termasuk container yang terhubung ke jaringan tersebut dan konfigurasi network.
- `docker compose exec proxy wget -qO- http://apache-web/` → menguji apakah container Nginx (`proxy`) dapat berkomunikasi dengan Apache melalui network Docker.
  - `exec proxy` → menjalankan perintah di dalam container `proxy`.
  - `wget` → mengakses URL.
  - `-qO-` → menampilkan hasil response tanpa informasi tambahan.
- `docker compose exec proxy wget -qO- http://flask-app:5000/health` → menguji apakah Nginx (`proxy`) dapat berkomunikasi dengan Flask melalui network Docker dan memastikan endpoint `/health` memberikan response.

### 3.13 Log

![docker compose logs proxy, apache-web, dan flask-app](images/bab-04/p12-2.png)

![Access log dan error log Nginx](images/bab-04/p12-3.png)

- `docker compose logs proxy` → melihat log container Nginx (`proxy`), termasuk request atau error yang terjadi pada reverse proxy.
- `docker compose logs apache-web` → melihat log container Apache, sehingga dapat mengetahui aktivitas dan error pada web server Apache.
- `docker compose logs flask-app` → melihat log container Flask, termasuk aktivitas aplikasi dan error pada backend.
- `tail -n 20 logs/nginx/access.log` → menampilkan 20 baris terakhir access log Nginx, berisi catatan request yang diterima, seperti URL dan status HTTP.
- `tail -n 20 logs/nginx/error.log` → menampilkan 20 baris terakhir error log Nginx, yang berguna untuk mengetahui error atau masalah pada Nginx.

### 3.14 Mematikan container

![docker compose down](images/bab-04/p13-1.png)

- `docker compose down`: untuk menghentikan dan menghapus container serta network yang dibuat oleh Docker Compose.

### 3.15 Checklist PASS

- [x] `docker compose config` tidak menghasilkan galat.
- [x] `flask-app` berstatus healthy.
- [x] HTTP port 8080 menghasilkan redirect 301.
- [x] HTTPS port 8443 menampilkan halaman Apache.
- [x] `/api/` menghasilkan JSON Flask.
- [x] TLS 1.2 atau TLS 1.3 berhasil dinegosiasikan.
- [x] Apache dan Flask tidak memiliki published port.
- [x] Request tercatat pada access log Nginx.

## 4. Peta Konsep

### 4.1 Perbandingan arsitektur Apache dan Nginx

![Perbandingan arsitektur Apache HTTPD dan Nginx](images/bab-04/p14-1.png)

| Aspek arsitektur | Apache HTTPD | Nginx |
|---|---|---|
| Model eksekusi | Process/Thread-per-Request (satu thread/proses dialokasikan khusus untuk tiap koneksi) | Event-Driven & Asynchronous (satu worker process menangani ribuan koneksi secara non-blocking via event loop) |
| Karakteristik resource | Membutuhkan lebih banyak memory (RAM) saat jumlah concurrent connection membengkak | Sangat efisien dan konsumsi memory tetap stabil meski melayani ribuan koneksi simultan |
| Peran utama di lab/produksi | Origin server, pemrosesan statis/dinamis, kompatibilitas `.htaccess` & virtual host | Reverse proxy, TLS termination, load balancer, & penyaji file statis berkecepatan tinggi |
| Penyimpanan konfigurasi | `/usr/local/apache2/conf` | `/etc/nginx` |
| Document root default | `/usr/local/apache2/htdocs` | `/usr/share/nginx/html` |

### 4.2 Cara menyimpan private key

![Peta konsep penyimpanan private key TLS](images/bab-04/p15-1.png)

1. **Dilarang simpan di image/repository**
   - Aturan utama: private key (`lab.key`) tidak boleh dimasukkan/dihardcode ke dalam Dockerfile atau di-commit ke repositori Git.
   - Pencegahan: tambahkan file `.key` ke `.gitignore` agar tidak sengaja terdorong ke repositori.
2. **Mount read-only saat runtime**
   - Implementasi: pasang direktori sertifikat ke dalam container `proxy` saat runtime menggunakan bind mount dengan opsi read-only (`:ro`) di `compose.yaml`.
   - Contoh: `- ./certs:/etc/nginx/certs:ro`.
3. **Hak akses minimum pada host**
   - Keamanan file: `lab.key` harus diberi izin akses yang sangat ketat.
   - Perintah: jalankan `chmod 600 certs/lab.key` pada sistem host agar hanya pemilik file (owner) yang dapat membaca dan menulis file tersebut.
4. **Pengelolaan secret di lingkungan produksi**
   - Praktik lanjutan: untuk lingkungan produksi (bukan sekadar lab/simulasi), gunakan mekanisme penanganan rahasia yang aman seperti Docker Secrets, HashiCorp Vault, atau Secret Manager.

### 4.3 Peta konsep hasil praktikum

![Workflow Bab 4: reverse proxy dan TLS](images/bab-04/p16-1.png)

1. **Permintaan dari klien (external request)**
   - Akses HTTP (`:8080`): jika klien mengakses `http://localhost:8080`, Nginx menerima permintaan ini dan langsung memberikan respon Redirect 301 untuk memaksa klien menggunakan HTTPS.
   - Akses HTTPS (`:8443`): klien melakukan TLS handshake di port 8443. Nginx melakukan TLS termination menggunakan sertifikat `lab.crt` dan `lab.key`.
2. **Pemrosesan di Nginx reverse proxy (`proxy`)**
   - Nginx menyisipkan header terpercaya seperti `X-Forwarded-For`, `X-Forwarded-Proto` (HTTPS), dan `X-Real-IP`.
   - Nginx mengevaluasi route/path dari URL yang diminta.
3. **Routing dan pembagian tugas backend**
   - Jalur halaman utama (`/`): diteruskan via internal network ke container `apache-web:80` untuk menyajikan file HTML statis (`index.html`).
   - Jalur API (`/api/`): diteruskan via internal network ke container `flask-app:5000` untuk menjalankan aplikasi Python/Gunicorn.
4. **Isolasi jaringan dan keamanan (`web-net`)**
   - Seluruh komunikasi antara Nginx, Apache, dan Flask berlangsung di dalam jaringan bridge internal `web-net`.
   - Container Apache dan Flask tidak mempublikasikan port ke luar host, sehingga tidak dapat diakses langsung oleh pihak luar tanpa melewati Nginx.

## 5. Kesimpulan

Berdasarkan materi dan hasil praktikum Bab 4, dapat disimpulkan bahwa reverse proxy Nginx dapat digunakan untuk mengatur lalu lintas antara client, Apache sebagai web server, dan Flask sebagai backend. Implementasi berhasil menerapkan HTTPS dengan TLS, redirect HTTP ke HTTPS, routing `/` ke Apache dan `/api/` ke Flask, serta health check dan logging untuk membantu monitoring dan debugging.

Hasil praktikum menunjukkan seluruh komponen berjalan sesuai konfigurasi, ditandai dengan status Flask healthy, redirect HTTP 301, halaman Apache yang dapat diakses melalui HTTPS, response JSON dari Flask, TLS yang berhasil dinegosiasikan, serta request yang tercatat pada access log Nginx. Selain itu, Apache dan Flask tidak mempublikasikan port langsung ke host sehingga komunikasi backend tetap melalui jaringan Docker `web-net`, sesuai prinsip isolasi dan keamanan yang dibahas pada Bab 4.
