# LAPORAN PRAKTIKUM BAB 2
## Containerization dan Docker sebagai Dasar Lingkungan DevSecOps

**Nama**: Aura Sasi Kirana Dharma Acintya  
**NRP**: 3126640022  
**Dosen Pengampu**: Dr. Ferry Astika Saputra, ST, M.Sc  
**Program Studi**: Sarjana Terapan Teknik Informatika, Departemen Teknik Informatika dan Komputer, Politeknik Elektronika Negeri Surabaya  

## 1. Rangkuman

Containerization dan Docker menjadi dasar lingkungan DevSecOps. Container mengemas aplikasi beserta dependency dan konfigurasi sehingga dapat dijalankan secara lebih konsisten di berbagai lingkungan. Berbeda dengan virtual machine yang memiliki guest OS dan kernel sendiri, container berbagi kernel host sehingga umumnya lebih ringan dan cepat dijalankan. Docker memiliki beberapa komponen penting, seperti Docker Client, Docker Engine/Daemon, image, container, registry, network, dan volume.

Materi kemudian mempraktikkan penggunaan Docker, mulai dari instalasi Docker Engine pada Ubuntu, menjalankan container Nginx dan Ubuntu, sampai membuat image custom menggunakan Dockerfile. Beberapa perintah penting yang perlu dipahami adalah `docker run` untuk membuat dan menjalankan container, `docker ps` untuk melihat container, `docker logs` untuk melihat log, `docker exec` untuk masuk ke container, dan `docker build` untuk membuat image dari Dockerfile. Image sendiri tersusun dari beberapa layer, sedangkan container menambahkan writable layer ketika image dijalankan.

Bagian penting lainnya adalah verifikasi dan keamanan container. Container harus diperiksa melalui status, log, network, volume, dan konfigurasi agar masalah dapat didiagnosis secara sistematis. Dockerfile sebaiknya menggunakan base image yang jelas/spesifik, menghindari penyimpanan secret di dalam image, dan menjalankan aplikasi sebagai non-root jika memungkinkan. Container memang lebih ringan daripada VM, tetapi bukan berarti otomatis aman; karena container berbagi kernel host, diperlukan hardening, pembatasan privilege, dan pengelolaan resource yang baik.

## 2. Evaluasi dan Latihan Mandiri

**1. Mengapa penggunaan tag `latest` tidak dianjurkan untuk deployment yang harus reproducible?**

Tag `latest` tidak dianjurkan karena tag tersebut dapat menunjuk ke image yang berbeda pada waktu yang berbeda. Hal ini menyebabkan hasil build dan deployment tidak selalu sama. Untuk reproducibility sebaiknya menggunakan versi image yang spesifik dan, jika diperlukan, melakukan pinning menggunakan digest.

**2. Jelaskan peran containerd dan runc dalam arsitektur Docker.**

containerd berperan mengelola lifecycle container, sedangkan runc merupakan low-level runtime yang menjalankan proses container berdasarkan standar OCI. Keduanya bekerja di bawah Docker daemon untuk menjalankan container.

**3. Apa konsekuensi keamanan dari memasukkan user ke group `docker`?**

Memasukkan user ke docker group memberikan user kemampuan untuk berinteraksi dengan Docker daemon tanpa menggunakan `sudo`. Masalahnya, Docker daemon memiliki hak akses yang sangat tinggi terhadap host. User yang memiliki akses tersebut dapat melakukan tindakan seperti menjalankan container dengan privilege tinggi atau memasang filesystem host ke dalam container. Akibatnya, akses ke Docker daemon pada praktiknya dapat memberikan kemampuan yang setara dengan akses root pada host. Oleh karena itu, docker group bukan mekanisme *least privilege*.

**4. Bandingkan layer image `nginx:1.26-alpine` dan image custom yang Anda buat.**

`nginx:1.26-alpine` merupakan base image yang menyediakan Alpine Linux dan Nginx. Image custom menggunakan image tersebut sebagai dasar, kemudian menambahkan file aplikasi seperti `index.html` melalui Dockerfile. Dengan sistem layer, layer dasar dapat digunakan kembali sehingga mengurangi duplikasi dan mempercepat proses build.

**5. Kapan sebaiknya memilih VM daripada container?**

VM sebaiknya digunakan ketika membutuhkan isolasi yang lebih kuat, guest OS/kernel sendiri, menjalankan sistem operasi berbeda, atau aplikasi legacy yang membutuhkan lingkungan khusus. Container lebih cocok untuk aplikasi modern, microservices, CI/CD, dan deployment yang membutuhkan startup cepat serta efisiensi resource.

