# LAPORAN WORKSHOP DEVOPS

**Bab 7: Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana**

![Logo PENS](assets/logo-pens.png)

* **Disusun oleh:** Aura Sasi Kirana Dharma Acintya (NRP. 3126640022)
* **Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
* **Program Studi:** Sarjana Terapan Teknik Informatika
* **Departemen:** Teknik Informatika dan Komputer
* **Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 1. PENDAHULUAN

### 1.1. Penjelasan Singkat
Dalam arsitektur aplikasi berbasis kontainer yang dinamis, pengelolaan log saja belum cukup untuk menjamin stabilitas layanan karena log hanya menjelaskan penyebab suatu peristiwa (*why*), sedangkan kondisi kesehatan dan pemakaian sumber daya secara *real-time* perlu diamati melalui pengukuran metrik (*what*). Tanpa pemantauan metrik yang terstruktur, lonjakan konsumsi CPU, tekanan memori (*memory pressure*), maupun kegagalan layanan sulit dideteksi sejak dini sebelum berdampak pada ketersediaan sistem. 

Untuk melengkapi kebutuhan observabilitas tersebut, praktikum Bab 7 ini mengimplementasikan sistem *resource monitoring* terpusat menggunakan Prometheus, Node Exporter, cAdvisor, dan Grafana. Prometheus bertugas mengumpulkan data *time-series* melalui model *pull* (*scrape*) dari Node Exporter untuk metrik tingkat *host* serta cAdvisor untuk metrik tingkat kontainer, yang kemudian diolah menggunakan PromQL dan divisualisasikan pada Grafana beserta aturan peringatan (*alerting*) serta integrasi data log PostgreSQL dari bab sebelumnya.

### 1.2. Tujuan Pembelajaran
* Membedakan monitoring *metrics* dan *logging events*.
* Menjalankan Prometheus sebagai *scraper* dan *time-series database*.
* Mengumpulkan metrik *host* dengan Node Exporter dan metrik *container* dengan cAdvisor.
* Membuat dashboard Grafana untuk CPU, *memory*, *disk*, *network*, dan *container usage*.
* Mengintegrasikan data log PostgreSQL dari bab sebelumnya ke Grafana.

### 1.3. Arsitektur
```mermaid
flowchart TD
    L["Load generator"] -->|"resource pressure"| C["cAdvisor"]
    N["Node Exporter"] -->|"host metrics"| P["Prometheus"]
    C -->|"container metrics"| P
    P -->|"PromQL"| G["Grafana"]
    D["PostgreSQL Bab 6"] -.->|"log query opsional"| G
```

---

## 2. PRAKTIKUM

### 2.1. Struktur Folder
![Struktur Direktori Bab 7](assets/2.1-struktur-folder.png)

```text
bab-7/
├── .env.example
├── .env
├── .gitignore
├── compose.yaml
├── prometheus/
│   ├── prometheus.yml
│   ├── rules/
│   │   ├── recording-rules.yml
│   │   └── alert-rules.yml
│   └── tests/
│       └── rules.test.yml
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/datasources.yml
│   │   └── dashboards/provider.yml
│   └── dashboards/
│       └── bab-7-overview.json
├── scripts/
│   ├── verify-stack.sh
│   └── connect-bab6.sh
└── reports/
```

---

### 2.2. Menyiapkan Direktori Bab 7
Tahap ini membangun kerangka folder kerja secara serentak dan memindahkan sesi terminal ke dalam direktori proyek:

![Menyiapkan Direktori Bab 7](assets/2.2-menyiapkan-direktori.png)

```bash
mkdir -p ~/docker-lab/bab-7/{prometheus/rules,prometheus/tests,grafana/provisioning/datasources,grafana/provisioning/dashboards,grafana/dashboards,scripts,reports}
cd ~/docker-lab/bab-7
```

* `mkdir -p ~/docker-lab/bab-7/{...}` $\Rightarrow$ membuat direktori induk `bab-7` beserta seluruh sub-direktori bertingkat dalam satu perintah menggunakan fitur *brace expansion* Bash, sekaligus mencegah galat jika folder sudah ada (`-p`).
* `cd ~/docker-lab/bab-7` $\Rightarrow$ memindahkan direktori kerja terminal aktif ke dalam folder `bab-7` agar seluruh perintah berikutnya berjalan pada jalur relatif yang tepat.

---

### 2.3. Script 1 — File `.env.example`
Berkas ini berfungsi sebagai templat terpusat untuk menyimpan kredensial dan parameter konfigurasi laboratorium tanpa menuliskannya secara langsung (*hardcoded*) di dalam `compose.yaml`:

![Konfigurasi .env.example](assets/2.3-env-example.png)

```dotenv
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=grafanaadmin123
GRAFANA_DB_USER=grafana_reader
GRAFANA_DB_PASSWORD=grafanareaderpass123
POSTGRES_DB=labdb
```

```bash
cp .env.example .env
chmod 600 .env
```

* `GRAFANA_ADMIN_USER` & `GRAFANA_ADMIN_PASSWORD` $\Rightarrow$ menentukan akun administrator utama untuk masuk ke antarmuka web Grafana.
* `GRAFANA_DB_USER` & `GRAFANA_DB_PASSWORD` $\Rightarrow$ mendefinisikan kredensial akun khusus dengan hak akses baca (*read-only*) yang digunakan Grafana saat terhubung ke PostgreSQL Bab 6.
* `POSTGRES_DB=labdb` $\Rightarrow$ menentukan nama basis data target pada PostgreSQL yang menyimpan tabel log.
* `cp .env.example .env` & `chmod 600 .env` $\Rightarrow$ menyalin templat menjadi berkas konfigurasi aktif `.env` dan membatasi izin aksesnya agar hanya dapat dibaca dan diubah oleh pemilik berkas demi keamanan kredensial lokal.

