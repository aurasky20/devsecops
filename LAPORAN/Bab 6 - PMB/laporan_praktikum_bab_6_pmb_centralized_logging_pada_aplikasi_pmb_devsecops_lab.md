# LAPORAN WORKSHOP DEVOPS

## Bab 6 (Studi Kasus PMB): Centralized Logging dengan Fluent Bit dan PostgreSQL pada Aplikasi PMB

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

Pada skenario aplikasi nyata berbasis mikroservis seperti sistem **Penerimaan Mahasiswa Baru (PMB)**, proses bisnis melibatkan interaksi lintas layanan (*service*) yang berjalan secara sinkron maupun asinkron. Ketika terjadi keluhan pengguna—misalnya pendaftaran yang berhenti pada status `PROCESSING` atau berujung `FAILED`—pemeriksaan status kontainer (`Up`) saja tidak cukup untuk mengidentifikasi akar permasalahan.

Pada praktikum **Bab 6 (PMB DevSecOps Laboratory)** ini, arsitektur *centralized logging* menggunakan **Fluent Bit** dan **PostgreSQL (`log-db`)** diterapkan langsung pada aplikasi transaksi PMB yang terdiri atas portal web/API (`registration-api`), layanan autentikasi internal (`auth-service`), pekerja latar belakang asinkron (`verification-worker`), serta basis data transaksi terpisah (`app-db`). Seluruh layanan memancarkan *structured log* berformat JSON ke `stdout` tanpa membocorkan kredensial atau data pribadi (*redaction*), lalu dikorelasikan lintas layanan menggunakan `request_id` untuk merekonstruksi kronologi transaksi maupun insiden.

## B. Tujuan

1. Membedakan peran basis data transaksi aplikasi (`app-db`) dan basis data penyimpanan log terpusat (`log-db` dengan skema `logs.fluentbit`).
2. Menerapkan *structured logging* pada aplikasi nyata dengan mekanisme penyamaran data sensitif (*redaction*) sehingga kredensial dan data pribadi tidak tercatat di log.
3. Mengorelasikan aliran peristiwa (*event*) lintas layanan (`registration-api`, `auth-service`, dan `verification-worker`) menggunakan `request_id` yang diteruskan melalui header `X-Request-ID`.
4. Merekonstruksi kronologi transaksi normal (*baseline*) maupun skenario gangguan (*timeout dependency*) menggunakan kueri SQL pada kolom `JSONB`.
5. Menguji pemulihan transaksi baru (*recovery*) setelah gangguan diatasi serta ketahanan *buffering* Fluent Bit saat `log-db` dihentikan sementara.

## C. Arsitektur dan Cara Kerja Sistem PMB

Sistem laboratorium PMB menjalankan enam kontainer yang saling terhubung melalui jaringan internal Docker (`app-net` dan `logging-net`), dengan alur pengumpulan log melalui *Docker fluentd logging driver*:

```mermaid
flowchart TD
    U["Browser Mahasiswa"] -->|":8080"| R["registration-api"]
    R -->|"POST /api/login (X-Request-ID)"| A["auth-service"]
    R -->|"INSERT/SELECT registrations"| D["app-db (PostgreSQL)"]
    W["verification-worker"] -->|"Polling SUBMITTED & Update Status"| D
    A -. "stdout (pmb.*)" .-> F["Fluent Bit (:24224)"]
    R -. "stdout (pmb.*)" .-> F
    W -. "stdout (pmb.*)" .-> F
    F -->|"pgsql / JSONB"| L["log-db (logs.fluentbit)"]
    F -->|"filesystem buffer"| B["Volume flb-storage"]
```

### Komponen dan Mekanisme Kerja

1. **`registration-api` (Port `127.0.0.1:8080`):**
   * Menyediakan antarmuka web portal PMB (`/login`, `/register`, `/status`) dan endpoint kesehatan (`/healthz`).
   * Setiap permintaan masuk diproses oleh `assign_request_id()` untuk memvalidasi header `X-Request-ID` (atau membuat ID baru berformat `REQ-<uuid>`), lalu mengembalikannya pada header respons agar dapat ditelusuri.
   * Menerapkan proteksi CSRF, *session cookie* `HttpOnly`, validasi input, dan pencatatan *event* terstruktur seperti `http_request` serta `registration_submitted`.
