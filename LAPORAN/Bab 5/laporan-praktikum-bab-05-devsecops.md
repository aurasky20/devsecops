# LAPORAN PRAKTIKUM BAB 5
## Database Service di Docker: PostgreSQL, pgAdmin, Volume, Backup, dan Restore

**Nama**: Aura Sasi Kirana Dharma Acintya  
**NRP**: 3126640022  
**Dosen Pengampu**: Dr. Ferry Astika Saputra, ST, M.Sc  
**Program Studi**: Sarjana Terapan Teknik Informatika, Departemen Teknik Informatika dan Komputer, Politeknik Elektronika Negeri Surabaya  

> Pengerjaan praktikum dilakukan secara mandiri. Tetapi penulisan laporan ini dibantu dengan AI.

## 1. Rangkuman

Materi Bab 5 tentang penggunaan Database Service di Docker: PostgreSQL berfokus pada cara menjalankan database PostgreSQL di dalam container Docker agar pengelolaan database lebih praktis dan konsisten. Dengan menggunakan Docker, PostgreSQL dapat dikonfigurasi melalui variabel lingkungan, seperti nama database, username, dan password, serta dijalankan bersama layanan aplikasi menggunakan Docker Compose. Pemisahan database ke dalam service tersendiri juga memudahkan pengaturan komunikasi antar-container melalui jaringan Docker.

Selain menjalankan database, hal penting yang perlu diperhatikan adalah penyimpanan data, kesiapan layanan, dan keamanan. Docker volume digunakan agar data PostgreSQL tetap tersimpan meskipun container dihentikan atau dibuat ulang, sedangkan health check membantu memastikan database siap menerima koneksi sebelum digunakan oleh layanan lain. Konfigurasi jaringan dan port perlu diatur sesuai kebutuhan agar akses database tetap terkendali.

Dengan demikian, penggunaan PostgreSQL sebagai database service di Docker membantu memisahkan pengelolaan data dari aplikasi, mempermudah konfigurasi lingkungan pengembangan, serta menjaga data tetap tersedia melalui penyimpanan persisten. Penerapan konfigurasi yang tepat juga mendukung stabilitas layanan dan menjadi dasar penting ketika PostgreSQL diintegrasikan dengan service lain dalam sebuah aplikasi berbasis Docker.

## 2. Evaluasi dan Latihan Mandiri

**1. Mengapa init script tidak dijalankan ulang saat volume lama masih ada?**

Init script tidak dijalankan ulang saat volume lama masih ada karena script inisialisasi PostgreSQL di Docker umumnya hanya dijalankan ketika direktori data database masih kosong atau saat pertama kali dibuat. Jika volume lama masih digunakan, data database sudah tersimpan sehingga proses inisialisasi dilewati agar data yang ada tidak tertimpa.

**2. Apa risiko menaruh password database pada `docker-compose.yml`?**

Password dapat terbaca oleh orang yang memiliki akses ke file tersebut atau repositori Git tempat file disimpan. Jika file dibagikan atau diunggah ke repositori publik, pihak lain dapat memperoleh akses database. Oleh karena itu, password sebaiknya dikelola menggunakan file `.env` yang tidak dimasukkan ke Git atau mekanisme pengelolaan secrets.

**3. Bagaimana cara membuktikan backup dapat dipulihkan?**

Dengan melakukan uji pemulihan (restore) ke database atau lingkungan pengujian yang terpisah. Setelah proses pemulihan selesai, periksa apakah tabel, struktur, dan data penting tersedia serta sesuai dengan database asal. Backup dianggap dapat diandalkan jika proses pemulihan berhasil dan data dapat digunakan kembali.

**4. Apa bedanya logical backup `pg_dump` dan backup filesystem volume mentah?**

`pg_dump` menyimpan struktur dan isi database dalam format logis yang dapat dipulihkan menggunakan PostgreSQL, sedangkan backup filesystem volume mentah menyalin berkas data fisik PostgreSQL dari volume. Backup mentah perlu memperhatikan konsistensi data dan kondisi database saat menyalin, sementara `pg_dump` lebih fleksibel untuk pemulihan logis atau pemindahan data.

**5. Apa dampak `docker compose down -v` terhadap database?**

Container dan jaringan yang dibuat oleh Docker Compose akan dihentikan dan dihapus, serta volume yang terkait dengan konfigurasi Compose juga akan dihapus. Jika data PostgreSQL disimpan pada volume tersebut, data database dapat ikut terhapus secara permanen. Oleh karena itu, harus memastikan backup tersedia sebelum menjalankan perintah ini.