---

### 2.4. Script 2 — File `.gitignore`
Berkas ini mencegah kebocoran kredensial maupun penumpukan berkas artefak lokal ke dalam repositori Git:

![Konfigurasi .gitignore](assets/2.4-gitignore.png)

```gitignore
.env
reports/*
!reports/.gitkeep
*.log
```

* `.env` $\Rightarrow$ mengecualikan berkas variabel lingkungan aktif yang berisi kata sandi dari pelacakan Git.
* `reports/*` dan `!reports/.gitkeep` $\Rightarrow$ mengabaikan seluruh berkas hasil laporan/bukti lokal di dalam folder `reports/`, namun tetap mempertahankan struktur direktori kosongnya di repositori melalui `.gitkeep`.
* `*.log` $\Rightarrow$ mencegah berkas log eksekusi sementara ikut terunggah saat melakukan *commit*.

---

### 2.5. Script 3 — File `compose.yaml`
Berkas ini mendefinisikan arsitektur multi-kontainer untuk stack monitoring di atas jaringan bridge internal terisolasi (`bab7-monitoring-net`) dengan versi image yang dipin secara spesifik:

![Konfigurasi compose.yaml](assets/2.5-compose-yaml.png)

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.14.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=7d
      - --web.console.libraries=/usr/share/prometheus/console_libraries
      - --web.console.templates=/usr/share/prometheus/consoles
    ports:
      - "127.0.0.1:9090:9090"
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prom-data:/prometheus
    networks:
      - monitoring-net
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  grafana:
    image: grafana/grafana:13.1.4
    environment:
      GF_SECURITY_ADMIN_USER: ${GRAFANA_ADMIN_USER}
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD}
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_AUTH_ANONYMOUS_ENABLED: "false"
      GRAFANA_DB_USER: ${GRAFANA_DB_USER}
      GRAFANA_DB_PASSWORD: ${GRAFANA_DB_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
    networks:
      - monitoring-net
    depends_on:
      - prometheus
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:v1.12.1
    command:
      - --path.rootfs=/host
      - --collector.filesystem.mount-points-exclude=^/(dev|proc|sys|var/lib/docker/.+|var/lib/containers/storage/.+)($|/)
    pid: host
    volumes:
      - /:/host:ro,rslave
    networks:
      - monitoring-net
    read_only: true
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  cadvisor:
    image: ghcr.io/google/cadvisor:v0.60.5
    privileged: true
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker:/var/lib/docker:ro
    networks:
      - monitoring-net
    restart: unless-stopped

  load-generator:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - while :; do :; done
    cpus: 0.50
    mem_limit: 64m
    profiles:
      - load
    networks:
      - monitoring-net
    read_only: true
    security_opt:
      - no-new-privileges:true

volumes:
  prom-data:
  grafana-data:

networks:
  monitoring-net:
    name: bab7-monitoring-net
    driver: bridge
```

* `prometheus` (`prom/prometheus:v3.14.0`): Bertugas melakukan *scrape* metrik setiap 15 detik, menyimpan data *time-series* pada volume `prom-data` dengan masa retensi 7 hari (`--storage.tsdb.retention.time=7d`), dan mengekspos antarmuka web hanya ke antarmuka lokal `127.0.0.1:9090`.
* `grafana` (`grafana/grafana:13.1.4`): Menyajikan visualisasi dashboard pada `127.0.0.1:3000`, menonaktifkan pendaftaran pengguna mandiri dan akses anonim, serta memuat konfigurasi *datasource* dan *dashboard* secara otomatis melalui *bind mount* bersifat *read-only*.
* `node-exporter` (`prom/node-exporter:v1.12.1`): Mengekspos metrik perangkat keras dan sistem operasi host (CPU, RAM, disk, jaringan) dengan berbagi PID namespace host (`pid: host`) dan membaca sistem berkas root secara *read-only* (`/:/host:ro,rslave`), sambil mengecualikan titik mount virtual kontainer.
* `cadvisor` (`ghcr.io/google/cadvisor:v0.60.5`): Mengumpulkan metrik pemakaian resource per kontainer Docker dengan membaca direktori sistem host (`/`, `/var/run`, `/sys`, `/var/lib/docker`) dan menjalankan mode `privileged: true` (khusus isolasi lab) untuk mengakses metadata runtime kontainer.
* `load-generator` (`alpine:3.20`): Layanan opsional di bawah profil `load` yang menjalankan *infinite loop* (`while :; do :; done`) dengan batasan kapasitas `0.50` CPU dan `64m` memori untuk menyimulasikan tekanan beban terukur pada kontainer.

---

### 2.6. Script 4 — File `prometheus/prometheus.yml`
Berkas ini mengatur perilaku inti mesin Prometheus dalam mengumpulkan dan mengevaluasi data *time-series*:

![Konfigurasi prometheus.yml](assets/2.6-prometheus-yml.png)

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s
  external_labels:
    environment: lab
    chapter: "7"

rule_files:
  - /etc/prometheus/rules/recording-rules.yml
  - /etc/prometheus/rules/alert-rules.yml

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - prometheus:9090

  - job_name: node-exporter
    static_configs:
      - targets:
          - node-exporter:9100

  - job_name: cadvisor
    static_configs:
      - targets:
          - cadvisor:8080
```

* `global`: Menetapkan jeda pengambilan data (`scrape_interval: 15s`), batas waktu tunggu (`scrape_timeout: 10s` yang wajib lebih singkat dari interval scrape), interval evaluasi aturan (`evaluation_interval: 15s`), serta label global (`environment: lab`, `chapter: "7"`).
* `rule_files`: Memuat berkas `recording-rules.yml` dan `alert-rules.yml` agar dievaluasi secara berkala oleh Prometheus.
* `scrape_configs`: Mendaftarkan tiga target utama melalui resolusi DNS internal Docker Compose tanpa perlu mengekspos port exporter ke host, yaitu `prometheus:9090`, `node-exporter:9100`, dan `cadvisor:8080`.

---

### 2.7. Script 5 — File `prometheus/rules/recording-rules.yml`
Berkas ini berisi aturan pra-komputasi (*recording rules*) yang menghitung ekspresi PromQL kompleks setiap 15 detik dan menyimpannya sebagai *time-series* baru agar pemuatan dashboard lebih ringan dan konsisten:

![Konfigurasi recording-rules.yml](assets/2.7-recording-rules.png)

```yaml
groups:
  - name: bab7-resource-recording
    interval: 15s
    rules:
      - record: instance:node_cpu_utilisation:ratio_rate5m
        expr: |
          1 - avg by (instance) (
            rate(node_cpu_seconds_total{mode="idle"}[5m])
          )

      - record: instance:node_memory_utilisation:ratio
        expr: |
          1 - (
            node_memory_MemAvailable_bytes
            /
            node_memory_MemTotal_bytes
          )

      - record: instance:node_filesystem_avail:ratio
        expr: |
          node_filesystem_avail_bytes{
            fstype!~"tmpfs|overlay|squashfs|nsfs"
          }
          /
          node_filesystem_size_bytes{
            fstype!~"tmpfs|overlay|squashfs|nsfs"
          }

      - record: container:cpu_usage_cores:rate1m
        expr: |
          sum by (name) (
            rate(container_cpu_usage_seconds_total{name!=""}[1m])
          )

      - record: container:memory_working_set_bytes:sum
        expr: |
          sum by (name) (
            container_memory_working_set_bytes{name!=""}
          )
```

* `instance:node_cpu_utilisation:ratio_rate5m` $\Rightarrow$ menghitung rasio utilisasi CPU host dari selisih waktu *idle* rata-rata selama 5 menit (`1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))`).
* `instance:node_memory_utilisation:ratio` $\Rightarrow$ menghitung proporsi memori RAM host yang terpakai berdasarkan rasio `MemAvailable` terhadap `MemTotal`.
* `instance:node_filesystem_avail:ratio` $\Rightarrow$ menghitung rasio sisa kapasitas penyimpanan disk host dengan mengecualikan sistem berkas virtual (`tmpfs`, `overlay`, `squashfs`, `nsfs`).
* `container:cpu_usage_cores:rate1m` $\Rightarrow$ menghitung laju pemakaian CPU per kontainer dalam satuan *core* selama jendela 1 menit.
* `container:memory_working_set_bytes:sum` $\Rightarrow$ menjumlahkan penggunaan memori aktif (*working set*) per kontainer yang tidak dapat langsung dibebaskan oleh kernel.

---

### 2.8. Script 6 — File `prometheus/rules/alert-rules.yml`
Berkas ini mendefinisikan aturan deteksi anomali (*alerting rules*) lengkap dengan durasi penahanan (`for`) agar peringatan tidak mudah terpicu oleh lonjakan sesaat (*spike*):

![Konfigurasi alert-rules.yml](assets/2.8-alert-rules.png)

```yaml
groups:
  - name: bab7-resource-alerts
    interval: 15s
    rules:
      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels:
          severity: warning
          category: availability
        annotations:
          summary: "Target {{ $labels.instance }} tidak dapat discrape"
          description: "Job {{ $labels.job }} gagal discrape selama sedikitnya satu menit."

      - alert: HostHighCPU
        expr: instance:node_cpu_utilisation:ratio_rate5m > 0.90
        for: 5m
        labels:
          severity: warning
          category: saturation
        annotations:
          summary: "Utilisasi CPU host melampaui 90 persen"
          description: "Nilai saat ini adalah {{ $value | humanizePercentage }}."

      - alert: HostLowAvailableMemory
        expr: instance:node_memory_utilisation:ratio > 0.90
        for: 5m
        labels:
          severity: warning
          category: saturation
        annotations:
          summary: "Memori host yang digunakan melampaui 90 persen"
          description: "Nilai saat ini adalah {{ $value | humanizePercentage }}."

      - alert: ContainerHighCPU
        expr: container:cpu_usage_cores:rate1m > 0.30
        for: 1m
        labels:
          severity: info
          category: saturation
        annotations:
          summary: "Container {{ $labels.name }} memakai CPU tinggi"
          description: "Rata-rata satu menit adalah {{ $value }} core CPU."

      - alert: PrometheusRuleEvaluationFailure
        expr: increase(prometheus_rule_evaluation_failures_total[5m]) > 0
        for: 1m
        labels:
          severity: warning
          category: monitoring
        annotations:
          summary: "Evaluasi rule Prometheus mengalami kegagalan"
          description: "Periksa status rule, ekspresi PromQL, dan log Prometheus."
```

* `TargetDown` (`warning`): Aktif jika target gagal di-scrape (`up == 0`) secara terus-menerus selama minimal `1m`.
* `HostHighCPU` (`warning`): Aktif jika utilisasi CPU host melampaui `90%` (`> 0.90`) selama `5m`.
* `HostLowAvailableMemory` (`warning`): Aktif jika pemakaian memori host melebihi `90%` (`> 0.90`) selama `5m`.
* `ContainerHighCPU` (`info`): Aktif jika pemakaian CPU suatu kontainer melebihi `0.30` core selama `1m`.
* `PrometheusRuleEvaluationFailure` (`warning`): Mendeteksi kegagalan internal saat Prometheus mengeksekusi evaluasi aturan dalam rentang `5m` selama `1m`.

---

### 2.9. Script 7 — File `prometheus/tests/rules.test.yml`
Berkas ini menyediakan skenario pengujian unit (*unit test*) yang dijalankan melalui `promtool` untuk memverifikasi logika aturan peringatan secara deterministik tanpa menunggu gangguan nyata pada server:

![Konfigurasi rules.test.yml](assets/2.9-rules-test.png)

```yaml
rule_files:
  - /etc/prometheus/rules/alert-rules.yml

evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      - series: 'up{job="node-exporter",instance="node-exporter:9100"}'
        values: '1 0 0 0'

    alert_rule_test:
      - eval_time: 2m
        alertname: TargetDown
        exp_alerts:
          - exp_labels:
              job: node-exporter
              instance: node-exporter:9100
              severity: warning
              category: availability
            exp_annotations:
              summary: "Target node-exporter:9100 tidak dapat discrape"
              description: "Job node-exporter gagal discrape selama sedikitnya satu menit."
```

* `input_series`: Menyimulasikan deret waktu metrik `up` pada `node-exporter:9100` dengan nilai `'1 0 0 0'` per interval 1 menit (menggambarkan target sehat lalu mati selama 3 menit).
* `alert_rule_test`: Memverifikasi bahwa pada menit ke-2 (`eval_time: 2m`), aturan `TargetDown` benar-benar berubah status menjadi aktif (*firing*) dengan label (`severity: warning`, `category: availability`) dan anotasi pesan yang sesuai.

---

### 2.10. Script 8 — File `grafana/provisioning/datasources/datasources.yml`
Berkas ini menerapkan konsep *provisioning* otomatis sehingga sumber data terpasang sejak kontainer Grafana pertama kali menyala tanpa konfigurasi manual melalui UI:

![Konfigurasi datasources.yml](assets/2.10-datasources.png)

```yaml
apiVersion: 1

deleteDatasources:
  - name: Prometheus Bab 7
    orgId: 1
  - name: PostgreSQL Logs Bab 6
    orgId: 1

datasources:
  - name: Prometheus Bab 7
    uid: prometheus-bab7
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
    jsonData:
      httpMethod: POST
      timeInterval: 15s

  - name: PostgreSQL Logs Bab 6
    uid: postgres-logs-bab6
    type: postgres
    access: proxy
    url: postgres-db:5432
    user: ${GRAFANA_DB_USER}
    editable: false
    secureJsonData:
      password: ${GRAFANA_DB_PASSWORD}
    jsonData:
      database: ${POSTGRES_DB}
      sslmode: disable
      postgresVersion: 1600
      timescaledb: false
```

* `Prometheus Bab 7` (`uid: prometheus-bab7`): Ditetapkan sebagai sumber data utama (`isDefault: true`) melalui akses proxy internal ke `http://prometheus:9090` dengan interval waktu `15s`.
* `PostgreSQL Logs Bab 6` (`uid: postgres-logs-bab6`): Menyiapkan koneksi ke kontainer `postgres-db:5432` menggunakan kredensial `GRAFANA_DB_USER` dan `GRAFANA_DB_PASSWORD` dari `.env` untuk membaca data log Bab 6.
* `editable: false`: Mengunci konfigurasi kedua sumber data pada antarmuka web agar perubahan hanya dilakukan secara terkontrol melalui berkas YAML.

---

### 2.11. Script 9 — File `grafana/provisioning/dashboards/provider.yml`
Berkas ini mengatur mekanisme pemuatan otomatis berkas JSON dashboard ke dalam Grafana:

![Konfigurasi provider.yml](assets/2.11-provider.png)

```yaml
apiVersion: 1

providers:
  - name: DevSecOps Lab
    orgId: 1
    folder: DevSecOps Lab
    type: file
    disableDeletion: false
    allowUiUpdates: false
    updateIntervalSeconds: 30
    options:
      path: /var/lib/grafana/dashboards
      foldersFromFilesStructure: false
```

* `folder: DevSecOps Lab`: Mengelompokkan seluruh dashboard praktikum ke dalam satu folder khusus di antarmuka Grafana.
* `path: /var/lib/grafana/dashboards` & `updateIntervalSeconds: 30`: Memindai direktori dashboard yang terpasang secara *read-only* setiap 30 detik untuk memuat definisi panel.
* `allowUiUpdates: false`: Mencegah modifikasi dashboard langsung dari browser agar definisi visualisasi tetap konsisten dan dapat dilacak melalui *version control*.

---

### 2.12. Script 10 — File `grafana/dashboards/bab-7-overview.json`
Berkas ini mendefinisikan struktur tampilan, tata letak grid, satuan unit, dan kueri PromQL untuk dashboard **Bab 7 — Resource Monitoring** (dengan penyegaran otomatis setiap `15s` dalam rentang `now-30m`):

![Konfigurasi bab-7-overview.json](assets/2.12-dashboard-json.png)

* **Panel 1 — Jumlah Target Up (`stat`):** Menampilkan total target aktif (`sum(up)`) dengan indikator warna merah jika di bawah 3 dan hijau jika seluruh 3 target aktif.
* **Panel 2 — Utilisasi CPU Host (`timeseries`):** Menampilkan grafik persentase penggunaan CPU host menggunakan recording rule `instance:node_cpu_utilisation:ratio_rate5m * 100`.
* **Panel 3 — Utilisasi Memori Host (`timeseries`):** Menampilkan grafik persentase pemakaian RAM host dari `instance:node_memory_utilisation:ratio * 100`.
* **Panel 4 — Top 5 CPU Container (`timeseries`):** Menampilkan 5 kontainer dengan konsumsi core CPU tertinggi (`topk(5, container:cpu_usage_cores:rate1m)`).
* **Panel 5 — Top 5 Memori Container (`timeseries`):** Menampilkan 5 kontainer dengan penggunaan memori *working set* terbesar (`topk(5, container:memory_working_set_bytes:sum)`).

---

### 2.13. Script 11 — File `scripts/verify-stack.sh`
Skrip otomatisasi ini melakukan pemeriksaan kesehatan (*smoke test*) menyeluruh setelah stack dijalankan untuk memastikan seluruh komponen monitoring berfungsi normal:

![Script verify-stack.sh](assets/2.13-verify-stack.png)

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

wait_http() {
    local name="$1"
    local url="$2"

    for attempt in {1..30}; do
        if curl -fsS "$url" >/dev/null; then
            echo "[PASS] $name siap: $url"
            return 0
        fi
        sleep 2
    done

    echo "[FAIL] $name tidak siap: $url" >&2
    return 1
}

wait_http "Prometheus" "http://127.0.0.1:9090/-/ready"
wait_http "Grafana" "http://127.0.0.1:3000/api/health"

targets="$(curl -fsS http://127.0.0.1:9090/api/v1/targets)"
up_count="$(grep -o '"health":"up"' <<<"$targets" | wc -l | tr -d ' ' || true)"
down_count="$(grep -o '"health":"down"' <<<"$targets" | wc -l | tr -d ' ' || true)"

if (( up_count >= 3 && down_count == 0 )); then
    echo "[PASS] Sedikitnya tiga target berstatus up."
else
    echo "[FAIL] Target up=$up_count, down=$down_count." >&2
    exit 1
fi

for expression in \
    'up' \
    'instance:node_cpu_utilisation:ratio_rate5m' \
    'instance:node_memory_utilisation:ratio' \
    'container_memory_working_set_bytes'; do
    response="$(
        curl -fsS --get \
            --data-urlencode "query=$expression" \
            http://127.0.0.1:9090/api/v1/query
    )"

    if [[ "$response" == *'"status":"success"'* ]]; then
        echo "[PASS] PromQL valid: $expression"
    else
        echo "[FAIL] PromQL gagal: $expression" >&2
        exit 1
    fi
