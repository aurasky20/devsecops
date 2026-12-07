# LAPORAN PRAKTIKUM BAB 5

## Database Service di Docker: PostgreSQL, pgAdmin, Volume, Backup, dan Restore

**Nama**: Aura Sasi Kirana Dharma Acintya  
**NRP**: 3126640022  
**Kelas**: LJ D4 Teknik Informatika B  
**Dosen Pengampu**: Dr. Ferry Astika Saputra, ST, M.Sc

## 1. Tujuan Praktikum

Praktikum Bab 5 bertujuan memahami pengelolaan layanan basis data relasional (*stateful service*) di dalam container menggunakan PostgreSQL dan antarmuka manajemen pgAdmin4. Melalui praktikum ini, mahasiswa diharapkan mampu:

1. Menjalankan PostgreSQL dengan konfigurasi berbasis *environment variable* (`.env`) dan penyimpanan persisten menggunakan *named volume*.
2. Menginisialisasi skema serta data awal database secara otomatis menggunakan skrip SQL pada direktori `/docker-entrypoint-initdb.d`.
3. Menghubungkan dan mengelola database melalui utilitas CLI `psql` maupun antarmuka web pgAdmin4 pada jaringan internal Docker.
4. Melakukan pencadangan (*logical backup*) dengan `pg_dump`, verifikasi integritas dengan checksum SHA-256, serta pengujian pemulihan (*restore exercise*) dengan `pg_restore`.
5. Menerapkan *healthcheck* (`pg_isready`) serta memahami risiko keamanan dan operasional database berbasis container.

## 2. Dasar Teori Singkat

Berbeda dengan *stateless service*, layanan basis data dalam container memperlakukan data sebagai aset utama yang harus bertahan melampaui siklus hidup container. Karena *writable layer* container bersifat sementara dan terhapus ketika container dihapus, PostgreSQL wajib menggunakan **Docker Volume** (`pg-data`) untuk menyimpan data secara persisten. Meskipun demikian, persistensi volume tidak menggantikan prosedur *backup* dan *restore*, karena volume tetap dapat rusak atau terhapus akibat kesalahan operasional seperti perintah `docker compose down -v`.

Pada *image* resmi PostgreSQL, berkas `.sql` maupun `.sh` yang dipasang pada `/docker-entrypoint-initdb.d` hanya dieksekusi satu kali ketika direktori data (`PGDATA`) pada volume masih kosong. Untuk menjaga kesiapan layanan, *healthcheck* berbasis `pg_isready` digunakan guna memastikan PostgreSQL benar-benar siap menerima koneksi sebelum layanan dependen seperti `pgadmin` dijalankan. Dari sisi keamanan (*least privilege* dan pengelolaan rahasia), kredensial database tidak boleh ditulis secara *hardcoded* di dalam `compose.yaml` atau masuk ke repositori Git, melainkan dipisahkan ke berkas `.env` yang dilindungi `.gitignore` serta izin akses ketat, atau dikelola melalui *secret manager* pada lingkungan produksi.

## 3. Alat dan Lingkungan

| Komponen | Hasil Identifikasi |
| :--- | :--- |
| **Operating System** | Ubuntu (WSL2) |
| **Kernel** | Linux `6.18.33.2-microsoft-standard-WSL2` |
| **Pengguna Eksekusi** | `aura` (user non-root dalam grup `docker`) |
| **Direktori Kerja** | `~/docker-lab/bab-5` |
| **Database Engine** | `postgres:16-alpine` (PostgreSQL `16.15`) |
| **Database Management UI** | `dpage/pgadmin4:latest` |
| **Tools Pengujian & Backup** | Docker Compose v2, `psql`, `pg_isready`, `pg_dump`, `pg_restore`, `sha256sum` |

## 4. Langkah Praktikum

### 4.1 Persiapan Struktur Direktori, `.env`, dan `.gitignore`

Membuat direktori praktikum beserta subdirektori untuk inisialisasi SQL, penyimpanan hasil *backup*, konfigurasi pgAdmin, dan skrip otomatisasi. Kredensial disalin dari `.env.example` ke `.env` dengan pembatasan hak akses pemilik (`chmod 600`), serta didaftarkan ke `.gitignore` bersama berkas `.dump` dan `.sha256`:

```bash
mkdir -p ~/docker-lab/bab-5/{init,backup,pgadmin,scripts}
cd ~/docker-lab/bab-5
cp .env.example .env
chmod 600 .env
```

### 4.2 Penyusunan `compose.yaml`

Mengorkestrasi layanan `postgres-db` dan `pgadmin` di dalam jaringan internal `data-net`. Port dipetakan khusus pada antarmuka loopback (`127.0.0.1:5432:5432` dan `127.0.0.1:5050:80`), menggunakan *named volume* `pg-data` dan `pgadmin-data`, serta dilengkapi *healthcheck* `pg_isready` agar `pgadmin` menunggu hingga database berstatus `healthy`.

[GAMBAR 1]

### 4.3 Skrip Inisialisasi Skema (`init/01-schema.sql`) dan Konfigurasi `pgadmin/servers.json`

1. **`init/01-schema.sql`**: Mendefinisikan tabel `students` (`id`, `nrp`, `name`, `created_at`), indeks `idx_students_name`, serta menyisipkan dua data awal mahasiswa (`31230001` dan `31230002`) secara idempoten (`ON CONFLICT (nrp) DO NOTHING`).
2. **`pgadmin/servers.json`**: Mendaftarkan koneksi otomatis ke server `PostgreSQL Bab 5` menggunakan hostname service internal `postgres-db` pada port `5432` dan database `labdb`.

[GAMBAR 2]

### 4.4 Skrip Otomatisasi Backup (`scripts/backup.sh`) dan Restore Test (`scripts/restore-test.sh`)

Membuat dua skrip Bash yang diberikan izin eksekusi (`chmod +x`):
1. **`scripts/backup.sh`**: Mengekspor database `labdb` ke format biner terkompresi (`--format custom`) di direktori `backup/` dan menghasilkan sidik jari integritas `.sha256`.
2. **`scripts/restore-test.sh`**: Memvalidasi *checksum* berkas `.dump`, membuat ulang database pengujian terpisah (`labdb_restore_test`), memulihkan data menggunakan `pg_restore`, dan memverifikasi jumlah baris data.

### 4.5 Validasi Konfigurasi, Eksekusi Stack, Pengujian, dan Cleanup

Memvalidasi struktur file serta konfigurasi Docker Compose, menjalankan stack, menguji persistensi volume, menjalankan *backup* dan *restore test*, memantau resource, serta membersihkan lingkungan setelah selesai:

```bash
chmod +x scripts/backup.sh scripts/restore-test.sh
find . -maxdepth 3 -type f | sort
docker compose config
docker compose up -d
```

## 5. Hasil Pengujian

### 5.1 Ringkasan Hasil Verifikasi

| Pemeriksaan | Hasil Aktual | Status |
| :--- | :--- | :--- |
| Validasi `compose.yaml` & izin skrip | Service `postgres-db` dan `pgadmin` valid tanpa galat | Terpenuhi |
| Status container (`docker compose ps`) | `postgres-db` (`Up (healthy)`), `pgadmin` (`Up`) | Terpenuhi |
| Inisialisasi tabel & data awal (`init/01-schema.sql`) | Tabel `students` terbentuk dengan 2 baris data awal | Terpenuhi |
| Koneksi antarmuka web pgAdmin (`localhost:5050`) | Login berhasil dan terhubung ke server `PostgreSQL Bab 5` (`postgres-db`) | Terpenuhi |
| Persistensi volume setelah `down` & `up` | Record tambahan (`31230003`) tetap tersimpan di volume `pg-data` | Terpenuhi |
| Pembuatan backup & validasi checksum (`backup.sh`) | File `.dump` (`3.4K`) terbentuk dan `sha256sum --check` berstatus `OK` | Terpenuhi |
| Uji pemulihan database (`restore-test.sh`) | Restore ke `labdb_restore_test` sukses dengan 3 baris data identik | Terpenuhi |
| Keamanan repositori & kredensial | `.env`, `*.dump`, dan `*.sha256` dikecualikan oleh `.gitignore` | Terpenuhi |