2. **`auth-service` (Internal Port `8081`):**
   * Menangani autentikasi akun sintetis laboratorium (`student`) menggunakan verifikasi hash `PBKDF2-SHA256` (`hmac.compare_digest`).
   * Mencatat event `login_success` atau `login_failed` (hanya mencatat `username_fingerprint` berupa 12 karakter awal hash SHA-256, tanpa pernah mencatat *password* asli).
3. **`verification-worker` (Background Worker):**
   * Melakukan *polling* periodik setiap 2 detik (`WORKER_POLL_SECONDS`) terhadap tabel `registrations` yang berstatus `SUBMITTED` menggunakan `FOR UPDATE SKIP LOCKED`, lalu mengubah statusnya menjadi `PROCESSING`.
   * Membaca konfigurasi tabel `lab_control` (`incident_mode`):
     * **Mode `none` (Normal):** Memproses verifikasi selama 1 detik, mengubah status menjadi `VERIFIED` (`attempt = 1`), dan memancarkan event `verification_started` $\rightarrow$ `verification_completed`.
     * **Mode `timeout` (Insiden):** Mensimulasikan kegagalan *dependency* (`document-verifier`) dengan melakukan percobaan ulang sebanyak 3 kali (`verification_retry` dengan severity `WARN`), lalu menandai transaksi menjadi `FAILED` dengan `attempt = 3` dan `failure_code = 'VERIFY-TIMEOUT'` serta memancarkan event `dependency_timeout` (`ERROR`).
4. **`app-db` & `log-db` (PostgreSQL 16 Alpine):**
   * `app-db` menyimpan data transaksi pendaftaran (`registrations`) termasuk nama lengkap dan email pendaftar, serta tabel kontrol `lab_control`.
   * `log-db` menyimpan seluruh telemetri kontainer pada tabel `logs.fluentbit` (`tag`, `time`, `data JSONB`) dengan indeks GIN untuk pencarian cepat.
5. **Keamanan & *Redaction* (`common.py`):**
   * Fungsi `emit_event()` mencetak log dalam satu baris JSON ke `stdout` dengan menyaring seluruh kunci yang mengandung kata sensitif (`authorization`, `cookie`, `password`, `passwd`, `secret`, `session`, `token`) menjadi `[REDACTED]`. Data pribadi seperti `full_name` dan `email` sengaja tidak pernah dikirim ke `emit_event()`.

## D. Struktur Proyek `pmb-devsecops-lab`

```text
pmb-devsecops-lab/
├── .env.example                  # Template variabel lingkungan dan kredensial sintetis
├── .env                          # Konfigurasi aktif hasil generate setup.sh
├── compose.yaml                  # Orkestrasi 6 service, volume, dan isolasi network
├── app/
│   ├── common.py                 # Utilitas structured logging, request_id, dan redaction
│   ├── registration_api.py       # Portal web, sesi, validasi, dan API pendaftaran
│   ├── auth_service.py           # Layanan autentikasi internal
│   ├── worker.py                 # Worker verifikasi asinkron & simulasi mode insiden
│   └── tests/test_common.py      # Unit test redaction dan validasi request_id
├── fluent-bit/
│   └── fluent-bit.conf           # Konfigurasi input Forward (:24224), buffer, dan output pgsql
├── init-app/
│   └── 01-init-app.sh            # Inisialisasi tabel registrations dan lab_control
├── init-log/
│   └── 01-init-log.sh            # Inisialisasi schema logs, tabel fluentbit, dan indeks GIN
├── queries/
│   └── incident-analysis.sql     # Kueri SQL korelasi request_id dan audit secret
└── scripts/
    ├── setup.sh                  # Pembuatan .env dengan secret acak
    ├── demo-normal.sh            # Simulasi transaksi normal (mode none)
    ├── demo-incident.sh          # Simulasi transaksi gagal (mode timeout)
    ├── set-incident.sh           # Pengubah parameter incident_mode di app-db
    └── verify.sh                 # Verifikasi kesehatan service, jumlah log, dan kebersihan secret
```

