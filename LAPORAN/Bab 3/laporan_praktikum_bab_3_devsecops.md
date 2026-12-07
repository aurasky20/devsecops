# LAPORAN PRAKTIKUM BAB 3

## Docker Network, Volume, Bind Mount, tmpfs, dan Compose

**Nama**: Aura Sasi Kirana Dharma Acintya

**NRP**: 3126640022

**Kelas**: LJ D4 Teknik Informatika B

**Dosen Pengampu**: Dr. Ferry Astika Saputra, ST, M.Sc

## 1. Tujuan Praktikum

Praktikum Bab 3 bertujuan memahami orkestrasi aplikasi *multi-container* menggunakan Docker Compose serta pengelolaan komunikasi jaringan dan persistensi data. Melalui praktikum ini, mahasiswa diharapkan mampu:

1. Membuat dan menerapkan *user-defined bridge network* untuk segmentasi jaringan serta memanfaatkan resolusi DNS internal antar-service.

2. Membedakan karakteristik penyimpanan **volume**, **bind mount**, dan **tmpfs** dari aspek persistensi data, portabilitas, serta keamanan host.

3. Menyusun berkas deklaratif `compose.yaml` untuk mengorkestrasi arsitektur 3-lapis (*Nginx*, *Flask*, dan *PostgreSQL*) beserta pengaturan *network*, *volume*, dan *healthcheck*.

4. Mengelola siklus hidup aplikasi *multi-container* menggunakan perintah `docker compose` (`config`, `up`, `ps`, `logs`, dan `down`).

## 2. Dasar Teori Singkat

Dalam arsitektur *multi-container*, **Docker Network** berperan sebagai *boundary* arsitektur yang membentuk graf keterjangkauan antarkomponen. Penggunaan *user-defined bridge network* jauh lebih disarankan dibandingkan *default bridge* karena menyediakan isolasi jaringan yang lebih baik serta resolusi DNS internal otomatis berdasarkan nama *service* atau *container* (misalnya `app:5000` dan `db:5432`) tanpa bergantung pada alamat IP yang dinamis. Selain itu, pemisahan jaringan ke dalam zona `frontend` dan `backend` memastikan layanan database tidak terekspos secara langsung ke jaringan publik, serta mengurangi permukaan serangan (*attack surface*).

Untuk memisahkan kode aplikasi dari data yang bersifat persisten maupun sementara, Docker menyediakan tiga mekanisme utama di luar *writable layer*: **Named Volume** (dikelola langsung oleh Docker pada host, tahan melewati siklus hidup container, dan direkomendasikan untuk database), **Bind Mount** (memetakan direktori/berkas host secara langsung ke container sehingga cocok untuk konfigurasi atau pengembangan, namun berisiko terhadap host bila diberi akses tulis), serta **tmpfs** (menyimpan data sementara di memori/RAM host dan terhapus saat container berhenti). Seluruh konfigurasi *service*, *network*, *volume*, hingga ketergantungan kesiapan layanan (`depends_on` dengan `condition: service_healthy`) kemudian disatukan secara deklaratif dalam berkas `compose.yaml`.

## 3. Alat dan Lingkungan

| Komponen | Hasil Identifikasi | 
| ----- | ----- | 
| **Operating System** | Ubuntu (WSL2) | 
| **Kernel** | Linux `6.18.33.2-microsoft-standard-WSL2` | 
| **Pengguna Eksekusi** | `aura` (user non-root dalam grup `docker`) | 
| **Direktori Kerja** | `~/docker-lab/bab-3-new` | 
| **Web Server / Proxy** | `nginx:alpine` (`nginx/1.31.5`) | 
| **Backend Application** | Custom image `bab-3-new-app` (`python:3.12-slim`, Flask `3.1.2`, Gunicorn `23.0.0`) | 
| **Database Engine** | `postgres:16-alpine` (PostgreSQL `16.15`) | 
| **Tools Pengujian** | Docker Compose v2, `curl` (`8.18.0`), Web Browser | 

## 4. Langkah Praktikum

### 4.1 Persiapan Struktur Direktori

Membuat direktori kerja beserta sub-direktori untuk aplikasi Flask (`app/`) dan berkas statis Nginx (`html/`):

```bash
mkdir -p ~/docker-lab/bab-3-new/app
mkdir -p ~/docker-lab/bab-3-new/html
cd ~/docker-lab/bab-3-new
```

