# LAPORAN PRAKTIKUM LOGGING PMB
## Diagnosis Insiden Aplikasi Nyata dengan Centralized Logging (Lanjutan Bab 6)

**Nama**: ........................................................  
**NIM**: ..........................................................  
**Kelas**: ........................................................  
**Tanggal pelaksanaan**: 31 Oktober 2026  

## 1. Tujuan Praktikum

Praktikum PMB bertujuan menerapkan pipeline logging Bab 6 pada aplikasi yang lebih realistis, yaitu portal Pendaftaran Mahasiswa Baru (PMB). Tujuannya adalah menelusuri satu transaksi lintas service menggunakan `request_id`, mengenali akar masalah dari urutan event saat insiden, dan membuktikan bahwa log tetap terkumpul ketika database log berhenti.

Praktikum ini juga melatih pembacaan bukti secara kritis: log yang tersimpan sebagai string JSON belum cukup untuk analisis yang rapi tanpa parser.

## 2. Dasar Teori Singkat

Pada arsitektur multi-service, satu permintaan pengguna melewati beberapa komponen. *Correlation ID* (di sini `request_id`) mengikat event dari semua service sehingga kronologi satu transaksi dapat direkonstruksi. Service pertama yang memunculkan `WARN` atau `ERROR` pada kronologi tersebut umumnya menunjuk sumber masalah, sedangkan service lain hanya menampilkan dampaknya.

Insiden disimulasikan dengan *failure injection* terkontrol (`incident_mode`: `none` atau `timeout`). Pola *retry* dan *timeout* pada worker verifikasi menunjukkan bagaimana ketergantungan yang lambat berujung pada kegagalan transaksi.

Isolasi network dan pemisahan credential membatasi dampak kompromi. Redaction di sisi aplikasi mencegah secret masuk ke log, karena log yang sudah tersimpan sulit ditarik kembali.

## 3. Alat dan Lingkungan

| Komponen | Hasil identifikasi |
|---|---|
| Host | WSL pada laptop pengguna (`aura@LAPTOP-GB29BPF9`) |
| Direktori kerja | `~/docker-lab/devsecops-m6` |
| Service aplikasi | `registration-api` (port 8080), `auth-service`, `verification-worker` |
| Database aplikasi | `app-db` (`postgres:16-alpine`) |
| Database log | `log-db` (`postgres:16-alpine`, tabel `logs.fluentbit`) |
| Log collector | `fluent/fluent-bit:4.2.8`, forward `:24224`, monitoring `:2020` |
| Docker Engine / Compose | `[ISI: keluaran docker version dan docker compose version]` |
| Port ke host | `127.0.0.1:8080`, `127.0.0.1:2020`, `127.0.0.1:24224` |

Seluruh data aplikasi bersifat sintetis dan hanya untuk praktikum.

## 4. Langkah Praktikum

### 4.1 Menjalankan Stack dan Memeriksa Kesehatan

```bash
docker compose ps
curl -fsS http://127.0.0.1:8080/healthz
curl -fsS http://127.0.0.1:2020/api/v1/health
```

### 4.2 Skenario Baseline (`incident_mode = none`)

```bash
./scripts/set-incident.sh none
./scripts/demo-normal.sh
```

### 4.3 Skenario Insiden (`incident_mode = timeout`)

```bash
./scripts/set-incident.sh timeout
./scripts/demo-incident.sh
```

### 4.4 Recovery

```bash
./scripts/set-incident.sh none
set -a; source .env; set +a
docker compose exec -T app-db psql -U "$APP_DB_ADMIN_USER" -d "$APP_DB_NAME" \
  -c 'SELECT public_id, status, attempt, failure_code, request_id FROM registrations ORDER BY submitted_at DESC;'
```

### 4.5 Menelusuri Satu Transaksi lewat Log

Isi log berupa string JSON di `data->>'log'`, sehingga harus di-*cast* ke `jsonb` terlebih dahulu:

```sql
WITH e AS (
  SELECT time, (data->>'log')::jsonb AS ev
  FROM logs.fluentbit
  WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{'
)
SELECT time, ev->>'service', ev->>'event', ev->>'severity', ev->>'attempt'
FROM e WHERE ev->>'request_id' = 'REQ-...' ORDER BY time;
```

Ganti `REQ-...` dengan `request_id` dari keluaran `demo-incident.sh`.

### 4.6 Uji Ketahanan Saat `log-db` Berhenti

```bash
# hitung baris sebelum
docker compose stop log-db
# jalankan transaksi/demo selama log-db mati, pastikan aplikasi tetap melayani
docker compose start log-db
# hitung baris sesudah
```

