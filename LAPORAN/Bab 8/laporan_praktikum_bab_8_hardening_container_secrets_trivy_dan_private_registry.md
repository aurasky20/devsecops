# LAPORAN WORKSHOP DEVOPS

**Bab 8: Hardening Container, Secrets, Trivy, dan Private Registry**

* **Disusun oleh:** Aura Sasi Kirana Dharma Acintya (NRP. 3126640022)
* **Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
* **Program Studi:** Sarjana Terapan Teknik Informatika — Departemen Teknik Informatika dan Komputer
* **Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 1. PENDAHULUAN

### 1.1. Penjelasan Singkat

Keamanan container pada Docker menuntut penerapan strategi *defense-in-depth* secara menyeluruh sepanjang siklus hidup aplikasi karena container berbagi kernel host yang sama dan hanya mengandalkan *namespace* serta *cgroup* sebagai isolasi. Celah seperti mode `--privileged`, *host network/PID*, atau pemasangan Docker socket (`/var/run/docker.sock`) dapat berujung pada pengambilalihan host. Oleh karena itu, penerapan *hardening* berlandaskan prinsip *least privilege* harus dilakukan sejak tahap *build* melalui pemilihan *base image* minimal, penggunaan *digest* yang tetap alih-alih *tag*, pemisahan perangkat kompilasi lewat *multi-stage build*, serta penyaringan berkas sensitif dengan `.dockerignore`. 

Pada tahap *runtime*, keamanan diperkuat dengan menjalankan proses sebagai *non-root* atau *rootless*, menghapus *Linux capabilities* berlebih (khususnya menghindari `CAP_SYS_ADMIN`), mengaktifkan `no-new-privileges`, membatasi *system call* melalui *seccomp* serta kebijakan AppArmor atau SELinux, menerapkan sistem berkas *read-only* dengan lokasi tulis terbatas pada `tmpfs` atau volume, membatasi sumber daya (CPU, memori, PID, dan *file descriptor*), serta mencegah *configuration drift* melalui *policy-as-code*, verifikasi bukti (*evidence*), dan pengelolaan *residual risk* secara berkelanjutan.

Di samping penguncian lingkungan eksekusi, perlindungan data sensitif dan integritas artefak diwujudkan melalui tata kelola *secrets*, pemindaian kerentanan menggunakan Trivy, serta pengamanan *private registry*. Kredensial seperti kata sandi, token, dan *private key* dilarang ditanamkan pada repositori, `Dockerfile`, *image layer*, maupun *environment variable* yang mudah terekspos, melainkan harus disuntikkan melalui *secret mount* saat *build* dan dikelola menggunakan *secret* berbasis berkas atau *secret manager* khusus saat *runtime* lengkap dengan mekanisme rotasi terkoordinasi dan pengujian *negative case*. Untuk mendeteksi celah keamanan sejak dini, Trivy digunakan memindai paket sistem operasi, dependensi bahasa pemrograman, *secret* yang tertinggal, serta kesalahan konfigurasi (*misconfiguration*), di mana temuan `HIGH` atau `CRITICAL` ditindaklanjuti melalui *triage* kontekstual dan dilengkapi pemindaian ulang (*re-scan*) maupun *rebuild* berkala untuk mengantisipasi kerentanan baru. Seluruh artefak tersebut kemudian didistribusikan melalui *private registry* yang diamankan dengan enkripsi TLS, autentikasi dan otorisasi berhak akses minimum, promosi *digest* yang identik antarlingkungan, serta verifikasi rantai pasok melalui tanda tangan digital (*signature*), pelacakan *provenance*, penyusunan *Software Bill of Materials* (SBOM), dan kebijakan penerimaan (*admission policy*).

### 1.2. Tujuan Pembelajaran

* Mengidentifikasi *attack surface* umum Docker: *root container*, *exposed socket*, *hardcoded secret*, *image* rentan, dan *resource abuse*.
* Menerapkan *non-root user*, *read-only filesystem*, *drop capabilities*, dan *resource limits*.
* Memindai *image* dengan Trivy untuk menemukan CVE dan *misconfiguration*.
* Membangun *private registry* untuk *push/pull image* internal.
* Memahami posisi Docker Bench for Security sebagai audit *baseline* host.

### 1.3. Arsitektur

```mermaid
flowchart TD
    S["Source + Dockerfile"] -->|"build"| I["pens-web:1.0"]
    I -->|"save archive"| T["Trivy gate"]
    T -->|"PASS"| R["Registry TLS + auth"]
    I -->|"Compose hardening"| A["App non-root"]
    F["Secret file"] -->|"/run/secrets"| A
```

---

## 2. PRAKTIKUM

### 2.1. Struktur Folder

```text
bab-8/
├── .env.example
├── .env
├── .gitignore
├── .dockerignore
├── compose.yaml
├── app/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── secrets/
│   ├── app_secret.txt.example
│   └── app_secret.txt
├── registry/
│   ├── auth/htpasswd
│   └── certs/
│       ├── domain.crt
│       └── domain.key
├── scripts/
│   ├── generate-registry-assets.sh
│   ├── scan-image.sh
│   ├── push-registry.sh
│   └── verify-hardening.sh
└── reports/
```

### 2.2. Menyiapkan Direktori Bab 8