## E. Praktikum dan Analisa Hasil

### 1. Pemeriksaan Status Layanan dan Kesehatan Pipeline

Setelah menjalankan seluruh layanan dengan Docker Compose, dilakukan pemeriksaan status kontainer dan *healthcheck* pada endpoint Portal PMB (`:8080`) serta Fluent Bit (`:2020`).

**Perintah dan Hasil Eksekusi:**

```bash
aura@LAPTOP-GB29BPF9:~/docker-lab/devsecops-m6$ docker compose ps
NAME                            IMAGE                        COMMAND                  SERVICE               CREATED          STATUS                    PORTS
pmb-lab-app-db-1                postgres:16-alpine           "docker-entrypoint.s…"   app-db                21 seconds ago   Up 20 seconds (healthy)   5432/tcp
pmb-lab-auth-service-1          pmb-lab-auth-service         "gunicorn --bind 0.0…"   auth-service          21 seconds ago   Up 14 seconds (healthy)   8080-8081/tcp
pmb-lab-fluent-bit-1            fluent/fluent-bit:4.2.8      "/fluent-bit/bin/flu…"   fluent-bit            21 seconds ago   Up 15 seconds             127.0.0.1:2020->2020/tcp, 127.0.0.1:24224->24224/tcp
pmb-lab-log-db-1                postgres:16-alpine           "docker-entrypoint.s…"   log-db                21 seconds ago   Up 20 seconds (healthy)   5432/tcp
pmb-lab-registration-api-1      pmb-lab-registration-api     "gunicorn --bind 0.0…"   registration-api      21 seconds ago   Up 9 seconds (healthy)    127.0.0.1:8080->8080/tcp, 8081/tcp
pmb-lab-verification-worker-1   pmb-lab-verification-worker  "python worker.py"       verification-worker   21 seconds ago   Up 14 seconds             8080-8081/tcp

aura@LAPTOP-GB29BPF9:~/docker-lab/devsecops-m6$ curl -fsS http://127.0.0.1:8080/healthz
{"service":"registration-api","status":"ok"}

aura@LAPTOP-GB29BPF9:~/docker-lab/devsecops-m6$ curl -fsS http://127.0.0.1:2020/api/v1/health
{"fluent-bit":{"version":"4.2.8","edition":"Community","flags":[...]}}
```

**Analisis:**
* Seluruh 6 kontainer berada dalam status `Up` dan `healthy`.
* Endpoint `/healthz` mengonfirmasi bahwa `registration-api` terhubung dengan baik ke `app-db`, sementara `/api/v1/health` memastikan *collector* Fluent Bit siap menerima aliran log pada port `24224`.
* **Temuan Teknis Jaringan:** Pada pengujian awal, *published port* `127.0.0.1:8080` sempat tidak tampil di `docker compose ps` (hanya port `2020` dan `24224` milik Fluent Bit yang terlihat), sehingga akses `curl` ke `:8080` gagal. Penyebabnya adalah konfigurasi `internal: true` pada `app-net` di `compose.yaml` yang memblokir eksposur port ke jaringan host. Setelah menambahkan jaringan eksternal (`edge-net` / membuka akses jaringan publikasi), port `127.0.0.1:8080->8080/tcp` berhasil dipublikasikan dan dapat diakses dari host maupun browser.

### 2. Skenario 1 — Alur Transaksi Normal (*Baseline*)

Pengujian alur normal dijalankan menggunakan `./scripts/demo-normal.sh` yang mengatur `incident_mode = none`, melakukan login sebagai `student`, mengirimkan formulir pendaftaran sintetis, dan memverifikasi hasil pemrosesan oleh `verification-worker`.

**Perintah dan Hasil Eksekusi:**

