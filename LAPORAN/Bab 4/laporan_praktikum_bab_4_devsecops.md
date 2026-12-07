# LAPORAN PRAKTIKUM BAB 4

## Web Service Container: Apache, Nginx, Reverse Proxy, dan TLS

**Nama**: Aura Sasi Kirana Dharma Acintya

**NRP**: 3126640022

**Kelas**: LJ D4 Teknik Informatika B

**Dosen Pengampu**: Dr. Ferry Astika Saputra, ST, M.Sc

## 1. Tujuan Praktikum

Praktikum Bab 4 bertujuan memahami arsitektur *web service* dalam container menggunakan Apache HTTP Server dan Nginx sebagai *reverse proxy*, serta penerapan enkripsi Transport Layer Security (TLS). Melalui praktikum ini, mahasiswa diharapkan mampu:

1. Menjalankan Apache (`httpd`) dan Nginx sebagai container dengan konfigurasi kustom.

2. Menggunakan Nginx sebagai *reverse proxy* yang mengarahkan lalu lintas berdasarkan *path* menuju layanan backend (`apache-web` dan `flask-app`).

3. Menerapkan sertifikat TLS *self-signed* untuk simulasi koneksi HTTPS, pengalihan (*redirect*) otomatis dari HTTP ke HTTPS, serta penyisipan *security headers* dan *forwarded headers*.

4. Mengisolasi layanan backend pada *bridge network* internal tanpa memublikasikan port langsung ke host, serta menganalisis *access log* dan *error log* untuk *debugging*.

## 2. Dasar Teori Singkat