## 3. Praktikum dan Analisis

### 3.1 File `.env.example` dan `.gitignore`

![Membuat .env.example, .env, chmod 600, dan .gitignore](images/bab-05/p04-1.png)

- `nano` → untuk membuka atau mengedit file teks melalui terminal.
- `.env.example` → file templat yang berisi daftar variabel lingkungan tanpa nilai rahasia asli, digunakan sebagai panduan/acuan pembuatan file `.env`.
- `cp` → untuk membuat salinan file atau direktori.
- `.env` → file penyimpan variabel lingkungan dan kredensial aktif yang dibaca oleh aplikasi/Docker.
- `chmod` → untuk mengubah hak akses (permissions) file atau direktori.
- `600` → opsi hak akses agar file hanya dapat dibaca dan ditulis oleh pemilik file (owner-only read/write).
- `.gitignore` → file konfigurasi Git untuk menentukan daftar file atau direktori yang diabaikan agar tidak terunggah ke repositori.

### 3.2 File `compose.yaml`

![nano compose.yaml](images/bab-05/p04-2.png)

![Isi compose.yaml](images/bab-05/p04-3.png)

- `compose.yaml` → file konfigurasi Docker Compose untuk mendefinisikan dan menjalankan beberapa container secara bersamaan.
- `postgres-db:` → nama layanan untuk container basis data PostgreSQL.
- `image:` → menentukan image Docker resmi yang digunakan beserta versinya (misal: `postgres:16-alpine` dan `dpage/pgadmin4:latest`).
- `environment:` → variabel lingkungan di dalam container yang nilainya diambil dari file `.env` (seperti `${POSTGRES_DB}`).
- `ports:` → memetakan port komputer lokal ke port container (`127.0.0.1:5432:5432` agar PostgreSQL hanya bisa diakses dari localhost).
- `pgadmin:` → nama layanan untuk aplikasi manajemen database berbasis web.
- `depends_on:` → memastikan pgAdmin baru akan berjalan setelah `postgres-db` berada dalam kondisi sehat (healthy).
- `volumes:` (tingkat utama) → mendefinisikan volume privat permanen (`pg-data` dan `pgadmin-data`) yang dikelola oleh Docker.
- `networks:` (tingkat utama) → mendefinisikan jaringan privat berjenis bridge yang menghubungkan antar-container.

### 3.3 File `init/01-schema.sql`

![nano init/01-schema.sql](images/bab-05/p05-1.png)

![Isi 01-schema.sql](images/bab-05/p05-2.png)

- `01-schema.sql` → file skrip SQL inisialisasi yang dieksekusi otomatis saat container PostgreSQL pertama kali dinyalakan untuk membuat struktur tabel dan mengisi data awal.

### 3.4 File `pgadmin/servers.json`

![nano pgadmin/servers.json](images/bab-05/p06-1.png)

![Isi servers.json](images/bab-05/p06-2.png)

- `servers.json` → file konfigurasi pgAdmin yang digunakan untuk mendaftarkan dan menghubungkan koneksi server PostgreSQL secara otomatis saat container pgAdmin pertama kali berjalan.
- `Servers` → objek tingkat utama (root object) yang menampung daftar seluruh server basis data yang dikonfigurasi.
- `1` → ID unik atau kunci pengenal untuk konfigurasi server pertama.
- `Name` → menentukan nama tampilan (display name) untuk koneksi server yang akan muncul pada antarmuka/pohon navigasi pgAdmin.
- `Group` → mengelompokkan server ke dalam folder/kategori spesifik di antarmuka pgAdmin untuk kerapian manajemen server.
- `Host` → menentukan alamat/nama host tujuan koneksi (menggunakan nama service Docker `postgres-db` agar terhubung melalui jaringan internal Docker).
- `Port` → menentukan nomor port layanan PostgreSQL yang dituju (5432).
- `MaintenanceDB` → menentukan nama basis data awal yang digunakan pgAdmin saat pertama kali membuat koneksi tingkat awal (`labdb`).
- `Username` → menentukan nama pengguna yang digunakan pgAdmin untuk otentikasi login ke basis data (`labuser`).
- `SSLMode` → menentukan mode enkripsi SSL untuk koneksi jaringan (`prefer` berarti mencoba koneksi aman terenkripsi SSL terlebih dahulu, lalu beralih ke koneksi biasa jika SSL tidak tersedia).

### 3.5 File `scripts/backup.sh` dan `scripts/restore-test.sh`

![nano scripts/backup.sh dan scripts/restore-test.sh](images/bab-05/p07-1.png)

