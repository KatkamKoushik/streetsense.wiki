# Welcome to the StreetSense Wiki

StreetSense is an edge-first, real-time activity and environmental sensing platform designed for pedestrian safety and intelligent alerting. It transforms standard mobile hardware into an adaptive sensing system that continuously leverages cheap physical evidence and activates compute-heavy AI specialists only when justified by anomalous kinetic or perceptual evidence.

---

## Technical Knowledge Base

Explore the complete architecture, protocol specifications, security guardrails, and deployment guides below:

```mermaid
flowchart LR
    A["Physical Sensors (IMU, Lux, GPS, Camera)"] --> B["On-Device Selective Router"]
    B --> C["Deterministic Level 0 & 1 Baseline"]
    C -->|Kinetic Anomaly| D["Level 2 Heavy AI Specialists"]
    C -->|Routine Motion| E["Low-Power Sleep / Idle"]
    D --> F["Level 3 Evidence Fusion & Arbitration"]
    F --> G["Local Waveform Haptics"]
    F --> H["Authenticated WSS Telemetry Gateway"]
    H --> I["Web Observation Console"]
```

### Core Documentation Modules

| Section | Description |
| :--- | :--- |
| **[System Architecture](Architecture)** | End-to-end design, data flow, component interactions, and multi-tier decoupling. |
| **[Expert System & Evidence Fusion](Expert-System-Pipeline)** | Selective capability routing, deterministic specialists, 8-factor confidence formula, and arbitration. |
| **[Security & Identity Management](Security-and-Identity)** | Cryptographic provisioning, `bcrypt` verifiers, JWT scope matrix, WebSocket gates, and location privacy. |
| **[Real-Time WebSocket Protocol](Real-Time-Protocol)** | Envelope wire schemas, monotonic sequence numbers, sliding-window rate limiters, and error taxonomy. |
| **[Operations & Deployment Runbook](Operations-Runbook)** | Setup instructions, environment variables, live verification scripts, and production deployment. |
| **[Hardware Verification Guide](Hardware-Verification-Guide)** | Hardware requirements, physical calibration parameters, and operational validation protocols. |

---

## Key Platform Tenets

1. **Evidence-First Multi-Expert Orchestration**: Avoids continuous battery-draining neural inference by using continuous cheap physical sensors to gate expensive models.
2. **Deterministic Baseline Safety**: Baseline motion evaluation and haptic triggers occur within milliseconds on-device, independent of cloud availability.
3. **Strict Zero-Mock Transparency**: No fabricated telemetry, dummy IMU signals, or synthetic bounding boxes. If model weights or sensors are absent, the pipeline tags the state and degrades gracefully.
4. **Zero-Trust Identity**: Every ingress frame is authenticated, verified against device status verifiers, and bound to the authenticated subject before ingestion or broadcast.

---

[Return to StreetSense Repository](https://github.com/KatkamKoushik/streetsense)