Pada arsitektur aplikasi modern berbasis container, **Reverse Proxy** memisahkan antarmuka publik (*public boundary*) dari layanan backend internal. Nginx bekerja menggunakan model *event-driven asynchronous* yang efisien dalam menangani banyak koneksi konkuren sekaligus, sehingga ideal berperan sebagai pintu masuk tunggal untuk melakukan **TLS Termination**, pengaturan *routing* berbasis URL/path (`/` menuju Apache dan `/api/` menuju Flask), pembatasan ukuran permintaan, serta penambahan header keamanan HTTP (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`). Dengan arsitektur ini, hanya *proxy* yang mempublikasikan port ke host, sementara backend terisolasi di dalam jaringan internal Docker (`web-net`).

Penerapan **Transport Layer Security (TLS)** melindungi kerahasiaan dan integritas data selama transit serta memverifikasi identitas server. Pada **TLS Termination**, koneksi HTTPS diakhiri di tingkat *reverse proxy* dan diteruskan ke backend melalui jaringan internal, sedangkan pada **End-to-End TLS**, lalu lintas tetap terenkripsi hingga mencapai layanan backend. Karena *private key* TLS (`lab.key`) merupakan material kriptografi yang sangat sensitif, berkas tersebut tidak boleh ditanamkan ke dalam *image* atau repositori kode, melainkan dipasang saat *runtime* menggunakan *bind mount* bersifat *read-only* (`:ro`) dengan izin akses berkas yang ketat (`chmod 600`).

## 3. Alat dan Lingkungan

| Komponen | Hasil Identifikasi |
| :--- | :--- |
| **Operating System** | Ubuntu (WSL2) |
| **Kernel** | Linux `6.18.33.2-microsoft-standard-WSL2` |
| **Pengguna Eksekusi** | `aura` (user non-root dalam grup `docker`) |
| **Direktori Kerja** | `~/docker-lab/bab-4` |
| **Reverse Proxy** | `nginx:alpine` (`nginx/1.31.5`) |
| **Web Server Statis** | `httpd:2.4-alpine` (`Apache/2.4.68`) |
| **Backend API** | Custom image `bab-4-flask-app` (`python:3.12-slim`, Flask `3.1.2`, Gunicorn `23.0.0`) |
| **Tools Pengujian** | Docker Compose v2, OpenSSL, `curl` (`8.18.0`), `wget` |

## 4. Langkah Praktikum

### 4.1 Persiapan Struktur Direktori dan Sertifikat TLS

Membuat struktur direktori praktikum serta menghasilkan sertifikat TLS *self-signed* (RSA 2048-bit, berlaku 365 hari) dengan *Subject Alternative Name* (SAN) untuk `localhost` dan `127.0.0.1`, diikuti pembatasan hak akses berkas kunci:

```bash
mkdir -p ~/docker-lab/bab-4/{apache/sites,nginx/conf,certs,logs/nginx,app}
cd ~/docker-lab/bab-4

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/lab.key \
  -out certs/lab.crt \
  -subj "/CN=localhost/O=DevSecOps Docker Lab" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

chmod 600 certs/lab.key
chmod 644 certs/lab.crt
```

[GAMBAR 1]

### 4.2 Penyusunan Konfigurasi Reverse Proxy (`nginx/conf/default.conf`)

Mengonfigurasi Nginx untuk mengalihkan seluruh trafik HTTP pada port `80` ke HTTPS (`return 301 https://$host:8443$request_uri;`), mengaktifkan `TLSv1.2` dan `TLSv1.3` pada port `443 ssl`, menambahkan header keamanan, serta mengarahkan rute `/` ke `upstream apache_backend` (`apache-web:80`) dan rute `/api/` ke `upstream flask_backend` (`flask-app:5000`).

[GAMBAR 2]

### 4.3 Penyusunan Web Statis (`apache/`), Backend API (`app/`), dan `compose.yaml`

1. **`apache/sites/index.html`**: Menyediakan halaman HTML statis yang dilayani oleh container `apache-web` di balik *reverse proxy*.

2. **`app/` (`requirements.txt`, `app.py`, `Dockerfile`)**: Membangun layanan API berbasis Flask yang dijalankan oleh Gunicorn sebagai pengguna non-root (`appuser` UID `10001`). Endpoint `/` mengembalikan status layanan beserta nilai header `X-Forwarded-Proto`, sementara `/health` menyediakan pengecekan kesehatan aplikasi.

3. **`compose.yaml`**: Mengorkestrasi tiga layanan (`proxy`, `apache-web`, dan `flask-app`) pada jaringan internal `web-net`. Hanya `proxy` yang memublikasikan port loopback `127.0.0.1:8080:80` dan `127.0.0.1:8443:443`, sementara direktori konfigurasi, halaman statis, dan sertifikat dipasang menggunakan mode *read-only* (`:ro`).

### 4.4 Validasi, Eksekusi Stack, Pengujian, dan Cleanup

Memvalidasi struktur berkas serta sintaks YAML, menjalankan stack di latar belakang, melakukan pengujian koneksi HTTPS serta isolasi jaringan, memeriksa log, dan membersihkan resource setelah selesai:

```bash
find . -maxdepth 3 -type f | sort
docker compose config
docker compose config --services
docker compose up -d --build
docker compose ps
docker compose down
```

## 5. Hasil Pengujian

### 5.1 Ringkasan Hasil Verifikasi

| Pemeriksaan | Hasil Aktual | Status |
| :--- | :--- | :--- |
| Validasi `compose.yaml` & struktur file | `apache-web`, `flask-app`, dan `proxy` terdeteksi tanpa galat | Terpenuhi |
| Status container (`docker compose ps`) | `proxy` (`Up`), `apache-web` (`Up`), `flask-app` (`Up (healthy)`) | Terpenuhi |
| Redirect HTTP ke HTTPS (`localhost:8080`) | Mengembalikan `HTTP/1.1 301 Moved Permanently` ke `https://localhost:8443/` | Terpenuhi |
| Akses halaman Apache via HTTPS (`https://localhost:8443/`) | Mengembalikan `HTTP/1.1 200 OK` beserta halaman HTML Apache & *security headers* | Terpenuhi |
| Akses API Flask via HTTPS (`https://localhost:8443/api/`) | Mengembalikan JSON dengan `"forwarded_proto": "https"` dan `"status": "ok"` | Terpenuhi |
| Endpoint kesehatan (`https://localhost:8443/api/health`) | Mengembalikan `HTTP/1.1 200 OK` dengan `{"status":"healthy"}` | Terpenuhi |
| Negosiasi protokol TLS (`openssl s_client`) | Koneksi berhasil dengan `Protocol version: TLSv1.3` (`TLS_AES_256_GCM_SHA384`) | Terpenuhi |
| Isolasi jaringan & port backend | `apache-web` (`80/tcp`) dan `flask-app` (`5000/tcp`) tidak dipublikasikan ke host | Terpenuhi |
| Pencatatan log (`logs/nginx/access.log`) | Seluruh request HTTP/HTTPS tercatat lengkap beserta status dan *user-agent* | Terpenuhi |

### 5.2 Bukti Eksekusi dan Output

#### A. Validasi Struktur Direktori dan Konfigurasi Compose

Pemeriksaan berkas menggunakan `find` dan validasi melalui `docker compose config` memastikan seluruh komponen telah berada pada jalur yang tepat dan siap dijalankan:

[GAMBAR 3]

```text
aura@LAPTOP-GB29BPF9:~/docker-lab/bab-4$ docker compose config --services
apache-web
flask-app
proxy
```

#### B. Pengujian Redirect HTTP, HTTPS Apache, dan Flask API

Pengujian melalui `curl` membuktikan bahwa akses HTTP diarahkan ke HTTPS (301), rute `/` menampilkan halaman dari Apache beserta header keamanan (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`), dan rute `/api/` diteruskan ke Flask dengan prefix `/api/` yang dipangkas menjadi `/` oleh aturan `proxy_pass http://flask_backend/;`:

[GAMBAR 4]

```text
aura@LAPTOP-GB29BPF9:~/docker-lab/bab-4$ curl -k https://localhost:8443/api/
{"forwarded_proto":"https","message":"API Bab 4 berhasil diakses melalui Nginx","service":"flask-app","status":"ok"}
```

#### C. Pengujian Endpoint Health dan Handshake TLS (`openssl s_client`)

Pemeriksaan endpoint `/api/health` dan pengujian koneksi TLS menggunakan `openssl s_client` mengonfirmasi bahwa negosiasi kriptografi menggunakan protokol **TLSv1.3** dengan sertifikat `CN=localhost, O=DevSecOps Docker Lab`:

[GAMBAR 5]

```text
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=localhost, O=DevSecOps Docker Lab
Hash used: SHA256
```

#### D. Pemeriksaan Log Service dan Log Nginx (`access.log` & `error.log`)

Pemeriksaan log container (`proxy`, `apache-web`, `flask-app`) serta berkas *bind mount* `logs/nginx/access.log` dan `logs/nginx/error.log` menunjukkan proses berjalan normal dan seluruh permintaan klien tercatat secara kronologis:

[GAMBAR 6]

## 6. Peta Konsep dan Alur Arsitektur

Untuk memperjelas hubungan antar-komponen dan kontrol keamanan yang diterapkan pada Bab 4, berikut adalah ringkasan visual dari konsep utama praktikum:

1. **Perbandingan Arsitektur Apache HTTPD vs Nginx:**
   Apache menggunakan model *process/thread per request* yang membutuhkan alokasi memori lebih besar saat koneksi konkuren meningkat, sedangkan Nginx menggunakan model *event-driven asynchronous* yang sangat ringan dan efisien untuk menangani ribuan koneksi secara *non-blocking* sebagai *reverse proxy*.

   [GAMBAR 7]

2. **Strategi Penyimpanan Private Key TLS:**
   Pengamanan kunci privat (`lab.key`) dilakukan melalui empat prinsip: larangan menyimpan kunci di dalam *image* atau repositori (gunakan `.gitignore`), pemasangan saat *runtime* menggunakan *bind mount* *read-only* (`./certs:/etc/nginx/certs:ro`), penetapan izin akses minimum pada host (`chmod 600`), serta penggunaan Docker Secrets atau *external secret manager* pada lingkungan produksi.

   [GAMBAR 8]

3. **Alur Kerja Reverse Proxy & TLS (`workflow`):**
   Permintaan klien pada port `8080` (HTTP) dialihkan secara otomatis menuju port `8443` (HTTPS), tempat Nginx melakukan terminasi TLS dan menyisipkan *forwarded headers*. Selanjutnya, trafik diarahkan secara internal melalui jaringan `web-net` menuju `apache-web:80` untuk path `/` dan menuju `flask-app:5000` untuk path `/api/`.

   [GAMBAR 9]

## 7. Troubleshooting dan Diagnosis Masalah

1. **Galat Resolusi Upstream pada Log Nginx (`host not found in upstream "apache-web:80"`):**
   * **Gejala:** Pada catatan `logs/nginx/error.log` saat inisialisasi awal ditemukan pesan `[emerg] 1#1: host not found in upstream "apache-web:80" in /etc/nginx/conf.d/default.conf:2`.
   * **Diagnosis:** Kondisi ini terjadi ketika container `proxy` mencoba memulai sebelum container `apache-web` terdaftar pada DNS internal jaringan Docker `web-net`.
   * **Solusi:** Memastikan deklarasi `depends_on` pada service `proxy` mencantumkan `apache-web` (`condition: service_started`) dan `flask-app` (`condition: service_healthy`) di dalam `compose.yaml` agar urutan penyalaan layanan terkoordinasi.

2. **Peringatan Sertifikat Self-Signed saat Pengujian (`verify error:num=18:self-signed certificate`):**
   * **Gejala:** Klien `curl` maupun `openssl s_client` menampilkan peringatan verifikasi sertifikat karena sertifikat dibuat secara mandiri (*self-signed*).
   * **Diagnosis:** Sertifikat tidak ditandatangani oleh *Certificate Authority* (CA) publik yang terdaftar pada *trust store* sistem operasi.
   * **Solusi:** Pada lingkungan pengujian laboratorium digunakan flag `-k` pada `curl` untuk melewati validasi rantai sertifikat, sedangkan untuk produksi wajib menggunakan sertifikat yang diterbitkan oleh CA tepercaya.

## 8. Analisis Risiko Keamanan dan Operasional

1. **Penggunaan Sertifikat Self-Signed dan Ketiadaan Otomatisasi Rotasi:**
   Sertifikat *self-signed* rentan terhadap serangan *Man-in-the-Middle* (MitM) jika digunakan di luar lingkungan tertutup karena klien terbiasa mengabaikan peringatan validasi sertifikat. Selain itu, sertifikat statis berisiko kedaluwarsa apabila tidak ada mekanisme pembaruan otomatis.

2. **Komunikasi Internal Proxy ke Backend Masih Menggunakan HTTP (TLS Termination):**
   Karena enkripsi TLS dihentikan di tingkat Nginx (*TLS termination*), lalu lintas data antara `proxy` dengan `apache-web` maupun `flask-app` di dalam jaringan `web-net` berjalan tanpa enkripsi. Pada infrastruktur *multi-host* atau jaringan dengan tingkat kepercayaan rendah, jalur internal ini berisiko disadap apabila jaringan berhasil ditembus.

3. **Penyimpanan Private Key via Bind Mount pada Host:**
   Meskipun telah dibatasi dengan `chmod 600` dan mount `:ro`, *private key* masih berada sebagai berkas biasa di sistem berkas *host*, sehingga tetap berisiko terekspos apabila terjadi kesalahan konfigurasi izin direktori atau kompromi akun pemilik berkas di *host*.

4. **Ketiadaan Pembatasan Resource dan Rate Limiting:**
   Konfigurasi `compose.yaml` dan `default.conf` belum menyertakan pembatasan CPU/memori container maupun *rate limiting* pada Nginx, sehingga layanan rentan terhadap serangan *Denial-of-Service* (DoS) atau lonjakan permintaan yang dapat menghabiskan sumber daya *host*.

## 9. Rekomendasi Perbaikan Menuju *Production-Like Environment*

1. **Migrasi ke Sertifikat CA Tepercaya dan Otomatisasi Renewal:** Ganti sertifikat *self-signed* dengan sertifikat resmi dari *Certificate Authority* tepercaya (seperti Let's Encrypt menggunakan Certbot/ACME) yang dilengkapi proses pembaruan otomatis sebelum masa berlaku habis, serta aktifkan header `Strict-Transport-Security` (HSTS).

2. **Pengelolaan Private Key Menggunakan Secret Manager:** Pindahkan penyimpanan *private key* TLS dari *bind mount* biasa ke mekanisme **Docker Secrets** atau **HashiCorp Vault** untuk meminimalkan paparan berkas kunci pada sistem *host*.

3. **Penerapan End-to-End TLS untuk Beban Kerja Sensitif:** Jika aplikasi memproses data yang sangat rahasia, aktifkan **End-to-End TLS** dengan memasang sertifikat pada backend (`apache-web` dan `flask-app`) agar lalu lintas tetap terenkripsi penuh dari klien hingga ke layanan backend.

4. **Penguatan Keamanan Nginx dan Resource Limits:** Terapkan *rate limiting* (`limit_req_zone`) dan pembatasan ukuran *payload* (`client_max_body_size`) pada Nginx untuk mencegah penyalahgunaan API, serta tetapkan batas CPU, memori, dan rotasi log pada `compose.yaml`.

## 10. Evaluasi dan Latihan Mandiri

1. **Mengapa reverse proxy tidak seharusnya menjalankan semua logic aplikasi?**
   *Reverse proxy* seperti Nginx dirancang untuk menangani penerimaan koneksi klien, terminasi TLS, *routing* lalu lintas, penyeimbangan beban (*load balancing*), dan penyajian berkas statis secara efisien. Memisahkan logika bisnis aplikasi ke layanan backend tersendiri (seperti Flask) menjaga arsitektur tetap modular, mempermudah pemeliharaan serta penskalaan komponen secara independen, dan membatasi dampak celah keamanan apabila salah satu lapisan mengalami kompromi.

2. **Apa perbedaan TLS termination dan end-to-end TLS?**
   Pada **TLS termination**, enkripsi HTTPS berakhir di *reverse proxy* (Nginx); proxy mendekripsi permintaan klien dan meneruskannya ke backend menggunakan HTTP biasa melalui jaringan internal. Sebaliknya, pada **end-to-end TLS**, lalu lintas tetap terenkripsi sepanjang jalur dari klien hingga ke server backend, di mana *reverse proxy* membuka koneksi TLS baru menuju backend yang juga dilengkapi sertifikat.

3. **Bagaimana cara mengisolasi backend agar tidak langsung diakses dari host?**
   Layanan backend (`apache-web` dan `flask-app`) ditempatkan pada *user-defined bridge network* internal (`web-net`) tanpa mendeklarasikan pemetaan `ports` ke *host*. Hanya container `proxy` yang mempublikasikan port ke *host* (`127.0.0.1:8080:80` dan `127.0.0.1:8443:443`), sehingga seluruh akses eksternal wajib melewati Nginx dan tidak dapat menjangkau port `80` Apache maupun port `5000` Flask secara langsung.

4. **Apa konsekuensi menyimpan private key TLS di bind mount?**
   Menyimpan *private key* melalui *bind mount* berarti berkas kunci tersebut tersimpan langsung pada sistem berkas *host* dan dipetakan ke dalam container. Jika izin akses berkas pada *host* terlalu longgar atau direktori tidak dilindungi, proses atau pengguna lain yang tidak berwenang pada *host* dapat membaca maupun menyalin kunci tersebut. Oleh karena itu, berkas kunci wajib dibatasi hak aksesnya (`chmod 600`), dipasang dalam mode *read-only* (`:ro`), dikecualikan dari repositori Git (`.gitignore`), dan digantikan dengan *secret manager* pada lingkungan produksi.

5. **Bandingkan log Nginx dan log Apache dari sisi format dan kegunaan debugging.**

| Aspek | Nginx | Apache HTTP Server |
| :--- | :--- | :--- |
| **Access Log** | Umumnya menggunakan format *combined* untuk mencatat alamat klien, waktu, *method*, URI, status HTTP, dan *user-agent*. | Umumnya menggunakan *Common* atau *Combined Log Format* dengan informasi akses permintaan klien. |
| **Error Log** | Mencatat kesalahan terkait koneksi, kegagalan resolusi *upstream/proxy*, masalah sertifikat TLS, dan sintaks konfigurasi. | Mencatat kesalahan pemrosesan aplikasi web, modul Apache, virtual host, dan konfigurasi server. |
| **Kegunaan Debugging** | Sangat efektif untuk melacak apakah permintaan klien berhasil diteruskan oleh *proxy* menuju layanan backend (`upstream`) serta melihat kode status HTTP. | Berguna untuk menelusuri gangguan pada penyajian konten statis/dinamis, kompatibilitas `.htaccess`, dan *worker/thread* server asal. |

## 11. Kesimpulan

Praktikum Bab 4 berhasil mengimplementasikan arsitektur *web service* terisolasi menggunakan Nginx sebagai *reverse proxy* di depan Apache HTTP Server dan backend API Flask dalam satu jaringan Docker (`web-net`). Seluruh mekanisme keamanan transportasi dan perutean telah diverifikasi berjalan sesuai rancangan, meliputi pengalihan otomatis HTTP (port `8080`) ke HTTPS (port `8443`), negosiasi protokol **TLSv1.3**, penyisipan *security headers* dan *forwarded headers*, penyajian halaman statis melalui `/`, serta penerusan permintaan API ke Flask melalui `/api/`.

Selain itu, isolasi jaringan tercapai secara efektif karena layanan `apache-web` dan `flask-app` tidak mengekspos port ke *host*, sedangkan pencatatan *access log* dan *error log* melalui *bind mount* terbukti sangat membantu proses pemantauan serta *troubleshooting* koneksi *upstream*. Untuk penerapan pada lingkungan *production-like*, arsitektur ini perlu disempurnakan dengan penggunaan sertifikat CA tepercaya yang diperbarui otomatis, pengelolaan *private key* melalui *secret manager*, serta pembatasan sumber daya container.

## 12. Referensi

1. Ferry Astika Saputra, “Bab 4 — Web Service Container: Apache, Nginx, Reverse Proxy, dan TLS,” repository DevSecOps PENS, `bab-04.md`, diakses 2026: https://github.com/ferryas-pens/devsecops/blob/main/bab-04.md

2. Docker Documentation, *Networking & Compose Specification*, https://docs.docker.com/compose/

3. Nginx Documentation, *HTTP Reverse Proxy & SSL Termination*, https://docs.nginx.com/