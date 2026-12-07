# LAPORAN PRAKTIKUM BAB 2

## Konsep Container dan Instalasi Docker

**Nama**: Aura Sasi Kirana Dharma Acintya  
**NRP**: 3126640022  
**Kelas**: LJ D4 Teknik Informatika B  


---

## 1. Tujuan Praktikum

Praktikum Bab 2 bertujuan membangun fondasi teknis mengenai containerization menggunakan Docker sebagai dasar lingkungan *software delivery* modern dalam DevSecOps. Melalui praktikum ini, mahasiswa diharapkan mampu:

1. Memahami perbedaan antara Virtual Machine (VM) dan container dari sisi isolasi proses, penggunaan kernel, ukuran *image*, *startup time*, serta *overhead* sumber daya.
2. Mengidentifikasi komponen utama arsitektur Docker (*client*, *daemon/engine*, `containerd`, `runc`, *registry*, *image*, *container*, *network*, dan *volume*).
3. Menginstal Docker Engine pada lingkungan Ubuntu/WSL2 dan mengonfigurasi akses pengguna.
4. Menjalankan container siap pakai, memeriksa log, melakukan diagnosis masalah konektivitas secara sistematis, serta membangun *image custom* menggunakan `Dockerfile`.

---

## 2. Dasar Teori Singkat

Containerization adalah mekanisme isolasi proses pada level *userspace* sistem operasi yang membungkus aplikasi beserta dependensi dan konfigurasi eksekusinya agar berjalan konsisten di berbagai lingkungan. Berbeda dengan Virtual Machine yang memvirtualisasikan perangkat keras dan membawa *guest OS* serta kernel sendiri, container berbagi kernel dengan sistem operasi *host* melalui fasilitas kernel Linux berupa **namespace** (memisahkan pandangan PID, *mount*, *network*, IPC, UTS, *user*, dan *cgroup*) serta **cgroup** (mengukur dan membatasi penggunaan CPU, memori, I/O, dan jumlah proses). Hal ini membuat container jauh lebih ringan dan cepat dijalankan, namun memiliki batas isolasi (*boundary*) yang tidak sekuat *hypervisor* pada VM sehingga tetap membutuhkan konfigurasi keamanan dan *hardening* runtime.

Pada arsitektur Docker, **Docker CLI** berkomunikasi dengan **Docker Daemon (`dockerd`)** melalui API, yang kemudian mendelegasikan pengelolaan *lifecycle* container kepada **`containerd`** dan eksekusi proses tingkat rendah berstandar OCI kepada **`runc`**. *Image* Docker bersifat *read-only*, tersusun dari tumpukan *layer* berbasis mekanisme *copy-on-write*, dan diidentifikasi secara unik melalui *cryptographic digest* (sedangkan *tag* bersifat dinamis). Ketika *image* dijalankan menjadi container, runtime menambahkan sebuah *writable layer* sementara di atasnya. Untuk membangun *image* secara deklaratif digunakan **`Dockerfile`**, dengan praktik keamanan awal berupa pemilihan *base image* spesifik, penyusunan urutan instruksi untuk optimalisasi *build cache*, penghindaran penyimpanan *secret* di dalam *layer*, serta menjalankan proses sebagai *non-root*.

---

## 3. Alat dan Lingkungan

| Komponen | Hasil Identifikasi |
| :--- | :--- |
| **Operating System** | Ubuntu (WSL2) |
| **Kernel** | Linux `6.18.33.2-microsoft-standard-WSL2` |
| **Pengguna Eksekusi** | `aura` (user non-root dalam grup `docker`) |
| **Direktori Kerja** | `~/docker-lab/custom-web` |
| **Web Server Base Image** | `nginx:1.26` & `nginx:1.26-alpine` |
| **Custom Image** | `pens-web:1.0` |
| **Tools Pengujian** | Docker CLI, Docker Engine, `curl` (`8.18.0`) |

---

## 4. Langkah Praktikum

### 4.1 Persiapan Direktori Kerja
Membuat direktori kerja terpisah untuk praktikum Bab 2 agar file `Dockerfile` dan artefak web statis terorganisasi dengan baik:

```bash
mkdir -p ~/docker-lab/bab-2
mkdir -p ~/docker-lab/custom-web && cd ~/docker-lab/custom-web
```

### 4.2 Menjalankan Container Nginx Publik (`web-public`)
Menarik *image* `nginx:1.26` dan menjalankannya di latar belakang (*detached mode*) dengan pemetaan port host `8080` ke port container `80`:

```bash
docker pull nginx:1.26
docker run -d --name web-public -p 8080:80 nginx:1.26
docker ps
docker logs --tail 20 web-public
curl http://localhost:8080
```

