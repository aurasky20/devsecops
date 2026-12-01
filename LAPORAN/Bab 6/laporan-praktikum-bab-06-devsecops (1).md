<img width="1798" height="532" alt="Screenshot 2026-11-24 211709" src="https://github.com/user-attachments/assets/a40209c7-075b-4a1f-8cc1-fd0fddd66175" /><img width="1707" height="447" alt="Screenshot 2026-10-31 224658" src="https://github.com/user-attachments/assets/a0d37b53-9ec2-4a97-8137-0b0bf075190e" /># LAPORAN PRAKTIKUM BAB 6
## Centralized Logging dengan Fluent Bit dan PostgreSQL

**Nama**: Aura Sasi Kirana Dharma A.
**NRP**: 3126640022

## 1. Tujuan Praktikum

Praktikum Bab 6 bertujuan membangun pipeline centralized logging untuk lingkungan container. Log `stdout`/`stderr` dari tiga container generator (`auth`, `api`, `worker`) dikirim melalui Docker *fluentd logging driver* ke Fluent Bit, lalu disimpan sebagai `JSONB` di PostgreSQL.

Praktikum ini juga menguji keandalan pipeline: apakah *filesystem buffering* Fluent Bit mampu menahan log ketika PostgreSQL berhenti, lalu mengirimkannya kembali setelah database pulih. Hasil harus dibaca secara kritis, yaitu hanya berlaku untuk skenario yang benar-benar diuji.

## 2. Dasar Teori Singkat

Container bersifat *ephemeral*. Log yang hanya tersimpan di dalam container hilang ketika container dihapus atau dibuat ulang, sehingga debugging, audit, dan investigasi insiden menjadi sulit. *Centralized logging* memindahkan log ke penyimpanan terpusat yang umur datanya tidak bergantung pada umur container.

Fluent Bit adalah *log collector/router* yang ringan. Alurnya terdiri atas *input* (plugin `forward` pada port 24224), *buffer* (memori dan `storage.type filesystem`), dan *output* (plugin `pgsql` serta `stdout`). Docker driver `fluentd` dengan `fluentd-async: "true"` mengirim log tanpa memblokir aplikasi, tetapi memiliki buffer terbatas di sisi Docker.

PostgreSQL menyimpan record dalam kolom `JSONB` (`tag`, `time`, `data`). Indeks GIN mempercepat pencarian atribut JSON tingkat atas. Namun, isi pesan aplikasi pada praktikum ini berada di dalam field `log` berupa string, sehingga pencarian di dalamnya tetap berupa pencocokan teks.

Log untuk observability berfokus pada tren dan deteksi cepat. Log untuk forensik menuntut integritas, retensi lebih panjang, dan kelengkapan.

## 3. Alat dan Lingkungan

| Komponen | Hasil identifikasi |
|---|---|
| Host | Ubuntu pada terminal pengguna `aura` (WSL/Linux) |
| Editor | GNU nano 8.7.1 |
| Direktori kerja | `~/docker-lab/bab-6` |
| Fluent Bit | `fluent/fluent-bit:4.2.8` (edisi Community) |
| PostgreSQL | `postgres:16-alpine` |
| Image generator | `alpine:3.20` |
| Docker Engine / Compose | `[ISI: keluaran docker version dan docker compose version]` |
| Network | `bab-6_logging-net` (bridge) |
| Volume | `bab-6_pg-data`, `bab-6_flb-storage` |
| Port terbuka ke host | `127.0.0.1:24224` (forward), `127.0.0.1:2020` (HTTP monitoring) |

Catatan: kredensial pada `.env` (`labadminpass123`, `fluentbitpass123`) bersifat sintetis untuk laboratorium. File `.env` dibatasi `chmod 600` dan dimasukkan ke `.gitignore`.

## 4. Langkah Praktikum

### 4.1 Struktur Direktori dan Konfigurasi

