# LAPORAN PRAKTIKUM BAB 7
## Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana

**Nama**: ........................................................  
**NIM**: ..........................................................  
**Kelas**: ........................................................  
**Tanggal pelaksanaan**: [ISI]  

> **Petunjuk pengisian.** Bagian bertanda `[ISI: ...]` harus diganti dengan hasil eksekusi nyata beserta screenshot. Sesuai prinsip Bab 1, hasil tidak boleh digantikan oleh output contoh. Hapus blok petunjuk ini sebelum dikumpulkan. Laporan Bab 7 dikumpulkan dalam PDF maksimum 5 halaman.

## 1. Tujuan Praktikum

Praktikum Bab 7 bertujuan membangun stack monitoring berbasis Prometheus, Node Exporter, cAdvisor, dan Grafana, lalu membuktikan bahwa target dapat discrape, query PromQL menghasilkan nilai yang benar, dashboard menampilkan CPU, memori, dan container usage, serta alert berubah state pada kondisi yang dirancang.

Praktikum ini juga melatih pembacaan metric secara kritis: `up = 1` hanya membuktikan scrape berhasil, bukan bahwa aplikasi sehat, dan counter harus dibaca dengan `rate()` bukan nilai mentah.

## 2. Dasar Teori Singkat

Monitoring menjawab "apa yang sedang terjadi" melalui time series, sedangkan logging menjawab "mengapa terjadi" melalui event. Keduanya saling melengkapi, dan pada praktikum ini dihubungkan melalui datasource PostgreSQL dari Bab 6.

Prometheus memakai model *pull*: server men-*scrape* endpoint `/metrics` secara berkala dan menyimpan sample berlabel. Node Exporter mengekspos metric host, dan cAdvisor mengekspos metric container. Grafana tidak menyimpan metric utama, tetapi meng-*query* datasource untuk visualisasi.

Counter (misalnya `node_cpu_seconds_total`) hanya bertambah sehingga dianalisis dengan `rate()`. Gauge (misalnya memori) dapat naik dan turun. Label dengan cardinality tinggi, seperti user ID atau request ID, tidak layak menjadi label metric karena membebani memori dan storage.

Alert yang baik bersifat *actionable*. Kondisi `for` menahan spike singkat, dan keberhasilan alert dibuktikan oleh perubahan state (pending → firing → resolved), bukan sekadar keberadaan rule. Perlu diingat bahwa pada Docker Desktop/WSL 2, Node Exporter dan cAdvisor mengamati VM Linux tempat Docker berjalan, bukan seluruh resource native Windows.

## 3. Alat dan Lingkungan

| Komponen | Hasil identifikasi |
|---|---|
| Operating system | `[ISI: Ubuntu/WSL 2, versi]` |
| Direktori kerja | `~/docker-lab/bab-7` |
| Docker Engine / Compose | `[ISI: keluaran docker version dan docker compose version]` |
| Prometheus | `prom/prometheus:v3.14.0` (sesuai `compose.yaml`) |
| Grafana | `grafana/grafana:13.1.4` |
| Node Exporter | `prom/node-exporter:v1.12.1` |
| cAdvisor | `ghcr.io/google/cadvisor:v0.60.5` (`privileged: true`) |
| Load generator | `alpine:3.20`, `cpus: 0.50`, `mem_limit: 64m` (profile `load`) |
| Network | `bab7-monitoring-net` (bridge) |
| Port ke host | `127.0.0.1:9090` (Prometheus), `127.0.0.1:3000` (Grafana); exporter tidak dipublikasikan |
| Scrape interval | 15 detik, timeout 10 detik, retensi TSDB 7 hari |

Catatan: kredensial Grafana pada `.env` bersifat sintetis dan `.env` dibatasi `chmod 600`. Verifikasi tag image dengan `docker compose images` dan catat hasilnya bila berbeda.

## 4. Langkah Praktikum

### 4.1 Membuat Struktur Direktori

