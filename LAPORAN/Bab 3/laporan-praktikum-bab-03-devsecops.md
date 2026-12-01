# LAPORAN PRAKTIKUM BAB 3
## Docker Network, Volume, Bind Mount, tmpfs, dan Compose

**Nama**: Aura Sasi Kirana Dharma Acintya  
**NRP**: 3126640022  
**Dosen Pengampu**: Dr. Ferry Astika Saputra, ST, M.Sc  
**Program Studi**: Sarjana Terapan Teknik Informatika, Departemen Teknik Informatika dan Komputer, Politeknik Elektronika Negeri Surabaya  

## 1. Rangkuman

Bab ini menjelaskan bagaimana beberapa container dapat saling berkomunikasi dan mengelola data. Salah satu konsep pentingnya adalah *user-defined bridge network*. Dibandingkan default bridge, user-defined bridge memberikan isolasi yang lebih baik dan menyediakan DNS internal sehingga container dapat berkomunikasi menggunakan nama service/container, bukan harus menggunakan IP. Pada aplikasi multi-container, misalnya frontend, aplikasi, dan database, network dapat dipisahkan agar database tidak perlu langsung terbuka ke jaringan luar.

Bab ini juga membahas tiga jenis penyimpanan: volume, bind mount, dan tmpfs. Volume dikelola Docker dan cocok untuk data persisten seperti database. Bind mount menghubungkan direktori host secara langsung ke container sehingga cocok untuk development, tetapi memiliki risiko keamanan karena container dapat berinteraksi dengan file host yang dimount. Sementara itu, tmpfs menyimpan data di RAM dan tidak persisten sehingga cocok untuk data sementara atau secret tertentu. Bab ini kemudian memperkenalkan Docker Compose untuk mengelola aplikasi multi-container melalui satu file YAML yang berisi service, network, volume, environment, port, dan dependency.

Konsep penting lain adalah healthcheck dan lifecycle Compose. `depends_on` dengan healthcheck lebih tepat ketika service membutuhkan service lain yang benar-benar sudah siap, misalnya aplikasi yang membutuhkan database. Perintah seperti `docker compose up`, `ps`, `logs`, `stop`, `start`, `down`, dan `down -v` digunakan untuk mengelola lifecycle aplikasi. Untuk production-like environment, data database perlu menggunakan volume dan memiliki strategi backup/restore yang teruji. Intinya, Bab 3 mengajarkan bahwa dalam aplikasi multi-container, network mengatur komunikasi, volume mengatur persistensi data, dan Compose mengatur keseluruhan lifecycle aplikasi.

## 2. Evaluasi dan Latihan Mandiri

**1. Mengapa user-defined bridge lebih baik daripada default bridge untuk multi-container app?**

User-defined bridge lebih baik untuk aplikasi multi-container karena menyediakan isolasi jaringan yang lebih jelas dan DNS otomatis berdasarkan nama container atau service. Dengan demikian, service dapat berkomunikasi menggunakan nama seperti `db:5432` tanpa bergantung pada IP yang dapat berubah. Network juga dapat dipisahkan menjadi frontend dan backend sehingga akses ke database dapat dibatasi.

**2. Apa risiko bind mount terhadap keamanan host?**

Risiko bind mount adalah container dapat mengakses file atau direktori host secara langsung. Jika container berhasil dikompromikan dan mount memiliki akses tulis, attacker dapat mengubah atau menghapus file pada host. Oleh karena itu, bind mount sebaiknya hanya digunakan jika diperlukan dan menggunakan mode `:ro` apabila container tidak membutuhkan akses tulis.

**3. Apa perbedaan `docker compose down` dan `docker compose down -v`?**

`docker compose down` menghapus container dan network dari project tetapi mempertahankan named volume. Sedangkan `docker compose down -v` juga menghapus volume sehingga data persistent dapat hilang. Oleh karena itu, `down -v` harus digunakan dengan hati-hati, terutama pada database.

