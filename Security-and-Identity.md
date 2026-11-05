# Security Architecture & Identity Management

StreetSense operates under a zero-trust model: **no unauthenticated device messages are ever accepted, and arbitrary token issuance is cryptographically prevented.**

---

## 1. Authentication & Key Lifecycle Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Provisioning Admin
    participant Edge as Android Edge Client
    participant Backend as FastAPI Gateway
    participant DB as SQL Database
    participant Console as Web Console Operator

    Admin->>Backend: POST /api/v1/devices/provision (X-Provisioning-Key)
    Backend->>Backend: Generate cryptographically secure 256-bit secret
    Backend->>DB: Store DeviceModel with bcrypt verifier hash (status: ACTIVE)
    Backend-->>Admin: Return device_id and device_secret once

    Edge->>Backend: POST /api/v1/auth/token {device_id, api_key: device_secret}
    Backend->>DB: Verify bcrypt hash & confirm status == ACTIVE
    Backend-->>Edge: Issue signed JWT (aud: streetsense:telemetry, scope: device:telemetry)

    Console->>Backend: POST /api/v1/auth/console-token (X-Console-Key)
    Backend-->>Console: Issue signed JWT (aud: streetsense:console, scope: console:observe)
```

---

## 2. Cryptographic Controls

### 2.1 Password Verifier Storage
- Device API secrets are never stored in plaintext or reversible encryption.
- Stored as `bcrypt` salted password hashes. Even full database exposure prevents an attacker from extracting plaintext device secrets.

### 2.2 Key Rotation & Revocation
- **Rotation (`POST /api/v1/devices/{device_id}/rotate-key`)**: Devices can rotate their secret key upon proving possession of their current key.
- **Revocation (`POST /api/v1/devices/{device_id}/revoke`)**: Administrators can immediately mark any device as `REVOKED`. The gateway terminates any active WebSocket connections for that device and denies all future token requests with HTTP 403.

### 2.3 Strict Fail-Closed Staging & Production
In `staging` and `production` environments:
- The configuration engine checks `JWT_SECRET`, `DEVICE_PROVISIONING_KEY`, and `CONSOLE_API_KEY`.
- If keys are missing, under 32 characters, or match development defaults, the backend throws an exception and halts immediately.

---

## 3. Real-Time WebSocket Guardrails

Before accepting telemetry frames, the gateway applies strict integrity and security checks:

```mermaid
flowchart TD
    Connect["Client Connects to /ws/telemetry"] --> AuthCheck{"Authenticated via Header, Protocol, or First Frame?"}
    AuthCheck -- No --> Timeout["Close 4401 (Auth Timeout)"]
    AuthCheck -- Yes --> Verify["Verify Signature, Issuer, Audience & Device ACTIVE Status"]
    Verify -- Failed --> CloseAuth["Close 4401 / 4403"]
    Verify -- Success --> Accept["Connection Accepted (auth.success)"]

    Accept --> Read["Read Incoming Message Frame"]
    Read --> GateSize{"Frame Size <= 64 KB?"}
    GateSize -- No --> DropSize["Close 4413 (Payload Too Large)"]
    GateSize -- Yes --> GateRate{"Rate <= 1200 msg/min (20 Hz)?"}
    GateRate -- No --> DropRate["Close 4429 (Rate Limit Exceeded)"]
    GateRate -- Yes --> GateSchema{"Valid WsMessageEnvelope Schema?"}
    GateSchema -- No --> DropSchema["Close 4400 (Malformed Schema)"]
    GateSchema -- Yes --> GateSubject{"envelope.device_id == token.subject?"}
    GateSubject -- No --> DropSpoof["Close 4403 (Identity Mismatch)"]
    GateSubject -- Yes --> GateSkew{"Clock Skew <= 300s?"}
    GateSkew -- No --> DropSkew["Send Error 4400 (Timestamp Skew)"]
    GateSkew -- Yes --> GateSeq{"sequence_number > previous seen?"}
    GateSeq -- No --> DropReplay["Send Error 4409 (Non-Monotonic Sequence)"]
    GateSeq -- Yes --> GateSession{"Session exists & belongs to device?"}
    GateSession -- No --> DropSession["Send Error 4400 (Invalid Session)"]
    GateSession -- Yes --> Commit["Transactional Persistence to DB"]
    Commit --> Broadcast["Broadcast to Observers (console:observe)"]
```

---

## 4. Privacy & Readiness Semantics

1. **Location Redaction in Logs**: GPS latitude and longitude are truncated to 2 decimal places in application logs (`redact_location`), obscuring exact coordinates.
2. **Data Retention Pruning (`purge_expired_records`)**: Raw sensor ticks and fine-grained breadcrumbs older than the retention period are purged from the database.
3. **Accurate Readiness Probe (`/ready`)**: Runs a live `SELECT 1` database query and schema check (`SELECT count(*) FROM devices`), returning HTTP 503 if disconnected.

---

[Back to Wiki Home](Home)