```bash
mkdir -p ~/docker-lab/bab-7/{prometheus/rules,prometheus/tests,grafana/provisioning/datasources,grafana/provisioning/dashboards,grafana/dashboards,scripts,reports}
cd ~/docker-lab/bab-7
cp .env.example .env && chmod 600 .env
```

### 4.2 Validasi Konfigurasi Sebelum Menjalankan

```bash
chmod +x scripts/verify-stack.sh scripts/connect-bab6.sh
bash -n scripts/verify-stack.sh && bash -n scripts/connect-bab6.sh
docker compose config --quiet
python3 -m json.tool grafana/dashboards/bab-7-overview.json >/dev/null

docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus \
  check config /etc/prometheus/prometheus.yml
docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus \
  test rules /etc/prometheus/tests/rules.test.yml
```

### 4.3 Menjalankan Stack dan Verifikasi Dasar

```bash
docker compose pull
docker compose up -d
docker compose ps
./scripts/verify-stack.sh
```

### 4.4 Query PromQL Dasar

Dijalankan melalui Prometheus Graph atau Grafana Explore:

```promql
up
instance:node_cpu_utilisation:ratio_rate5m * 100
instance:node_memory_utilisation:ratio * 100
topk(5, container:cpu_usage_cores:rate1m)
topk(5, container:memory_working_set_bytes:sum)
```

### 4.5 Uji Beban Container

```bash
docker compose --profile load up -d load-generator
# amati minimal 2 menit:
#   container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
#   ALERTS{alertname="ContainerHighCPU"}
docker compose --profile load stop load-generator
docker compose --profile load rm -f load-generator
```

### 4.6 Negative Test Target Down dan Recovery

```bash
docker compose stop node-exporter
# setelah ≥ 75 detik: up{job="node-exporter"} dan ALERTS{alertname="TargetDown",alertstate="firing"}
docker compose start node-exporter
```

### 4.7 Integrasi Log Bab 6 (Opsional)

```bash
./scripts/connect-bab6.sh
```

Query pada Grafana Explore (datasource **PostgreSQL Logs Bab 6**):

```sql
SELECT time AS "time", tag,
       replace(data ->> 'container_name', '/', '') AS container_name,
       data ->> 'source' AS source, data ->> 'log' AS log_message
FROM logs.fluentbit
WHERE $__timeFilter(time)
ORDER BY time DESC LIMIT 200;
```

### 4.8 Cleanup

```bash
docker compose --profile load down --remove-orphans             # data dipertahankan
docker compose --profile load down --volumes --remove-orphans   # destruktif; ekspor evidence dahulu
```

## 5. Hasil Pengujian

### 5.1 Hasil Perintah Utama

| No. | Pemeriksaan | Hasil aktual | Status |
|---:|---|---|---|
| 1 | `docker compose config --quiet` | `[ISI: exit code]` | `[PASS/FAIL]` |
| 2 | `promtool test rules` | `[ISI: SUCCESS / pesan galat]` | `[PASS/FAIL]` |
| 3 | Prometheus `/-/ready` | `[ISI: HTTP code]` | `[PASS/FAIL]` |
| 4 | Grafana `/api/health` | `[ISI: HTTP code, database ok?]` | `[PASS/FAIL]` |
| 5 | Target scrape (`prometheus`, `node-exporter`, `cadvisor`) | `[ISI: jumlah UP/DOWN]` | `[PASS/FAIL]` |
| 6 | Query CPU dan memori host | `[ISI: nilai dan label instance]` | `[PASS/FAIL]` |
| 7 | Query container (cAdvisor) | `[ISI: nama container dan nilai]` | `[PASS/FAIL]` |
| 8 | Dashboard terprovisi (5 panel) | `[ISI: panel berisi data/No data, unit]` | `[PASS/FAIL]` |
| 9 | Load test | `[ISI: CPU load-generator sebelum → sesudah, mendekati 0,5 core?]` | `[PASS/FAIL]` |
| 10 | Negative test `TargetDown` | `[ISI: pending → firing, waktu]` | `[PASS/FAIL]` |
| 11 | Recovery `up{job="node-exporter"}` | `[ISI: kembali 1, waktu]` | `[PASS/FAIL]` |
| 12 | Integrasi Bab 6 (role read-only) | `[ISI: log tampil / galat]` | `[PASS/FAIL/Tidak dijalankan]` |

