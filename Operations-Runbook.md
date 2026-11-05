# Operations & Deployment Runbook

## 1. System Requirements

- **Python**: 3.12+
- **Node.js**: 20+ LTS / npm 10+
- **Android Development**: Android Studio with Android SDK API 34+ and JDK 17
- **Database**: SQLite with aiosqlite (Local development) or PostgreSQL 16 with PostGIS (Production)

---

## 2. Quickstart Deployment Workflow

```mermaid
flowchart LR
    A["Configure backend/.env"] --> B["Start FastAPI Gateway"]
    B --> C["Start Web Console"]
    C --> D["Provision Device (POST /provision)"]
    D --> E["Acquire Token (POST /token)"]
    E --> F["Connect WSS Telemetry Stream"]
```

### Step 1: Start FastAPI Gateway
```bash
cd backend
python -m venv .venv

# Activate Virtual Environment
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
python -m uvicorn app.main:app --port 8000 --reload
```
- API Docs: `http://localhost:8000/docs`
- Health Probe: `http://localhost:8000/health`
- Readiness Probe: `http://localhost:8000/ready`

### Step 2: Launch Web Observation Console
```bash
cd web-console
npm install
npm run dev
```
Dashboard is live at `http://localhost:5173`.

### Step 3: Run Live Pipeline Verification
Verify end-to-end device provisioning, token issuance, session registration, and telemetry broadcast:
```bash
python verify_live_stream.py
```

---

## 3. Device Provisioning & Key Lifecycle Operations

### Provision a New Field Device
```bash
curl -X POST http://localhost:8000/api/v1/devices/provision \
  -H "X-Provisioning-Key: streetsense_dev_provisioning_master_key_32c" \
  -H "Content-Type: application/json" \
  -d '{
    "device_id": "field_unit_01",
    "name": "Field Unit Alpha",
    "model": "Pixel 8 Pro",
    "os_version": "Android 14"
  }'
```

### Rotate Device Secret
```bash
curl -X POST http://localhost:8000/api/v1/devices/field_unit_01/rotate-key \
  -H "Content-Type: application/json" \
  -d '{
    "current_secret": "<CURRENT_SECRET>"
  }'
```

### Immediately Revoke a Compromised Device
```bash
curl -X POST http://localhost:8000/api/v1/devices/field_unit_01/revoke \
  -H "X-Provisioning-Key: streetsense_dev_provisioning_master_key_32c"
```

---

[Back to Wiki Home](Home)