```bash
mkdir -p ~/docker-lab/bab-6/{init,fluent-bit,queries,scripts}
cd ~/docker-lab/bab-6
cp .env.example .env && chmod 600 .env
```

```text
bab-6/
├── .env.example / .env / .gitignore
├── compose.yaml                 # postgres-db, fluent-bit, 3 generator
├── fluent-bit/fluent-bit.conf   # input forward, output pgsql + stdout
├── init/01-init-logging.sh      # role, schema logs, tabel, indeks, view
├── queries/analysis.sql         # query analisis log
└── scripts/
    ├── generate-logs.sh
    └── test-buffering.sh
```

Konfigurasi kunci Fluent Bit: `storage.path /var/log/flb-storage`, `storage.checksum on`, input `forward` dengan `storage.type filesystem`, dan output `pgsql` dengan `storage.total_limit_size 256M`.

### 4.2 Validasi Sebelum Menjalankan

```bash
chmod +x init/01-init-logging.sh scripts/*.sh
bash -n init/01-init-logging.sh
bash -n scripts/generate-logs.sh
bash -n scripts/test-buffering.sh
docker compose config --quiet
docker compose run --rm --no-deps fluent-bit --dry-run --config=/fluent-bit/etc/fluent-bit.conf
```

### 4.3 Menjalankan Pipeline dan Menghasilkan Log

```bash
./scripts/generate-logs.sh
sleep 25
docker compose ps --all
```
<img width="928" height="445" alt="Screenshot 2026-10-31 223338" src="https://github.com/user-attachments/assets/20a866cf-52bf-4a64-b267-4f63fd676fdf" />

### 4.4 Verifikasi Monitoring dan Record

```bash
curl -fsS http://127.0.0.1:2020/api/v1/health
curl -fsS http://127.0.0.1:2020/api/v1/metrics

<img width="942" height="67" alt="Screenshot 2026-10-31 223902" src="https://github.com/user-attachments/assets/6399f48c-be64-438b-a551-b70986e35860" />

set -a; source .env; set +a
docker compose exec -T postgres-db psql \
  --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" \
  --file /dev/stdin < queries/analysis.sql
docker compose exec -T postgres-db psql \
  --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" \
  --command 'TABLE logs.recent_logs;'
```

### 4.5 Uji Buffering dan Pemulihan

```bash
./scripts/test-buffering.sh
docker compose exec -T postgres-db psql \
  --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" \
  --command 'SELECT pg_typeof(data), count(*) FROM logs.fluentbit GROUP BY pg_typeof(data);'
```

Skrip menghitung baris awal, menghentikan `postgres-db`, membuat ulang tiga generator selama 25 detik, menyalakan kembali database, menunggu `pg_isready`, lalu membandingkan jumlah baris sebelum dan sesudah.

### 4.6 Cleanup

```bash
docker compose down --remove-orphans             # data volume dipertahankan
docker compose down --volumes --remove-orphans   # destruktif: menghapus data dan buffer
```

## 5. Hasil Pengujian

### 5.1 Hasil Perintah Utama

| Pemeriksaan | Hasil aktual | Status |
|---|---|---|
| Sintaks skrip (`bash -n`) dan `docker compose config --quiet` | Tidak ada galat | Terpenuhi |
| `fluent-bit --dry-run` | `configuration test is successful` | Terpenuhi |
| `docker compose up -d postgres-db fluent-bit` | `postgres-db` Healthy, `fluent-bit` Started | Terpenuhi |
| Tiga generator | Status `Exited (0)` setelah 20 baris per container | Terpenuhi |
| Endpoint `/api/v1/health` | Fluent Bit 4.2.8 merespons | Terpenuhi |
| Endpoint `/api/v1/metrics` | `forward.0` 60 record; `pgsql.0` 60 record, `errors:0`, `retries:0`, `dropped_records:0` | Terpenuhi |
| Total event di `logs.fluentbit` | 60 | Terpenuhi |
| Distribusi per tag | `generator-api-1` 20, `generator-auth-1` 20, `generator-worker-1` 20 | Terpenuhi |
| View `logs.recent_logs` | Menampilkan log terbaru beserta `container_name` dan `source` | Terpenuhi |
| Pencarian `severity":"ERROR"` | 20 baris, seluruhnya dari `generator-worker-1` | Terpenuhi |
| Ringkasan per menit | Satu bucket `15:34`, total 60 | Terpenuhi |
| Uji buffering | Awal 60, sesudah pemulihan 120, kenaikan 60 | Terpenuhi (skenario terbatas) |
| Tipe kolom `data` | `jsonb` pada 120 baris | Terpenuhi |