done

docker compose exec -T prometheus \
    promtool check config /etc/prometheus/prometheus.yml

docker compose exec -T prometheus \
    promtool check rules \
    /etc/prometheus/rules/recording-rules.yml \
    /etc/prometheus/rules/alert-rules.yml

echo "[PASS] Verifikasi dasar stack selesai."
```

* `wait_http`: Melakukan *polling* HTTP hingga 30 percobaan ke endpoint kesiapan Prometheus (`/-/ready`) dan Grafana (`/api/health`).
* **Pemeriksaan Target (`/api/v1/targets`):** Menghitung jumlah target berstatus `up` dan `down`, lalu memastikan minimal 3 target berstatus `up` tanpa ada target yang `down`.
* **Validasi Ekspresi PromQL (`/api/v1/query`):** Menguji eksekusi kueri `up`, utilisasi CPU/memori host, dan memori kontainer melalui API Prometheus.
* **Audit Konfigurasi Internal:** Menjalankan `promtool check config` dan `promtool check rules` langsung di dalam kontainer Prometheus.

---

### 2.14. Script 12 — File `scripts/connect-bab6.sh`
Skrip ini mengintegrasikan basis data PostgreSQL dari praktikum Bab 6 ke dalam jaringan monitoring Bab 7 secara aman dengan prinsip *least privilege*:

![Script connect-bab6.sh](assets/2.14-connect-bab6.png)

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

bab6_dir="${BAB6_DIR:-../bab-6}"

if [[ ! -f .env || ! -f "$bab6_dir/.env" ]]; then
    echo "[FAIL] File .env Bab 7 atau Bab 6 tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

reader_user="$GRAFANA_DB_USER"
reader_password="$GRAFANA_DB_PASSWORD"

set -a
source "$bab6_dir/.env"
set +a

db_container="$(
    docker compose --project-directory "$bab6_dir" ps -q postgres-db
)"

if [[ -z "$db_container" ]]; then
    echo "[FAIL] Container PostgreSQL Bab 6 tidak berjalan." >&2
    exit 1
fi

if ! docker network inspect bab7-monitoring-net >/dev/null 2>&1; then
    echo "[FAIL] Network Bab 7 belum tersedia. Jalankan stack Bab 7 dahulu." >&2
    exit 1
fi

if ! docker inspect "$db_container" \
    --format '{{json .NetworkSettings.Networks}}' \
    | grep -q 'bab7-monitoring-net'; then
    docker network connect \
        --alias postgres-db \
        bab7-monitoring-net \
        "$db_container"
fi

docker compose --project-directory "$bab6_dir" exec -T postgres-db \
    psql \
    --set=ON_ERROR_STOP=1 \
    --username "$POSTGRES_USER" \
    --dbname "$POSTGRES_DB" \
    --set=reader_user="$reader_user" \
    --set=reader_password="$reader_password" <<'SQL'
SELECT format(
    'CREATE ROLE %I LOGIN PASSWORD %L',
    :'reader_user',
    :'reader_password'
)
WHERE NOT EXISTS (
    SELECT 1 FROM pg_roles WHERE rolname = :'reader_user'
)
\gexec

SELECT format(
    'ALTER ROLE %I PASSWORD %L',
    :'reader_user',
    :'reader_password'
)
\gexec

SELECT format(
    'GRANT CONNECT ON DATABASE %I TO %I',
    current_database(),
    :'reader_user'
)
\gexec

SELECT format('GRANT USAGE ON SCHEMA logs TO %I', :'reader_user')
\gexec

SELECT format(
    'GRANT SELECT ON ALL TABLES IN SCHEMA logs TO %I',
    :'reader_user'
)
\gexec

SELECT format(
    'ALTER DEFAULT PRIVILEGES IN SCHEMA logs GRANT SELECT ON TABLES TO %I',
    :'reader_user'
)
\gexec
SQL

docker compose restart grafana
echo "[PASS] PostgreSQL Bab 6 terhubung dengan role read-only."
```