## 3. Praktikum

### 3.1 `docker compose ps` atau `docker ps` yang sedang berjalan

![Hasil docker ps: web-public dan pens-app berjalan](images/bab-02/p07-1.png)

Berdasarkan hasil `docker ps`, terdapat dua container yang sedang berjalan, yaitu `web-public` menggunakan image `nginx:1.26` dan `pens-app` menggunakan image custom `pens-web:1.0`. Container `web-public` memetakan port host 8080 ke port 80 container, sedangkan `pens-app` memetakan port host 9090 ke port 80 container. Hal ini menunjukkan bahwa kedua service berhasil dibuat dan dijalankan oleh Docker.

### 3.2 Hasil curl/browser/API/dashboard

![curl ke localhost:8080 (Nginx)](images/bab-02/p07-2.png)

![curl ke localhost:9090 (pens-app)](images/bab-02/p07-3.png)

Pengujian dilakukan menggunakan curl untuk memastikan service tidak hanya berstatus running, tetapi juga dapat menerima request. Request ke `localhost:8080` mengarah ke container `web-public` yang menjalankan Nginx. Sementara request ke `localhost:9090` mengarah ke container `pens-app` yang menggunakan image custom `pens-web:1.0`. Hasil response menunjukkan bahwa kedua service dapat diakses sesuai port yang telah dipublikasikan.

### 3.3 Cuplikan log atau query yang menunjukkan sistem bekerja

![docker logs --tail 20 web-public](images/bab-02/p08-1.png)

Pemeriksaan log dilakukan menggunakan `docker logs` untuk melihat aktivitas container. Setelah service diakses menggunakan curl, log digunakan untuk memastikan request benar-benar diproses oleh container. Pemeriksaan log juga dapat digunakan sebagai langkah awal troubleshooting apabila service tidak dapat diakses.

### 3.4 Masalah yang muncul dan cara mendiagnosis

![Connection refused saat mengakses localhost:8080](images/bab-02/p08-2.png)

Masalah yang ditemukan adalah `Connection refused` ketika mengakses `localhost:8080`. Diagnosis dimulai dengan memeriksa status container menggunakan `docker ps` dan `docker ps -a`. Pemeriksaan tersebut digunakan untuk mengetahui apakah container `web-public` sedang berjalan. Selanjutnya log container diperiksa menggunakan `docker logs` dan port mapping diverifikasi menggunakan `docker port`. Dari pemeriksaan tersebut diketahui bahwa service yang seharusnya menggunakan port 8080 tidak sedang berjalan. Container kemudian dijalankan kembali dengan mapping `-p 8080:80`, setelah itu pengujian `curl http://localhost:8080` dilakukan kembali dan berhasil mendapatkan response Nginx.

### 3.5 Risiko keamanan atau operasional yang relevan

Salah satu risiko keamanan pada praktikum adalah publikasi port menggunakan `-p 8080:80`. Jika port dipublikasikan pada seluruh interface host, service dapat diakses dari jaringan yang seharusnya tidak memiliki akses. Pada production-like environment, hanya service yang memang perlu diakses dari luar yang sebaiknya dipublikasikan. Service internal sebaiknya ditempatkan pada network internal dan akses eksternal dikendalikan menggunakan firewall atau reverse proxy.

Dari sisi operasional, container yang tidak memiliki batas resource berpotensi menggunakan CPU atau memory secara berlebihan. Kondisi tersebut dapat menyebabkan service lain pada host mengalami penurunan performa atau bahkan berhenti. Oleh karena itu, production-like environment perlu menerapkan resource limit berdasarkan hasil pengukuran workload.

### 3.6 Rekomendasi perbaikan bila dibawa ke production-like environment

Jika praktikum ini dikembangkan menjadi production-like environment, beberapa perbaikan perlu dilakukan:

1. Published port harus dibatasi hanya untuk service yang memang membutuhkan akses eksternal.
2. Container sebaiknya dijalankan menggunakan user non-root dan privilege yang minimal.
3. Resource seperti CPU, memory, dan jumlah proses perlu dibatasi untuk mencegah satu container mengganggu service lain.
4. Image perlu dilakukan vulnerability scanning dan diperbarui secara berkala.
5. Konfigurasi secret tidak boleh disimpan langsung di Dockerfile atau image.
6. Untuk operasional, logging dan monitoring perlu diterapkan agar gangguan dapat terdeteksi dan ditelusuri.
