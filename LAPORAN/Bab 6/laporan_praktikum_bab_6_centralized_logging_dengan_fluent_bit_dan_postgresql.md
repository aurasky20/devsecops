# LAPORAN WORKSHOP DEVOPS
## Bab 6: Centralized Logging dengan Fluent Bit dan PostgreSQL

**Disusun oleh:**  
Aura Sasi Kirana Dharma Acintya (NRP. 3126640022)

**Dosen Pengampu:**  
Dr. Ferry Astika Saputra, ST, M.Sc

**PROGRAM STUDI SARJANA TERAPAN TEKNIK INFORMATIKA**  
**DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER**  
**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**  
**2026**

---

## A. Pendahuluan

Pada arsitektur aplikasi modern berbasis kontainer, sifat kontainer yang *ephemeral* (sementara) menjadi tantangan tersendiri dalam pengelolaan log. Ketika sebuah kontainer mengalami *crash*, dihentikan, atau diperbarui, data log aplikasi yang tersimpan secara lokal di dalam kontainer tersebut akan hilang. Hal ini menyulitkan proses penelusuran masalah (*debugging*), pemantauan sistem, dan kebutuhan pemeliharaan (*audit log*).

Untuk mengatasi permasalahan tersebut, diterapkan mekanisme **Centralized Logging**. Pada praktikum Bab 6 ini, *centralized logging* diimplementasikan menggunakan **Fluent Bit** sebagai *log collector/router* yang ringan dan **PostgreSQL** sebagai *backend storage*. Melalui integrasi Docker `fluentd` *logging driver*, seluruh keluaran `stdout` dan `stderr` dari berbagai kontainer (*service generator*) dapat dikumpulkan secara terpusat. Data log kemudian disimpan dalam bentuk tipe data `JSONB` di PostgreSQL untuk memfasilitasi pencarian dan analisis terstruktur secara efisien.

## B. Tujuan

1. Menjelaskan pentingnya penerapan *centralized logging* pada lingkungan kontainer.
2. Mengonfigurasi dan menyalurkan log `stdout`/`stderr` kontainer ke Fluent Bit memanfaatkan Docker `fluentd` *logging driver*.
3. Menyimpan data log terstruktur ke dalam kolom `JSONB` pada database PostgreSQL dan membuat *view* kueri untuk analisis data.
4. Menguji tingkat keandalan (*reliability*) sistem logging melalui mekanisme *filesystem buffering* Fluent Bit saat *backend storage* (PostgreSQL) mengalami kondisi *down*/*unreachable*.

## C. Arsitektur Praktikum

```mermaid
flowchart TD
    G["3 container generator"] -->|"Docker fluentd driver :24224"| F["Fluent Bit"]
    F -->|"pgsql / JSONB"| P["PostgreSQL"]
    F -->|"filesystem buffer"| B["Volume flb-storage"]
    M["Mahasiswa"] -->|"HTTP metrics :2020"| F
    M -->|"psql melalui docker compose exec"| P
```

## D. Struktur Proyek

```text
bab-6/
├── .env.example              # Template konfigurasi
├── .env                      # Salinan .env.example
├── .gitignore                # Mengabaikan file agar tidak diunggah ke Git
├── compose.yaml              # Mengatur layanan dan container Docker
├── fluent-bit/
│   └── fluent-bit.conf       # Mengatur pengumpulan dan pengiriman log
├── init/
│   └── 01-init-logging.sh    # Membuat tabel dan hak akses database
├── queries/
│   └── analysis.sql          # Berisi query untuk analisis log
└── scripts/
    ├── generate-logs.sh      # Membuat log pengujian
    └── test-buffering.sh     # Menguji buffering log saat database mati
```

## E. Praktikum dan Analisa

### 1. Menyiapkan Direktori Bab 6

```bash
aura:~$ mkdir -p ~/docker-lab/bab-6/{init,fluent-bit,queries,scripts}
aura:~$ cd ~/docker-lab/bab-6
aura:~/docker-lab/bab-6$
```

**Analisis:**
* `mkdir -p ~/docker-lab/bab-6/{init,fluent-bit,queries,scripts}` $\Rightarrow$ membuat struktur direktori kerja utama `bab-6` beserta 4 sub-direktori sekaligus dalam satu baris perintah.
  * `mkdir` $\rightarrow$ *make directory*, perintah dasar Linux untuk membuat folder/direktori baru.
  * `-p` $\rightarrow$ opsi *parents*, berfungsi membuat direktori induk jika belum ada, serta mencegah error jika folder tersebut sudah pernah dibuat sebelumnya.
  * `~/docker-lab/bab-6/` $\rightarrow$ *path*/lokasi folder (tanda tilde `~` merujuk ke direktori *home* user aktif).
  * `{init,fluent-bit,queries,scripts}` $\rightarrow$ fitur *brace expansion* pada shell Bash untuk mendefinisikan dan membuat 4 sub-folder sekaligus (`init`, `fluent-bit`, `queries`, dan `scripts`).
* `cd ~/docker-lab/bab-6` $\Rightarrow$ berpindah direktori kerja terminal ke dalam folder `bab-6` yang baru dibuat.
  * `cd` $\rightarrow$ *change directory*, perintah untuk navigasi atau berpindah folder.
  * `~/docker-lab/bab-6` $\rightarrow$ lokasi direktori tujuan.

---

### 2. File `.env.example` dan `.env`

**Perintah eksekusi:**

```bash
aura:~/docker-lab/bab-6$ nano .env.example
aura:~/docker-lab/bab-6$ cp .env.example .env
aura:~/docker-lab/bab-6$ chmod 600 .env
aura:~/docker-lab/bab-6$ nano .env
```

**Isi file `.env`:**

```dotenv
POSTGRES_DB=labdb
POSTGRES_USER=labadmin
POSTGRES_PASSWORD=labadminpass123
FLUENTBIT_DB_USER=fluentbit_user
FLUENTBIT_DB_PASSWORD=fluentbitpass123
```

**Analisis:**
* `nano .env.example` $\Rightarrow$ membuka editor teks Nano untuk membuat atau mengedit file template konfigurasi `.env.example`.
* `cp .env.example .env` $\Rightarrow$ menyalin (menggandakan) file template `.env.example` menjadi file konfigurasi aktif bernama `.env`.
* `chmod 600 .env` $\Rightarrow$ mengubah hak akses file `.env` agar hanya bisa dibaca dan ditulis oleh pemilik file (*owner*) demi keamanan *credential*.
* `nano .env` $\Rightarrow$ membuka editor teks Nano untuk memeriksa atau mengedit nilai variabel pada file konfigurasi aktif `.env`.
* `POSTGRES_DB=labdb` $\Rightarrow$ menentukan nama database utama PostgreSQL yang akan digunakan untuk menyimpan log.
* `POSTGRES_USER=labadmin` $\Rightarrow$ menentukan nama akun administrator (*superuser*) pada database PostgreSQL.
* `POSTGRES_PASSWORD=labadminpass123` $\Rightarrow$ menentukan kata sandi untuk akun administrator PostgreSQL.
* `FLUENTBIT_DB_USER=fluentbit_user` $\Rightarrow$ menentukan nama akun pengguna khusus yang digunakan oleh Fluent Bit untuk mengakses database.
* `FLUENTBIT_DB_PASSWORD=fluentbitpass123` $\Rightarrow$ menentukan kata sandi untuk akun pengguna Fluent Bit.

---

### 3. File `.gitignore`

**Isi file `.gitignore`:**

```gitignore
.env
*.log
reports/
```