### 4.2 Penyusunan Aplikasi Backend (`app/`)

1. **`app/requirements.txt`**: Mendefinisikan dependensi Python yang diperlukan (`Flask==3.1.2`, `psycopg[binary]==3.2.9`, dan `gunicorn==23.0.0`).

2. **`app/app.py`**: Membuat API Flask dengan endpoint `/` untuk menguji kueri `SELECT version();` ke PostgreSQL serta endpoint `/health` untuk pemeriksaan kesehatan koneksi database.

3. **`app/Dockerfile`**: Membangun *image* aplikasi berbasis `python:3.12-slim`, memasang dependensi, membuat pengguna non-root (`appuser` dengan UID `10001`), dan menjalankan aplikasi menggunakan Gunicorn pada port `5000`.

### 4.3 Penyusunan Konfigurasi Reverse Proxy (`nginx.conf`) dan `compose.yaml`

1. **`nginx.conf`**: Mengonfigurasi Nginx sebagai *reverse proxy* yang meneruskan permintaan pada `/` ke `upstream flask_backend` (`app:5000`) dan melayani `/static.html` dari `/usr/share/nginx/html`.

2. **`compose.yaml`**: Mendefinisikan tiga *service* utama:
   - `web`: Mempublikasikan port lokal `127.0.0.1:8080:80`, melakukan *bind mount* read-only (`:ro`) untuk `html/` dan `nginx.conf`, serta terhubung ke network `frontend`.
   - `app`: Membangun *image* dari `./app`, terhubung ke network `frontend` dan `backend`, serta menunggu `db` berstatus `service_healthy`.
   - `db`: Menjalankan `postgres:16-alpine` dengan *named volume* `pg-data`, terhubung hanya ke network `backend` tanpa *published port*, serta dilengkapi *healthcheck* `pg_isready`.

### 4.4 Validasi, Eksekusi Stack, dan Cleanup

Memvalidasi sintaks konfigurasi, menjalankan seluruh layanan di latar belakang, serta membersihkan *container* dan *network* setelah pengujian selesai:

```bash
docker compose config
docker compose config --services
docker compose up -d --build
docker compose ps
docker compose logs --tail 100
docker compose down
```

## 5. Hasil Pengujian

### 5.1 Ringkasan Hasil Verifikasi

| Pemeriksaan | Hasil Aktual | Status | 
| ----- | ----- | ----- | 
| Validasi berkas `compose.yaml` | `docker compose config --services` menampilkan `db`, `app`, `web` tanpa galat | Terpenuhi | 
| Orkestrasi & status service (`docker compose ps`) | `web-1` (`Up`), `app-1` (`Up`), dan `db-1` (`Up (healthy)`) berjalan bersamaan | Terpenuhi | 
| Komunikasi end-to-end (`http://localhost:8080/`) | Mengembalikan JSON status `"ok"` beserta versi `PostgreSQL 16.15` | Terpenuhi | 
| Endpoint kesehatan (`http://localhost:8080/health`) | Mengembalikan HTTP `200 OK` dengan body `{"status":"healthy"}` | Terpenuhi | 
| Akses file statis (`http://localhost:8080/static.html`) | Mengembalikan `404 Not Found` karena file bernama `index.html` di direktori `html/` | Teridentifikasi | 
| Pemeriksaan log gabungan (`docker compose logs`) | Gunicorn, PostgreSQL, dan Nginx berjalan normal tanpa error | Terpenuhi | 

### 5.2 Bukti Eksekusi dan Output

#### A. Status Container dan Eksekusi Stack (`docker compose ps`)

Hasil eksekusi `docker compose up -d --build` berhasil membangun *image* `bab-3-new-app`, membuat volume `bab-3-new_pg-data`, serta membentuk dua jaringan terisolasi (`bab-3-new_frontend` dan `bab-3-new_backend`). Pemeriksaan melalui `docker compose ps` menunjukkan ketiga layanan aktif:

```text
aura@LAPTOP-GB29BPF9:~/docker-lab/bab-3-new$ docker compose ps
NAME              IMAGE                 COMMAND                  SERVICE   CREATED         STATUS                   PORTS
bab-3-new-app-1   bab-3-new-app         "gunicorn --bind 0.0…"   app       8 seconds ago   Up 2 seconds             5000/tcp
bab-3-new-db-1    postgres:16-alpine    "docker-entrypoint.s…"   db        8 seconds ago   Up 7 seconds (healthy)   5432/tcp
bab-3-new-web-1   nginx:alpine          "/docker-entrypoint.…"   web       8 seconds ago   Up 2 seconds             127.0.0.1:8080->80/tcp
```