### 5.2 Bukti Eksekusi dan Output

#### A. Eksekusi Stack dan Akses Web UI pgAdmin4

Menjalankan `docker compose up -d` menghasilkan status `Healthy` pada `postgres-db` dan `Started` pada `pgadmin`. Melalui browser pada `http://localhost:5050`, pengguna dapat masuk dan mengelola basis data `labdb` secara grafis:

[GAMBAR 3]

[GAMBAR 4]

[GAMBAR 5]

```text
NAME                  IMAGE                   SERVICE       STATUS                    PORTS
bab-5-pgadmin-1       dpage/pgadmin4:latest   pgadmin       Up 5 seconds              443/tcp, 127.0.0.1:5050->80/tcp
bab-5-postgres-db-1   postgres:16-alpine      postgres-db   Up 49 minutes (healthy)   127.0.0.1:5432->5432/tcp
```

#### B. Pengujian Skema Awal dan Persistensi Volume

Setelah menambahkan record baru (`31230003`, `Mahasiswa Tiga`), container dihentikan dan dihapus melalui `docker compose down`, lalu dijalankan kembali dengan `docker compose up -d`. Hasil kueri membuktikan seluruh 3 baris data tetap utuh di dalam volume `pg-data`:

```text
   nrp    |      name      
----------+----------------
 31230001 | Mahasiswa Satu
 31230002 | Mahasiswa Dua
 31230003 | Mahasiswa Tiga
(3 rows)
```

#### C. Pengujian Logical Backup (`pg_dump`), Checksum SHA-256, dan Restore Test (`pg_restore`)

Eksekusi `./scripts/backup.sh` menghasilkan berkas cadangan terkompresi beserta berkas `.sha256`. Selanjutnya, pengujian `./scripts/restore-test.sh` memvalidasi *checksum* dan memulihkan data ke database terpisah `labdb_restore_test` dengan hasil jumlah record yang sesuai:

[GAMBAR 6]

```text
backup/labdb-20261009T212147Z.dump: OK
total_students 
----------------
              3
(1 row)

[PASS] Restore berhasil ke database: labdb_restore_test
```

#### D. Monitoring Status Layanan, Volume, dan Penggunaan Disk

Pemeriksaan kesiapan database (`pg_isready`), versi PostgreSQL, daftar volume (`docker volume ls`), dan penggunaan ruang penyimpanan (`docker system df -v`) memastikan layanan berjalan stabil:

[GAMBAR 7]

## 6. Peta Konsep Arsitektur Bab 5

Diagram berikut merangkum alur keseluruhan arsitektur praktikum Bab 5, mulai dari pemisahan parameter konfigurasi yang aman dari repositori Git, inisialisasi skema SQL ke dalam PostgreSQL dengan penyimpanan persisten `pg-data`, manajemen via pgAdmin4 pada jaringan `data-net`, hingga siklus pencadangan (`pg_dump` + `sha256sum`) dan pengujian pemulihan pada database terpisah (`labdb_restore_test`):

[GAMBAR 8]

## 7. Troubleshooting dan Diagnosis Masalah

1. **Skrip Inisialisasi SQL Tidak Dijalankan Ulang saat Container Dibuat Ulang:**
   * **Gejala:** Pada log container ditemukan pesan `PostgreSQL Database directory appears to contain a database; Skipping initialization`, sehingga perubahan pada `init/01-schema.sql` tidak diterapkan.
   * **Diagnosis:** Entrypoint resmi PostgreSQL hanya mengeksekusi berkas di `/docker-entrypoint-initdb.d` apabila direktori data pada volume `pg-data` masih kosong guna mencegah penimpaan data eksisting.
   * **Solusi:** Untuk pengujian ulang inisialisasi dari awal di lingkungan lab, volume lama dibersihkan terlebih dahulu menggunakan `docker compose down -v`, sedangkan untuk perubahan skema pada database yang sudah berisi data digunakan mekanisme migrasi SQL terpisah.