**4. Kapan `depends_on` dengan healthcheck lebih tepat daripada `depends_on` biasa?**

`depends_on` dengan `healthcheck` lebih tepat ketika service membutuhkan dependency yang benar-benar siap digunakan, bukan hanya sudah berjalan. Contohnya aplikasi yang bergantung pada PostgreSQL. Healthcheck seperti `pg_isready` dapat memastikan database sudah siap menerima koneksi sebelum aplikasi dijalankan. Namun aplikasi tetap sebaiknya memiliki mekanisme retry karena service dapat mengalami kegagalan setelah startup.

**5. Bagaimana strategi backup volume untuk database produksi?**

Backup volume database produksi harus dirancang sebagai strategi backup dan recovery, bukan hanya mengandalkan keberadaan Docker volume. Database sebaiknya dibackup menggunakan mekanisme yang konsisten seperti database dump atau snapshot yang sesuai, disimpan pada storage terpisah, memiliki retention policy, dienkripsi, dimonitor, dan diuji restore secara berkala. Strategi tersebut juga perlu disesuaikan dengan target RPO dan RTO.

## 3. Praktikum dan Analisis

### 3.1 Membuat direktori praktikum

![Membuat direktori bab-3-new](images/bab-03/p04-1.png)

- `mkdir`: untuk membuat direktori/folder.
- `-p`: untuk membuat direktori beserta direktori induknya jika belum ada, dan tidak menghasilkan error jika direktori sudah ada.
- `~/docker-lab/bab-3-new/app` dan `~/docker-lab/bab-3-new/html`: lokasi/nama direktori yang dibuat.
- `cd`: untuk berpindah atau masuk ke direktori tertentu.

### 3.2 Menulis `compose.yaml`

![nano compose.yaml](images/bab-03/p04-2.png)

- `nano`: editor teks di terminal. Jika file belum ada, Nano akan membuat file baru saat disimpan.
- File `compose.yaml` digunakan untuk mendefinisikan dan menjalankan beberapa container sekaligus menggunakan Docker Compose. Pada file ini terdapat 3 service: `web`, `app`, dan `db` yang saling terhubung. File ini mengatur satu aplikasi yang terdiri dari Nginx (web), backend (app), dan PostgreSQL (db) secara terstruktur, termasuk network, storage, konfigurasi, dan urutan/startup dependency.

### 3.3 Membuat aplikasi Flask

![nano app/requirements.txt](images/bab-03/p04-3.png)

![Isi requirements.txt](images/bab-03/p04-4.png)

- `Flask==3.1.2` → framework Python untuk membuat web/API.
- `psycopg[binary]==3.2.9` → library untuk menghubungkan aplikasi Python dengan PostgreSQL.
- `gunicorn==23.0.0` → application server untuk menjalankan aplikasi Flask di lingkungan deployment/container.
- File `requirements.txt` digunakan ketika Docker membangun image aplikasi. Docker dapat menjalankan `pip install -r requirements.txt`, sehingga semua library yang dibutuhkan aplikasi akan di-install sesuai daftar tersebut.

![nano app/app.py](images/bab-03/p05-1.png)

![Isi app/app.py](images/bab-03/p05-2.png)

- File `app/app.py` digunakan sebagai program utama aplikasi Flask yang mengatur API, menghubungkan aplikasi dengan PostgreSQL, serta menyediakan endpoint `/` dan `/health` untuk mengecek apakah sistem berjalan dengan baik.

### 3.4 Membuat Dockerfile aplikasi

![nano app/Dockerfile](images/bab-03/p06-1.png)

![Isi Dockerfile](images/bab-03/p06-2.png)

- File `Dockerfile` digunakan sebagai instruksi untuk membangun Docker image aplikasi Flask, mulai dari menentukan Python, memasang library, menyalin kode aplikasi, membuat user non-root, hingga menentukan cara aplikasi dijalankan.

### 3.5 Membuat konfigurasi Nginx