* **Validasi Kontainer & Jaringan:** Memastikan kontainer `postgres-db` dari direktori Bab 6 sedang berjalan dan jaringan `bab7-monitoring-net` telah tersedia.
* `docker network connect --alias postgres-db`: Menghubungkan kontainer PostgreSQL Bab 6 ke jaringan internal Bab 7 dengan alias DNS `postgres-db` tanpa perlu mengekspos port database ke host.
* **Pembuatan Role Read-Only (`grafana_reader`):** Mengeksekusi perintah SQL untuk membuat pengguna khusus beserta hak akses terbatas (`CONNECT` ke database, `USAGE` pada schema `logs`, dan `SELECT` pada seluruh tabel log) tanpa memberikan hak administrator kepada Grafana.
* `docker compose restart grafana`: Memulai ulang layanan Grafana agar koneksi sumber data PostgreSQL langsung aktif.

---

### 2.15. Izin Eksekusi dan Validasi Konfigurasi
Tahap ini memastikan seluruh skrip dan berkas konfigurasi bebas dari kesalahan sintaks sebelum kontainer dijalankan:

![Izin Eksekusi dan Validasi Konfigurasi](assets/2.15-validasi-konfigurasi.png)

```bash
chmod +x scripts/verify-stack.sh scripts/connect-bab6.sh
bash -n scripts/verify-stack.sh
bash -n scripts/connect-bab6.sh
docker compose config --quiet
python3 -m json.tool grafana/dashboards/bab-7-overview.json >/dev/null

docker compose run --rm --no-deps \
  --entrypoint /bin/promtool \
  prometheus \
  check config /etc/prometheus/prometheus.yml

docker compose run --rm --no-deps \
  --entrypoint /bin/promtool \
  prometheus \
  test rules /etc/prometheus/tests/rules.test.yml
```