#### B. Pengujian Aplikasi Melalui Browser dan `curl`

Pengujian melalui browser (`127.0.0.1:8080`) dan `curl` membuktikan bahwa alur komunikasi dari Nginx menuju Flask hingga kueri ke database PostgreSQL berjalan sukses:

[GAMBAR 1]

```text
aura@LAPTOP-GB29BPF9:~/docker-lab/bab-3-new$ curl http://localhost:8080/
{"database":"PostgreSQL 16.15 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0) 15.2.0, 64-bit","message":"Nginx, Flask, dan PostgreSQL berhasil terhubung","status":"ok"}

aura@LAPTOP-GB29BPF9:~/docker-lab/bab-3-new$ curl -i http://localhost:8080/health
HTTP/1.1 200 OK
Server: nginx/1.31.5
Date: Tue, 29 Sep 2026 11:07:26 GMT
Content-Type: application/json
Content-Length: 21
Connection: keep-alive

{"status":"healthy"}
```

#### C. Cuplikan Log Aktivitas Setiap Service (`docker compose logs`)

Pemeriksaan log pada masing-masing *service* (`app`, `db`, dan `web`) mengonfirmasi bahwa proses Gunicorn mendengarkan pada `0.0.0.0:5000`, PostgreSQL siap menerima koneksi pada port `5432`, dan Nginx memuat konfigurasi tanpa kendala:

[GAMBAR 2]

```text
aura@LAPTOP-GB29BPF9:~/docker-lab/bab-3-new$ docker compose logs app
app-1  | [2026-09-29 13:19:10 +0000] [1] [INFO] Starting gunicorn 23.0.0
app-1  | [2026-09-29 13:19:10 +0000] [1] [INFO] Listening at: http://0.0.0.0:5000 (1)
app-1  | [2026-09-29 13:19:10 +0000] [7] [INFO] Booting worker with pid: 7
app-1  | [2026-09-29 13:19:10 +0000] [8] [INFO] Booting worker with pid: 8

aura@LAPTOP-GB29BPF9:~/docker-lab/bab-3-new$ docker compose logs db
db-1   | 2026-09-29 13:19:04.404 UTC [1] LOG:  starting PostgreSQL 16.15 on x86_64-pc-linux-musl...
db-1   | 2026-09-29 13:19:04.404 UTC [1] LOG:  listening on IPv4 address "0.0.0.0", port 5432
db-1   | 2026-09-29 13:19:04.419 UTC [1] LOG:  database system is ready to accept connections
```

*(Catatan: Untuk tangkapan layar pengujian berulang pada halaman 9 dan 10 laporan PDF juga dapat disimpan sebagai `[GAMBAR 3]` dan `[GAMBAR 4]` di dalam folder `img/`).*

## 6. Troubleshooting dan Diagnosis Masalah

Selama pelaksanaan praktikum Bab 3, ditemukan dua kendala teknis yang berhasil didiagnosis dan diselesaikan secara sistematis:

1. **Berkas `Dockerfile` dan `requirements.txt` Tidak Ditemukan saat Build:**
   - **Gejala:** Eksekusi `docker compose up -d --build` berhenti dengan pesan galat `failed to read dockerfile` dan `COPY requirements.txt .: not found`.
   - **Diagnosis:** Memeriksa isi direktori menggunakan `ls -la app`, yang menunjukkan bahwa sub-direktori `./app` masih kosong sehingga *build context* tidak memiliki berkas instruksi maupun daftar dependensi.
   - **Solusi:** Membuat berkas `Dockerfile`, `requirements.txt`, dan `app.py` secara lengkap di dalam direktori `./app` sebelum menjalankan ulang proses *build*.