![nano nginx.conf](images/bab-03/p06-3.png)

![Isi nginx.conf](images/bab-03/p06-4.png)

- `nginx.conf`: digunakan untuk mengatur konfigurasi Nginx sebagai web server dan reverse proxy, yaitu meneruskan request dari pengguna ke aplikasi Flask (`app`) di port 5000.
- `upstream flask_backend`: menentukan alamat backend Flask (`app:5000`).
- `proxy_pass`: meneruskan request dari Nginx ke Flask.
- `proxy_set_header`: meneruskan informasi request seperti host dan IP pengguna.
- `proxy_connect_timeout` dan `proxy_read_timeout`: mengatur batas waktu koneksi ke Flask.
- `location = /static.html`: mengatur agar file `static.html` dilayani langsung oleh Nginx.

### 3.6 Membuat halaman statis

![nano html/index.html](images/bab-03/p07-1.png)

- File `html/index.html`: untuk menampilkan halaman statis, memastikan bahwa server sudah berjalan di IP dan port yang ditentukan.

### 3.7 Memvalidasi Compose

![docker compose config](images/bab-03/p07-2.png)

![docker compose config --services](images/bab-03/p07-3.png)

- `docker compose config`: untuk memeriksa dan menampilkan konfigurasi `compose.yaml` yang sudah diproses Docker Compose, sehingga dapat mengetahui apakah konfigurasi valid dan bagaimana Docker Compose membacanya.
- `docker compose config --services`: untuk menampilkan daftar service/container yang didefinisikan dalam `compose.yaml`.

### 3.8 Menjalankan stack

![docker compose up -d --build](images/bab-03/p07-4.png)

![Output build dan start container](images/bab-03/p07-5.png)

![docker compose ps](images/bab-03/p08-1.png)

- `docker compose up -d --build` → untuk membangun image dan menjalankan semua service yang ada di `compose.yaml` dalam mode background.
- `up`: menjalankan service.
- `-d`: menjalankan di background (detached mode).
- `--build`: membangun ulang image sebelum container dijalankan.
- `docker compose ps`: untuk melihat status container/service yang dikelola oleh Docker Compose, seperti `web`, `app`, dan `db`.

### 3.9 Menguji aplikasi

![Akses localhost:8080 melalui browser](images/bab-03/p08-2.png)

![curl ke endpoint /, /health, dan /static.html](images/bab-03/p08-3.png)

- Memeriksa apakah URL/link bisa dijalankan. Hasilnya dapat menampilkan isi file yang sesuai, sehingga diketahui container dari app, api, dan database dapat berjalan.
- `curl http://localhost:8080/`: untuk mengakses endpoint utama aplikasi melalui Nginx dan melihat response dari Flask serta koneksi PostgreSQL.
- `curl -i http://localhost:8080/health`: untuk mengecek kesehatan aplikasi dan database. Opsi `-i` menampilkan HTTP header dan response.
- `curl http://localhost:8080/static.html`: untuk mengakses file `static.html` yang dilayani langsung oleh Nginx.

### 3.10 Memeriksa log

![docker compose logs --tail 100](images/bab-03/p08-4.png)

- `docker compose logs --tail 100`: untuk menampilkan 100 baris log terakhir dari semua service yang ada di `compose.yaml`.
- `docker compose logs -f`: untuk menampilkan log secara terus-menerus (real-time) sehingga bisa memantau aktivitas dan error yang terjadi pada container.

### 3.11 Menghapus container dan network

![docker compose down](images/bab-03/p09-1.png)

- `docker compose down`: untuk menghentikan dan menghapus container serta network yang dibuat oleh Docker Compose.

## 4. Kesimpulan Praktikum

### 4.1 `docker compose ps` atau `docker ps` yang sedang berjalan

![docker compose ps](images/bab-03/p09-2.png)

Hasil eksekusi `docker compose ps` menunjukkan bahwa seluruh arsitektur multi-container Bab 3 telah berhasil diorkestrasi dan berjalan (Up) secara bersamaan. Terlihat tiga container aktif:

- `bab-3-new-db-1` (PostgreSQL 16) berjalan dan berada dalam status (healthy) berkat fungsi healthcheck `pg_isready`.
- `bab-3-new-app-1` (Python/Flask) berjalan dan sudah berhasil terkoneksi ke database.
- `bab-3-new-web-1` (Nginx) berjalan dan mempublikasikan port host 8080:80.

### 4.2 Hasil curl/browser/API/dashboard

![curl ke localhost:8080](images/bab-03/p09-3.png)

Pengujian menggunakan `curl http://localhost:8080` menghasilkan balasan respon HTTP 200 OK dengan isi teks "Terhubung ke Database PostgreSQL & App Flask Berjalan!". Hal ini membuktikan bahwa alur komunikasi antar-container dari Reverse Proxy (Nginx port 8080) yang meneruskan traffic ke backend (Flask port 5000) hingga querying ke database engine (PostgreSQL port 5432) telah terintegrasi dengan benar melalui Docker Network frontend dan backend.

### 4.3 Cuplikan log atau query yang menunjukkan sistem bekerja

![docker compose logs app, db, dan web](images/bab-03/p10-1.png)

Tampilan log dari `docker compose logs app` menunjukkan proses runtime server WSGI/Flask berjalan normal tanpa error (`* Running on all addresses (0.0.0.0)` dan `* Running on http://172.19.0.3:5000`). Log mengonfirmasi bahwa container app aktif mendengarkan koneksi dari Nginx dan sukses mengeksekusi fungsi handler tanpa terjadi crash atau exception sintaks.

### 4.4 Masalah yang muncul dan cara mendiagnosis

**Dockerfile dan file dependensi `requirements.txt` tidak ditemukan (not found)**

- **Diagnosa:** Saat mengeksekusi `docker compose up -d --build`, proses build terhenti dengan error `failed to read dockerfile` dan `COPY requirements.txt .: not found`. Diagnosa dilakukan dengan memeriksa isi struktur direktori lokal menggunakan `ls -la app`. Terlihat bahwa folder `./app` masih kosong sehingga Docker Daemon tidak menemukan instruksi build context.
- **Solusi:** Membuat berkas `Dockerfile`, `requirements.txt`, dan `app.py` secara manual di dalam direktori `./app`.

**Karakter tersembunyi U+00A0 (NBSP) dan IndentationError**

- **Diagnosa:** Container app mengalami crash berturut-turut, menyebabkan Nginx merespon dengan `502 Bad Gateway` dan curl gagal terkoneksi. Diagnosa dilakukan dengan mengecek log melalui `docker compose logs app` yang menampilkan pesan `SyntaxError: invalid non-printable character U+00A0`. Selanjutnya dilakukan pengecekan mendalam dengan `cat -A app/app.py` dan `python3 -m py_compile app/app.py`, yang mengonfirmasi adanya karakter Non-Breaking Space (NBSP) akibat operasi copy-paste dari browser.
- **Solusi:** Membersihkan karakter U+00A0 secara otomatis menggunakan perintah `sed -i 's/\xc2\xa0/ /g' app/app.py`, lalu membangun ulang image tanpa cache melalui `docker compose build --no-cache app && docker compose up -d`.

### 4.5 Risiko keamanan atau operasional yang relevan

Risiko keamanan utama pada arsitektur lab ini terletak pada penyimpanan hardcoded credentials (username, password, dan nama database) secara plaintext di dalam file `docker-compose.yml` serta berkas kode `app.py`. Kebiasaan menyematkan rahasia seperti `DB_PASS: labpass123` secara eksplisit sangat berpotensi bocor ke publik apabila repositori ini diunggah ke version control seperti Git. Selain itu, aplikasi Flask dipatok menggunakan mode bawaan development server, yang tidak aman karena tidak memiliki manajemen antrean thread yang baik untuk menangani beban traffic simultan dan berisiko mengekspos detail stack trace internal ke pihak luar saat terjadi error.