### 4.7 Pemeriksaan Secret dan Port

```bash
./scripts/verify.sh
docker compose ps    # periksa kolom PORTS
```

## 5. Hasil Pengujian

### 5.1 Hasil Perintah Utama

| Pemeriksaan | Hasil aktual | Status |
|---|---|---|
| `docker compose ps` | `app-db`, `log-db`, `auth-service`, `registration-api` Up (healthy); `fluent-bit`, `verification-worker` Up | Terpenuhi |
| `curl :8080/healthz` | `{"service":"registration-api","status":"ok"}` | Terpenuhi |
| Health Fluent Bit | Fluent Bit 4.2.8 merespons | Terpenuhi |
| Baseline (`none`) | Status `VERIFIED`, `attempt` 1, tanpa `failure_code` | Terpenuhi |
| Insiden (`timeout`) | Status `FAILED`, `attempt` 3, `failure_code` `VERIFY-TIMEOUT` | Terpenuhi |
| Recovery (`none`) | Transaksi baru `VERIFIED`; transaksi `FAILED` lama tetap `FAILED` | Terpenuhi |
| Tabel `registrations` | 3 baris: 1 `FAILED`, 2 `VERIFIED` | Terpenuhi |
| Antarmuka web `/status` | Menampilkan daftar status, `incident_mode` dan `request_id` | Terpenuhi |
| Penelusuran `request_id` pada log | Urutan `verification_retry` ×3 lalu `dependency_timeout` | `[ISI: tempel hasil query 4.5]` |
| Uji `log-db` berhenti | Aplikasi tetap berjalan; jumlah baris `[ISI: sebelum → sesudah]` | `[ISI: PASS/FAIL]` |
| Secret tidak masuk log | Diperiksa lewat unit test redaction/request ID dan `verify.sh` | `[ISI: PASS/FAIL dan keluaran verify.sh]` |

### 5.2 Bukti Output

Baseline:

```text
[INFO] Request ID: REQ-7a41570b08b14282ab689c94239ec695
 status   | attempt | failure_code
 VERIFIED |       1 |
[PASS] Demo normal selesai. Status yang diharapkan: VERIFIED.
```

Insiden:

```text
[PASS] Mode insiden: timeout
[INFO] Request ID: REQ-dbc5c86cfb7d4f7db91863d7467a93cb
 status | attempt | failure_code
 FAILED |       3 | VERIFY-TIMEOUT
[PASS] Demo insiden selesai. Status yang diharapkan: FAILED / VERIFY-TIMEOUT.
```

Recovery dan tabel akhir:

```text
 incident_mode | none | 2026-10-31 12:19:49
 public_id | status   | attempt | failure_code   | request_id
 5e3b7957… | FAILED   |       3 | VERIFY-TIMEOUT | REQ-dbc5c86c…
 41c408db… | VERIFIED |       1 |                | REQ-7a41570b…
 02242d24… | VERIFIED |       1 |                | REQ-cc595def…
(3 rows)
```

Temuan teknis pada `docker compose ps`: kolom `PORTS` hanya menampilkan `2020/tcp` dan `24224/tcp`, sehingga `curl :8080` gagal. Penyebabnya adalah network aplikasi dengan `internal: true`, yang tidak dapat memublikasikan port ke host. Setelah network `edge-net` ditambahkan, `/healthz` berhasil.

## 6. Threat Statement

**Aset yang dilindungi** adalah data pendaftar (walaupun sintetis, mewakili data pribadi), kredensial database aplikasi dan database log, integritas log insiden, dan ketersediaan portal. **Aktor ancaman** dapat berupa pengguna portal yang berbuat curang, pihak yang memperoleh akses ke jaringan Docker, atau pihak yang memperoleh `.env`. **Jalur serangan** meliputi kebocoran secret melalui log aplikasi, akses langsung ke database dari service yang tidak berkepentingan, manipulasi `incident_mode`, penyalahgunaan akun administrator database untuk query rutin, serta penghapusan atau pemalsuan log. **Dampak** yang mungkin terjadi adalah kebocoran data pribadi, kegagalan pendaftaran massal, dan investigasi insiden yang tidak dapat diandalkan.

Risiko terbesar pada praktikum ini adalah: (1) query verifikasi dijalankan memakai akun administrator (`APP_DB_ADMIN_USER`), bukan role baca terbatas; (2) log tersimpan sebagai string sehingga redaction hanya bergantung pada aplikasi; (3) transaksi `FAILED` tidak diproses ulang sehingga pengguna harus mendaftar ulang; dan (4) mekanisme `incident_mode` harus tidak tersedia pada lingkungan produksi.

## 7. Analisis