* `chmod +x scripts/*.sh` $\Rightarrow$ memberikan hak eksekusi (*executable*) pada berkas `verify-stack.sh` dan `connect-bab6.sh`.
* `bash -n` $\Rightarrow$ memeriksa sintaks skrip Bash secara *dry-run* tanpa menjalankannya.
* `docker compose config --quiet` $\Rightarrow$ memvalidasi struktur YAML dan interpolasi variabel lingkungan pada `compose.yaml`.
* `python3 -m json.tool grafana/dashboards/bab-7-overview.json >/dev/null` $\Rightarrow$ memverifikasi bahwa struktur JSON dashboard valid dan dapat diparse.
* `promtool check config` & `promtool test rules` $\Rightarrow$ menguji keabsahan berkas `prometheus.yml` serta menjalankan unit test `rules.test.yml` menggunakan kontainer sementara (`--rm --no-deps`) sebelum stack utama dinyalakan.

---

### 2.16. Menjalankan Stack Monitoring
Tahap ini mengunduh image yang telah dipin, mengaktifkan seluruh layanan monitoring, dan memverifikasi kesiapannya:

![Menjalankan Stack Monitoring](assets/2.16-menjalankan-stack.png)

```bash
docker compose pull
docker compose up -d
docker compose ps
./scripts/verify-stack.sh
```