### 5.2 Bukti Output

Sertakan (screenshot atau cuplikan teks) bukti minimum berikut:

1. `docker compose ps` yang menunjukkan service berjalan.
2. Halaman Prometheus **Status → Targets** atau keluaran `./scripts/verify-stack.sh`.
3. Dashboard **Bab 7 — Resource Monitoring** dengan rentang waktu terlihat.
4. Grafik beban `load-generator` dan status alert `ContainerHighCPU`.
5. Alert `TargetDown` saat firing, dan `up` setelah recovery.

```text
[ISI: tempel keluaran docker compose ps]
[ISI: tempel keluaran ./scripts/verify-stack.sh]
[ISI: tempel hasil query, lengkap dengan ekspresi PromQL dan waktu observasi]
```

Untuk setiap query, catat ekspresi PromQL, waktu observasi, label target, dan event pemicu agar evidence dapat ditelusuri.

## 6. Threat Statement

**Aset yang dilindungi** adalah metric dan dashboard (yang dapat mengungkap hostname, mount point, versi, nama service, dan pola beban), kredensial Grafana dan datasource PostgreSQL, volume `prom-data` dan `grafana-data`, serta host Docker. **Aktor ancaman** dapat berupa pengguna lokal atau container lain pada jaringan lab, pihak yang memperoleh `.env`, atau proses berbahaya yang memanfaatkan privilege cAdvisor. **Jalur serangan** meliputi akses ke endpoint exporter atau Prometheus tanpa autentikasi, login Grafana dengan kredensial lemah/default, penyalahgunaan datasource PostgreSQL, serta pemanfaatan container `privileged` untuk membaca metadata host. **Dampak** yang mungkin terjadi adalah kebocoran informasi infrastruktur, pengintaian untuk serangan lanjutan, dan keputusan operasional keliru akibat data monitoring yang salah atau tidak lengkap.

Risiko terbesar pada konfigurasi ini adalah: (1) cAdvisor berjalan dengan `privileged: true` dan memount `/`, `/sys`, serta `/var/lib/docker`; (2) Node Exporter memount root filesystem host (read-only); (3) kredensial Grafana dan database bersifat lemah dan koneksi PostgreSQL memakai `sslmode: disable`; serta (4) Prometheus tidak memiliki autentikasi dan hanya dilindungi oleh pengikatan ke `127.0.0.1`. Mitigasi yang sudah ada: exporter tidak dipublikasikan ke host, akun anonim Grafana dinonaktifkan, `no-new-privileges` dipakai, dashboard terprovisi tidak dapat diedit dari UI, dan Grafana memakai role PostgreSQL read-only.

## 7. Analisis

**Verifikasi per lapisan.** Pengujian monitoring mencakup empat lapisan: (a) target dapat discrape, (b) query menghasilkan nilai benar, (c) dashboard menyajikan unit dan rentang tepat, dan (d) alert berubah state sesuai rancangan. `[ISI: ringkas lapisan mana yang lulus dan buktinya dari tabel 5.1.]`

**Masalah yang muncul dan diagnosisnya.** `[ISI: satu masalah nyata yang Anda temui, gejala, langkah diagnosis (status container → log → network → volume → konfigurasi), dan perbaikan.]` Contoh kandidat yang umum pada WSL 2, gunakan hanya bila benar-benar terjadi: galat mount propagation `rslave` pada Node Exporter (diperiksa melalui `docker compose logs node-exporter`, diatasi dengan mengubah mount menjadi `/:/host:ro` dan mendokumentasikan dampaknya), atau cAdvisor tidak membaca runtime container.