```bash
aura@LAPTOP-GB29BPF9:~/docker-lab/devsecops-m6$ ./scripts/demo-normal.sh
[PASS] Portal PMB siap
[INFO] Request ID: REQ-7a41570b08b14282ab689c94239ec695
              public_id               |  status  | attempt | failure_code |              request_id
--------------------------------------+----------+---------+--------------+--------------------------------------
 41c408db-662a-4e9f-ab38-fe7630561bda | VERIFIED |       1 |              | REQ-7a41570b08b14282ab689c94239ec695
(1 row)

[PASS] Demo normal selesai. Status yang diharapkan: VERIFIED.

aura@LAPTOP-GB29BPF9:~/docker-lab/devsecops-m6$ ./scripts/set-incident.sh none
UPDATE 1
      key      | value |          updated_at
---------------+-------+-------------------------------
 incident_mode | none  | 2026-10-31 12:18:33.931971+00
(1 row)

[PASS] Mode insiden: none
```

**Analisis:**
* Transaksi dengan `request_id = REQ-7a41570b08b14282ab689c94239ec695` (ID publik `41c408db-662a-4e9f-ab38-fe7630561bda`) berhasil diproses dalam 1 kali percobaan (`attempt = 1`) dan mencapai status akhir `VERIFIED` tanpa `failure_code`.
* Pada log terpusat, seluruh rangkaian *event* (`login_success` $\rightarrow$ `registration_submitted` $\rightarrow$ `verification_started` $\rightarrow$ `verification_completed`) tercatat dengan tingkat keparahan `INFO`.

### 3. Skenario 2 — Injeksi Kegagalan (*Timeout Dependency*) dan Pemulihan (*Recovery*)

Selanjutnya dilakukan simulasi gangguan eksternal dengan menjalankan `./scripts/demo-incident.sh` (mengaktifkan `incident_mode = timeout`), kemudian mengembalikan sistem ke mode `none` dan memeriksa seluruh catatan transaksi di `app-db` maupun tampilan portal web (`http://127.0.0.1:8080/status`).

**Perintah dan Hasil Eksekusi:**

```bash
aura@LAPTOP-GB29BPF9:~/docker-lab/devsecops-m6$ ./scripts/demo-incident.sh
[PASS] Portal PMB siap
[INFO] Request ID: REQ-dbc5c86cfb7d4f7db91863d7467a93cb
              public_id               | status | attempt |  failure_code  |              request_id
--------------------------------------+--------+---------+----------------+--------------------------------------
 5e3b7957-9baf-41c8-b57c-b0e8407f3647 | FAILED |       3 | VERIFY-TIMEOUT | REQ-dbc5c86cfb7d4f7db91863d7467a93cb
(1 row)

[INFO] Gunakan request ID di atas pada queries/incident-analysis.sql.
[PASS] Demo insiden selesai. Status yang diharapkan: FAILED / VERIFY-TIMEOUT.

aura@LAPTOP-GB29BPF9:~/docker-lab/devsecops-m6$ ./scripts/set-incident.sh timeout
UPDATE 1
      key      |  value  |          updated_at
---------------+---------+-------------------------------
 incident_mode | timeout | 2026-10-31 12:19:37.903528+00
(1 row)

[PASS] Mode insiden: timeout

aura@LAPTOP-GB29BPF9:~/docker-lab/devsecops-m6$ ./scripts/set-incident.sh none
UPDATE 1
      key      | value |          updated_at
---------------+-------+-------------------------------
 incident_mode | none  | 2026-10-31 12:19:49.559149+00
(1 row)

[PASS] Mode insiden: none

aura@LAPTOP-GB29BPF9:~/docker-lab/devsecops-m6$ set -a; source .env; set +a
aura@LAPTOP-GB29BPF9:~/docker-lab/devsecops-m6$ docker compose exec -T app-db \
>   psql -U "$APP_DB_ADMIN_USER" -d "$APP_DB_NAME" \
>   -c 'SELECT public_id, status, attempt, failure_code, request_id FROM registrations ORDER BY submitted_at DESC;'
              public_id               |  status  | attempt |  failure_code  |              request_id
--------------------------------------+----------+---------+----------------+--------------------------------------
 5e3b7957-9baf-41c8-b57c-b0e8407f3647 | FAILED   |       3 | VERIFY-TIMEOUT | REQ-dbc5c86cfb7d4f7db91863d7467a93cb
 41c408db-662a-4e9f-ab38-fe7630561bda | VERIFIED |       1 |                | REQ-7a41570b08b14282ab689c94239ec695
 02242d24-473a-43f1-9bb8-ee9bd018cc75 | VERIFIED |       1 |                | REQ-cc595defe10a4604a00be913d9782587
(3 rows)
```