2. **Pencegahan Kegagalan Koneksi pgAdmin saat Startup Bersamaan:**
   * **Gejala:** Layanan `pgadmin` dapat mengalami kegagalan koneksi awal apabila dijalankan sebelum proses inisialisasi PostgreSQL selesai sepenuhnya.
   * **Diagnosis:** Status container `running` belum menjamin daemon PostgreSQL siap menerima koneksi klien.
   * **Solusi:** Menerapkan `healthcheck` berbasis `pg_isready` pada `postgres-db` dan mengonfigurasi `depends_on` dengan `condition: service_healthy` pada layanan `pgadmin`.

## 8. Analisis Risiko Keamanan dan Operasional

1. **Keterbatasan Keamanan Berkas `.env` pada Lingkungan Produksi:**
   Meskipun `.env` telah dipisahkan dari `compose.yaml` dan dilindungi dengan `chmod 600` serta `.gitignore`, nilai variabel di dalamnya dimuat sebagai *environment variable* teks biasa (*plaintext*) yang dapat terbaca melalui `docker inspect`, *diagnostic dump*, atau celah kebocoran variabel proses.
2. **Eksposur Port Database ke Host dan Ketiadaan Enkripsi TLS Database:**
   Publikasi port `127.0.0.1:5432:5432` memungkinkan akses langsung dari sistem *host*, dan pengaturan `SSLMode: prefer` pada pgAdmin belum mewajibkan enkripsi TLS untuk komunikasi basis data.
3. **Risiko Penghapusan Data Permanen dan Ketiadaan Jadwal Backup Otomatis:**
   Perintah `docker compose down -v` menghapus seluruh *named volume* secara permanen. Selain itu, skrip `backup.sh` masih dijalankan secara manual dan menyimpan berkas cadangan pada sistem berkas lokal yang sama dengan *host* database, sehingga rentan hilang jika terjadi kegagalan disk *host*.
4. **Ketiadaan Pembatasan Resource dan Pemisahan Hak Akses Role:**
   Container PostgreSQL belum dilengkapi batas penggunaan CPU dan memori (`resource limits`), serta aplikasi dan manajemen masih menggunakan satu akun berhak akses tinggi (`labuser`).

## 9. Rekomendasi Perbaikan Menuju *Production-Like Environment*

1. **Penerapan Secret Manager dan Autentikasi yang Lebih Kuat:** Ganti penggunaan `.env` untuk kredensial sensitif dengan **Docker Secrets**, **HashiCorp Vault**, atau *Cloud Secrets Manager* yang mendukung rotasi kredensial otomatis, serta pisahkan role database sesuai prinsip *least privilege* (membedakan akun admin/migrasi dengan akun aplikasi).
2. **Penghapusan Published Port Database dan Wajib TLS:** Hapus pemetaan port `5432` ke *host* apabila akses cukup dilakukan melalui jaringan internal Docker, serta aktifkan sertifikat TLS pada server PostgreSQL dengan mode `sslmode=verify-full`.
3. **Otomatisasi Backup Off-Site, Enkripsi, dan WAL Archiving:** Jadwalkan eksekusi *backup* secara berkala (misalnya via *cron* atau *orchestrator job*), enkripsi berkas cadangan, simpan salinan ke penyimpanan eksternal terpisah (*off-site object storage*), serta terapkan *WAL archiving* untuk memenuhi target RPO dan RTO yang ketat.
4. **Penetapan Resource Limits dan Monitoring:** Tambahkan batasan memori dan CPU pada `compose.yaml` untuk mencegah *Out-Of-Memory* (OOM), serta integrasikan pemantauan metrik database menggunakan Prometheus (`postgres_exporter`) dan Grafana.

## 10. Evaluasi dan Latihan Mandiri

1. **Mengapa init script tidak dijalankan ulang saat volume lama masih ada?**
   Skrip inisialisasi pada `/docker-entrypoint-initdb.d` dirancang oleh *image* resmi PostgreSQL hanya untuk dijalankan ketika direktori data (`PGDATA`) masih kosong saat pertama kali dibuat. Jika *named volume* lama masih terpasang dan sudah berisi basis data, proses inisialisasi dilewati secara otomatis untuk melindungi data yang ada agar tidak tertimpa atau rusak.