**Membaca hasil dengan benar.**
- `up = 1` hanya membuktikan scrape berhasil, bukan fungsi layanan.
- Pada load test, beban 0,5 core tampak kecil pada persentase CPU host jika host memiliki banyak core. Bandingkan core usage container dengan jumlah core host, jangan menyamakan keduanya.
- Query yang sukses namun hasilnya kosong berbeda dari nilai nol. Series yang hilang harus ditangani secara eksplisit.
- Interval scrape 15 detik dapat melewatkan spike lebih singkat, dan agregasi dapat menyembunyikan outlier. `[ISI: nyatakan resolusi dan periode observasi Anda.]`
- Jika dijalankan di WSL 2, nyatakan bahwa metric host mewakili VM Linux, bukan seluruh Windows.

**Jawaban evaluasi.**
1. *Mengapa model scrape (pull)?* Prometheus mengontrol target dan frekuensi, mudah mendeteksi target mati (`up`), dan target tidak perlu mengetahui alamat server. Model push tetap berguna untuk job berumur pendek.
2. *Dampak `scrape_interval` terlalu kecil.* Jumlah sampel, trafik jaringan, beban CPU, dan penggunaan storage meningkat, sedangkan resolusi spike membaik.
3. *Mengapa `rate()` untuk counter.* Counter hanya naik dan di-*reset* saat proses restart. `rate()` mengubahnya menjadi laju per detik, sehingga merepresentasikan throughput sebenarnya.
4. *Indikator awal memory pressure.* Working set mendekati limit cgroup, kenaikan OOM event, restart container, dan peningkatan swap atau page fault.
5. *Menghubungkan alert dengan pencarian log.* Gunakan label (container, instance) dan rentang waktu alert untuk memfilter log pada datasource PostgreSQL Bab 6 dengan `$__timeFilter(time)`. Korelasi waktu belum cukup untuk menyatakan sebab-akibat.

**Rekomendasi bila dibawa ke lingkungan production-like.**
- Kurangi privilege cAdvisor berdasarkan pengujian, atau gunakan integrasi monitoring sesuai platform.
- Terapkan autentikasi/TLS atau reverse proxy pada Prometheus dan Grafana, serta gunakan secret manager dan rotasi kredensial.
- Aktifkan TLS pada datasource PostgreSQL.
- Tetapkan threshold alert berdasarkan baseline dan SLO, bukan angka eksperimen.
- Tambahkan Alertmanager dengan routing, owner, dan runbook.
- Pin image dengan digest dan simpan konfigurasi sebagai code yang direview.

## 8. Tindak Lanjut

1. `[ISI: perbaikan untuk gagal/FAIL pada tabel 5.1, bila ada.]`
2. Menjalankan ulang `promtool test rules` setelah mengubah rule atau threshold.
3. Menambahkan alert filesystem tersisa di bawah 10 persen beserta unit test.
4. Menambahkan panel network receive/transmit dengan `rate(node_network_receive_bytes_total[5m])` dan `rate(node_network_transmit_bytes_total[5m])`.
5. Mengukur cardinality label cAdvisor dan menentukan label yang dipertahankan.
6. Menghubungkan metric Fluent Bit (`dropped_records`, `retries`) dari Bab 6 ke Prometheus.
7. Mengekspor dashboard dan evidence sebelum menjalankan cleanup `--volumes`.

## 9. Kesimpulan

`[ISI setelah eksekusi.]` Contoh kerangka: "Praktikum Bab 7 berhasil menjalankan stack Prometheus, Node Exporter, cAdvisor, dan Grafana dengan [jumlah] target berstatus UP. Dashboard menampilkan metric CPU, memori, dan container, load test menaikkan CPU container hingga [nilai], dan alert `TargetDown` berpindah dari pending ke firing lalu pulih setelah Node Exporter dinyalakan kembali. Hasil ini dibatasi oleh interval scrape 15 detik, [platform uji], dan konfigurasi privileged pada cAdvisor yang hanya layak untuk lab terisolasi."

## 10. Referensi

1. Ferry Astika Saputra, “Bab 7 — Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana,” repository DevSecOps PENS.
2. Prometheus Documentation: Configuration, Query functions, Recording rules, Alerting rules.
3. Grafana Documentation: Provisioning dan Data sources.
4. Prometheus Node Exporter dan Google cAdvisor releases (GitHub).
