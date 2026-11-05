# System Architecture & Component Interaction

StreetSense coordinates three core tiers:
1. **Android Edge Sensing Client** (Native Kotlin, CameraX, Room, Jetpack Compose)
2. **FastAPI Gateway & Persistence Engine** (Python 3.12, SQLAlchemy 2.0 Async, SQLite / PostGIS)
3. **Web Observation Console** (React 18, Vite, TypeScript, Canvas 2D)

---

## 1. High-Level System Flowchart

```mermaid
flowchart TD
    subgraph MobileEdge["Android Edge Client (Physical Mobile Phone)"]
        Sensors["Sensors: IMU (50Hz), Light, GPS, Camera"] --> Normalizer["Sensor Normalizer & Ring Buffer"]
        Normalizer --> Router["Selective Capability Router"]
        Router --> Level0["Level 0: SensorQualityExpert"]
        Router --> Level1["Level 1: MotionExpert"]
        Level1 -->|Shock >= 24.5 m/s²| Level2["Level 2: Location, Light, Vision"]
        Level1 -->|Routine Motion| IdleMode["Sleep / Energy Saver"]
        Level2 --> Fusion["Level 3: Multi-Modal Evidence Fusion"]
        Level1 --> Fusion
        Fusion --> Arbitration["Level 3: Conflict Arbitration"]
        Arbitration --> Reasoning["Level 3: Local Reasoning"]
        Arbitration --> Haptics["Instant Haptic Feedback"]
        Arbitration --> RoomDB["Offline Room SQLite Storage"]
        Arbitration --> OkHttpWs["OkHttp Secure WebSocket Client"]
    end

    subgraph BackendGateway["FastAPI Real-Time Gateway"]
        OkHttpWs --> WsIngress["/ws/telemetry (Authenticated WSS Ingress)"]
        WsIngress --> Guardrails["Ingress Guardrails: Monotonic Seq, 64KB, Rate Limit, Skew"]
        Guardrails --> TxPersist["Transactional Persistence"]
        TxPersist --> DB[("Database: SQLite / PostgreSQL")]
        TxPersist --> WsEgress["/ws/console (Authenticated Broadcast Egress)"]
    end

    subgraph ConsoleTier["Web Observation Console"]
        WsEgress --> WebClient["Browser WebSocket Client"]
        WebClient --> Canvas["Real-time 60 FPS IMU Waveform Canvas"]
        WebClient --> AlertFeed["Live Hazard Incident Feed & Map"]
    end
```

---

## 2. Component Breakdown

### Tier 1: Mobile Edge Client
- **Sensor Collection**: Implemented via Android `SensorEventListener` and `LocationListener`. Samples tri-axial accelerometer, gyroscope, magnetometer, ambient light, and GPS fine coordinates.
- **Volatile Ring Buffer**: Stores recent sensor frames in memory-only arrays (5-second window), avoiding disk writes during steady-state walking.
- **Capability-Driven Selective Router**: Executes inexpensive mathematical specialists ($L_0$ and $L_1$) on every tick. Activates $L_2$ neural models only upon kinetic deceleration spikes.
- **Offline Persistence**: If disconnected from the server, incidents are persisted to local Android Room SQLite and automatically re-transmitted upon reconnection.

### Tier 2: Real-Time Gateway & Backend
- **Asynchronous Execution**: Built on FastAPI and AnyIO, supporting concurrent bi-directional WebSocket streams.
- **Zero-Trust Access Control**: JWT validation checks token audience (`streetsense:telemetry`), subject binding, and active device status verifiers.
- **Integrity Validation**: Evaluates timestamp clock skew (300-second window), sliding-window rate limits (1200 msgs/min), 64KB envelope caps, and strictly monotonic sequence numbers.
- **Transactional Persistence**: Records are committed to SQL tables before downstream broadcast to observers.

### Tier 3: Web Observation Console
- **Sub-Millisecond UI Refresh**: React 18 single-page dashboard with raw HTML5 Canvas 2D telemetry rendering.
- **Audience Scope Isolation**: Connects to `/ws/console` using an operator token possessing `console:observe` scope.
- **Auditable Evidence Inspection**: Operators inspect full multi-modal confidence breakdowns and human-readable reasoning explanations for every incident.

---

[Back to Wiki Home](Home)