* `docker compose pull` $\Rightarrow$ mengunduh seluruh image kontainer sesuai tag versi yang ditentukan dalam `compose.yaml`.
* `docker compose up -d` $\Rightarrow$ membangun jaringan internal, volume persisten, serta menjalankan kontainer `prometheus`, `grafana`, `node-exporter`, dan `cadvisor` di latar belakang (*detached mode*).
* `docker compose ps` & `./scripts/verify-stack.sh` $\Rightarrow$ memastikan seluruh layanan berstatus aktif (`Up`) dan lulus seluruh pengujian endpoint, target scrape, serta aturan PromQL.
* **Akses Antarmuka Web:** Membuka Prometheus pada `http://127.0.0.1:9090` dan Grafana pada `http://127.0.0.1:3000` menggunakan kredensial dari `.env` untuk mengamati dashboard **Bab 7 — Resource Monitoring**.

![Tampilan Web Prometheus](assets/2.16-prometheus-ui.png)

![Tampilan Web Grafana](assets/2.16-grafana-ui.png)

---

### 2.17. Query PromQL Dasar
Tahap ini menguji pengambilan data metrik host dan kontainer secara langsung melalui menu **Prometheus $\rightarrow$ Graph** atau **Grafana Explore**:

![Query up pada Prometheus](assets/2.17-query-up.png)