### 5.2 Bukti Output

Statistik Fluent Bit (cuplikan):

```text
{"input":{"forward.0":{"records":60,"bytes":14233}, ...},
 "output":{"pgsql.0":{"proc_records":60,"proc_bytes":14233,"errors":0,
           "retries":0,"retries_failed":0,"dropped_records":0,"retried_records":0},
           "stdout.1":{"proc_records":60, ...}}}
```

Hasil query analisis:

```text
 total_event |    event_pertama    |    event_terakhir
-------------+---------------------+---------------------
          60 | 2026-10-31 15:34:36 | 2026-10-31 15:34:55

 tag                            | total
 docker.bab-6-generator-api-1    |  20
 docker.bab-6-generator-auth-1   |  20
 docker.bab-6-generator-worker-1 |  20
```

Hasil uji buffering:

```text
[INFO] Jumlah awal: 60
[INFO] PostgreSQL berhenti; generator berjalan selama 25 detik.
[PASS] Jumlah sesudah pemulihan: 120
[INFO] Kenaikan record: 60
```

Tipe data:

```text
 pg_typeof | count
-----------+-------
 jsonb     |   120
```

## 6. Threat Statement

**Aset yang dilindungi** adalah isi log (yang dapat memuat identitas pengguna, token, atau pesan error sensitif), kredensial pada `.env`, volume buffer `flb-storage`, dan database `logs.fluentbit`. **Aktor ancaman** dapat berupa proses/container lain pada host, pengguna lokal tanpa wewenang, atau pihak yang memperoleh akses ke repository atau kredensial database. **Jalur serangan** meliputi akses ke port forward 24224 dan HTTP 2020, injeksi atau pemalsuan log melalui input `forward` yang tidak terautentikasi, penyalahgunaan role `fluentbit_user`, pembacaan trafik Fluent Bit ke PostgreSQL yang tidak terenkripsi, serta penghapusan volume buffer atau tabel. **Dampak** yang mungkin terjadi adalah kebocoran data sensitif di log, hilangnya bukti insiden, log palsu yang menyesatkan analisis, dan kegagalan audit.

Risiko terbesar pada konfigurasi ini adalah: (1) role `fluentbit_user` diberi `CREATE` pada schema `logs`, padahal tugasnya hanya `INSERT`; (2) trafik ke PostgreSQL tanpa TLS; (3) input `forward` tanpa autentikasi (dimitigasi karena port hanya di-*bind* ke `127.0.0.1`); (4) log sensitif tidak disaring sebelum disimpan; dan (5) kebijakan retensi baru berupa contoh `DELETE` yang dikomentari.

## 7. Analisis

**Pipeline bekerja pada skenario uji.** Jumlah record konsisten di setiap tahap: 60 record masuk di `forward.0`, 60 diproses `pgsql.0` tanpa galat, retry, atau drop, dan 60 baris tersimpan di tabel. Ketiga container terwakili masing-masing 20 baris. Kolom `data` bertipe `jsonb`, dan metadata Docker (`container_name`, `source`) dapat diekstrak dengan operator `->>`.