**`scripts/backup.sh`**

- `scripts/backup.sh` → melakukan pencadangan (backup) basis data PostgreSQL ke dalam file `.dump` terkompresi beserta pembuatan nilai hash SHA-256 untuk verifikasi integritas file.
- `cd "$(dirname "$0")/.."` → memastikan skrip selalu dieksekusi dari direktori utama proyek (project root).
- `set -a` / `source .env` / `set +a` → memuat dan mengimpor seluruh variabel dari file `.env` ke dalam environment skrip.
- `mkdir -p backup` → membuat direktori `backup/` jika belum ada.
- `docker compose exec -T postgres-db` → menjalankan perintah di dalam container `postgres-db` secara non-interaktif (tanpa alokasi TTY).
- `pg_dump` → utilitas bawaan PostgreSQL untuk mengekstrak/mengekspor struktur dan isi basis data.
- `--format custom` → mengompres file hasil backup menjadi format biner kustom PostgreSQL yang optimal dan siap dipulihkan kembali menggunakan `pg_restore`.
- `--no-owner` dan `--no-privileges` → mencegah penyimpanan hak kepemilikan dan izin akses lokal agar file backup fleksibel dipulihkan di lingkungan/server lain.
- `sha256sum "$dump_file" > "$checksum_file"` → menghitung dan menyimpan sidik jari digital (checksum SHA-256) dari file backup untuk pengujian integritas data.

**`scripts/restore-test.sh`**

- `scripts/restore-test.sh` → menguji proses pemulihan data (disaster recovery) dari file `.dump` ke basis data pengujian (temporary restore database) serta memverifikasi jumlah data yang berhasil dipulihkan.
- `dump_file="${1:-}"` → mengambil argumen pertama dari perintah CLI sebagai jalur (path) file `.dump` yang akan dipulihkan.
- `restore_database="${POSTGRES_DB}_restore_test"` → menentukan nama basis data khusus untuk uji pemulihan agar tidak menimpa (overwrite) basis data utama.
- `sha256sum --check "${dump_file}.sha256"` → memverifikasi apakah file backup mengalami kerusakan data (corrupt) atau modifikasi sebelum dipulihkan.
- `dropdb` → menghapus basis data pengujian lama jika sudah ada (`--if-exists`).
- `createdb` → membuat basis data baru sebagai wadah uji coba pemulihan data.
- `pg_restore` → utilitas untuk memulihkan isi basis data dari file ekspor berformat custom yang dihasilkan oleh `pg_dump`.

### 3.6 Permission dan validasi file

![chmod +x, find, dan docker compose config](images/bab-05/p08-1.png)

![docker compose config --services](images/bab-05/p08-2.png)

- `chmod +x scripts/backup.sh scripts/restore-test.sh` → untuk memberikan hak akses eksekusi (executable permission) pada skrip `backup.sh` dan `restore-test.sh` agar keduanya bisa dijalankan langsung sebagai program/skrip Bash.
- `find . -maxdepth 3 -type f | sort` → untuk mencari dan menampilkan daftar seluruh file (`-type f`) dari direktori saat ini hingga kedalaman maksimal 3 tingkat folder (`-maxdepth 3`), lalu mengurutkan hasilnya secara abjad (`sort`).
- `docker compose config` → untuk memvalidasi sintaks serta menampilkan hasil penggabungan/resolusi konfigurasi file `compose.yaml` (termasuk nilai variabel dari `.env` yang sudah terisi).
- `docker compose config --services` → untuk menampilkan daftar nama seluruh layanan (services) yang didefinisikan di dalam `compose.yaml` (`postgres-db` dan `pgadmin`).

### 3.7 Menjalankan stack

![docker compose up -d, ps, dan logs](images/bab-05/p09-1.png)

![Halaman login pgAdmin (localhost:5050)](images/bab-05/p09-2.png)

![Dashboard pgAdmin dengan server PostgreSQL Bab 5](images/bab-05/p09-3.png)

- `docker compose up -d` → membuat dan menjalankan seluruh layanan/container (`postgres-db` dan `pgadmin`) di latar belakang (detached mode).
- `docker compose ps` → menampilkan status daftar container yang sedang berjalan beserta status healthcheck, port, dan nama containernya.
- `docker compose logs --tail 100` → menampilkan 100 baris terakhir dari catatan aktivitas (log) seluruh container untuk memeriksa apakah ada error saat inisialisasi.

### 3.8 Menguji schema dan data awal

![Query tabel students](images/bab-05/p10-1.png)