```promql
up
```
* `up` $\Rightarrow$ memverifikasi status ketersediaan seluruh target scrape (`1` menandakan endpoint berhasil dijangkau, `0` menandakan gagal).

![Query CPU dan Memory Host](assets/2.17-query-host-cpu-mem.png)

```promql
instance:node_cpu_utilisation:ratio_rate5m * 100
instance:node_memory_utilisation:ratio * 100
```
* `instance:node_cpu_utilisation:ratio_rate5m * 100` & `instance:node_memory_utilisation:ratio * 100` $\Rightarrow$ mengamati persentase penggunaan CPU dan RAM host hasil perhitungan *recording rules*.

![Query Top 5 CPU dan Memory Container](assets/2.17-query-topk-container.png)

```promql
topk(5, container:cpu_usage_cores:rate1m)
topk(5, container:memory_working_set_bytes:sum)
```
* `topk(5, container:cpu_usage_cores:rate1m)` & `topk(5, container:memory_working_set_bytes:sum)` $\Rightarrow$ mengidentifikasi 5 kontainer dengan konsumsi CPU dan memori aktif tertinggi.
* **Penggunaan fungsi `rate()`:** Pada metrik bertipe *counter* seperti `node_cpu_seconds_total` dan `container_cpu_usage_seconds_total`, fungsi `rate()` wajib digunakan untuk menghitung laju pertambahan per detik dalam jendela waktu tertentu sekaligus menangani *counter reset* saat restart, karena pembacaan nilai counter mentah hanya menampilkan angka akumulatif yang terus naik.

---

### 2.18. Menguji Beban Container
Tahap ini menyimulasikan lonjakan konsumsi CPU pada satu kontainer untuk memvalidasi akurasi pemantauan cAdvisor dan mekanisme peringatan:

![Menjalankan Load Generator](assets/2.18-load-generator-start.png)

```bash
docker compose --profile load up -d load-generator
```

![Grafik Kenaikan CPU Load Generator dan Alert Firing](assets/2.18-load-generator-graph.png)

```promql
container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
ALERTS{alertname="ContainerHighCPU"}
```

![Menghentikan Load Generator](assets/2.18-load-generator-stop.png)

```bash
docker compose --profile load stop load-generator
docker compose --profile load rm -f load-generator
```

* `docker compose --profile load up -d load-generator` $\Rightarrow$ menyalakan kontainer `load-generator` yang menjalankan komputasi loop terus-menerus dengan batas maksimal `0.50` core CPU.
* `container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}` $\Rightarrow$ memantau kenaikan laju penggunaan CPU kontainer yang akan mendekati batas `0.5` core dalam waktu sekitar 1–2 menit.
* `ALERTS{alertname="ContainerHighCPU"}` $\Rightarrow$ membuktikan perubahan status aturan peringatan dari `pending` menjadi `firing` setelah konsumsi CPU melampaui ambang `0.30` core selama lebih dari 1 menit.
* `docker compose --profile load stop load-generator` & `rm -f` $\Rightarrow$ menghentikan dan menghapus kontainer generator beban setelah bukti pengujian diperoleh agar tidak membebani sistem.

---

### 2.19. Negative Test Target Down
Tahap ini menguji keandalan deteksi kegagalan (*failure injection*) ketika salah satu komponen pemantauan berhenti beroperasi:

![Negative Test Stop dan Start Node Exporter](assets/2.19-negative-test-target-down.png)

```bash
docker compose stop node-exporter
```

```promql
up{job="node-exporter"}
ALERTS{alertname="TargetDown",alertstate="firing"}
```

```bash
docker compose start node-exporter
```

* `docker compose stop node-exporter` $\Rightarrow$ menghentikan layanan `node-exporter` secara sengaja untuk menyimulasikan kegagalan target scrape.
* `up{job="node-exporter"}` & `ALERTS{alertname="TargetDown",alertstate="firing"}` $\Rightarrow$ setelah menunggu lebih dari 75 detik (melewati durasi penahanan `for: 1m`), nilai `up` turun menjadi `0` dan peringatan `TargetDown` berubah status menjadi `firing`.
* `docker compose start node-exporter` $\Rightarrow$ memulihkan layanan `node-exporter` dan memastikan nilai `up` kembali ke `1` dalam satu hingga dua siklus scrape sehingga status peringatan kembali normal.

---

### 2.20. Integrasi Operasional Log Bab 6
Tahap ini menggabungkan pemantauan metrik (*metrics*) dengan catatan peristiwa (*logs*) dalam satu antarmuka Grafana untuk mendukung investigasi insiden (*troubleshooting*):

![Integrasi Operasional Log Bab 6 di Grafana](assets/2.20-integrasi-bab6.png)

```bash
./scripts/connect-bab6.sh
```

```sql
SELECT
    time AS "time",
    tag,
    replace(data ->> 'container_name', '/', '') AS container_name,
    data ->> 'source' AS source,
    data ->> 'log' AS log_message
FROM logs.fluentbit
WHERE $__timeFilter(time)
ORDER BY time DESC
LIMIT 200;
```

* `./scripts/connect-bab6.sh` $\Rightarrow$ menghubungkan kontainer PostgreSQL Bab 6 ke jaringan monitoring Bab 7 menggunakan peran baca `grafana_reader`.
* **Kueri SQL pada Grafana Explore:** Memilih sumber data **PostgreSQL Logs Bab 6** dan mengeksekusi kueri SQL untuk mengambil data dari tabel `logs.fluentbit`.
* **Korelasi Observabilitas:** Makro `$__timeFilter(time)` menyelaraskan rentang waktu log PostgreSQL dengan grafik metrik Prometheus, sehingga anomali lonjakan resource pada metrik dapat langsung ditelusuri akar penyebabnya melalui pesan log kontainer pada waktu yang sama.