Tahap ini membangun struktur direktori kerja terisolasi di `~/docker-lab/bab-8` untuk memisahkan kode sumber aplikasi, berkas *secret*, aset keamanan *registry*, skrip otomatisasi, dan laporan audit:

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep
```

* `mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}` => membuat direktori induk `bab-8` beserta seluruh sub-direktori fungsional dalam satu perintah menggunakan *brace expansion* Bash, sekaligus mencegah galat apabila folder sudah ada (`-p`).
* `cd ~/docker-lab/bab-8` => memindahkan direktori kerja terminal aktif ke dalam folder `bab-8` agar seluruh perintah berikutnya berjalan pada jalur relatif yang tepat.
* `touch reports/.gitkeep` => membuat berkas penanda kosong agar struktur folder `reports/` tetap terlacak di repositori Git meskipun berkas bukti lokal di dalamnya diabaikan.

### 2.3. Script 1 — File `.env.example`

Berkas ini berfungsi sebagai templat terpusat untuk menyimpan identitas *image* dan kredensial akses *private registry* tanpa menuliskannya secara langsung (*hardcoded*) di dalam skrip maupun `compose.yaml`:

```dotenv
APP_IMAGE=pens-web:1.0
REGISTRY_HOST=localhost:5000
REGISTRY_USER=labpublisher
REGISTRY_PASSWORD=registrypass123
```

Perintah aktivasi berkas konfigurasi lokal:

```bash
cp .env.example .env
chmod 600 .env
```

* `APP_IMAGE=pens-web:1.0` => menetapkan nama dan tag standar *image* aplikasi yang akan dibangun, dipindai, dan didistribusikan.
* `REGISTRY_HOST=localhost:5000` => mendefinisikan alamat *loopback* tujuan untuk layanan *private registry* lokal.
* `REGISTRY_USER` & `REGISTRY_PASSWORD` => menyimpan pasangan akun sintetis (`labpublisher` / `registrypass123`) untuk autentikasi *push* dan *pull image* ke *registry*.
* `cp .env.example .env` & `chmod 600 .env` => menyalin templat menjadi berkas konfigurasi aktif `.env` dan membatasi izin baca/tulisnya hanya bagi pemilik berkas demi keamanan lokal.

### 2.4. Script 2 — File `.gitignore`

Berkas ini mencegah kebocoran materi kriptografi, kredensial aktif, dan artefak lokal berukuran besar ke dalam repositori Git:

```gitignore
.env
secrets/*.txt
!secrets/*.txt.example
registry/auth/*
registry/certs/*
reports/*
!reports/.gitkeep
*.tar
*.log
```

* `.env` & `secrets/*.txt` (dengan pengecualian `!secrets/*.txt.example`) => memastikan variabel lingkungan aktif dan berkas *secret* riil tidak terunggah ke Git, sementara berkas templat contohnya tetap tersimpan.
* `registry/auth/*` & `registry/certs/*` => mengecualikan berkas hash kata sandi `htpasswd`, kunci privat TLS (`domain.key`), dan sertifikat *registry* dari pelacakan Git.
* `reports/*` (`!reports/.gitkeep`), `*.tar`, & `*.log` => mencegah arsip ekspor *image*, laporan kerentanan Trivy, dan log eksekusi lokal menumpuk di dalam repositori.

### 2.5. Script 3 — File `.dockerignore`

Berkas ini menyaring berkas yang dikirim ke *Docker build context* agar ukuran konteks tetap ringkas dan data sensitif tidak pernah masuk ke lapisan (*layer*) *image*:

```dockerignore
.git
.gitignore
.env
secrets/
registry/
reports/
scripts/
compose.yaml
**/__pycache__/
**/*.py[cod]
**/*.log
**/*.tar
```

* `secrets/`, `registry/`, & `.env` => lapisan pencegahan tambahan agar kunci privat, kredensial *registry*, dan *app secret* tidak ikut terkirim ke daemon pembangun (*builder*) meskipun konteks *build* berada di direktori root `bab-8`.
* `.git`, `reports/`, `scripts/`, & `compose.yaml` => mengecualikan riwayat Git, skrip host, definisi orkestrasi, dan hasil laporan audit dari lingkungan *build image*.
* `**/__pycache__/`, `**/*.py[cod]`, `**/*.log`, & `**/*.tar` => membersihkan artefak kompilasi sementara Python dan arsip lokal agar hasil *build* tetap bersih serta deterministik.

### 2.6. Script 4 — File `app/requirements.txt`

Berkas ini mengunci daftar pustaka Python yang dibutuhkan aplikasi secara eksplisit untuk menjamin reproduktibilitas *build* dan konsistensi audit kerentanan:

```text
Flask==3.1.3
gunicorn==26.1.0
```

* `Flask==3.1.3` => memin versi kerangka kerja web *micro-framework* Flask agar perilaku aplikasi dan dependensi transitifnya tetap konsisten setiap kali dibangun ulang.
* `gunicorn==26.1.0` => memin versi WSGI HTTP server produksi untuk menjalankan aplikasi Python secara aman dan stabil tanpa menggunakan *development server* bawaan Flask.

### 2.7. Script 5 — File `app/app.py`

Berkas ini merupakan kode sumber layanan web Flask sederhana yang dirancang untuk menguji identitas proses *non-root* dan ketersediaan *secret mount* saat *runtime*:

```python
import os
from pathlib import Path

from flask import Flask, jsonify


app = Flask(__name__)
SECRET_PATH = Path("/run/secrets/app_secret")


@app.get("/")
def index():
    return jsonify(
        service="pens-web",
        status="running",
        uid=os.getuid(),
        gid=os.getgid(),
        secret_mounted=SECRET_PATH.is_file(),
    )


@app.get("/health")
def health():
    if not SECRET_PATH.is_file():
        return jsonify(status="degraded", reason="secret_missing"), 503
    return jsonify(status="ok"), 200
```

* `SECRET_PATH = Path("/run/secrets/app_secret")` => mengarahkan aplikasi membaca *secret* dari jalur standar Docker Compose secrets di memori sementara (`/run/secrets/`), bukan dari variabel lingkungan.
* **Endpoint `/` (`index()`):** Mengembalikan respons JSON berisi status layanan, `uid` (`os.getuid()`), `gid` (`os.getgid()`), dan indikator boolean `secret_mounted` tanpa membocorkan isi nilai *secret* ke respons maupun log.
* **Endpoint `/health` (`health()`):** Bertindak sebagai titik pemeriksaan kesehatan (*healthcheck*) yang mengembalikan HTTP `200` (`status="ok"`) apabila berkas *secret* terpasang, atau HTTP `503` (`status="degraded"`) jika berkas *secret* tidak ditemukan.

### 2.8. Script 6 — File `app/Dockerfile`

Berkas ini membangun *image* `pens-web:1.0` dengan menerapkan *multi-stage build* dan prinsip *least privilege* agar *image* akhir minimal serta berjalan tanpa hak akses *root*:

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.11.16-slim AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /build

COPY app/requirements.txt ./requirements.txt

RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt


FROM python:3.11.16-slim AS runtime

ARG APP_UID=10001
ARG APP_GID=10001

ENV PATH="/opt/venv/bin:${PATH}" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN groupadd --gid "${APP_GID}" appgroup \
    && useradd \
        --uid "${APP_UID}" \
        --gid "${APP_GID}" \
        --no-create-home \
        --shell /usr/sbin/nologin \
        appuser

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY --chown=10001:10001 app/app.py ./app.py

USER 10001:10001

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"]

CMD ["gunicorn", "--bind=0.0.0.0:8080", "--workers=2", "--threads=2", "--worker-tmp-dir=/tmp", "--access-logfile=-", "--error-logfile=-", "app:app"]
```

* **Stage `builder` (`python:3.11.16-slim`):** Membuat *virtual environment* `/opt/venv` dan memasang paket dari `requirements.txt` dengan `--no-cache-dir` agar cache `pip` tidak menambah ukuran lapisan *image*.
* **Stage `runtime` (`python:3.11.16-slim`):** Hanya menyalin hasil `/opt/venv` dan `app.py` (dengan kepemilikan `--chown=10001:10001`) sehingga *build tools* tidak terbawa ke *image* produksi.
* **Konfigurasi User Non-Root (`USER 10001:10001`):** Membuat grup dan akun sistem `appuser` ber-UID/GID numerik `10001` dengan shell `/usr/sbin/nologin` dan tanpa direktori *home* untuk memperkecil dampak eksploitasi.
* **`HEALTHCHECK` & `CMD`:** Menjalankan Gunicorn pada port `8080` dengan `--worker-tmp-dir=/tmp` (agar tetap berjalan pada *read-only root filesystem*) serta memeriksa kesehatan endpoint `/health` setiap 10 detik.

### 2.9. Script 7 — File `secrets/app_secret.txt.example`

Berkas ini mendokumentasikan format berkas *secret* yang dibutuhkan layanan aplikasi tanpa menyimpan nilai rahasia aktif di repositori:

```text
GANTI_DENGAN_NILAI_ACAK_KHUSUS_LAB
```

Pembangkitan nilai acak untuk *secret* aktif:

```bash
openssl rand -hex 32 > secrets/app_secret.txt
chmod 600 secrets/app_secret.txt
```

* `GANTI_DENGAN_NILAI_ACAK_KHUSUS_LAB` => templat pengingat agar pengguna membangkitkan token acak sendiri dan tidak menyalin nilai contoh.
* `openssl rand -hex 32 > secrets/app_secret.txt` & `chmod 600 secrets/app_secret.txt` => membangkitkan string heksadesimal acak 32-byte (256-bit) sebagai berkas *secret* aktif dan membatasi izin aksesnya hanya bagi pemilik berkas.

### 2.10. Script 8 — File `compose.yaml`

Berkas ini mengatur orkestrasi layanan `app`, `registry`, dan `trivy` beserta kontrol *runtime hardening* berlapis (*defense-in-depth*) dan jaringan internal terisolasi:

```yaml
services:
  app:
    build:
      context: .
      dockerfile: app/Dockerfile
    image: ${APP_IMAGE}
    user: "10001:10001"
    init: true
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m,mode=1777
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 100
    cpus: 0.50
    mem_limit: 256m
    memswap_limit: 256m
    secrets:
      - app_secret
    ports:
      - "127.0.0.1:8088:8080"
    networks:
      - app-net
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
    restart: unless-stopped

  registry:
    image: registry:3.1.1
    environment:
      REGISTRY_HTTP_ADDR: 0.0.0.0:5000
      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/domain.crt
      REGISTRY_HTTP_TLS_KEY: /certs/domain.key
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: DevSecOps Registry
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "false"
      OTEL_TRACES_EXPORTER: none
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=32m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:5000:5000"
    volumes:
      - registry-data:/var/lib/registry
      - ./registry/certs:/certs:ro
      - ./registry/auth:/auth:ro
    networks:
      - registry-net
    restart: unless-stopped

  trivy:
    image: aquasec/trivy:0.74.0
    profiles:
      - tools
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - .:/workspace:ro
      - trivy-cache:/root/.cache
    security_opt:
      - no-new-privileges:true

secrets:
  app_secret:
    file: ./secrets/app_secret.txt

volumes:
  registry-data:
  trivy-cache:

networks:
  app-net:
    internal: true
  registry-net:
    internal: true
```

* **Layanan `app`:** Menjalankan kontainer sebagai `user: "10001:10001"` dengan `init: true`, sistem berkas utama terkunci (`read_only: true`), ruang tulis sementara terbatas pada `/tmp` (`tmpfs` dengan opsi `noexec,nosuid`), penghapusan seluruh kapabilitas kernel (`cap_drop: [ALL]`), pemblokiran eskalasi hak akses (`no-new-privileges:true`), pembatasan sumber daya (`pids_limit: 100`, `cpus: 0.50`, `mem_limit: 256m`, `memswap_limit: 256m`), injeksi `secrets: [app_secret]`, serta publikasi port hanya ke antarmuka lokal `127.0.0.1:8088:8080`.
* **Layanan `registry` (`registry:3.1.1`):** Mengaktifkan komunikasi terenkripsi HTTPS melalui sertifikat `/certs/domain.crt` dan kunci `/certs/domain.key`, mewajibkan autentikasi `htpasswd`, menonaktifkan penghapusan *image* (`REGISTRY_STORAGE_DELETE_ENABLED: "false"`), serta menerapkan `read_only: true` dan `cap_drop: [ALL]` pada port loopback `127.0.0.1:5000:5000`.
* **Layanan `trivy` (`aquasec/trivy:0.74.0`):** Berada di bawah profil `tools` untuk memindai arsip *image* dan konfigurasi melalui *bind mount* direktori kerja secara *read-only* (`.:/workspace:ro`) tanpa perlu memasang `/var/run/docker.sock`.
* **`secrets`, `volumes`, & `networks`:** Mendeklarasikan file secret `./secrets/app_secret.txt`, volume persisten `registry-data` serta `trivy-cache`, dan jaringan `app-net` serta `registry-net` dengan mode `internal: true`.

### 2.11. Script 9 — File `scripts/generate-registry-assets.sh`

Skrip otomatisasi ini membangkitkan aset kriptografi TLS *self-signed* dan berkas autentikasi pengguna untuk *private registry* secara aman:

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

: "${REGISTRY_USER:?REGISTRY_USER belum diatur}"
: "${REGISTRY_PASSWORD:?REGISTRY_PASSWORD belum diatur}"

command -v openssl >/dev/null || {
    echo "[FAIL] OpenSSL tidak tersedia." >&2
    exit 1
}

mkdir -p registry/certs registry/auth
umask 077

if [[ -e registry/certs/domain.key || -e registry/auth/htpasswd ]]; then
    echo "[FAIL] Aset registry sudah ada; rotasi harus dilakukan secara sadar." >&2
    exit 1
fi

openssl req \
    -newkey rsa:3072 \
    -nodes \
    -sha256 \
    -x509 \
    -days 365 \
    -keyout registry/certs/domain.key \
    -out registry/certs/domain.crt \
    -subj "/CN=localhost/O=DevSecOps Lab" \
    -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" \
    -addext "extendedKeyUsage=serverAuth"

printf '%s\n' "$REGISTRY_PASSWORD" \
    | docker run --rm -i \
        --entrypoint htpasswd \
        httpd:2.4-alpine \
        -Bni "$REGISTRY_USER" \
    > registry/auth/htpasswd

chmod 600 registry/certs/domain.key registry/auth/htpasswd
chmod 644 registry/certs/domain.crt

echo "[PASS] Sertifikat dan htpasswd berhasil dibuat."
echo "[INFO] Sertifikat berlaku 365 hari untuk localhost."
```

* **Proteksi Overwrite & `umask 077`:** Memastikan skrip berhenti apabila kunci privat atau berkas `htpasswd` sudah ada (mencegah penimpaan tak sengaja) dan mengatur izin default berkas baru agar hanya dapat diakses oleh pemiliknya.
* **`openssl req -newkey rsa:3072 ... -x509 -days 365`:** Membuat pasangan kunci privat RSA 3072-bit (`domain.key`) dan sertifikat X.509 (`domain.crt`) yang berlaku 365 hari dengan ekstensi *Subject Alternative Name* (`SAN`) `DNS:localhost,IP:127.0.0.1` serta `extendedKeyUsage=serverAuth` agar valid diverifikasi oleh klien TLS modern.
* **`htpasswd -Bni` via `httpd:2.4-alpine`:** Menghasilkan entri kata sandi ter-hash menggunakan algoritma `bcrypt` (`-B`) ke dalam `registry/auth/htpasswd` untuk akun `REGISTRY_USER`, lalu mengatur izin `chmod 600` pada kunci privat dan `htpasswd`.

### 2.12. Script 10 — File `scripts/scan-image.sh`

Skrip ini mengekspor *image* ke dalam bentuk arsip `.tar`, menjalankan pemindaian keamanan menyeluruh menggunakan Trivy, menghasilkan SBOM, dan menegakkan keputusan *security gate*:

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

: "${APP_IMAGE:?APP_IMAGE belum diatur}"

mkdir -p reports
archive_name="pens-web-1.0.tar"

docker image inspect "$APP_IMAGE" >/dev/null
docker image save --output "reports/$archive_name" "$APP_IMAGE"

run_trivy() {
    docker compose --profile tools run --rm --no-deps trivy "$@"
}

run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --scanners vuln,secret \
    --image-config-scanners misconfig,secret \
    --format json \
    > reports/trivy-image.json

run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --format cyclonedx \
    > reports/pens-web-1.0.cdx.json

run_trivy config \
    --severity MEDIUM,HIGH,CRITICAL \
    /workspace/app \
    > reports/trivy-config.txt

run_trivy config \
    --severity MEDIUM,HIGH,CRITICAL \
    /workspace/compose.yaml \
    >> reports/trivy-config.txt

run_trivy fs \
    --scanners secret \
    /workspace/app \
    > reports/trivy-secret.txt

set +e
run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --scanners vuln \
    --severity HIGH,CRITICAL \
    --ignore-unfixed \
    --exit-code 1 \
    > reports/trivy-gate.txt
gate_status=$?
set -e

if [[ "$gate_status" -eq 0 ]]; then
    printf 'PASS\n' > reports/gate-status.txt
    echo "[PASS] Security gate lulus."
else
    printf 'BLOCKED\n' > reports/gate-status.txt
    echo "[BLOCKED] Temuan HIGH/CRITICAL yang dapat diperbaiki terdeteksi." >&2
    echo "[INFO] Tinjau reports/trivy-gate.txt dan perbarui image." >&2
    exit 1
fi

docker image inspect "$APP_IMAGE" \
    --format '{{json .RepoDigests}}' \
    > reports/local-image-digests.json

sha256sum \
    reports/trivy-image.json \
    reports/pens-web-1.0.cdx.json \
    reports/trivy-config.txt \
    reports/trivy-secret.txt \
    reports/trivy-gate.txt \
    > reports/SHA256SUMS

echo "[PASS] Laporan, SBOM, dan checksum berhasil dibuat."
```

* **Ekspor Arsip (`docker image save`):** Menyimpan `pens-web:1.0` menjadi `reports/pens-web-1.0.tar` agar Trivy dapat memindai *image* secara *offline* tanpa memerlukan akses ke Docker socket.
* **Audit Multi-Dimensi & SBOM:** Menghasilkan laporan kerentanan dan *secret image* dalam format JSON (`trivy-image.json`), daftar komponen perangkat lunak *Software Bill of Materials* format CycloneDX (`pens-web-1.0.cdx.json`), audit miskonfigurasi `app/` dan `compose.yaml` (`trivy-config.txt`), serta pemindaian *secret* pada kode sumber (`trivy-secret.txt`).
* **Penegakan Security Gate (`--exit-code 1`):** Memeriksa kerentanan tingkat `HIGH` dan `CRITICAL` yang sudah memiliki perbaikan (`--ignore-unfixed`); jika bersih maka menulis `PASS` ke `reports/gate-status.txt`, sedangkan jika ditemukan kerentanan maka menulis `BLOCKED` dan menghentikan proses dengan kode keluar galat.
* **Integritas Bukti (`RepoDigests` & `SHA256SUMS`):** Mencatat *digest image* lokal dan menghitung checksum SHA-256 atas seluruh berkas laporan audit.

### 2.13. Script 11 — File `scripts/push-registry.sh`

Skrip ini mendistribusikan *image* aplikasi ke *private registry* lokal hanya apabila status *security gate* telah dinyatakan lulus (`PASS`):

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

: "${APP_IMAGE:?APP_IMAGE belum diatur}"
: "${REGISTRY_HOST:?REGISTRY_HOST belum diatur}"
: "${REGISTRY_USER:?REGISTRY_USER belum diatur}"
: "${REGISTRY_PASSWORD:?REGISTRY_PASSWORD belum diatur}"

if [[ ! -f reports/gate-status.txt ]] \
    || [[ "$(< reports/gate-status.txt)" != "PASS" ]]; then
    echo "[BLOCKED] Image belum lulus security gate." >&2
    exit 1
fi

printf '%s\n' "$REGISTRY_PASSWORD" \
    | docker login "$REGISTRY_HOST" \
        --username "$REGISTRY_USER" \
        --password-stdin

remote_image="$REGISTRY_HOST/pens-web:1.0"

docker tag "$APP_IMAGE" "$remote_image"
docker push "$remote_image"
docker pull "$remote_image"

curl --fail --silent --show-error \
    --cacert registry/certs/domain.crt \
    --user "$REGISTRY_USER:$REGISTRY_PASSWORD" \
    "https://$REGISTRY_HOST/v2/_catalog" \
    | tee reports/registry-catalog.json

curl --fail --silent --show-error \
    --cacert registry/certs/domain.crt \
    --user "$REGISTRY_USER:$REGISTRY_PASSWORD" \
    "https://$REGISTRY_HOST/v2/pens-web/tags/list" \
    | tee reports/registry-tags.json

docker image inspect "$remote_image" \
    --format '{{json .RepoDigests}}' \
    | tee reports/registry-digests.json

docker logout "$REGISTRY_HOST"
echo "[PASS] Push, pull, katalog, tag, dan digest telah diverifikasi."
```

* **Validasi Gate (`reports/gate-status.txt`):** Memblokir proses distribusi apabila berkas status tidak ditemukan atau tidak bernilai `PASS`.
* **Autentikasi & Distribusi (`docker login`, `tag`, `push`, `pull`):** Masuk ke `localhost:5000` menggunakan `--password-stdin`, memberi tag `localhost:5000/pens-web:1.0`, mengunggah *image* ke *registry*, lalu menariknya kembali untuk menguji alur distribusi dua arah.
* **Verifikasi API Registry V2 & Pembersihan Sesi:** Mengkueri endpoint `/v2/_catalog` dan `/v2/pens-web/tags/list` melalui HTTPS menggunakan `--cacert registry/certs/domain.crt`, menyimpan *digest remote* ke `reports/registry-digests.json`, dan mengakhiri sesi autentikasi dengan `docker logout`.

### 2.14. Script 12 — File `scripts/verify-hardening.sh`

Skrip pengujian otomatis ini melakukan serangkaian *negative test* dan inspeksi *runtime* untuk membuktikan bahwa seluruh kontrol keamanan berjalan efektif:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

pass_count=0

pass() {
    echo "[PASS] $1"
    pass_count=$((pass_count + 1))
}

fail() {
    echo "[FAIL] $1" >&2
    exit 1
}

uid="$(docker compose exec -T app id -u)"
[[ "$uid" == "10001" ]] \
    && pass "Proses aplikasi berjalan sebagai UID 10001." \
    || fail "UID aplikasi adalah $uid."

if docker compose exec -T app sh -c 'touch /unauthorized-write' 2>/dev/null; then
    fail "Filesystem root masih dapat ditulis."
else
    pass "Penulisan ke filesystem root ditolak."
fi

docker compose exec -T app sh -c 'touch /tmp/allowed-write && rm /tmp/allowed-write' \
    && pass "tmpfs /tmp dapat digunakan aplikasi." \
    || fail "tmpfs /tmp tidak dapat digunakan."

cap_eff="$(
    docker compose exec -T app sh -c \
        "awk '/CapEff/ {print \$2}' /proc/1/status"
)"
[[ "$cap_eff" == "0000000000000000" ]] \
    && pass "Seluruh Linux capability efektif telah dihapus." \
    || fail "Capability efektif masih tersedia: $cap_eff"

no_new_privs="$(
    docker compose exec -T app sh -c \
        "awk '/NoNewPrivs/ {print \$2}' /proc/1/status"
)"
[[ "$no_new_privs" == "1" ]] \
    && pass "NoNewPrivs aktif." \
    || fail "NoNewPrivs tidak aktif."

docker compose exec -T app test -r /run/secrets/app_secret \
    && pass "Secret tersedia sebagai file read-only." \
    || fail "Secret tidak dapat dibaca aplikasi."

if docker compose exec -T app env | grep -q '^APP_SECRET='; then
    fail "Secret ditemukan sebagai environment variable."
else
    pass "Secret tidak diekspos sebagai APP_SECRET."
fi

docker compose exec -T app test ! -S /var/run/docker.sock \
    && pass "Docker socket tidak tersedia di container aplikasi." \
    || fail "Docker socket terpasang ke container aplikasi."

container_id="$(docker compose ps -q app)"
read -r memory nano_cpus pids readonly_root <<<"$(
    docker inspect "$container_id" \
        --format '{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}} {{.HostConfig.PidsLimit}} {{.HostConfig.ReadonlyRootfs}}'
)"

if (( memory > 0 && nano_cpus > 0 && pids > 0 )) \
    && [[ "$readonly_root" == "true" ]]; then
    pass "Limit memory, CPU, PID, dan read-only rootfs aktif."
else
    fail "Runtime limit tidak lengkap."
fi

app_ready="false"
for attempt in {1..30}; do
    if curl --fail --silent --show-error \
        http://127.0.0.1:8088/health >/dev/null 2>&1; then
        app_ready="true"
        break
    fi
    sleep 2
done

[[ "$app_ready" == "true" ]] \
    && pass "Health endpoint aplikasi merespons sukses." \
    || fail "Health endpoint aplikasi gagal."

unauth_code=""
for attempt in {1..30}; do
    unauth_code="$(
        curl --silent \
            --output /dev/null \
            --write-out '%{http_code}' \
            --cacert registry/certs/domain.crt \
            https://localhost:5000/v2/ \
            || true
    )"
    [[ "$unauth_code" == "401" ]] && break
    sleep 2
done
[[ "$unauth_code" == "401" ]] \
    && pass "Registry menolak akses anonim dengan HTTP 401." \
    || fail "Registry memberi status anonim $unauth_code."

echo "[PASS] Total kontrol terverifikasi: $pass_count"
```

* **Identitas & Sistem Berkas:** Memverifikasi proses berjalan sebagai UID `10001` (`id -u`), memastikan penulisan ke direktori root gagal (`touch /unauthorized-write`), serta menguji direktori sementara `/tmp` tetap dapat ditulis dan dihapus.
* **Kapabilitas Kernel & Eskalasi Privilege:** Memeriksa `/proc/1/status` untuk memastikan `CapEff` bernilai `0000000000000000` (seluruh *capability* efektif dihapus) dan `NoNewPrivs` bernilai `1`.
* **Perlindungan Secret & Socket:** Memastikan `/run/secrets/app_secret` terbaca oleh aplikasi, tidak ada variabel `APP_SECRET` yang bocor di `env`, dan `/var/run/docker.sock` tidak terpasang di dalam kontainer.
* **Limit Sumber Daya, Healthcheck, & Registry Auth:** Memvalidasi pengaturan `Memory`, `NanoCpus`, `PidsLimit`, dan `ReadonlyRootfs` melalui `docker inspect`, mengecek respons sukses `/health`, serta memastikan akses anonim ke `https://localhost:5000/v2/` ditolak dengan kode status HTTP `401`.

### 2.15. Izin Eksekusi dan Validasi Statis

Tahap ini memberikan hak eksekusi pada skrip Bash dan memeriksa validitas sintaks seluruh berkas sebelum pembuatan aset maupun pembangunan *image* dilakukan:

```bash
chmod +x scripts/*.sh
for f in scripts/*.sh; do bash -n "$f"; done
python3 -m py_compile app/app.py
docker compose config --quiet
```

* `chmod +x scripts/*.sh` => memberikan izin *executable* pada keempat skrip otomatisasi di dalam folder `scripts/`.
* `bash -n scripts/*.sh` => memeriksa sintaks seluruh skrip Bash secara *dry-run* tanpa mengeksekusinya.
* `python3 -m py_compile app/app.py` & `docker compose config --quiet` => memastikan kode aplikasi Python bebas dari galat sintaks serta struktur YAML dan interpolasi variabel pada `compose.yaml` valid.

### 2.16. Buat Secret, Sertifikat TLS, dan Akun Registry

Tahap ini membangkitkan seluruh materi rahasia dan identitas kriptografi yang dibutuhkan sebelum layanan dijalankan:

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
./scripts/generate-registry-assets.sh
```

Verifikasi izin berkas dan masa berlaku sertifikat:

```bash
stat -c '%a %n' secrets secrets/app_secret.txt registry/certs/* registry/auth/*
openssl x509 -in registry/certs/domain.crt -noout -dates -ext subjectAltName
```

Output hasil verifikasi:

```text
700 secrets
444 secrets/app_secret.txt
644 registry/certs/domain.crt
600 registry/certs/domain.key
600 registry/auth/htpasswd

notBefore=Dec  7 17:10:21 2026 GMT
notAfter=Dec  7 17:10:21 2027 GMT
X509v3 Subject Alternative Name: 
    DNS:localhost, IP Address:127.0.0.1
```

* `openssl rand -hex 32 > secrets/app_secret.txt` & `chmod 600`/`444` => membuat nilai acak 256-bit untuk *secret* aplikasi dengan pembatasan akses berkas.
* `./scripts/generate-registry-assets.sh` => menghasilkan sertifikat TLS *self-signed* (`domain.crt`), kunci privat (`domain.key`), dan akun *registry* terenkripsi bcrypt (`htpasswd`).
* `openssl x509 -in registry/certs/domain.crt -noout -dates -ext subjectAltName` => memverifikasi masa berlaku 365 hari dan kecocokan SAN `localhost` serta `127.0.0.1`.

### 2.17. Batas Validasi TLS Docker Engine

Karena *registry* menggunakan sertifikat *self-signed*, sertifikat publik CA (`domain.crt`) harus didaftarkan ke *trust store* Docker daemon pada host agar perintah `docker login`, `push`, dan `pull` tidak ditolak akibat galat verifikasi `x509`:

* **Docker Engine Native Linux:** Menyalin `domain.crt` ke `/etc/docker/certs.d/localhost:5000/ca.crt` dan me-restart daemon melalui `sudo systemctl restart docker`.
* **Docker Engine Rootless Linux:** Menyalin `ca.crt` ke direktori pengguna `~/.config/docker/certs.d/localhost:5000/` dan me-restart layanan systemd level pengguna (`systemctl --user restart docker`).
* **Docker Desktop (Windows/macOS):** Menyalin `ca.crt` ke `~/.docker/certs.d/localhost:5000/` dan me-restart aplikasi Docker Desktop agar *trust store* diperbarui.

### 2.18. Build Image dan Jalankan Runtime

Tahap ini membangun *image* aplikasi yang telah diperkeras, menjalankan layanan `app` dan `registry`, serta memverifikasi respons awal aplikasi:

```bash
docker compose build --pull app
docker compose up -d app registry
docker compose ps
curl -fsS http://127.0.0.1:8088/ | python3 -m json.tool
```

Output hasil verifikasi endpoint:

```json
{
    "gid": 10001,
    "secret_mounted": true,
    "service": "pens-web",
    "status": "running",
    "uid": 10001
}
```

* `docker compose build --pull app` => membangun *image* `pens-web:1.0` menggunakan `app/Dockerfile` sambil menarik versi terbaru dari *base image* `python:3.11.16-slim`.
* `docker compose up -d app registry` & `docker compose ps` => menyalakan kontainer aplikasi dan *private registry* di latar belakang serta memastikan status keduanya aktif (`Up` / `healthy`).
* `curl -fsS http://127.0.0.1:8088/ | python3 -m json.tool` => menguji endpoint utama aplikasi dan memastikan output JSON menampilkan `uid: 10001`, `gid: 10001`, dan `secret_mounted: true`.

### 2.19. Jalankan Negative Test Hardening

Tahap ini menguji ketahanan konfigurasi *runtime* terhadap skenario pelanggaran keamanan dan menyimpan konfigurasi efektif kontainer sebagai bukti audit:

```bash
./scripts/verify-hardening.sh
```

Output hasil pengujian:

```text
[PASS] Proses aplikasi berjalan sebagai UID 10001.
[PASS] Penulisan ke filesystem root ditolak.
[PASS] tmpfs /tmp dapat digunakan aplikasi.
[PASS] Seluruh Linux capability efektif telah dihapus.
[PASS] NoNewPrivs aktif.
[PASS] Secret tersedia sebagai file read-only.
[PASS] Secret tidak diekspos sebagai APP_SECRET.
[PASS] Docker socket tidak tersedia di container aplikasi.
[PASS] Limit memory, CPU, PID, dan read-only rootfs aktif.
[PASS] Health endpoint aplikasi merespons sukses.
[PASS] Registry menolak akses anonim dengan HTTP 401.
[PASS] Total kontrol terverifikasi: 11
```

Ekspor konfigurasi efektif sebagai bukti audit tambahan:

```bash
docker inspect "$(docker compose ps -q app)" --format '{{json .HostConfig}}' > reports/app-hostconfig.json
docker image inspect pens-web:1.0 --format '{{json .Config}}' > reports/app-image-config.json
```

### 2.20. Pindai Image dan Tentukan Security Gate

Tahap ini mengaudit kerentanan paket, miskonfigurasi, serta kebocoran *secret* pada *image* dan berkas proyek sebelum *image* diizinkan masuk ke *registry*:

```bash
./scripts/scan-image.sh
cat reports/gate-status.txt
sha256sum --check reports/SHA256SUMS
```

Output hasil pemindaian pada pengujian:

```text
[BLOCKED] Temuan HIGH/CRITICAL yang dapat diperbaiki terdeteksi.
[INFO] Tinjau reports/trivy-gate.txt dan perbarui image.
```

* `./scripts/scan-image.sh` => menjalankan pemindaian Trivy pada arsip `pens-web-1.0.tar`, membangkitkan SBOM CycloneDX, serta mengevaluasi ambang batas kerentanan `HIGH`/`CRITICAL`.
* `cat reports/gate-status.txt` & `sha256sum --check reports/SHA256SUMS` => memeriksa keputusan *security gate* (`PASS` atau `BLOCKED`) dan memverifikasi keutuhan seluruh berkas laporan audit menggunakan checksum SHA-256.

### 2.21. Uji Registry dan Distribusikan Image

Tahap ini memverifikasi kontrol autentikasi pada *private registry* dan mendistribusikan *image* yang telah lulus *security gate*:

```bash
curl -s -o /dev/null -w 'HTTP %{http_code}\n' --cacert registry/certs/domain.crt https://localhost:5000/v2/
./scripts/push-registry.sh
```

Output pengujian:

```text
HTTP 401
[BLOCKED] Image belum lulus security gate.
```

* `curl -s -o /dev/null -w 'HTTP %{http_code}\n' --cacert registry/certs/domain.crt https://localhost:5000/v2/` => melakukan pengujian negatif untuk memastikan permintaan tanpa kredensial ke API Registry V2 ditolak dengan kode `HTTP 401`.
* `./scripts/push-registry.sh` => memblokir distribusi secara otomatis apabila *security gate* belum berstatus `PASS`, atau melakukan login terautentikasi, `push`, `pull`, dan perekaman katalog serta digest repositori apabila status gate sudah `PASS`.

### 2.22. Buktikan Secret Tidak Masuk Image

Tahap ini memastikan bahwa nilai maupun berkas *secret runtime* tidak tertanam secara permanen di dalam lapisan (*layer*) atau riwayat pembangunan *image*:

```bash
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt
grep -qF -f secrets/app_secret.txt reports/docker-history.txt && echo FAIL || echo PASS

docker run --rm -i --network none --entrypoint sh pens-web:1.0 \
  -c 'read -r s; grep -rqsF "$s" /app /opt /etc /usr/local && echo FAIL || echo PASS' \
  < secrets/app_secret.txt
```

Output hasil verifikasi:

```text
PASS
PASS
```

* `docker history --no-trunc pens-web:1.0` => memeriksa seluruh instruksi riwayat *layer image* secara lengkap untuk memastikan tidak ada argumen *build* atau perintah yang mengekspos nilai *secret*.
* `docker run --rm ...` => menjalankan kontainer sementara tanpa Compose untuk membuktikan bahwa berkas maupun nilai *secret* tidak tersimpan di dalam sistem berkas *image*.

### 2.23. Bersihkan Lingkungan Lab

Tahap akhir ini menghentikan seluruh layanan praktikum dan membersihkan sumber daya kontainer, jaringan, serta volume penyimpanan sementara setelah seluruh bukti audit dikumpulkan:

```bash
docker compose --profile tools down --remove-orphans
docker compose --profile tools down --volumes --remove-orphans
```

* `docker compose --profile tools down --remove-orphans` => menghentikan dan menghapus kontainer `app`, `registry`, dan kontainer alat bantu tanpa menghapus volume data *registry* maupun cache Trivy.
* `docker compose --profile tools down --volumes --remove-orphans` => membersihkan seluruh kontainer, jaringan internal, serta menghapus volume persisten `registry-data` dan `trivy-cache` secara menyeluruh (sementara berkas laporan audit di `reports/` tetap tersimpan di host).

---

## 3. EVALUASI DAN LATIHAN MANDIRI

1. **Mengapa root di container tetap berbahaya meskipun bukan selalu root host?**
   * Container berbagi kernel yang sama dengan host, sehingga tanpa *user namespace remapping*, UID 0 di dalam container tetap dikenali sebagai UID 0 oleh kernel. Jika terjadi celah *container escape* atau terdapat konfigurasi berisiko (seperti *bind mount* direktori host, mode `--privileged`, atau *Linux capabilities* berlebih), penyerang yang menguasai proses root di container dapat memodifikasi file sistem, membajak proses, hingga mengambil alih kendali penuh atas host.

2. **Apa kelemahan menyimpan secret pada environment variable?**
   * *Environment variable* mudah terekspos secara tidak sengaja karena nilainya dapat dibaca melalui perintah `docker inspect`, berkas `/proc/<pid>/environ`, maupun *crash dump* dan log diagnostik aplikasi. Selain itu, variabel lingkungan otomatis diwariskan ke seluruh proses anak (*child processes*) di dalam container, sehingga memperluas permukaan serangan dibandingkan mekanisme *file secret mount* seperti `/run/secrets/`.

3. **Bagaimana menentukan apakah CVE harus segera diperbaiki atau dapat ditoleransi sementara?**
   * Penentuan dilakukan melalui *triage* berbasis konteks risiko aplikasi, bukan sekadar melihat label *severity* (`HIGH`/`CRITICAL`) dari scanner:
     * **Segera diperbaiki:** Jika komponen yang rentan benar-benar digunakan oleh aplikasi, jalur kodenya dapat dijangkau (*reachable*) dari luar, tersedia eksploit publik, serta sudah ada *patch* resmi yang dapat diterapkan.
     * **Dapat ditoleransi sementara:** Jika belum ada *patch* resmi (*unfixed*), fungsi yang rentan tidak dieksekusi oleh aplikasi, atau sudah terlindungi oleh *compensating control* (seperti isolasi jaringan internal, *read-only filesystem*, dan *drop capabilities*), dengan syarat dicatat sebagai *exception* resmi yang memiliki pemilik (*owner*), alasan, dan batas waktu kedaluwarsa.

4. **Apa perbedaan registry private biasa dan registry dengan policy scanning gate?**
   * *Registry private* biasa hanya berfokus pada penyimpanan dan pembatasan akses distribusi *image* (autentikasi, otorisasi, dan TLS), sehingga setiap *image* yang di-*push* oleh pengguna terautentikasi akan langsung diterima tanpa pemeriksaan keamanan isi. Sebaliknya, *registry* dengan *policy scanning gate* menerapkan validasi otomatis (misalnya melalui Trivy) untuk memindai CVE, *misconfiguration*, atau *hardcoded secret* sebelum *image* dipromosikan atau ditarik—hanya *image* yang lulus kebijakan (`PASS`) yang diizinkan beredar, sedangkan yang melanggar ambang batas otomatis diblokir (`BLOCKED`).

5. **Mengapa Docker socket setara dengan akses administratif ke Docker host?**
   * Berkas `/var/run/docker.sock` adalah titik komunikasi utama menuju Docker daemon yang berjalan dengan hak akses root di host. Siapa pun atau container mana pun yang memiliki akses ke socket ini dapat memerintahkan daemon untuk membuat container baru dalam mode `--privileged`, memasang seluruh direktori root host (`/` -> `/host`) sebagai volume, maupun mengeksekusi perintah pada container lain yang secara praktis memberikan kendali penuh (*root-equivalent*) atas seluruh sistem host.

---

## 4. KESIMPULAN

Penerapan *defense-in-depth* pada lingkungan kontainer berhasil memperkecil *attack surface* aplikasi secara terukur mulai dari tahap pembangunan *image* hingga eksekusi *runtime*. Penggunaan *multi-stage build* serta penetapan pengguna *non-root* (`UID 10001`) memisahkan lingkungan kompilasi dari *runtime* dan membatasi hak akses proses di dalam kontainer. Kontrol *runtime hardening* pada Docker Compose—meliputi *read-only root filesystem*, direktori sementara `tmpfs` terbatas, penghapusan seluruh kapabilitas kernel (`cap_drop: ALL`), `no-new-privileges`, pembatasan sumber daya (CPU, memori, dan *PID*), serta injeksi *secret* melalui berkas `/run/secrets/app_secret`—terbukti efektif melalui rangkaian *negative test* (`verify-hardening.sh`) dan inspeksi *layer* bahwa sistem menolak penulisan ilegal maupun kebocoran kredensial ke dalam *image* dan variabel lingkungan.

Pada aspek rantai pasok dan distribusi artefak, integrasi Trivy dan *private registry* membentuk mekanisme kendali rilis yang terverifikasi. Pemindaian arsip *image* secara luring menggunakan Trivy berhasil mengaudit kerentanan paket, miskonfigurasi, kebocoran *secret*, serta menghasilkan *Software Bill of Materials* (SBOM) berformat CycloneDX tanpa mengekspos `/var/run/docker.sock` ke kontainer pemindai. Penerapan *security gate* memastikan hanya *image* yang bebas dari kerentanan `HIGH` dan `CRITICAL` yang dapat dipromosikan ke *private registry* lokal, sementara konfigurasi TLS dan autentikasi `htpasswd` bcrypt pada *registry* terbukti menolak akses anonim (`HTTP 401`) dan menjamin distribusi *image* terautentikasi berdasarkan *digest* yang konsisten.