- `docker compose exec` → mengeksekusi/menjalankan perintah di dalam container Docker yang sedang berjalan.
- `-T` → opsi untuk menonaktifkan alokasi TTY interaktif (berguna untuk menjalankan skrip non-interaktif atau otomatisasi).
- `postgres-db` → nama layanan (service) container basis data yang dituju.
- `psql` → utilitas CLI (command-line interface) bawaan PostgreSQL untuk mengeksekusi perintah atau query SQL.
- `-U labuser` → menentukan nama pengguna untuk login ke basis data (`labuser`).
- `-d labdb` → menentukan nama basis data target yang ingin diakses (`labdb`).
- `-c` → opsi untuk menjalankan satu perintah/query SQL langsung dari baris perintah tanpa masuk ke mode interaktif `psql`.
- `"\dt"` → perintah internal `psql` untuk menampilkan daftar tabel (display tables) yang ada di dalam basis data `labdb`.

### 3.9 Menguji persistensi volume

![INSERT, docker compose down, up, lalu SELECT](images/bab-05/p11-1.png)

- `docker compose exec` → mengeksekusi/menjalankan perintah di dalam container Docker yang sedang berjalan.
- `docker compose down` → menghentikan (stop) dan menghapus (remove) seluruh container dan jaringan virtual yang dibuat oleh `docker compose up`, namun data pada named volume `pg-data` tetap aman tersimpan.
- `psql -c "SELECT nrp, name FROM students ORDER BY nrp;"` → query SQL untuk mengambil dan menampilkan kolom `nrp` dan `name` dari tabel `students` dengan urutan berdasarkan NRP. Perintah ini biasanya gagal jika dijalankan langsung setelah `docker compose down` karena container PostgreSQL dalam kondisi mati.

### 3.10 Backup dan restore test

![Backup, verifikasi checksum, dan restore test](images/bab-05/p12-1.png)

- `ls -lh backup/` → menampilkan daftar seluruh file di dalam folder `backup/` secara detail (long format) beserta ukuran file dalam format yang mudah dibaca (human-readable seperti KB, MB).
- `sha256sum --check backup/*.dump.sha256` → memverifikasi integritas file cadangan berformat `.dump` dengan mencocokkan nilai hash SHA-256 yang tersimpan untuk memastikan file tidak rusak (corrupt).
- `latest_dump="$(find backup -maxdepth 1 -name '*.dump' -type f | sort | tail -n 1)"` → mencari file `.dump` di direktori `backup/`, mengurutkannya, lalu mengambil file backup terbaru/terakhir (`tail -n 1`) dan menyimpannya ke dalam variabel `latest_dump`.
- `./scripts/restore-test.sh "$latest_dump"` → mengeksekusi skrip pengujian restore untuk memulihkan file backup terbaru ke basis data uji coba (`labdb_restore_test`).
- `-d labdb_restore_test` → menentukan nama basis data target pengujian pemulihan (`labdb_restore_test`).

### 3.11 Monitoring

![Log, pg_isready, versi PostgreSQL, volume, dan disk usage](images/bab-05/p13-1.png)

- `docker compose logs postgres-db --tail 10` → menampilkan 10 baris terakhir dari catatan aktivitas (log) khusus untuk layanan container `postgres-db`.
- `docker compose exec -T postgres-db pg_isready -U labuser -d labdb` → menjalankan utilitas `pg_isready` di dalam container untuk mengecek status kesiapan server PostgreSQL dalam menerima koneksi pada basis data `labdb` dengan pengguna `labuser`.
- `docker compose exec -T postgres-db psql -U labuser -d labdb -c "SELECT version();"` → mengeksekusi query SQL di dalam container untuk mengambil dan menampilkan informasi versi sistem PostgreSQL yang sedang aktif.
- `docker volume ls` → menampilkan daftar seluruh volume penyimpanan yang dikelola oleh Docker di komputer/server lokal (termasuk `pg-data` dan `pgadmin-data`).
- `docker system df -v` → menampilkan analisis dan rincian penggunaan ruang disk oleh seluruh komponen Docker (image, container, volume, dan build cache) secara mendetail (verbose).

### 3.12 Cleanup aman

![dropdb restore test dan docker compose down -v](images/bab-05/p14-1.png)

- `dropdb` → utilitas CLI bawaan PostgreSQL untuk menghapus/membuang suatu basis data.
- `--if-exists` → opsi agar perintah tidak menghasilkan error jika basis data target tidak ditemukan.
- `labdb_restore_test` → nama basis data pengujian hasil restore yang akan dihapus untuk membersihkan sisa pengujian.
- `-v` → opsi (volumes) untuk menghapus seluruh named volumes (`pg-data` dan `pgadmin-data`), sehingga seluruh data basis data dan konfigurasi pgAdmin dibersihkan secara permanen (clean teardown).