### 4.3 Membangun dan Menjalankan *Custom Image* (`pens-web:1.0`)
Membuat berkas `index.html` dan `Dockerfile` berbasis `nginx:1.26-alpine`, lalu melakukan *build* dan menjalankan container `pens-app` pada port host `9090`:

```bash
cat > index.html << 'EOF'
<h1>Docker Lab PENS</h1>
<p>Container berhasil berjalan.</p>
EOF

cat > Dockerfile << 'EOF'
FROM nginx:1.26-alpine
LABEL maintainer="admin@pens.ac.id"
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF

docker build -t pens-web:1.0 .
docker run -d --name pens-app -p 9090:80 pens-web:1.0
curl http://localhost:9090
```

---

## 5. Hasil Pengujian

### 5.1 Ringkasan Hasil Verifikasi

| Pemeriksaan | Hasil Aktual | Status |
| :--- | :--- | :--- |
| Eksekusi Docker oleh user non-root | User `aura` dapat menjalankan perintah `docker` tanpa `sudo` | Terpenuhi |
| Status container `web-public` & `pens-app` | Keduanya berstatus `Up` pada `docker ps` | Terpenuhi |
| Akses HTTP ke `web-public` (`localhost:8080`) | Mengembalikan halaman standar *Welcome to nginx!* (HTTP 200) | Terpenuhi |
| Akses HTTP ke `pens-app` (`localhost:9090`) | Mengembalikan konten HTML custom *Docker Lab PENS* | Terpenuhi |
| Pemeriksaan log aktivitas (`docker logs`) | Tercatat log worker process Nginx dan request `GET / HTTP/1.1` dari `curl` | Terpenuhi |

### 5.2 Bukti Eksekusi dan Output

#### A. Status Container Berjalan (`docker ps`)
Berdasarkan hasil pemeriksaan `docker ps`, terdapat dua container aktif yang berjalan bersamaan dengan pemetaan port yang berbeda agar tidak terjadi konflik di sisi *host*:

```text
aura@LAPTOP-GB29BPF9:~/docker-lab/custom-web$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS          PORTS                                        NAMES
cff9124fd528   nginx:1.26     "/docker-entrypoint.…"   17 minutes ago   Up 17 minutes   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp      web-public
a16047929bb3   pens-web:1.0   "/docker-entrypoint.…"   32 minutes ago   Up 32 minutes   0.0.0.0:9090->80/tcp, [::]:9090->80/tcp      pens-app
```

#### B. Pengujian Akses Layanan dengan `curl`
Pengujian menggunakan `curl` memastikan kedua layanan web tidak hanya berjalan sebagai proses, tetapi juga merespons permintaan jaringan melalui port *host* masing-masing (`8080` dan `9090`):

```text
aura@LAPTOP-GB29BPF9:~/docker-lab/custom-web$ curl http://localhost:8080
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
<h1>Welcome to nginx!</h1>
...
</html>

aura@LAPTOP-GB29BPF9:~/docker-lab/custom-web$ curl http://localhost:9090
<h1>Docker Lab PENS</h1>
<p>Container berhasil berjalan.</p>
```

#### C. Cuplikan Log Container (`docker logs`)
Pemeriksaan log pada container `web-public` membuktikan bahwa inisialisasi *worker process* Nginx berjalan normal dan setiap permintaan `GET / HTTP/1.1` dari `curl/8.18.0` berhasil diproses dengan kode status `200`:

```text
aura@LAPTOP-GB29BPF9:~/docker-lab/custom-web$ docker logs --tail 20 web-public
2026/09/13 09:42:51 [notice] 1#1: built by gcc 12.2.0 (Debian 12.2.0-14)
2026/09/13 09:42:51 [notice] 1#1: OS: Linux 6.18.33.2-microsoft-standard-WSL2
...
172.17.0.1 - - [13/Sep/2026:09:45:20 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.18.0"
172.17.0.1 - - [13/Sep/2026:10:02:47 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.18.0"
```

---

## 6. Troubleshooting dan Diagnosis Masalah

Pada saat pengujian dilakukan, sempat muncul kendala ketika mengakses layanan web di alamat `http://localhost:8080` yang menghasilkan pesan galat `Connection refused`, serta galat `no configuration file provided: not found` saat mencoba menjalankan `docker compose ps`.

```text
aura@LAPTOP-GB29BPF9:~/docker-lab/custom-web$ docker compose ps
no configuration file provided: not found
aura@LAPTOP-GB29BPF9:~/docker-lab/custom-web$ curl -v http://localhost:8080
* Trying [::1]:8080...
* connect to ::1 port 8080 from ::1 port 47294 failed: Connection refused
* Trying 127.0.0.1:8080...
* connect to 127.0.0.1 port 8080 from 127.0.0.1 port 35256 failed: Connection refused
curl: (7) Failed to connect to localhost port 8080 after 0 ms: Could not connect to server
```

