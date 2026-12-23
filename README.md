# Predictive Maintenance — Pipeline CI/CD Pelatihan Model & Docker Delivery

Repositori ini mengotomatisasi proses *retraining* model *Predictive Maintenance* menggunakan **MLflow Project** dan **GitHub Actions**, mengarsipkan artefak pelatihan, lalu membangun serta mempublikasikan Docker image siap produksi (`alfdmsr/predictive-maintenance:latest`) ke **Docker Hub**.

---

## Latar Belakang & Permasalahan

Pelatihan ulang model secara manual rentan terhadap perbedaan versi library (*environment drift*), proses *packaging* yang lambat, serta keterlambatan distribusi model terbaru ke layanan *serving*.

Pipeline CI/CD di repositori ini menstandarisasi pelatihan ulang model menggunakan `MLProject` dan otomatis mengemas model terlatih menjadi container HTTP API yang konsisten setiap kali ada perubahan kode atau dataset di branch `main`.

---

## Alur Kerja CI/CD

Workflow [`.github/workflows/mlproject-ci.yml`](.github/workflows/mlproject-ci.yml) berjalan otomatis pada `push` ke branch `main` maupun pemicu manual (`workflow_dispatch`):

```text
Push / Manual Trigger
        │
        ▼
[1] Setup Python 3.12.7 & Dependensi (MLflow 2.19.0, Scikit-Learn, Pandas, NumPy)
        │
        ▼
[2] Retraining Model via `mlflow run MLProject --env-manager=local`
        │
        ▼
[3] Ekstraksi `run_id` Terbaru & Upload Artefak Model ke GitHub Actions Artifacts
        │
        ▼
[4] Build Docker Image via `mlflow models build-docker --env-manager local`
        │
        ▼
[5] Login, Tag, & Push Image ke Docker Hub (`alfdmsr/predictive-maintenance:latest`)
```

---

## Struktur Repositori

```text
Workflow-CI/
├── .github/
│   └── workflows/
│       └── mlproject-ci.yml                       # Pipeline GitHub Actions CI/CD
├── docker-hub.txt                                 # Tautan Docker Hub image hasil build
└── MLProject/
    ├── MLProject                                  # Definisi entry point & parameter pelatihan
    ├── conda.yaml                                 # Spesifikasi environment Python 3.12.7 & dependensi
    ├── modelling.py                               # Script training RandomForest + MLflow logging
    └── ai4i2020_preprocessing/
        └── ai4i2020_preprocessed.csv              # Dataset sensor siap latih (10.000 x 9)
```

### Konfigurasi Secrets (Untuk Menjalankan CI pada Fork/Repo Sendiri)
Tambahkan 2 *Repository Secrets* di **Settings → Secrets and variables → Actions**:
- `DOCKER_USERNAME`: Username akun Docker Hub.
- `DOCKER_PASSWORD`: Personal Access Token Docker Hub (*Read & Write*).

---

## Cara Menjalankan Secara Lokal (Linux & Windows)

### Prasyarat
- **Python `3.12.7`** (disarankan menggunakan [`uv`](https://docs.astral.sh/uv/) atau Miniconda)
- **Docker** (Docker Engine di Linux atau Docker Desktop di Windows)
- **Git**

### Opsi 1 — Langsung Menjalankan Model Serving dari Docker Hub (Tercepat)
Berlaku sama di **Linux & Windows**:
```bash
docker pull alfdmsr/predictive-maintenance:latest
docker run -d --name predictive-maintenance-serving -p 5005:8080 alfdmsr/predictive-maintenance:latest
```

Uji *health check* dan kirim 1 contoh request inferensi:

#### Linux (Bash / Zsh)
```bash
# Cek status API
curl -i http://127.0.0.1:5005/ping

# Uji prediksi 1 sampel data sensor
curl -X POST http://127.0.0.1:5005/invocations \
  -H "Content-Type: application/json" \
  -d '{
    "dataframe_split": {
      "columns": ["type", "air_temperature", "process_temperature", "rotational_speed", "torque", "tool_wear", "temp_diff", "power"],
      "data": [[1, -0.95, -0.94, 0.06, 0.28, -1.69, 0.50, 0.63]]
    }
  }'
```

#### Windows (PowerShell)
```powershell
# Cek status API
Invoke-WebRequest http://127.0.0.1:5005/ping

# Uji prediksi 1 sampel data sensor
$body = @{
  dataframe_split = @{
    columns = @("type", "air_temperature", "process_temperature", "rotational_speed", "torque", "tool_wear", "temp_diff", "power")
    data    = @(@(1, -0.95, -0.94, 0.06, 0.28, -1.69, 0.50, 0.63))
  }
} | ConvertTo-Json -Depth 4

Invoke-RestMethod -Uri "http://127.0.0.1:5005/invocations" -Method Post -ContentType "application/json" -Body $body
```

---

### Opsi 2 — Menjalankan Retraining `MLProject` Secara Lokal

1. **Clone repositori:**
   ```bash
   git clone https://github.com/alfdmsr/Workflow-CI_Alif-Masrur.git
   cd Workflow-CI_Alif-Masrur
   ```
2. **Setup environment:**
   - **Linux (Bash / Zsh):**
     ```bash
     uv venv --python 3.12.7 .venv
     source .venv/bin/activate
     uv pip install mlflow==2.19.0 pandas numpy scikit-learn matplotlib
     ```
   - **Windows (PowerShell):**
     ```powershell
     uv venv --python 3.12.7 .venv
     .venv\Scripts\Activate.ps1
     uv pip install mlflow==2.19.0 pandas numpy scikit-learn matplotlib
     ```
3. **Jalankan MLflow Project** (sama di Linux & Windows):
   ```bash
   mlflow run MLProject --env-manager=local --experiment-name "Predictive_Maintenance_CI"
   ```
   *(Anda juga bisa menyesuaikan hyperparameter lewat parameter `-P`, misalnya: `mlflow run MLProject --env-manager=local -P n_estimators=300 -P max_depth=15`.)*

---

## Tautan Terkait
- **Docker Hub Image:** https://hub.docker.com/r/alfdmsr/predictive-maintenance
- **Repositori Data Pipeline & EDA:** https://github.com/alfdmsr/Eksperimen_SML_Alif-Masrur
- **Remote MLflow Experiments (DagsHub):** https://dagshub.com/alfdmsr/MSML_Predictive_Maintenance/experiments