---

### 2.21. Cleanup
Tahap akhir ini membersihkan sumber daya kontainer dan jaringan setelah seluruh bukti praktikum selesai dikumpulkan:

![Cleanup Stack Bab 7](assets/2.21-cleanup.png)

```bash
docker compose --profile load down --remove-orphans
docker compose --profile load down --volumes --remove-orphans
```

* `docker compose --profile load down --remove-orphans` $\Rightarrow$ menghentikan dan menghapus seluruh kontainer serta jaringan internal `bab7-monitoring-net` tanpa menghapus volume data `prom-data` maupun `grafana-data`.
* `docker compose --profile load down --volumes --remove-orphans` $\Rightarrow$ melakukan pembersihan menyeluruh termasuk menghapus volume penyimpanan data *time-series* Prometheus dan konfigurasi lokal Grafana secara permanen.

---

## 3. EVALUASI DAN LATIHAN MANDIRI

1. **Mengapa Prometheus menggunakan scrape model dan bukan hanya push model?**
   * Prometheus memakai model *pull* (*scrape*) agar server dapat mendeteksi langsung apakah target aktif atau mati melalui metrik `up` ($1 = \text{aktif}$, $0 = \text{mati}$) serta mengendalikan laju pengambilan data (*backpressure*) secara terpusat. Selain itu, target cukup mengekspos endpoint `/metrics` secara *stateless* tanpa perlu mengelola alamat tujuan atau antrean *retry*, dan identitas label tetap konsisten melalui *service discovery*.

2. **Apa dampak `scrape_interval` terlalu kecil terhadap storage dan network?**
   * **Storage:** Jumlah titik sampel pada *Time-Series Database* (TSDB) melonjak drastis sehingga disk lebih cepat penuh, sementara beban RAM dan CPU untuk kompresi blok maupun evaluasi rule meningkat tajam.
   * **Network:** Trafik permintaan HTTP ke endpoint `/metrics` menjadi sangat padat, membebani CPU target/exporter saat mengumpulkan metrik, dan memperbesar risiko terjadinya *scrape timeout*.

3. **Mengapa `rate` diperlukan untuk counter seperti `node_cpu_seconds_total`?**
   * Nilai *counter* mentah bersifat akumulatif dan terus bertambah, sehingga tanpa `rate()` grafik hanya menunjukkan *uptime* mesin, bukan beban aktual. Fungsi `rate()` menghitung laju perubahan per detik dalam rentang waktu tertentu (misalnya `[5m]`) untuk memperoleh proporsi utilisasi CPU aktual sekaligus otomatis menangani *counter reset* ketika sistem atau container mengalami restart.

4. **Apa indikator awal container mengalami memory pressure?**
   * Indikator awalnya adalah nilai `container_memory_working_set_bytes` (memori aktif yang tidak dapat langsung dibebaskan) terus mendaki mendekati batas `mem_limit` cgroup, disertai lonjakan *major page faults* (`container_memory_failures_total`) dan menyusutnya porsi *page cache* sebelum akhirnya berujung pada `OOMKilled` dan *restart* container.

5. **Bagaimana menghubungkan alert metrics dengan pencarian log?**
   * Gunakan stempel waktu saat *alert* berubah menjadi `firing` untuk membatasi rentang waktu query log (`WHERE $__timeFilter(time)`), lalu petakan label identitas metrik (seperti nama container atau job) ke kolom `container_name` dan `tag` pada tabel `logs.fluentbit`. Setelah waktu dan layanan selaras, saring pesan berlevel `WARN`/`ERROR` atau telusuri `request_id` untuk menemukan akar penyebab insiden.

---

## 4. KESIMPULAN

Implementasi *resource monitoring* menggunakan Prometheus, Node Exporter, cAdvisor, dan Grafana berhasil membangun sistem pemantauan infrastruktur dan kontainer secara terpusat melalui mekanisme *pull* (*scrape*) pada jaringan internal Docker Compose. Node Exporter menyediakan visibilitas menyeluruh pada tingkat host (utilisasi CPU, memori, dan kapasitas penyimpanan), sedangkan cAdvisor memantau konsumsi sumber daya secara spesifik pada setiap kontainer Docker. Penerapan fungsi `rate()` serta *recording rules* pada PromQL terbukti efektif mengonversi metrik bertipe *counter* yang bersifat akumulatif menjadi laju utilisasi aktual yang akurat, sekaligus meringankan beban kueri pada dashboard Grafana yang terkonfigurasi secara otomatis melalui *provisioning*.

Pengujian operasional juga membuktikan keandalan mekanisme deteksi anomali dan korelasi observabilitas lintas layanan. Simulasi lonjakan beban CPU menggunakan `load-generator` serta pengujian negatif (*failure injection*) dengan menghentikan layanan `node-exporter` berhasil memicu perubahan status *alert* (`ContainerHighCPU` dan `TargetDown`) secara tepat setelah melampaui durasi penahanan (`for`), dan kembali pulih secara otomatis ketika target diaktifkan kembali. Selain itu, integrasi basis data PostgreSQL dari praktikum Bab 6 ke dalam Grafana menggunakan hak akses *read-only* memungkinkan penyelarasan antara grafik metrik dan catatan log kontainer pada rentang waktu yang sama, sehingga mempermudah penelusuran akar penyebab gangguan (*troubleshooting*) secara menyeluruh.