**Langkah Diagnosis dan Penyelesaian:**
1. **Identifikasi Perintah Orkestrasi vs Standalone:** Perintah `docker compose` gagal karena praktikum ini dijalankan secara *standalone* menggunakan `docker run` tanpa berkas `docker-compose.yml`. Pemeriksaan dialihkan menggunakan perintah `docker ps` dan `docker ps -a`.
2. **Pemeriksaan Status & Port Mapping:** Melalui `docker ps`, `docker logs`, dan `docker port`, ditemukan bahwa container `web-public` yang memetakan port `8080` belum dalam kondisi berjalan (*running*), sehingga tidak ada proses pada *host* yang mendengarkan koneksi di port tersebut.
3. **Tindakan Korektif:** Menjalankan ulang container dengan pemetaan port eksplisit `-p 8080:80` (`docker run -d --name web-public -p 8080:80 nginx:1.26`). Setelah container aktif, pengujian ulang menggunakan `curl http://localhost:8080` berhasil mendapatkan respons halaman Nginx.

---

## 7. Analisis Risiko Keamanan dan Operasional

1. **Eksposur Port ke Seluruh Interface Host (`0.0.0.0`):**  
   Penggunaan flag `-p 8080:80` dan `-p 9090:80` tanpa pembatasan alamat IP *bind* menyebabkan port dipublikasikan ke seluruh *interface* jaringan host (`0.0.0.0` dan `[::]`). Jika diterapkan pada lingkungan jaringan publik tanpa *firewall*, layanan internal berisiko diakses oleh pihak yang tidak berwenang.
2. **Ketiadaan Pembatasan Sumber Daya (*Resource Limits*):**  
   Container dijalankan tanpa parameter batas memori (`--memory`), kuota CPU (`--cpus`), maupun batas jumlah proses (`--pids-limit`). Apabila terjadi lonjakan beban atau *bug* pada aplikasi, satu container dapat menguras seluruh sumber daya *host* dan mengganggu layanan lain (*Denial of Service*).
3. **Hak Akses Grup `docker` dan Eksekusi User:**  
   Memasukkan pengguna ke grup `docker` memberikan akses penuh ke Docker Daemon yang secara efektif setara dengan hak akses `root` pada *host*. Selain itu, proses di dalam container perlu dipastikan berjalan dengan hak akses minimal (*least privilege*) dan menggunakan *image* yang dipindai kerentanannya secara berkala.

---

## 8. Rekomendasi Perbaikan Menuju *Production-Like Environment*

Apabila arsitektur laboratorium pada Bab 2 ini akan ditingkatkan menuju lingkungan *production-like*, beberapa langkah perbaikan berikut wajib diterapkan:

1. **Pembatasan Eksposur Jaringan:** Hanya publikasikan port untuk layanan *edge/reverse proxy* yang memang membutuhkan akses eksternal (atau ikat ke interface lokal `127.0.0.1:8080:80` bila di belakang proxy), serta tempatkan layanan internal pada *user-defined bridge network* terisolasi.
2. **Hardening Runtime & Non-Root User:** Konfigurasikan instruksi `USER` *non-root* di dalam `Dockerfile`, terapkan `read-only` root filesystem bila memungkinkan, hilangkan *Linux capabilities* yang tidak diperlukan, dan aktifkan profil keamanan seperti `no-new-privileges` serta *seccomp*.
3. **Penerapan Resource Limits:** Tambahkan batas penggunaan `--memory`, `--cpus`, dan `--pids-limit` sesuai hasil pengukuran *baseline* beban kerja aplikasi untuk mencegah *resource exhaustion*.
4. **Manajemen Image dan Secret yang Aman:** Ganti penggunaan *tag* dinamis dengan versi spesifik atau *digest pinning*, lakukan pemindaian kerentanan (*vulnerability scanning* seperti Trivy) sebelum deployment, dan pastikan tidak ada kredensial atau *secret* yang ditanamkan di dalam `Dockerfile` maupun *layer image*.
5. **Observabilitas Terpusat:** Integrasikan pengiriman log container dan pemantauan metrik sumber daya ke sistem *logging* dan *monitoring* terpusat agar anomali operasional maupun insiden keamanan dapat segera dideteksi.

---

## 9. Evaluasi dan Latihan Mandiri