**Observasi Antarmuka Web Portal PMB (`http://127.0.0.1:8080/status`):**

1. **Saat Pendaftaran Baru Dikirim:** Halaman menampilkan notifikasi *"Pendaftaran diterima dan menunggu verifikasi"*, dengan baris transaksi ID `02242d24` (Program `D3 Teknik Informatika`, `REQ-cc595defe10a4604a00be913d9782587`) berstatus awal `PROCESSING` (`Percobaan: 0`).
2. **Setelah Pemrosesan Worker Selesai:**
   * Transaksi uji manual (`02242d24`) dan transaksi skenario normal (`41c408db`, `REQ-7a41570b08b14282ab689c94239ec695`) berubah menjadi `VERIFIED` dengan `Percobaan: 1`.
   * Transaksi skenario insiden (`5e3b7957`, `REQ-dbc5c86cfb7d4f7db91863d7467a93cb`) berhenti pada status `FAILED` dengan `Percobaan: 3` dan kode kegagalan `VERIFY-TIMEOUT`.

**Analisis:**
* Saat mode `timeout` aktif, `verification-worker` mencoba memverifikasi dokumen sebanyak 3 kali (`attempt` 1 hingga 3) dan mencatat peringatan `verification_retry` (`WARN`), sebelum akhirnya mencatat `dependency_timeout` (`ERROR`) dengan `error_code = VERIFY-TIMEOUT`.
* **Perilaku Pemulihan (*Recovery*):** Setelah mode dikembalikan ke `none`, pendaftaran baru berhasil diproses hingga `VERIFIED`. Namun, transaksi lama yang sudah berstatus `FAILED` (`5e3b7957`) **tidak otomatis diproses ulang** karena kueri *claim* pada `worker.py` hanya mengambil baris dengan kondisi `WHERE status = 'SUBMITTED'`. Hal ini mencegah terjadinya *infinite retry loop* pada transaksi yang gagal permanen; di lingkungan produksi, transaksi seperti ini perlu diarahkan ke *Dead-Letter Queue* (DLQ) atau mekanisme *manual/controlled replay*.

### 4. Rekonstruksi Kronologi Lintas Service dengan SQL

Untuk melacak seluruh perjalanan satu transaksi lintas `registration-api`, `auth-service`, dan `verification-worker`, digunakan kueri korelasi `request_id` pada database `log-db` (seperti pada `queries/incident-analysis.sql`):

```sql
WITH e AS (
    SELECT time, (data ->> 'log')::jsonb AS ev
    FROM logs.fluentbit
    WHERE tag LIKE 'pmb.%'
      AND left(ltrim(data ->> 'log'), 1) = '{'
)
SELECT
    time,
    ev ->> 'service' AS service,
    ev ->> 'event' AS event_name,
    ev ->> 'severity' AS severity,
    ev ->> 'attempt' AS attempt,
    ev ->> 'error_code' AS error_code
FROM e
WHERE ev ->> 'request_id' = 'REQ-dbc5c86cfb7d4f7db91863d7467a93cb'
ORDER BY time;
```

**Analisis:**
* Filtering `left(ltrim(data ->> 'log'), 1) = '{'` diperlukan agar baris log standar *non-JSON* (seperti log startup Gunicorn) tidak menyebabkan kegagalan *casting* `::jsonb`.
* Dari hasil pengurutan berdasarkan `time`, tim operasi dapat membuktikan secara objektif bahwa `auth-service` dan `registration-api` berjalan normal (`INFO`), sedangkan `verification-worker` adalah layanan pertama yang menghasilkan `WARN` (`verification_retry`) dan `ERROR` (`dependency_timeout`).