2. **Karakter Tersembunyi `U+00A0` (Non-Breaking Space) Menyebabkan `502 Bad Gateway`:**
   - **Gejala:** Layanan `app` mengalami *crash loop* saat dijalankan sehingga Nginx merespons permintaan klien dengan `502 Bad Gateway`.
   - **Diagnosis:** Mengikuti prinsip *troubleshooting* (cek status, lalu baca log melalui `docker compose logs app`), ditemukan pesan `SyntaxError: invalid non-printable character U+00A0`. Pemeriksaan lanjutan dengan `cat -A app/app.py` dan `python3 -m py_compile app/app.py` mengonfirmasi adanya karakter spasi tidak terlihat (*Non-Breaking Space*) akibat proses *copy-paste*.
   - **Solusi:** Membersihkan karakter tersebut menggunakan `sed -i 's/\xc2\xa0//g' app/app.py`, kemudian membangun ulang *image* tanpa *cache* (`docker compose build --no-cache app && docker compose up -d`).

## 7. Analisis Risiko Keamanan dan Operasional

1. **Penyimpanan Kredensial Plaintext (*Hardcoded Secrets*):**
   Pada berkas `compose.yaml`, nilai kredensial database (`DB_PASS` dan `POSTGRES_PASSWORD`) ditulis secara eksplisit dalam bentuk teks terang (`labpass123`). Jika berkas ini disimpan ke repositori Git, kredensial dapat bocor ke pihak yang tidak berwenang.

2. **Komunikasi Internal dan Eksternal Belum Terenkripsi (Tanpa TLS):**
   Layanan Nginx masih melayani lalu lintas menggunakan protokol HTTP biasa pada port `8080` tanpa enkripsi TLS/HTTPS, serta komunikasi internal antar-service juga belum terenkripsi, sehingga rentan terhadap penyadapan (*sniffing*) atau serangan *Man-in-the-Middle* (MitM) pada jaringan yang tidak terpercaya.

3. **Titik Lompatan Jaringan pada Service `app`:**
   Meskipun segmentasi jaringan `frontend` dan `backend` telah memisahkan `web` dari `db`, container `app` terhubung ke kedua zona jaringan tersebut sekaligus. Apabila aplikasi Flask memiliki kerentanan dan berhasil dikompromikan oleh penyerang, `app` dapat dimanfaatkan sebagai jembatan untuk menyerang database `db`.

4. **Ketiadaan Pembatasan Resource dan Rotasi Log:**
   Konfigurasi `compose.yaml` belum mendefinisikan batas alokasi CPU dan memori (*resource limits*) maupun kebijakan rotasi log, sehingga lonjakan beban atau pertumbuhan log yang tidak terkendali berpotensi menghabiskan sumber daya *host*.

## 8. Rekomendasi Perbaikan Menuju *Production-Like Environment*

1. **Penerapan Secret Management:** Hapus seluruh kredensial *plaintext* dari `compose.yaml`. Gunakan fitur `secrets` pada Docker Compose (yang dipasang ke `/run/secrets`) atau *secret manager* khusus seperti HashiCorp Vault, serta pastikan berkas `.env` dikecualikan melalui `.gitignore`.