**Buffering terbukti pada satu skenario.** Ketika PostgreSQL dihentikan 25 detik, Fluent Bit tetap hidup dan jumlah baris naik dari 60 menjadi 120 setelah database pulih. Kenaikan tepat 60 sesuai dengan 3 generator × 20 baris, sehingga pada uji ini tidak ada record yang hilang. Pernyataan "lossless" tidak boleh digeneralisasi karena skenario ini tidak mencakup: Fluent Bit yang mati atau di-*restart*, gangguan yang lebih lama dari kapasitas buffer 256 MB, volume `flb-storage` yang dihapus, atau buffer asinkron Docker yang penuh. Pada kondisi tersebut log tetap dapat hilang, dan kehilangan itu tidak terlihat tanpa metrik pemantauan pipeline.

**Keterbatasan penyimpanan log sebagai string.** Isi pesan aplikasi tersimpan sebagai string di `data->>'log'`. Query `ILIKE '%"severity":"ERROR"%'` bekerja tetapi rapuh terhadap perubahan format dan tidak memanfaatkan indeks GIN pada `data`. Untuk analisis yang rapi diperlukan parser (atau filter) di Fluent Bit agar `severity`, `service`, dan `event` menjadi field tersendiri.

**Dampak keamanan konfigurasi.** Praktik yang sudah baik: `.env` dibatasi `chmod 600` dan di-*ignore* Git, port dipublikasikan hanya ke `127.0.0.1`, `no-new-privileges` aktif pada Fluent Bit, dan role khusus dipakai untuk Fluent Bit. Kelemahan: hak `CREATE` yang berlebihan, kata sandi lab yang lemah, dan tidak adanya TLS.

**Kapan PostgreSQL tidak lagi cocok.** Untuk volume log sangat besar, retensi panjang, atau pencarian teks bebas pada miliaran baris, `DELETE` menimbulkan *bloat* dan beban *vacuum*, serta biaya penyimpanan membengkak. Sistem seperti Loki, OpenSearch, atau ClickHouse lebih sesuai.

## 8. Tindak Lanjut

1. Mencabut hak `CREATE` pada schema `logs` dari `fluentbit_user` dan menyisakan `INSERT` (dan `SELECT` hanya bila dibutuhkan).
2. Menambahkan parser/filter Fluent Bit agar field `severity`, `service`, dan `event` menjadi kolom atau key JSON tersendiri.
3. Mengaktifkan TLS pada koneksi Fluent Bit ke PostgreSQL dan mengganti kata sandi lab dengan secret yang kuat.
4. Menerapkan retensi terjadwal (misalnya partisi tabel per hari) dan mencatat kebijakannya.
5. Memantau metrik Fluent Bit (`dropped_records`, `retries`, ukuran buffer) melalui Prometheus (Bab 7) dan membuat alert.
6. Menguji skenario tambahan: Fluent Bit di-restart, gangguan lebih lama, dan buffer penuh.
7. Menambahkan redaction untuk secret atau data pribadi sebelum log disimpan.

## 9. Kesimpulan

Pipeline Docker `fluentd` driver → Fluent Bit → PostgreSQL `JSONB` berhasil berjalan. Sebanyak 60 record dari tiga container diterima dan disimpan tanpa galat, dan view serta query analisis berfungsi. Uji buffering menunjukkan kenaikan record dari 60 menjadi 120 setelah PostgreSQL pulih, sehingga tidak ada kehilangan pada skenario uji tersebut. Kesimpulan ini terbatas pada skenario yang dijalankan.

Pipeline dapat dianggap siap digunakan secara lebih luas setelah hak akses database diperketat, TLS dan parser diterapkan, retensi ditetapkan, serta kondisi gagal lain diuji dan dipantau.

## 10. Referensi

1. Ferry Astika Saputra, “Bab 6 — Centralized Logging dengan Fluent Bit dan PostgreSQL,” repository DevSecOps PENS, diakses 31 Oktober 2026.
2. Fluent Bit Documentation: Forward input, PostgreSQL output, Buffering and Storage.
3. Docker Documentation: Fluentd logging driver.
4. PostgreSQL 16 Documentation: JSON Types dan GIN Indexes.