## F. Perbandingan Praktikum Dasar (Bab 6) dan Studi Kasus PMB (Bab 6 PMB)

| Aspek | Praktikum Dasar Bab 6 | Studi Kasus Aplikasi PMB |
| :--- | :--- | :--- |
| **Sumber Log** | 3 kontainer generator sintetis (`alpine:3.20`) dengan loop statis 20 baris | 3 layanan aplikasi nyata (`registration-api`, `auth-service`, `verification-worker`) |
| **Tag Log Docker** | `docker.{{.Name}}` | `pmb.{{.Name}}` |
| **Korelasi Transaksi** | Menggunakan nomor urut (`sequence` / `attempt`) | Menggunakan `request_id` (`REQ-...`) yang diteruskan lintas layanan via HTTP header |
| **Pemisahan Database** | 1 database (`postgres-db`) khusus untuk log | 2 database terpisah: `app-db` (transaksi) dan `log-db` (centralized logging) |
| **Perlindungan Data Sensitif** | Belum ada skenario data pribadi/kredensial | Menerapkan *redaction* otomatis (`[REDACTED]`), *hashing* username, dan pemisahan PII (`full_name`, `email`) dari log |
| **Isolasi Jaringan** | Satu jaringan `logging-net` | Jaringan terpisah antara `app-net` dan `logging-net` dengan prinsip *least privilege* |

## G. Verifikasi Keamanan dan Keandalan Sistem

1. **Kerahasiaan Data (*Confidentiality*):**
   * Pengujian kueri audit pada `verify.sh` dan `incident-analysis.sql` (`WHERE data ->> 'log' ~* '(password|authorization|bearer|cookie|session[_-]?secret|api[_-]?key)'`) menghasilkan **0 temuan**. Kata sandi pengguna, token sesi, maupun data pribadi pendaftar tidak bocor ke dalam `logs.fluentbit`.
2. **Ketahanan *Buffering* (`log-db` Down):**
   * Ketika kontainer `log-db` dihentikan sementara (`docker compose stop log-db`), aplikasi PMB (`registration-api` dan `verification-worker`) tetap melayani pendaftaran karena *logging driver* menggunakan mode `fluentd-async: "true"` dan Fluent Bit menyimpan antrean log ke volume *filesystem* (`flb-storage`, kapasitas maksimal `256M`). Setelah `log-db` dinyalakan kembali, seluruh *backlog* otomatis dikirim ulang hingga jumlah *record* pada `logs.fluentbit` bertambah sesuai transaksi yang terjadi selama gangguan.
3. **Catatan Peningkatan Menuju Produksi:**
   * Pesan aplikasi JSON saat ini masih tersimpan sebagai *string* di dalam atribut `data->>'log'`. Untuk kemudahan kueri dan pengindeksan di lingkungan produksi, disarankan menambahkan **JSON Parser** pada konfigurasi Fluent Bit agar atribut seperti `service`, `severity`, `request_id`, dan `event` langsung diekstrak menjadi kunci tingkat atas (*top-level keys*) pada kolom `JSONB`.

## H. Kesimpulan

Penerapan *centralized logging* dengan Fluent Bit dan PostgreSQL pada studi kasus **PMB DevSecOps Laboratory** membuktikan bahwa arsitektur pengumpulan log terpusat efektif digunakan untuk mendiagnosis insiden pada aplikasi mikroservis nyata. Melalui propagasi `request_id` lintas layanan (`registration-api`, `auth-service`, dan `verification-worker`), tim operasi dapat merekonstruksi kronologi transaksi secara presisi, membedakan alur normal (`VERIFIED`) dari kegagalan *dependency* (`FAILED` / `VERIFY-TIMEOUT`), serta membuktikan pemulihan layanan tanpa harus mengandalkan asumsi status kontainer semata. Selain itu, penerapan *structured logging* yang disertai *redaction* data sensitif dan *filesystem buffering* menjaga keamanan informasi sekaligus memastikan keandalan pencatatan peristiwa meskipun database log mengalami gangguan sementara.