### 3.13 Checklist PASS

- [x] `docker compose config` tidak menghasilkan galat.
- [x] PostgreSQL berstatus healthy.
- [x] Tabel `students` dan data awal tersedia.
- [x] pgAdmin dapat terhubung menggunakan hostname `postgres-db`.
- [x] Data tetap tersedia setelah `docker compose down` dan `up`.
- [x] Backup dump berukuran lebih dari nol.
- [x] Checksum backup valid.
- [x] Restore berhasil pada database `labdb_restore_test`.
- [x] Jumlah dan isi record hasil restore sesuai database sumber.
- [x] Credential dan dump tidak masuk repository Git.

## 4. Pertanyaan Tambahan

### 4.1 Bagaimana cara terbaik menyimpan kredensial database, jika `.env` tidak direkomendasikan?

**Alasan `.env` tidak direkomendasikan:**

- Environment variable bisa terekspos. Data dari `.env` dimuat ke environment variable yang dapat terlihat melalui log, `docker inspect`, crash dump, atau bahkan diakses oleh library berbahaya.
- File `.env` disimpan sebagai teks biasa, tidak terenkripsi. File ini bisa tidak sengaja masuk ke Git, backup, atau terbaca jika terjadi celah keamanan seperti LFI.
- `.env` cocok untuk konfigurasi biasa, tetapi bukan tempat yang aman untuk menyimpan kredensial penting seperti master password, API key, atau root database credentials di lingkungan produksi. Gunakan Secret Manager atau Vault yang lebih aman.

**Alternatif yang lebih aman daripada `.env`:**

- **Secrets Manager**: aplikasi mengambil rahasia langsung saat berjalan, bukan menyimpannya di file.
  - HashiCorp Vault: mendukung dynamic secrets, auto-rotation, dan audit log.
  - Cloud Secrets Manager: AWS Secrets Manager, GCP Secret Manager, Azure Key Vault.
- **Secrets pada container/Kubernetes**: untuk aplikasi berbasis container.
  - Docker Secrets: menyimpan rahasia di memori, bukan environment variable.
  - Kubernetes Secrets + External Secrets Operator (ESO): sinkronisasi rahasia dari Vault atau cloud secrets manager tanpa menyimpannya di Git.
- **Passwordless authentication**: mengurangi atau menghilangkan kebutuhan menyimpan password.
  - IAM Database Authentication: login menggunakan identitas server/pod dan token sementara.
  - mTLS / Certificate Authentication: menggunakan sertifikat digital sebagai pengganti password.

### 4.2 Peta konsep praktikum Bab 5

![Peta konsep Bab 5: PostgreSQL, pgAdmin, volume, backup, dan restore](images/bab-05/p16-1.png)

## 5. Kesimpulan

Implementasi PostgreSQL, pgAdmin, Volume, Backup, dan Restore pada praktikum ini berhasil membangun lingkungan basis data yang terisolasi, aman, dan dapat diandalkan menggunakan Docker Compose. Penggunaan container PostgreSQL dan pgAdmin yang terhubung dalam jaringan internal privat terbukti mempermudah pengelolaan serta akses antarmuka web secara efisien. Keandalan penyimpanan data telah teruji melalui penerapan Docker Volume yang menjaga persistensi data agar tidak hilang saat container dihentikan. Selain itu, aspek keamanan dan integritas data diperkuat dengan pemisahan kredensial melalui variabel lingkungan, proteksi hak akses file, pembatasan upload ke Git, serta otomatisasi pembuatan cadangan logis terkompresi yang dilengkapi verifikasi checksum SHA-256 dan pengujian pemulihan pada database terpisah.

Secara keseluruhan, penggunaan arsitektur berbasis container ini sangat efektif untuk memisahkan manajemen data dari logika aplikasi utama, menyederhanakan konfigurasi lingkungan pengembangan, serta menjamin ketersediaan data. Skema ini memberikan landasan operasional DevSecOps yang kokoh karena mempermudah otomatisasi tugas-tugas rutin seperti inisialisasi skema awal, pemantauan status kesehatan layanan, pencadangan berkala, hingga prosedur pemulihan bencana (disaster recovery). Dengan demikian, pendekatan ini sangat direkomendasikan untuk diterapkan baik pada tahap pengembangan lokal maupun sebagai dasar integrasi layanan basis data pada skala produksi.