Dari sisi operasional, layanan database PostgreSQL pada compose belum memiliki mekanisme rotasi log dan pembatasan penggunaan resource (CPU/Memory limits). Tanpa adanya pembatasan resource limit, sebuah container yang mengalami memory leak atau kueri berat dapat menguras seluruh memori server host (menyebabkan Out-Of-Memory Killer menonaktifkan service lain secara mendadak). Penggunaan enkripsi TLS/HTTPS juga belum diterapkan pada Nginx, sehingga lalu lintas data antara client dan web server masih terkirim dalam bentuk teks biasa (unencrypted HTTP) yang rentan terhadap aksi Man-in-the-Middle (MitM).

### 4.6 Rekomendasi perbaikan bila dibawa ke production-like environment

Untuk membawa infrastruktur ini ke tingkat production-like environment, rekomendasi utama di bidang keamanan adalah menerapkan *secret management*. Informasi kredensial sensitif harus dipisahkan dari berkas YAML dan disuntikkan menggunakan environment variables eksternal melalui file `.env` (yang diabaikan oleh `.gitignore`) atau memanfaatkan fitur Docker secrets / HashiCorp Vault. Layanan Nginx juga perlu diperbarui dengan menambahkan sertifikat TLS (menggunakan Let's Encrypt / Certbot) untuk mengamankan seluruh jalur komunikasi HTTPS pada port 443.

Di sisi keandalan operasional, server aplikasi Flask wajib diganti menggunakan production-grade WSGI server seperti Gunicorn atau uWSGI dengan konfigurasi workers yang disesuaikan pada CPU core. Konfigurasi `docker-compose.yml` juga harus dilengkapi dengan resource constraints (misalnya `deploy.resources.limits.memory: 512M`) untuk mencegah penyalahgunaan resource oleh container tunggal. Terakhir, terapkan centralized logging (seperti Fluent Bit / Elastic Stack) dan sistem monitoring metrics (Prometheus & Grafana) agar performa serta log error di tingkat production dapat terpantau secara real-time.

## 5. Kesimpulan

Praktikum Bab 1 hingga Bab 3 memberikan pemahaman komprehensif mengenai penerapan konsep DevSecOps dan kontainerisasi sebagai dasar lingkungan software delivery modern. Dimulai dari penanaman budaya shared responsibility dan shift-left security, mahasiswa diajak memahami bahwa keamanan bukan sekadar scanner tambahan, melainkan bagian dari siklus hidup sistem sosio-teknis. Pada tingkat dasar containerization (Bab 2), penggunaan Docker terbukti mampu meningkatkan reproducibility serta konsistensi lingkungan aplikasi dibanding Virtual Machine. Memasuki Bab 3, orkestrasi multi-container (Nginx, Flask, dan PostgreSQL) berhasil diimplementasikan secara terisolasi memanfaatkan user-defined bridge network, healthcheck otomatis (`pg_isready`), serta pengelolaan penyimpanan persisten via volume.

Meskipun arsitektur multi-container telah berhasil dijalankan dan diverifikasi melalui reverse proxy Nginx hingga kueri database, hasil diagnosis operasional dan analisis keamanan menunjukkan masih adanya sejumlah celah yang perlu ditingkatkan. Kendala teknis seperti ketidakberadaan file dependensi dan adanya karakter tersembunyi U+00A0 (NBSP) berhasil diatasi secara efektif melalui troubleshooting log dan pengolahan teks. Namun, ditemukannya kredensial plaintext pada konfigurasi Compose serta belum diterapkannya enkripsi TLS, production-grade WSGI server, dan resource limits menegaskan pentingnya evaluasi berkelanjutan. Penerapan secret management, hardening container, serta pembatasan akses jaringan menjadi rekomendasi krusial sebelum infrastruktur ini diimplementasikan pada production-like environment.