**Analisis:**
* File `.gitignore` $\Rightarrow$ menentukan berkas atau direktori yang harus diabaikan oleh Git agar tidak ikut terunggah (*commit*) ke dalam *repository*.
* `.env` $\Rightarrow$ menyembunyikan file variabel lingkungan agar kredensial rahasia (*password*/*user*) tidak bocor ke *repository*.
* `*.log` $\Rightarrow$ mengabaikan semua file dengan ekstensi `.log` agar log hasil eksekusi lokal tidak memenuhi repositori.
* `reports/` $\Rightarrow$ mengabaikan seluruh isi folder `reports` yang berisi artefak atau hasil laporan praktikum lokal.

---

### 4. File `compose.yaml`

File `compose.yaml` digunakan untuk mendefinisikan arsitektur *multi-container* Docker (PostgreSQL, Fluent Bit, dan 3 kontainer generator log) beserta konfigurasi jaringan, penyimpanan (*volume*), dan aturan *logging driver*-nya.

**Isi file `compose.yaml`:**

```yaml
services:
  postgres-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      FLUENTBIT_DB_USER: ${FLUENTBIT_DB_USER}
      FLUENTBIT_DB_PASSWORD: ${FLUENTBIT_DB_PASSWORD}
    volumes:
      - pg-data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    networks:
      - logging-net
    healthcheck:
      test:
        - CMD-SHELL
        - "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"
      interval: 5s
      timeout: 5s
      retries: 12
      start_period: 10s
    restart: unless-stopped

  fluent-bit:
    image: fluent/fluent-bit:4.2.8
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      FLUENTBIT_DB_USER: ${FLUENTBIT_DB_USER}
      FLUENTBIT_DB_PASSWORD: ${FLUENTBIT_DB_PASSWORD}
    volumes:
      - ./fluent-bit/fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro
      - flb-storage:/var/log/flb-storage
    ports:
      - "127.0.0.1:24224:24224"
      - "127.0.0.1:2020:2020"
    networks:
      - logging-net
    depends_on:
      postgres-db:
        condition: service_healthy
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  generator-auth:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - |
        i=1
        while [ "$$i" -le 20 ]; do
          printf '{"service":"auth","severity":"INFO","event":"login_test","sequence":%s}\n' "$$i"
          i=$$((i + 1))
          sleep 1
        done
    logging:
      driver: fluentd
      options:
        fluentd-address: "127.0.0.1:24224"
        fluentd-async: "true"
        tag: "docker.{{.Name}}"
    depends_on:
      - fluent-bit

  generator-api:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - |
        i=1
        while [ "$$i" -le 20 ]; do
          printf '{"service":"api","severity":"WARN","event":"latency_test","duration_ms":%s}\n' "$$((i * 10))"
          i=$$((i + 1))
          sleep 1
        done
    logging:
      driver: fluentd
      options:
        fluentd-address: "127.0.0.1:24224"
        fluentd-async: "true"
        tag: "docker.{{.Name}}"
    depends_on:
      - fluent-bit

  generator-worker:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - |
        i=1
        while [ "$$i" -le 20 ]; do
          printf '{"service":"worker","severity":"ERROR","event":"retry_test","attempt":%s}\n' "$$i"
          i=$$((i + 1))
          sleep 1
        done
    logging:
      driver: fluentd
      options:
        fluentd-address: "127.0.0.1:24224"
        fluentd-async: "true"
        tag: "docker.{{.Name}}"
    depends_on:
      - fluent-bit

volumes:
  pg-data:
  flb-storage:

networks:
  logging-net:
    driver: bridge
```

**Analisis:**
* `postgres-db:` $\Rightarrow$ mendefinisikan kontainer basis data PostgreSQL yang berfungsi sebagai *backend storage* untuk menyimpan data log terstruktur dalam format `JSONB`.
* `fluent-bit:` $\Rightarrow$ mendefinisikan kontainer Fluent Bit yang berfungsi sebagai *log collector/router* untuk menerima log dari kontainer lain (melalui port `24224`), mengantrekannya, dan meneruskannya ke PostgreSQL.
* `generator-auth:` $\Rightarrow$ mendefinisikan kontainer simulasi layanan otentikasi yang menghasilkan 20 baris pesan log berformat JSON dengan tingkat keparahan (*severity*) `INFO` secara periodik.
* `generator-api:` $\Rightarrow$ mendefinisikan kontainer simulasi layanan API yang menghasilkan 20 baris pesan log berformat JSON dengan *severity* `WARN` beserta data latensi secara periodik.
* `generator-worker:` $\Rightarrow$ mendefinisikan kontainer simulasi layanan proses latar belakang (*worker*) yang menghasilkan 20 baris pesan log berformat JSON dengan *severity* `ERROR` secara periodik.
* `volumes:` $\Rightarrow$ mendefinisikan *named volumes* (`pg-data` untuk menyimpan data PostgreSQL agar tidak hilang saat kontainer dihentikan, dan `flb-storage` untuk menyimpan *buffer* antrean log Fluent Bit pada *filesystem*).
* `networks:` $\Rightarrow$ mendefinisikan jaringan *bridge* terisolasi bernama `logging-net` agar kontainer Fluent Bit dan PostgreSQL dapat saling berkomunikasi secara aman di dalam host Docker.

---

### 5. File `init/01-init-logging.sh`

File `init/01-init-logging.sh` berfungsi sebagai skrip inisialisasi awal PostgreSQL, mulai dari membuat *user/role*, *schema*, tabel log, indeks, *view* analisis, serta mengatur hak akses (*privileges*) khusus Fluent Bit.

**Isi file `init/01-init-logging.sh`:**

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

: "${POSTGRES_USER:?POSTGRES_USER belum diatur}"
: "${POSTGRES_DB:?POSTGRES_DB belum diatur}"
: "${FLUENTBIT_DB_USER:?FLUENTBIT_DB_USER belum diatur}"
: "${FLUENTBIT_DB_PASSWORD:?FLUENTBIT_DB_PASSWORD belum diatur}"

psql \
  --set=ON_ERROR_STOP=1 \
  --username "$POSTGRES_USER" \
  --dbname "$POSTGRES_DB" \
  --set=fb_user="$FLUENTBIT_DB_USER" \
  --set=fb_password="$FLUENTBIT_DB_PASSWORD" <<'SQL'
SELECT format(
    'CREATE ROLE %I LOGIN PASSWORD %L',
    :'fb_user',
    :'fb_password'
)
WHERE NOT EXISTS (
    SELECT 1 FROM pg_roles WHERE rolname = :'fb_user'
)
\gexec

CREATE SCHEMA IF NOT EXISTS logs;

CREATE TABLE IF NOT EXISTS logs.fluentbit (
    tag  TEXT NOT NULL,
    time TIMESTAMP WITHOUT TIME ZONE NOT NULL,
    data JSONB NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_fluentbit_time
    ON logs.fluentbit (time DESC);

CREATE INDEX IF NOT EXISTS idx_fluentbit_tag
    ON logs.fluentbit (tag);

CREATE INDEX IF NOT EXISTS idx_fluentbit_data_gin
    ON logs.fluentbit USING GIN (data);

CREATE OR REPLACE VIEW logs.recent_logs AS
SELECT
    time,
    tag,
    replace(data ->> 'container_name', '/', '') AS container_name,
    data ->> 'source' AS source,
    left(data ->> 'log', 200) AS log_preview
FROM logs.fluentbit
ORDER BY time DESC
LIMIT 100;

SELECT format(
    'ALTER ROLE %I IN DATABASE %I SET search_path TO logs, public',
    :'fb_user',
    current_database()
)
\gexec

SELECT format('GRANT USAGE, CREATE ON SCHEMA logs TO %I', :'fb_user')
\gexec

SELECT format(
    'GRANT SELECT, INSERT ON TABLE logs.fluentbit TO %I',
    :'fb_user'
)
\gexec

SELECT format('GRANT SELECT ON TABLE logs.recent_logs TO %I', :'fb_user')
\gexec
SQL
```

**Analisis:**
* `#!/usr/bin/env bash` $\Rightarrow$ *shebang* untuk mendefinisikan *interpreter* skrip menggunakan Bash yang terpasang di sistem.
* `set -Eeuo pipefail` $\Rightarrow$ mengaktifkan *strict mode* Bash agar skrip otomatis berhenti jika ada perintah yang gagal, variabel belum diisi, atau alur *pipe* error.
* `: "${POSTGRES_USER:?POSTGRES_USER belum diatur}"` $\Rightarrow$ validasi untuk memastikan variabel `POSTGRES_USER` sudah terisi di `.env`, jika kosong skrip langsung berhenti dan menampilkan pesan error.
* `: "${POSTGRES_DB:?POSTGRES_DB belum diatur}"` $\Rightarrow$ validasi untuk memastikan variabel nama database `POSTGRES_DB` sudah terisi.
* `: "${FLUENTBIT_DB_USER:?FLUENTBIT_DB_USER belum diatur}"` $\Rightarrow$ validasi untuk memastikan variabel user Fluent Bit sudah diatur.
* `: "${FLUENTBIT_DB_PASSWORD:?FLUENTBIT_DB_PASSWORD belum diatur}"` $\Rightarrow$ validasi untuk memastikan kata sandi database Fluent Bit sudah diatur.
* `psql --set=ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" ... <<'SQL'` $\Rightarrow$ menjalankan CLI `psql` untuk mengeksekusi blok query SQL yang dilampirkan (*here-doc*), dan langsung membatalkan proses jika ada query SQL yang gagal (`ON_ERROR_STOP=1`).
* `SELECT format('CREATE ROLE %I LOGIN PASSWORD %L', :'fb_user', :'fb_password') WHERE NOT EXISTS (...) \gexec` $\Rightarrow$ membuat *user/role* baru di PostgreSQL untuk Fluent Bit jika akun tersebut belum pernah dibuat sebelumnya.
* `CREATE SCHEMA IF NOT EXISTS logs;` $\Rightarrow$ membuat *schema* bernama `logs` sebagai wadah khusus penyimpanan tabel-tabel log.
* `CREATE TABLE IF NOT EXISTS logs.fluentbit (...)` $\Rightarrow$ membuat tabel `fluentbit` di dalam *schema* `logs` yang berisikan kolom `tag` (teks), `time` (*timestamp*), dan `data` (`JSONB`).
* `CREATE INDEX IF NOT EXISTS idx_fluentbit_time ON logs.fluentbit (time DESC);` $\Rightarrow$ membuat indeks pencarian berdasarkan kolom waktu secara *descending* untuk mempercepat query pencarian log terbaru.
* `CREATE INDEX IF NOT EXISTS idx_fluentbit_tag ON logs.fluentbit (tag);` $\Rightarrow$ membuat indeks pada kolom `tag` untuk mempercepat pemfilteran log berdasarkan nama kontainer/layanan.
* `CREATE INDEX IF NOT EXISTS idx_fluentbit_data_gin ON logs.fluentbit USING GIN (data);` $\Rightarrow$ membuat indeks berjenis GIN (*Generalized Inverted Index*) pada kolom JSONB `data` agar query pencarian atribut di dalam JSON berlangsung cepat.
* `CREATE OR REPLACE VIEW logs.recent_logs AS SELECT ... FROM logs.fluentbit ... LIMIT 100;` $\Rightarrow$ membuat tabel virtual (*view*) yang memformat 100 log terbaru agar mudah dibaca oleh admin (menampilkan kolom waktu, tag, nama kontainer, sumber, dan cuplikan pesan log).
* `SELECT format('ALTER ROLE %I IN DATABASE %I SET search_path TO logs, public', ...) \gexec` $\Rightarrow$ mengarahkan urutan jalur pencarian *schema* (`search_path`) akun `fluentbit_user` secara otomatis ke *schema* `logs`.
* `SELECT format('GRANT USAGE, CREATE ON SCHEMA logs TO %I', :'fb_user') \gexec` $\Rightarrow$ memberikan izin kepada user Fluent Bit untuk menggunakan dan membuat objek di dalam *schema* `logs`.
* `SELECT format('GRANT SELECT, INSERT ON TABLE logs.fluentbit TO %I', :'fb_user') \gexec` $\Rightarrow$ memberikan hak akses membaca (`SELECT`) dan menambah data (`INSERT`) pada tabel log untuk Fluent Bit.
* `SELECT format('GRANT SELECT ON TABLE logs.recent_logs TO %I', :'fb_user') \gexec` $\Rightarrow$ memberikan akses *read-only* (`SELECT`) pada *view* `recent_logs` untuk user Fluent Bit.

---

### 6. File `fluent-bit/fluent-bit.conf`

File `fluent-bit/fluent-bit.conf` mengonfigurasi alur kerja Fluent Bit mulai dari penerimaan log (*Input* protokol Forward), penyimpanan sementara (*Buffering* pada *filesystem*), pengaktifan API pemantauan (*Service*), hingga penerusan data (*Output*) ke PostgreSQL dan `stdout`.

**Isi file `fluent-bit/fluent-bit.conf`:**

```ini
[SERVICE]
    Flush                     1
    Daemon                    Off
    Log_Level                 info
    storage.path              /var/log/flb-storage
    storage.sync              normal
    storage.checksum          on
    storage.backlog.mem_limit 10M
    HTTP_Server               On
    HTTP_Listen               0.0.0.0
    HTTP_Port                 2020

[INPUT]
    Name          forward
    Listen        0.0.0.0
    Port          24224
    Mem_Buf_Limit 10M
    storage.type  filesystem

[OUTPUT]
    Name                     pgsql
    Match                    *
    Host                     postgres-db
    Port                     5432
    User                     ${FLUENTBIT_DB_USER}
    Password                 ${FLUENTBIT_DB_PASSWORD}
    Database                 ${POSTGRES_DB}
    Table                    fluentbit
    storage.total_limit_size 256M

[OUTPUT]
    Name   stdout
    Match  *
    Format json_lines
```

**Analisis:**
* `[SERVICE]` $\Rightarrow$ mendefinisikan pengaturan global sistem Fluent Bit.
  * `Flush 1` $\Rightarrow$ mengatur interval waktu pengiriman data dari *buffer* ke tujuan (*output*) setiap 1 detik.
  * `Daemon Off` $\Rightarrow$ menjalankan Fluent Bit di latar depan (*foreground*) agar selaras dengan standar eksekusi kontainer Docker.
  * `Log_Level info` $\Rightarrow$ menentukan tingkat detail pencatatan internal Fluent Bit pada level `info`.
  * `storage.path /var/log/flb-storage` $\Rightarrow$ menentukan lokasi folder penyimpanan *buffer* log pada *filesystem* di dalam kontainer.
  * `storage.sync normal` $\Rightarrow$ mengatur metode sinkronisasi data *buffer* ke media penyimpanan secara aman (*normal mode*).
  * `storage.checksum on` $\Rightarrow$ mengaktifkan pengecekan integritas data (*checksum*) untuk mencegah data *buffer* korup.
  * `storage.backlog.mem_limit 10M` $\Rightarrow$ membatasi penggunaan RAM maksimal 10 MB saat memproses kembali antrean log (*backlog*) lama.
  * `HTTP_Server On` $\Rightarrow$ mengaktifkan fitur REST API internal Fluent Bit untuk kebutuhan pemantauan status (*monitoring*).
  * `HTTP_Listen 0.0.0.0` $\Rightarrow$ mengizinkan koneksi REST API *monitoring* diakses dari seluruh *interface* jaringan di dalam kontainer.
  * `HTTP_Port 2020` $\Rightarrow$ menentukan nomor port `2020` untuk layanan REST API *monitoring*.
* `[INPUT]` $\Rightarrow$ mendefinisikan sumber penerimaan data log.
  * `Name forward` $\Rightarrow$ mengaktifkan penerima masukan (*input plugin*) berprotokol Forward yang kompatibel dengan Docker `fluentd` *logging driver*.
  * `Listen 0.0.0.0` $\Rightarrow$ membuka layanan penerima log di semua antarmuka jaringan.
  * `Port 24224` $\Rightarrow$ menentukan port `24224` sebagai jalur masuk aliran data log dari kontainer lain.
  * `Mem_Buf_Limit 10M` $\Rightarrow$ membatasi alokasi RAM maksimum sebesar 10 MB untuk *buffer* input sebelum dialihkan ke media penyimpanan.
  * `storage.type filesystem` $\Rightarrow$ mengaktifkan mekanisme penampungan *buffer* log ke dalam *filesystem* (*disk*) agar log tidak hilang jika PostgreSQL berstatus *down*.
* `[OUTPUT]` (Pertama - PostgreSQL) $\Rightarrow$ mendefinisikan tujuan pengiriman log utama ke basis data PostgreSQL.
  * `Name pgsql` $\Rightarrow$ mengaktifkan *plugin* keluaran (*output plugin*) khusus database PostgreSQL.
  * `Match *` $\Rightarrow$ menangkap dan mengirimkan seluruh log dari semua sumber tag tanpa terkecuali.
  * `Host postgres-db` $\Rightarrow$ menentukan alamat *host* database PostgreSQL menggunakan nama *service* Docker Compose.
  * `Port 5432` $\Rightarrow$ menentukan port standar PostgreSQL.
  * `User ${FLUENTBIT_DB_USER}` $\Rightarrow$ membaca nama user database dari variabel lingkungan `.env`.
  * `Password ${FLUENTBIT_DB_PASSWORD}` $\Rightarrow$ membaca kata sandi database dari variabel lingkungan `.env`.
  * `Database ${POSTGRES_DB}` $\Rightarrow$ membaca nama database tujuan dari variabel lingkungan `.env`.
  * `Table fluentbit` $\Rightarrow$ menentukan tabel `fluentbit` sebagai lokasi penyimpanan data log.
  * `storage.total_limit_size 256M` $\Rightarrow$ membatasi kapasitas maksimal penampungan antrean log pada *disk* sebesar 256 MB ketika koneksi ke PostgreSQL terputus.
* `[OUTPUT]` (Kedua - `stdout`) $\Rightarrow$ mendefinisikan jalur observasi tambahan untuk menampilkan aliran data log ke layar terminal.
  * `Name stdout` $\Rightarrow$ menggunakan *plugin* keluaran `stdout` (standar *output* terminal).
  * `Match *` $\Rightarrow$ menangkap seluruh data log yang masuk.
  * `Format json_lines` $\Rightarrow$ memformat keluaran log pada terminal agar tampil sebagai baris-baris teks berformat JSON (`json_lines`).

---

### 7. File `queries/analysis.sql`

File `queries/analysis.sql` merupakan berkas SQL yang berisi kumpulan perintah query untuk melakukan analisis, pencarian, dan verifikasi data log terstruktur yang tersimpan di PostgreSQL.

**Isi file `queries/analysis.sql`:**

```sql
\pset pager off
\timing on

-- 1. Jumlah event dan rentang waktu.
SELECT
    count(*) AS total_event,
    min(time) AS event_pertama,
    max(time) AS event_terakhir
FROM logs.fluentbit;

-- 2. Distribusi berdasarkan tag Docker.
SELECT
    tag,
    count(*) AS total
FROM logs.fluentbit
GROUP BY tag
ORDER BY total DESC, tag;

-- 3. Metadata terstruktur dari Docker logging driver.
SELECT
    time,
    tag,
    replace(data ->> 'container_name', '/', '') AS container_name,
    data ->> 'source' AS source,
    left(data ->> 'log', 160) AS log_preview
FROM logs.fluentbit
ORDER BY time DESC
LIMIT 15;

-- 4. Pencarian severity pada JSON yang masih berada di field log.
SELECT
    time,
    tag,
    data ->> 'log' AS log_message
FROM logs.fluentbit
WHERE data ->> 'log' ILIKE '%"severity":"ERROR"%'
ORDER BY time DESC;

-- 5. Ringkasan per menit untuk mengamati laju ingest.
SELECT
    date_trunc('minute', time) AS minute_bucket,
    count(*) AS total
FROM logs.fluentbit
GROUP BY minute_bucket
ORDER BY minute_bucket DESC
LIMIT 10;

-- Contoh retensi; tinjau dahulu sebelum menghapus data.
-- DELETE FROM logs.fluentbit
-- WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days';
```

**Analisis:**
* `\pset pager off` $\Rightarrow$ mematikan fitur *pager* (seperti `less`) di terminal agar seluruh hasil query ditampilkan sekaligus tanpa terhenti di tengah layar.
* `\timing on` $\Rightarrow$ mengaktifkan fitur pengukur waktu eksekusi query untuk mengamati performa pencarian log.
* `SELECT count(*) AS total_event, min(time) AS event_pertama, max(time) AS event_terakhir FROM logs.fluentbit;` $\Rightarrow$ menghitung total seluruh *event* log yang tersimpan serta menampilkan stempel waktu (*timestamp*) log paling awal dan paling baru.
* `SELECT tag, count(*) AS total FROM logs.fluentbit GROUP BY tag ORDER BY total DESC, tag;` $\Rightarrow$ menghitung distribusi jumlah log berdasarkan pengelompokan `tag` kontainer Docker.
* `SELECT time, tag, replace(data ->> 'container_name', '/', '') AS ...;` $\Rightarrow$ mengambil 15 log terbaru dengan mengekstrak metadata JSONB (nama kontainer, sumber `stdout`/`stderr`, dan 160 karakter pertama isi log).
* `SELECT time, tag, data ->> 'log' AS ... WHERE data ->> 'log' ILIKE '%"severity":"ERROR"%';` $\Rightarrow$ melakukan pencarian spesifik terhadap log yang mengandung status *severity* `ERROR` di dalam isi teks JSON pada kolom `data`.
* `SELECT date_trunc('minute', time) AS ...;` $\Rightarrow$ mengelompokkan dan menghitung jumlah log per menit dalam 10 menit terakhir untuk memantau kecepatan *ingest* log.
* `-- DELETE FROM logs.fluentbit WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days';` $\Rightarrow$ contoh query kebijakan retensi data untuk membersihkan atau menghapus log yang berumur lebih dari 7 hari.

---

### 8. File `scripts/generate-logs.sh`

File `scripts/generate-logs.sh` berfungsi sebagai skrip otomatisasi untuk memastikan *service* utama (PostgreSQL dan Fluent Bit) siap, lalu membuat ulang serta menjalankan 3 kontainer generator log secara simultan.

**Isi file `scripts/generate-logs.sh`:**

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

docker compose up -d postgres-db fluent-bit

for attempt in {1..30}; do
    if curl -fsS http://127.0.0.1:2020/api/v1/health >/dev/null; then
        break
    fi

    if [[ "$attempt" -eq 30 ]]; then
        echo "[FAIL] Endpoint kesehatan Fluent Bit belum siap." >&2
        exit 1
    fi
    sleep 2
done

docker compose up -d --force-recreate \
    generator-auth \
    generator-api \
    generator-worker

echo "[PASS] Tiga generator telah dijalankan. Tunggu sekitar 25 detik."
echo "[INFO] Pantau dengan: docker compose ps"
```

**Analisis:**
* `#!/usr/bin/env bash` $\Rightarrow$ *shebang* untuk menentukan *interpreter* skrip menggunakan Bash yang terpasang di sistem.
* `set -Eeuo pipefail` $\Rightarrow$ mengaktifkan *strict mode* pada Bash agar skrip langsung berhenti jika terjadi error, variabel belum diisi, atau alur *pipe* gagal.
* `cd "$(dirname "$0")/.."` $\Rightarrow$ memindahkan lokasi kerja terminal ke direktori utama (`bab-6`), yaitu satu tingkat di atas lokasi folder skrip berada (`scripts/`).
* `if [[ ! -f .env ]]; then` $\Rightarrow$ mengecek kondisi apakah file konfigurasi lingkungan `.env` tidak ditemukan di direktori kerja.
* `echo "[FAIL] File .env tidak ditemukan." >&2` $\Rightarrow$ mencetak pesan kesalahan ke saluran *error* standar (`stderr`).
* `exit 1` $\Rightarrow$ menghentikan eksekusi skrip secara paksa dengan kode keluar `1` yang mengindikasikan terjadinya kegagalan.
* `fi` $\Rightarrow$ penutup dari blok pengecekan kondisi `if`.
* `docker compose up -d postgres-db fluent-bit` $\Rightarrow$ menyalakan *service* database PostgreSQL dan Fluent Bit di latar belakang (*detached mode*).
* `for attempt in {1..30}; do` $\Rightarrow$ membuat perulangan (*looping*) percobaan hingga 30 kali untuk mengecek kesiapan *service* Fluent Bit.
* `if curl -fsS http://127.0.0.1:2020/api/v1/health >/dev/null; then` $\Rightarrow$ melakukan tes koneksi HTTP ke REST API kesehatan Fluent Bit tanpa menampilkan teks *output* di layar.
* `break` $\Rightarrow$ menghentikan perulangan lebih awal karena endpoint Fluent Bit terdeteksi sudah aktif dan siap.
* `if [[ "$attempt" -eq 30 ]]; then` $\Rightarrow$ mengecek apakah jumlah percobaan pengecekan sudah mencapai batas maksimum (kali ke-30).
* `echo "[FAIL] Endpoint kesehatan Fluent Bit belum siap." >&2` $\Rightarrow$ mencetak pesan kegagalan ke saluran `stderr` jika Fluent Bit tidak kunjung siap hingga akhir percobaan.
* `sleep 2` $\Rightarrow$ memberi jeda penundaan waktu selama 2 detik sebelum melakukan pengujian *loop* berikutnya.
* `done` $\Rightarrow$ penutup dari blok perulangan `for`.
* `docker compose up -d --force-recreate generator-auth generator-api generator-worker` $\Rightarrow$ memaksa Docker menghapus dan membuat ulang 3 kontainer generator log (`auth`, `api`, `worker`) di latar belakang.
* `echo "[PASS] Tiga generator telah dijalankan. Tunggu sekitar 25 detik."` $\Rightarrow$ menampilkan pesan indikator bahwa ketiga generator log berhasil diaktifkan.
* `echo "[INFO] Pantau dengan: docker compose ps"` $\Rightarrow$ menampilkan saran perintah bagi pengguna untuk memantau status kontainer yang sedang berjalan.

---

### 9. File `scripts/test-buffering.sh`

File `scripts/test-buffering.sh` berfungsi sebagai skrip pengujian untuk membuktikan fitur *buffering* Fluent Bit (menahan antrean log di *filesystem* saat basis data PostgreSQL dihentikan sementara, lalu mengirimkannya kembali saat basis data pulih).

**Isi file `scripts/test-buffering.sh`:**

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

count_rows() {
    docker compose exec -T postgres-db \
        psql \
        --username "$POSTGRES_USER" \
        --dbname "$POSTGRES_DB" \
        --tuples-only \
        --no-align \
        --command 'SELECT count(*) FROM logs.fluentbit;'
}

before="$(count_rows)"
echo "[INFO] Jumlah awal: $before"

docker compose stop postgres-db

docker compose up -d --force-recreate \
    generator-auth \
    generator-api \
    generator-worker

echo "[INFO] PostgreSQL berhenti; generator berjalan selama 25 detik."
sleep 25

docker compose start postgres-db

for attempt in {1..30}; do
    if docker compose exec -T postgres-db \
        pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB" >/dev/null 2>&1; then
        break
    fi

    if [[ "$attempt" -eq 30 ]]; then
        echo "[FAIL] PostgreSQL tidak kembali sehat." >&2
        exit 1
    fi
    sleep 2
done

for attempt in {1..60}; do
    after="$(count_rows)"
    if (( after > before )); then
        echo "[PASS] Jumlah sesudah pemulihan: $after"
        echo "[INFO] Kenaikan record: $((after - before))"
        exit 0
    fi
    sleep 2
done

echo "[FAIL] Tidak ada record baru setelah PostgreSQL pulih." >&2
echo "[INFO] Periksa: docker compose logs --tail 200 fluent-bit" >&2
exit 1
```

**Analisis:**
* `set -a` $\Rightarrow$ mengaktifkan fitur ekspor otomatis untuk semua variabel lingkungan yang dimuat setelahnya.
* `source .env` $\Rightarrow$ membaca dan memuat seluruh isi variabel dari file `.env` ke dalam sesi Bash aktif.
* `set +a` $\Rightarrow$ mematikan fitur ekspor otomatis variabel.
* `count_rows() { ... }` $\Rightarrow$ membuat fungsi *helper* untuk menghitung jumlah total baris log di tabel `logs.fluentbit` PostgreSQL.
* `before="$(count_rows)"` $\Rightarrow$ menghitung dan menyimpan jumlah baris log awal ke dalam variabel `before` sebelum pengujian dimulai.
* `docker compose stop postgres-db` $\Rightarrow$ menghentikan kontainer PostgreSQL untuk menyimulasikan kondisi basis data yang mati (*down*).
* `docker compose up -d --force-recreate generator-auth generator-api generator-worker` $\Rightarrow$ membuat ulang dan menjalankan 3 kontainer generator log agar tetap memproduksi pesan log.
* `docker compose start postgres-db` $\Rightarrow$ menyalakan kembali kontainer basis data PostgreSQL yang sempat dihentikan.
* `if docker compose exec -T postgres-db pg_isready ...` $\Rightarrow$ memeriksa kesiapan PostgreSQL menggunakan perintah `pg_isready` sampai basis data benar-benar aktif.
* `if (( after > before )); then` $\Rightarrow$ mengecek apakah ada penambahan jumlah log (`after > before`) untuk membuktikan antrean log di *buffer* berhasil dikirim.

---

### 10. Izin Eksekusi dan Validasi Berkas

**Perintah dan Hasil Eksekusi:**

```bash
aura:~/docker-lab/bab-6$ chmod +x init/01-init-logging.sh
aura:~/docker-lab/bab-6$ chmod +x scripts/generate-logs.sh scripts/test-buffering.sh
aura:~/docker-lab/bab-6$ bash -n init/01-init-logging.sh
aura:~/docker-lab/bab-6$ bash -n scripts/generate-logs.sh
aura:~/docker-lab/bab-6$ bash -n scripts/test-buffering.sh
aura:~/docker-lab/bab-6$ docker compose config --quiet

aura:~/docker-lab/bab-6$ docker compose run --rm --no-deps fluent-bit \
>   --dry-run \
>   --config=/fluent-bit/etc/fluent-bit.conf
[+] run 3/3
 ✔ Volume bab-6_pg-data     Created                                       0.0s
 ✔ Network bab-6_logging-net Created                                      0.1s
 ✔ Volume bab-6_flb-storage Created                                       0.0s
Container bab-6-fluent-bit-run-6c1062a741bf Creating
Container bab-6-fluent-bit-run-6c1062a741bf Created
Fluent Bit v4.2.8
* Copyright (C) 2015-2026 The Fluent Bit Authors
* Fluent Bit is a CNCF graduated project under the Fluent organization
* https://fluentbit.io
configuration test is successful

aura:~/docker-lab/bab-6$ docker compose up -d postgres-db fluent-bit
[+] up 2/2
 ✔ Container bab-6-postgres-db-1  Healthy                                 5.8s
 ✔ Container bab-6-fluent-bit-1   Started                                 5.9s

aura:~/docker-lab/bab-6$ docker compose logs --tail 100 fluent-bit
fluent-bit-1  | Fluent Bit v4.2.8
fluent-bit-1  | * Copyright (C) 2015-2026 The Fluent Bit Authors
fluent-bit-1  | * Fluent Bit is a CNCF graduated project under the Fluent organization
fluent-bit-1  | * https://fluentbit.io
fluent-bit-1  | [2026/10/31 15:32:48.740716290] [ info] [fluent bit] version=4.2.8, commit=...
```

**Analisis:**
* `chmod +x init/01-init-logging.sh` $\Rightarrow$ memberikan izin eksekusi (*executable*) pada berkas inisialisasi database agar dapat dijalankan sebagai skrip.
* `chmod +x scripts/generate-logs.sh scripts/test-buffering.sh` $\Rightarrow$ memberikan izin eksekusi pada skrip pembuatan log dan pengujian *buffering*.
* `bash -n init/01-init-logging.sh` $\Rightarrow$ melakukan pengecekan sintaks skrip Bash secara *dry-run* tanpa mengeksekusinya untuk memastikan tidak ada kesalahan pembacaan kode.
* `docker compose config --quiet` $\Rightarrow$ memvalidasi struktur dan sintaksis file `compose.yaml` tanpa menampilkan seluruh konfigurasi ke layar.
* `docker compose run --rm --no-deps fluent-bit --dry-run --config=/fluent-bit/etc/fluent-bit.conf` $\Rightarrow$ menguji keabsahan berkas konfigurasi Fluent Bit secara terisolasi tanpa mengaktifkan *service* dependen lainnya.

---

### 11. Menjalankan Pipeline dan Menghasilkan Log

**Perintah dan Hasil Eksekusi:**

```bash
aura:~/docker-lab/bab-6$ ./scripts/generate-logs.sh
[+] up 2/2
 ✔ Container bab-6-postgres-db-1  Healthy                                 0.5s
 ✔ Container bab-6-fluent-bit-1   Running                                 0.0s
[+] up 6/6
 ✔ Container bab-6-postgres-db-1       Healthy                            0.6s
 ✔ Container bab-6-fluent-bit-1        Running                            0.0s
 ✔ Network bab-6_default               Created                            0.0s
 ✔ Container bab-6-generator-worker-1  Started                            0.8s
 ✔ Container bab-6-generator-auth-1    Started                            0.9s
 ✔ Container bab-6-generator-api-1     Started                            1.0s
[PASS] Tiga generator telah dijalankan. Tunggu sekitar 25 detik.
[INFO] Pantau dengan: docker compose ps

aura:~/docker-lab/bab-6$ sleep 25
aura:~/docker-lab/bab-6$ docker compose ps --all
NAME                       IMAGE                     COMMAND                  SERVICE            CREATED          STATUS                      PORTS
bab-6-fluent-bit-1         fluent/fluent-bit:4.2.8   "/fluent-bit/bin/flu…"   fluent-bit         2 minutes ago    Up 2 minutes                127.0.0.1:2020->2020/tcp, 127.0.0.1:24224->24224/tcp
bab-6-generator-api-1      alpine:3.20               "/bin/sh -c 'i=1\nwhi…"   generator-api      48 seconds ago   Exited (0) 26 seconds ago
bab-6-generator-auth-1     alpine:3.20               "/bin/sh -c 'i=1\nwhi…"   generator-auth     48 seconds ago   Exited (0) 26 seconds ago
bab-6-generator-worker-1   alpine:3.20               "/bin/sh -c 'i=1\nwhi…"   generator-worker   48 seconds ago   Exited (0) 26 seconds ago
bab-6-postgres-db-1        postgres:16-alpine        "docker-entrypoint.s…"   postgres-db        2 minutes ago    Up 2 minutes (healthy)      5432/tcp
```

**Analisis:**
* `./scripts/generate-logs.sh` $\Rightarrow$ mengeksekusi skrip otomatisasi untuk menyalakan *service* dan memicu pembuatan data log simulasi dari 3 generator.
* `sleep 25` $\Rightarrow$ memberikan jeda penundaan selama 25 detik agar seluruh kontainer generator selesai mengirim pesan log ke Fluent Bit.
* `docker compose ps --all` $\Rightarrow$ menampilkan status seluruh kontainer (baik yang aktif maupun yang sudah selesai dieksekusi/*exited*). Status `Exited (0)` pada ketiga generator adalah kondisi normal setelah perulangan 20 pesan selesai.

---

### 12. Memeriksa Monitoring Fluent Bit

**Perintah dan Hasil Eksekusi:**

```bash
aura:~/docker-lab/bab-6$ curl -fsS http://127.0.0.1:2020/api/v1/health
{"fluent-bit":{"version":"4.2.8","edition":"Community","flags":["FLB_HAVE_SYS_WAIT_H","FLB_HAVE_SIMD","FLB_HAVE_IN_STORAGE_BACKLOG","FLB_HAVE_CHUNK_TRACE","FLB_HAVE_PARSER","FLB_HAVE_RECORD_ACCESSOR","FLB_HAVE_STREAM_PROCESSOR","FLB_HAVE_UNICODE_ENCODER","FLB_EVENT_LOOP_AUTO_DISCOVERY","FLB_HAVE_TLS","FLB_HAVE_OPENSSL","FLB_HAVE_METRICS","FLB_HAVE_PROFILES","FLB_HAVE_WASM","FLB_HAVE_KAFKA_SASL","FLB_HAVE_KAFKA_OAUTHBEARER","FLB_HAVE_AWS_MSK_IAM","FLB_HAVE_AWS","FLB_HAVE_AWS_CREDENTIAL_PROCESS","FLB_HAVE_SIGNV4","FLB_HAVE_SQLDB","FLB_LOG_NO_CONTROL_CHARS","FLB_HAVE_HTTP_SERVER","FLB_HAVE_SYSTEMD","FLB_HAVE_SYSTEMD_SDBUS","FLB_HAVE_FORK","FLB_HAVE_GMTOFF","FLB_HAVE_TIME_ZONE","FLB_HAVE_UNIX_SOCKET","FLB_HAVE_LITTLE_ENDIAN_SYSTEM","FLB_HAVE_LIBYAML","FLB_HAVE_ATTRIBUTE_ALLOC_SIZE","FLB_HAVE_PROXY_GO","FLB_HAVE_JEMALLOC","FLB_HAVE_LIBBACKTRACE","FLB_HAVE_REGEX","FLB_HAVE_UTF8_ENCODER","FLB_HAVE_LUAJIT","FLB_HAVE_ACCEPT4","FLB_HAVE_INOTIFY","FLB_HAVE_GETENTROPY","FLB_HAVE_GETENTROPY_SYS_RANDOM"]}}

aura:~/docker-lab/bab-6$ curl -fsS http://127.0.0.1:2020/api/v1/metrics
{"input":{"forward.0":{"records":60,"bytes":14233},"storage_backlog.1":{"records":0,"bytes":0}},"filter":{},"output":{"pgsql.0":{"proc_records":60,"proc_bytes":14233,"errors":0,"retries":0,"retries_failed":0,"dropped_records":0,"retried_records":0},"stdout.1":{"proc_records":60,"proc_bytes":14233,"errors":0,"retries":0,"retries_failed":0,"dropped_records":0,"retried_records":0}}}
```

**Analisis:**
* `curl -fsS http://127.0.0.1:2020/api/v1/health` $\Rightarrow$ melakukan pengecekan HTTP ke endpoint API lokal untuk memverifikasi bahwa *service* Fluent Bit berstatus sehat/aktif.
* `curl -fsS http://127.0.0.1:2020/api/v1/metrics` $\Rightarrow$ mengambil data metrik performa internal (seperti jumlah log masuk `60 records` dan keluar `60 proc_records` tanpa *error* atau *dropped records*) dari REST API Fluent Bit.

---

### 13. Memverifikasi Record PostgreSQL

**Perintah dan Hasil Eksekusi:**

```bash
aura:~/docker-lab/bab-6$ set -a
aura:~/docker-lab/bab-6$ source .env
aura:~/docker-lab/bab-6$ set +a
aura:~/docker-lab/bab-6$ docker compose exec -T postgres-db \
>   psql \
>   --username "$POSTGRES_USER" \
>   --dbname "$POSTGRES_DB" \
>   --file /dev/stdin \
>   < queries/analysis.sql
Pager usage is off.
Timing is on.
 total_event |    event_pertama    |   event_terakhir
-------------+---------------------+---------------------
          60 | 2026-10-31 15:34:36 | 2026-10-31 15:34:55
(1 row)

Time: 2.169 ms
               tag               | total
---------------------------------+-------
 docker.bab-6-generator-api-1    |    20
 docker.bab-6-generator-auth-1   |    20
 docker.bab-6-generator-worker-1 |    20
(3 rows)

Time: 1.535 ms
        time         |               tag               |      container_name      | source |                                   log_preview
---------------------+---------------------------------+--------------------------+--------+----------------------------------------------------------------------------------
 2026-10-31 15:34:55 | docker.bab-6-generator-worker-1 | bab-6-generator-worker-1 | stdout | {"service":"worker","severity":"ERROR","event":"retry_test","attempt":20}
 2026-10-31 15:34:55 | docker.bab-6-generator-auth-1   | bab-6-generator-auth-1   | stdout | {"service":"auth","severity":"INFO","event":"login_test","sequence":20}
 2026-10-31 15:34:55 | docker.bab-6-generator-api-1    | bab-6-generator-api-1    | stdout | {"service":"api","severity":"WARN","event":"latency_test","duration_ms":200}
 ...
(15 rows)

Time: 1.158 ms
        time         |               tag               |                                log_message
---------------------+---------------------------------+---------------------------------------------------------------------------
 2026-10-31 15:34:55 | docker.bab-6-generator-worker-1 | {"service":"worker","severity":"ERROR","event":"retry_test","attempt":20}
 ...
 2026-10-31 15:34:36 | docker.bab-6-generator-worker-1 | {"service":"worker","severity":"ERROR","event":"retry_test","attempt":1}
(20 rows)

Time: 0.587 ms
    minute_bucket    | total
---------------------+-------
 2026-10-31 15:34:00 |    60
(1 row)

Time: 0.397 ms

aura:~/docker-lab/bab-6$ docker compose exec -T postgres-db \
>   psql \
>   --username "$POSTGRES_USER" \
>   --dbname "$POSTGRES_DB" \
>   --command 'TABLE logs.recent_logs;'
```

**Analisis:**
* `set -a` $\Rightarrow$ mengaktifkan fitur ekspor variabel otomatis di sesi terminal aktif.
* `source .env` $\Rightarrow$ memuat seluruh nilai variabel lingkungan dari file `.env` ke dalam shell terminal.
* `set +a` $\Rightarrow$ menonaktifkan kembali fitur ekspor otomatis variabel.
* `docker compose exec -T postgres-db psql --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" --file /dev/stdin < queries/analysis.sql` $\Rightarrow$ mengeksekusi seluruh kueri SQL dari berkas `queries/analysis.sql` di dalam kontainer PostgreSQL secara langsung melalui *standard input*.
* `docker compose exec -T postgres-db psql --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" --command 'TABLE logs.recent_logs;'` $\Rightarrow$ mengeksekusi kueri cepat untuk menampilkan seluruh isi *view* `logs.recent_logs` di terminal.

---

### 14. Menguji Buffering dan Pemulihan

**Perintah dan Hasil Eksekusi:**

```bash
aura:~/docker-lab/bab-6$ ./scripts/test-buffering.sh
[INFO] Jumlah awal: 60
[+] stop 1/1
 ✔ Container bab-6-postgres-db-1  Stopped                                 0.2s
[+] up 5/5
 ✔ Container bab-6-fluent-bit-1        Running                            0.0s
 ✔ Container bab-6-generator-worker-1  Started                            6.2s
 ✔ Container bab-6-generator-api-1     Started                            6.1s
 ✔ Container bab-6-generator-auth-1    Started                            5.9s
 ✔ Container bab-6-postgres-db-1       Healthy                            5.6s
[INFO] PostgreSQL berhenti; generator berjalan selama 25 detik.
[PASS] Jumlah sesudah pemulihan: 120
[INFO] Kenaikan record: 60

aura:~/docker-lab/bab-6$ docker compose logs --tail 200 fluent-bit
fluent-bit-1  | {"date":1793461713.0,"container_id":"206b063e571dbdc63d307ba4464f5ccbf1b738442df2154ca47d8496d3864d13","container_name":"/bab-6-generator-worker-1","source":"stdout","log":"{\"service\":\"worker\",\"severity\":\"ERROR\",\"event\":\"retry_test\",\"attempt\":18}"}
fluent-bit-1  | {"date":1793461714.0,"container_id":"ac2aa39bc378c3f1367ceba5607a271ff5081bb148473f8755c3864164d34607","container_name":"/bab-6-generator-auth-1","source":"stdout","log":"{\"service\":\"auth\",\"severity\":\"INFO\",\"event\":\"login_test\",\"sequence\":19}"}
fluent-bit-1  | {"date":1793461714.0,"container_id":"2a05efb829d48cf5379ea8686c72b2fc72b33a497cb26af95c49e8556e8acc90","container_name":"/bab-6-generator-api-1","source":"stdout","log":"{\"service\":\"api\",\"severity\":\"WARN\",\"event\":\"latency_test\",\"duration_ms\":190}"}
...

aura:~/docker-lab/bab-6$ docker volume ls
DRIVER    VOLUME NAME
local     bab-6_flb-storage
local     bab-6_pg-data
local     data-vol

aura:~/docker-lab/bab-6$ docker compose exec -T postgres-db \
>   psql \
>   --username "$POSTGRES_USER" \
>   --dbname "$POSTGRES_DB" \
>   --command 'SELECT pg_typeof(data), count(*) FROM logs.fluentbit GROUP BY pg_typeof(data);'
 pg_typeof | count
-----------+-------
 jsonb     |   120
(1 row)
```

**Analisis:**
* `./scripts/test-buffering.sh` $\Rightarrow$ menjalankan skrip pengujian ketahanan antrean *buffer* disk Fluent Bit saat PostgreSQL mati sementara. Terbukti jumlah awal `60` meningkat menjadi `120` (kenaikan `60` record tanpa kehilangan data) setelah PostgreSQL pulih.
* `docker compose logs --tail 200 fluent-bit` $\Rightarrow$ menampilkan 200 baris log internal terakhir dari kontainer Fluent Bit untuk keperluan *troubleshooting*.
* `docker volume ls` $\Rightarrow$ menampilkan daftar volume Docker aktif yang digunakan untuk penyimpanan *persistent* data log (`bab-6_pg-data`) dan *buffer* (`bab-6_flb-storage`).
* Query `pg_typeof(data)` membuktikan seluruh `120` baris tersimpan dengan tipe data `jsonb`.

---

### 15. Cleanup

**Perintah dan Hasil Eksekusi:**

```bash
aura:~/docker-lab/bab-6$ docker compose down --remove-orphans
[+] down 7/7
 ✔ Container bab-6-generator-worker-1  Removed                            0.0s
 ✔ Container bab-6-generator-auth-1    Removed                            0.0s
 ✔ Container bab-6-generator-api-1     Removed                            0.0s
 ✔ Container bab-6-fluent-bit-1        Removed                            1.3s
 ✔ Container bab-6-postgres-db-1       Removed                            0.2s
 ✔ Network bab-6_logging-net           Removed                            0.2s
 ✔ Network bab-6_default               Removed                            0.3s

aura:~/docker-lab/bab-6$ docker compose down --volumes --remove-orphans
[+] down 2/2
 ✔ Volume bab-6_flb-storage  Removed                                      0.0s
 ✔ Volume bab-6_pg-data      Removed                                      0.0s
```

**Analisis:**
* `docker compose down --remove-orphans` $\Rightarrow$ menghentikan dan menghapus kontainer serta jaringan lab tanpa menghapus data log di volume.
* `docker compose down --volumes --remove-orphans` $\Rightarrow$ menghapus seluruh kontainer, jaringan, dan volume lab secara destruktif (termasuk basis data PostgreSQL dan antrean Fluent Bit).

---

## F. Verifikasi dan Skenario Pengujian

* [x] Fluent Bit menerima log dari minimal tiga container.
* [x] Tabel `logs.fluentbit` berisi data dengan `tag`, `time`, dan `data` JSONB.
* [x] View `recent_logs` menampilkan log terbaru.
* [x] Query distribusi per tag dan pencarian keyword berjalan.
* [x] Mahasiswa memahami apa yang terjadi jika collector mati sementara.

---

## G. Evaluasi dan Latihan Mandiri

### 1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?
* Log yang dikirim saat Fluent Bit (pencatat) mati bisa hilang. Docker driver dengan `fluentd-async` hanya memiliki *buffer* memori kecil yang terbatas, dan jika penuh, log baru akan dibuang. Akibatnya log (*error*, login gagal, serangan) tidak tersedia saat dibutuhkan untuk *debugging*, audit, atau investigasi insiden. Kehilangan log juga bisa tidak terlihat jika tidak ada metrik yang memantau *pipeline*.
* Risiko serupa muncul jika Fluent Bit hidup tetapi PostgreSQL mati. *Buffer* *filesystem* Fluent Bit menahan data, tetapi bisa penuh (batas `256 MB`) atau hilang jika volume dihapus.

### 2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?
* *Plain text* harus di-*parse* dengan pola teks (*regex* atau `LIKE`) yang rapuh dan berubah-ubah setiap format pesan berubah. *Structured log* (JSON) sudah memisahkan datanya ke *field* yang jelas, seperti `severity`, `service`, `request_id`, dan `event`. Dengan struktur tersebut, kita dapat memfilter, mengelompokkan, menghitung, dan menghubungkan satu transaksi lintas *service* lewat query langsung, misalnya `WHERE data->>'severity' = 'ERROR'`, tanpa menebak format kalimat.

### 3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?
PostgreSQL mulai tidak cocok ketika:
* Volume log sangat besar dan terus-menerus masuk, sehingga satu node penulis menjadi *bottleneck*.
* Retensi (penyimpanan jangka waktu) panjang membuat tabel membengkak, indeks (terutama banyak nilai dalam satu *field*) menjadi berat, dan operasi `DELETE` memicu *bloat* serta beban *vacuum*.
* Pencarian teks bebas dan agregasi atas miliaran baris menjadi lambat.
* Biaya penyimpanan per GB terasa mahal karena tidak ada kompresi berbasis kolom (*columnar compression*).

Pada kondisi tersebut, lebih tepat memilih sistem yang dirancang khusus untuk log seperti **Loki**, **OpenSearch**, atau **ClickHouse**.

### 4. Apa perbedaan log untuk observability dan log untuk forensik?

| Aspek | Observability | Forensik |
| :--- | :--- | :--- |
| **Tujuan** | Memantau kesehatan dan performa, mendeteksi masalah secara cepat | Merekonstruksi kejadian dan membuktikan apa yang sebenarnya terjadi |
| **Fokus** | Tren, *latency*, *error rate*, *debugging* | Siapa, melakukan apa, pada *resource* apa, kapan, dan hasilnya |
| **Retensi** | Relatif pendek (hari sampai minggu) | Lebih panjang sesuai kebijakan atau kepatuhan |
| **Integritas** | Cukup akurat | Harus utuh dan tidak bisa diubah (akses terbatas, *checksum*, penyimpanan *immutable*) |
| **Keterlambatan** | Perlu mendekati *real-time* | Boleh lebih lambat, tetapi harus lengkap |

### 5. Buat query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir.
Query di bawah ini menampilkan jumlah log per menit dalam 10 menit terakhir (jalankan `./scripts/generate-logs.sh` terlebih dahulu agar datanya tersedia):

```sql
SELECT date_trunc('minute', time) AS menit,
       count(*)                   AS jumlah_log
FROM logs.fluentbit
WHERE time >= now() - interval '10 minutes'
GROUP BY menit
ORDER BY menit DESC;
```

---

## H. Kesimpulan

Centralized Logging menggunakan Fluent Bit dan PostgreSQL berhasil mensimulasikan arsitektur pengumpulan data log secara terpusat dari lingkungan kontainer yang bersifat *ephemeral*. Melalui konfigurasi Docker `fluentd` *logging driver*, seluruh log standar (`stdout`/`stderr`) yang dihasilkan secara periodik oleh kontainer generator (`auth`, `api`, dan `worker`) berhasil ditangkap oleh Fluent Bit melalui saluran berprotokol Forward. Data log tersebut kemudian diteruskan dan disimpan ke dalam basis data PostgreSQL dalam format `JSONB` yang fleksibel. Penggunaan struktur data `JSONB` dan indeks GIN terbukti mempermudah proses kueri serta verifikasi analisis log, seperti memantau laju *ingest*, melacak *severity error*, hingga memisahkan metadata kontainer secara presisi.

Selain itu, skenario pengujian keberlanjutan sistem melalui fitur *buffering* pada *filesystem* memperlihatkan tingkat keandalan (*reliability*) yang tinggi. Ketika layanan PostgreSQL dihentikan sementara (*down*), Fluent Bit tidak kehilangan data log melainkan menampungnya sementara di dalam rantai antrean *disk buffer*. Saat basis data pulih dan aktif kembali, seluruh antrean log yang tertahan otomatis dikirim ulang tanpa adanya kehilangan *record* (*lossless recovery*). Dengan demikian, praktikum ini mempertegas pentingnya penerapan *centralized logging* dan strategi *buffering* untuk menjaga integritas data observabilitas serta audit pada arsitektur berbasis mikroservis.