2. **Implementasi Enkripsi TLS (HTTPS):** Konfigurasikan sertifikat TLS pada Nginx (misalnya menggunakan Let's Encrypt) untuk mengamankan komunikasi eksternal melalui port `443`, serta pertimbangkan enkripsi koneksi menuju database.

3. **Penguatan Konfigurasi Runtime & Resource Limits:** Tambahkan batas sumber daya (`deploy.resources.limits` untuk CPU dan memori) pada setiap service, aktifkan `read_only: true` pada container yang memungkinkan dengan `tmpfs` untuk direktori sementara, dan pertahankan eksekusi menggunakan *non-root user* (`appuser`).

4. **Strategi Backup dan Uji Restore Volume Database:** Lengkapi *named volume* `pg-data` dengan jadwal pencadangan otomatis menggunakan `pg_dump` yang disimpan ke lokasi penyimpanan terpisah dan terenkripsi, serta lakukan simulasi *restore* secara berkala sesuai target RPO dan RTO.

5. **Sentralisasi Logging dan Monitoring:** Terapkan *log driver* dengan batas ukuran berkas (`max-size` dan `max-file`) serta integrasikan ke sistem *monitoring* terpusat (seperti Prometheus dan Grafana) untuk memantau kesehatan dan performa *stack* secara *real-time*.

## 9. Evaluasi dan Latihan Mandiri

1. **Mengapa user-defined bridge lebih baik daripada default bridge untuk multi-container app?**
   *User-defined bridge* menyediakan isolasi jaringan yang lebih terstruktur antarproyek serta menyediakan resolusi DNS internal otomatis berdasarkan nama *service* atau *container*. Dengan demikian, aplikasi dapat menghubungi database menggunakan identitas logis seperti `db:5432` tanpa bergantung pada alamat IP yang dapat berubah saat container dibuat ulang. Selain itu, jaringan dapat disegmentasi menjadi zona `frontend` dan `backend` untuk membatasi akses langsung ke database.

2. **Apa risiko bind mount terhadap keamanan host?**
   *Bind mount* menghubungkan berkas atau direktori sistem *host* secara langsung ke dalam filesystem container. Apabila container berhasil dikompromikan oleh penyerang dan *mount* tersebut memiliki hak akses tulis (*read-write*), penyerang dapat memodifikasi, menyisipkan *malware*, atau menghapus berkas penting pada sistem *host*. Oleh karena itu, *bind mount* harus dibatasi hanya pada path yang diperlukan dan wajib menggunakan mode *read-only* (`:ro`) jika container tidak memerlukan akses tulis.

3. **Apa perbedaan `docker compose down` dan `docker compose down -v`?**
   Perintah `docker compose down` menghentikan dan menghapus seluruh *container* serta *network* yang dibuat oleh proyek Compose, namun tetap mempertahankan *named volume* (seperti `pg-data`) beserta data di dalamnya. Sebaliknya, `docker compose down -v` turut menghapus seluruh *named volume* yang terdefinisi pada proyek tersebut, sehingga bersifat destruktif dan menghilangkan data persisten database secara permanen.

4. **Kapan `depends_on` dengan `healthcheck` lebih tepat daripada `depends_on` biasa?**
   `depends_on` standar hanya mengatur urutan dimulainya proses container, tetapi tidak menjamin bahwa layanan di dalamnya sudah benar-benar siap menerima koneksi. Penggunaan `depends_on` dengan `condition: service_healthy` jauh lebih tepat ketika suatu layanan bergantung pada kesiapan fungsional layanan lain—misalnya aplikasi Flask yang membutuhkan PostgreSQL siap menerima kueri setelah menjalankan inisialisasi atau *recovery* (diuji melalui `pg_isready`). Meski demikian, mekanisme *retry* pada kode aplikasi tetap diperlukan untuk menangani gangguan setelah *startup*.

5. **Bagaimana strategi backup volume untuk database produksi?**
   Strategi *backup* database produksi tidak cukup hanya mengandalkan keberadaan *named volume* Docker. Database harus dicadangkan menggunakan metode yang menjamin konsistensi transaksional (seperti `pg_dump` terjadwal atau *WAL archiving*), disimpan pada media penyimpanan terpisah (*off-site/object storage*) dalam keadaan terenkripsi, diatur kebijakan retensinya, dipantau keberhasilannya, serta diuji melalui latihan pemulihan (*restore exercise*) secara berkala agar memenuhi target RPO dan RTO organisasi.

## 10. Kesimpulan

Praktikum Bab 3 berhasil mendemonstrasikan perancangan dan orkestrasi aplikasi *multi-container* 3-lapis (*Nginx*, *Flask*, dan *PostgreSQL*) menggunakan Docker Compose. Penerapan *user-defined bridge network* terbukti mampu memisahkan jalur komunikasi `frontend` dan `backend` serta mempermudah koneksi antarlayanan melalui DNS internal, sementara penggunaan *named volume* (`pg-data`) menjaga persistensi data database melewati siklus hidup container.

Dari sisi operasional dan keamanan, proses *troubleshooting* terhadap berkas yang belum lengkap dan karakter tersembunyi `U+00A0` menunjukkan pentingnya pemeriksaan log serta validasi sintaks secara sistematis. Untuk membawa arsitektur ini ke lingkungan *production-like*, diperlukan penyempurnaan berupa pengelolaan *secret* yang aman, enkripsi TLS, pembatasan sumber daya (*resource limits*), serta strategi *backup* dan *restore* yang teruji.

## 11. Referensi

1. Ferry Astika Saputra, “Bab 3 — Docker Network, Volume, Bind Mount, tmpfs, dan Compose,” repository DevSecOps PENS, `bab-03.md`, diakses 2026: https://github.com/ferryas-pens/devsecops/blob/main/bab-03.md

2. Docker Documentation, *Networking Overview & Compose Specification*, https://docs.docker.com/compose/