# Hardware Verification & Field Protocol

## 1. Hardware Specifications & Prerequisites

### Mobile Edge Requirements
- **OS Version**: Android 14+ (API Level 34)
- **Reference Target**: Google Pixel 7 / 8 / 9 Pro or equivalent mobile hardware with dedicated NPU / GPU compute.
- **Sensor Manifest**:
  - Tri-axial Accelerometer & Gyroscope ($\ge 50\text{ Hz}$ sampling rate)
  - Ambient Light Photodiode
  - GNSS / GPS Receiver with Fine Location support
  - Wide-Angle Camera ($\ge 30\text{ FPS}$ preview feed)
  - Linear Resonant Haptic Actuator

---

## 2. 13 Live Operational Verification Scenarios

```mermaid
flowchart TD
    S1["1. Launch Application"] --> S2["2. Grant Runtime Permissions"]
    S2 --> S3["3. Tap Start Sensing"]
    S3 --> S4["4. Normal Walking Motion"]
    S4 --> S5["5. Rotate Device"]
    S5 --> S6["6. Cover Light Sensor"]
    S6 --> S7["7. Move Outdoors"]
    S7 --> S8["8. Kinetic Shock Trigger (>= 2.5g)"]
    S8 --> S9["9. Real-time Haptic Feedback"]
    S9 --> S10["10. WSS Ingress to Gateway"]
    S10 --> S11["11. Transactional SQL Persistence"]
    S11 --> S12["12. Web Console Broadcast"]
    S12 --> S13["13. Offline Queue & Reconnect Sync"]
```

| Step | Test Action | Expected System Behavior |
| :---: | :--- | :--- |
| **1** | Launch App | Jetpack Compose HUD renders clean UI without crashes. |
| **2** | Grant Permissions | System camera, location, and activity tracking permissions active. |
| **3** | Start Sensing | Sensor listeners register and begin filling memory ring buffer. |
| **4** | Routine Motion | Tri-axial accelerometer samples ($9.8 \pm 4.0\text{ m/s}^2$). Level 1 motion expert reports normal walking; Level 2 experts remain idle. |
| **5** | Rotate Phone | Gyroscope orientation matrix updates cleanly in memory buffer. |
| **6** | Cover Light Sensor | Ambient photodiode reading drops $< 10\text{ lux}$; Level 2 illumination expert classifies as low light. |
| **7** | Move Outdoors | GNSS acquires satellite lock with fine accuracy. |
| **8** | Kinetic Shock Trigger | Rapid shake or deceleration exceeds $24.5\text{ m/s}^2$ ($> 2.5g$). Router escalates to Level 2 and Level 3 fusion. |
| **9** | Haptic Feedback | Device linear actuator pulses warning waveform pattern. |
| **10**| WebSocket Ingress | Authenticated frame arrives at `/ws/telemetry` with valid sequence number. |
| **11**| SQL Persistence | Event is transactionally committed to `events` table in SQLite/PostgreSQL. |
| **12**| Console Broadcast | Incident card appears live on Web Observation Console dashboard with evidence citations. |
| **13**| Network Disconnect & Reconnect | Severing network causes events to queue locally in Android Room SQLite. Restoring network flushes queue idempotently with sequence numbers preserved. |

---

[Back to Wiki Home](Home)