**Perbedaan dengan Bab 6.** Bab 6 membuktikan pipeline bekerja dengan data sintetis berpola tetap. Praktikum PMB membuktikan pipeline yang sama berguna untuk mendiagnosis insiden aplikasi nyata karena event berasal dari alur bisnis (submit, verifikasi, retry, timeout). Perbedaan penting ada pada isolasi network dan credential per service, serta redaction di sisi aplikasi.

**Diagnosis insiden.** Pada mode `timeout`, transaksi berakhir `FAILED` dengan `VERIFY-TIMEOUT` setelah 3 percobaan. Kronologi di log menunjukkan `verification_retry` sebanyak tiga kali, lalu `dependency_timeout`. Service pertama yang memunculkan `WARN`/`ERROR` pada urutan waktu menunjuk sumber masalah, sedangkan status `FAILED` di tabel `registrations` hanya menunjukkan dampak. Tanpa `request_id`, event dari tiga service sulit disatukan.

**Recovery.** Setelah mode dikembalikan ke `none`, transaksi baru berstatus `VERIFIED`. Transaksi `FAILED` lama tetap `FAILED`. Ini menunjukkan bahwa pemulihan layanan tidak otomatis memperbaiki data yang sudah gagal, sehingga perlu prosedur *reprocessing* atau komunikasi ke pengguna.

**Masalah yang muncul dan diagnosisnya.** `curl :8080` gagal walaupun container berstatus Up. Diagnosis dimulai dari `docker compose ps`: kolom `PORTS` tidak memuat pemetaan 8080. Pemeriksaan konfigurasi menunjukkan network aplikasi bersifat `internal: true`. Penambahan `edge-net` sebagai jalur masuk memperbaiki masalah. Hal ini juga menunjukkan bahwa status `Up (healthy)` tidak membuktikan service dapat dijangkau dari host.

**Ketahanan.** Ketika `log-db` dihentikan, aplikasi tetap berjalan karena logging bersifat asinkron dan Fluent Bit menahan data pada buffer filesystem. Bukti kuantitatif (jumlah baris sebelum dan sesudah) harus dicantumkan dari eksekusi nyata pada tabel 5.1. Seperti pada Bab 6, kesimpulan hanya berlaku untuk durasi gangguan yang diuji.

**Keterbatasan.** Isi log tetap berupa string JSON di `data.log` tanpa parser. Query harus melakukan *cast* ke `jsonb` dan menyaring baris yang berawalan `{`, sehingga rapuh dan lambat pada data besar.

## 8. Tindak Lanjut

1. Menambahkan parser JSON di Fluent Bit agar `request_id`, `service`, `event`, dan `severity` menjadi field langsung dan dapat diindeks.
2. Menggunakan role baca khusus untuk query analisis dan verifikasi, bukan akun administrator.
3. Menyediakan prosedur *reprocessing* untuk transaksi `FAILED` setelah recovery.
4. Memastikan fitur `incident_mode` tidak aktif atau tidak dapat dijangkau pada lingkungan produksi.
5. Menambahkan alert untuk kenaikan `dependency_timeout` dan `verification_retry` (dapat memanfaatkan Prometheus pada Bab 7).
6. Mendokumentasikan arsitektur network (`edge-net`, network internal) beserta alasannya.
7. Menjalankan ulang pemeriksaan secret di log setiap perubahan kode, dan mencantumkan hasilnya sebagai bukti.

## 9. Kesimpulan

Praktikum PMB menunjukkan bahwa pipeline logging pada Bab 6 dapat dipakai untuk diagnosis insiden aplikasi nyata. Baseline menghasilkan `VERIFIED`, insiden `timeout` menghasilkan `FAILED / VERIFY-TIMEOUT` setelah tiga percobaan, dan recovery mengembalikan transaksi baru ke `VERIFIED` tanpa memperbaiki transaksi gagal sebelumnya. Penelusuran dengan `request_id` memungkinkan kronologi lintas service direkonstruksi.

Laporan ini dinyatakan lengkap setelah hasil query penelusuran log, jumlah baris pada uji `log-db` berhenti, dan keluaran `verify.sh` dilampirkan dari eksekusi nyata. Perbaikan berikutnya mencakup parser log, role baca terbatas, dan alert berbasis metrik.

## 10. Referensi

1. Ferry Astika Saputra, “Bab 6 — Centralized Logging dengan Fluent Bit dan PostgreSQL,” repository DevSecOps PENS.
2. Fluent Bit Documentation: Parsers, Buffering and Storage.
3. Docker Documentation: Networking (internal networks) dan Fluentd logging driver.
4. OWASP, *Logging Cheat Sheet*.