1. **Mengapa penggunaan tag `latest` tidak dianjurkan untuk deployment yang harus reproducible?**  
   Tag `latest` bersifat dinamis dan dapat menunjuk ke *image* dengan isi atau versi yang berbeda pada waktu yang berlainan. Hal ini menyebabkan proses *build* dan *deployment* menjadi tidak konsisten serta sulit ditelusuri saat terjadi perubahan perilaku aplikasi. Untuk menjaga *reproducibility*, sebaiknya gunakan versi *tag* yang spesifik (misalnya `nginx:1.26-alpine`) atau melakukan *pinning* menggunakan *cryptographic digest* (`sha256:...`).

2. **Jelaskan peran `containerd` dan `runc` dalam arsitektur Docker.**  
   Dalam arsitektur Docker modern, Docker Daemon (`dockerd`) mendelegasikan pengelolaan siklus hidup container tingkat tinggi (seperti penarikan *image*, manajemen *snapshot storage*, dan pengawasan eksekusi) kepada **`containerd`**. Selanjutnya, **`runc`** bertindak sebagai *low-level container runtime* yang berinteraksi langsung dengan kernel Linux untuk menyiapkan *namespace*, *cgroup*, dan menjalankan proses utama container sesuai standar *OCI Runtime Specification*.

3. **Apa konsekuensi keamanan dari memasukkan user ke group `docker`?**  
   Memasukkan pengguna ke dalam grup `docker` mengizinkan pengguna tersebut berkomunikasi dengan *Unix socket* Docker Daemon tanpa memerlukan `sudo`. Karena Docker Daemon berjalan dengan hak akses tertinggi pada sistem *host*, pengguna di dalam grup `docker` dapat menjalankan container dengan mode `--privileged` atau melakukan *bind mount* direktori sensitif *host* (seperti `/` atau `/etc`) ke dalam container. Secara praktis, hak akses ini setara dengan akses `root` penuh pada mesin *host*, sehingga bukan merupakan praktik *least privilege*.

4. **Bandingkan layer image `nginx:1.26-alpine` dan image custom yang Anda buat.**  
   Image `nginx:1.26-alpine` berfungsi sebagai *base image* baca-saja (*read-only*) yang berisi lapisan sistem operasi minimalis Alpine Linux beserta paket binary dan konfigurasi standar Nginx. Image custom `pens-web:1.0` mewarisi seluruh *layer* dasar dari `nginx:1.26-alpine` tanpa menduplikasinya, lalu menambahkan *layer* baru di bagian atas berisi metadata `LABEL` serta berkas statis `index.html` melalui instruksi `COPY`. Mekanisme *layering* ini menghemat ruang penyimpanan dan mempercepat waktu distribusi serta *build*.

5. **Kapan sebaiknya memilih VM daripada container?**  
   Virtual Machine (VM) lebih tepat dipilih ketika beban kerja membutuhkan isolasi keamanan yang sangat ketat melalui batas *hypervisor* dan kernel terpisah (misalnya lingkungan *multi-tenant* yang tidak saling percaya), ketika aplikasi harus berjalan di atas sistem operasi yang berbeda dari *host* (misalnya menjalankan Windows Server di atas *host* Linux), atau ketika menjalankan aplikasi *legacy* monolitik yang bergantung pada modul kernel maupun konfigurasi sistem tingkat rendah tertentu.

---

## 10. Kesimpulan

Praktikum Bab 2 berhasil membuktikan cara kerja dasar containerization menggunakan Docker Engine dalam mengemas dan menjalankan layanan web secara konsisten dan ringan. Melalui pengujian langsung terhadap container `web-public` (`nginx:1.26`) dan *custom image* `pens-web:1.0` (`nginx:1.26-alpine`), seluruh tahapan mulai dari penyusunan `Dockerfile`, *build image*, pemetaan port *host-to-container*, verifikasi fungsional dengan `curl`, hingga pembacaan log dan diagnosis galat `Connection refused` telah berhasil dilaksanakan secara sistematis.

Dari perspektif DevSecOps, praktikum ini menegaskan bahwa efisiensi container yang berbagi kernel *host* harus diimbangi dengan kesadaran terhadap batas keamanan (*security boundary*). Penerapan prinsip *least privilege*, pembatasan publikasi port jaringan, pengaturan *resource limits*, serta pemindaian kerentanan *image* merupakan langkah esensial yang harus diterapkan sebelum infrastruktur container dibawa ke lingkungan produksi.

---

## 11. Referensi

1. Ferry Astika Saputra, “Bab 2 — Konsep Container dan Instalasi Docker,” repository DevSecOps PENS, `bab-02.md`, diakses 2026: https://github.com/ferryas-pens/devsecops/blob/main/bab-02.md
2. Docker Documentation, *Docker Engine Security & Overview*, https://docs.docker.com/engine/security/
3. Open Container Initiative (OCI), *OCI Runtime and Image Specifications*, https://opencontainers.org/