2. **Apa risiko menaruh password database pada `docker-compose.yml`?**
   Menyimpan kata sandi secara eksplisit (*hardcoded*) di dalam `docker-compose.yml` berisiko membocorkan kredensial kepada siapa pun yang memiliki akses baca ke berkas konfigurasi tersebut atau ke repositori Git apabila berkas tidak sengaja terunggah (*commit*). Kredensial seharusnya dipisahkan ke berkas `.env` yang dikecualikan melalui `.gitignore` untuk tahap pengembangan, serta dikelola menggunakan *Docker Secrets* atau *Secret Manager* pada lingkungan produksi.

3. **Bagaimana cara membuktikan backup dapat dipulihkan?**
   Keberhasilan *backup* tidak cukup dibuktikan hanya dari keberadaan berkas `.dump` atau kecocokan nilai *checksum* SHA-256, melainkan harus dibuktikan melalui **uji pemulihan (*restore exercise*)** ke instance atau database terpisah (seperti `labdb_restore_test`). Setelah `pg_restore` selesai, dilakukan verifikasi struktur skema, integritas relasi, serta kesesuaian jumlah dan isi *record* dibandingkan dengan database sumber.

4. **Apa bedanya logical backup `pg_dump` dan backup filesystem volume mentah?**
   *Logical backup* menggunakan `pg_dump` mengekstrak struktur skema (DDL) dan isi data (DML) dalam format logis yang konsisten secara transaksional, bersifat portabel lintas versi PostgreSQL maupun arsitektur sistem, serta dapat dipulihkan secara selektif menggunakan `pg_restore`. Sebaliknya, *backup filesystem* volume mentah menyalin berkas biner fisik PostgreSQL secara langsung; metode ini menuntut kondisi database dalam keadaan berhenti (*cold backup*) atau mekanisme *filesystem snapshot* yang konsisten dengan WAL agar berkas data tidak korup, serta terikat pada versi mayor PostgreSQL yang sama.

5. **Apa dampak `docker compose down -v` terhadap database?**
   Perintah `docker compose down -v` menghentikan dan menghapus seluruh container, jaringan internal, sekaligus **menghapus seluruh *named volume*** (`pg-data` dan `pgadmin-data`) yang didefinisikan pada proyek Compose. Akibatnya, seluruh data basis data dan pengaturan server yang tersimpan di dalam volume tersebut akan terhapus secara permanen.

## 11. Kesimpulan

Praktikum Bab 5 berhasil membangun dan memverifikasi layanan basis data PostgreSQL beserta antarmuka manajemen pgAdmin4 secara terisolasi menggunakan Docker Compose. Penerapan *named volume* (`pg-data` dan `pgadmin-data`) terbukti menjaga persistensi data meskipun container dihentikan dan dibuat ulang, sementara penggunaan `healthcheck` (`pg_isready`) menjamin kesiapan koneksi sebelum layanan dependen dijalankan.

Selain itu, aspek keamanan dan pemulihan bencana (*disaster recovery*) telah dipraktikkan melalui pemisahan kredensial ke berkas `.env` yang dilindungi `.gitignore` serta izin akses ketat, otomatisasi *logical backup* terkompresi menggunakan `pg_dump`, verifikasi integritas melalui *checksum* SHA-256, serta pengujian pemulihan pada database terpisah (`labdb_restore_test`). Untuk kesiapan lingkungan *production-like*, konfigurasi ini perlu ditingkatkan dengan penerapan *secret manager*, enkripsi TLS koneksi database, pembatasan sumber daya container, serta penyimpanan cadangan otomatis di lokasi eksternal yang terenkripsi.

## 12. Referensi

1. Ferry Astika Saputra, “Bab 5 — Database Service di Docker: PostgreSQL,” repository DevSecOps PENS, `bab-05.md`, diakses 2026: https://github.com/ferryas-pens/devsecops/blob/main/bab-05.md
2. PostgreSQL Global Development Group, *PostgreSQL 16 Documentation: Backup and Restore (`pg_dump` & `pg_restore`)*, https://www.postgresql.org/docs/16/backup.html
3. Docker Documentation, *Manage data in Docker (Volumes)*, https://docs.docker.com/storage/volumes/