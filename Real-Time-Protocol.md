# Real-Time WebSocket Protocol Specification

## 1. Transport Overview

The StreetSense real-time transport enables low-latency, bidirectional telemetry and event streaming:
- **Mobile Edge Clients**: Ingests sensor status, device health, and edge-fused hazard events over `/ws/telemetry`.
- **Observation Consoles**: Streams real-time incidents and telemetry to web operators over `/ws/console`.
- **Wire Protocol**: Standard RFC 6455 WebSocket over TLS (`wss://`).

---

## 2. Authentication Handshake Modes

The gateway supports three transport authentication options:

1. **HTTP Authorization Header**:
   ```http
   Authorization: Bearer <JWT_ACCESS_TOKEN>
   ```
2. **WebSocket Subprotocol Header**:
   ```http
   Sec-WebSocket-Protocol: bearer.<JWT_ACCESS_TOKEN>
   ```
3. **First-Frame JSON Handshake (Browsers)**:
   Connect directly and transmit the authentication frame within 5.0 seconds:
   ```json
   {
     "event_type": "auth",
     "token": "<JWT_ACCESS_TOKEN>"
   }
   ```
   Gateway responds with:
   ```json
   {
     "event_type": "auth.success",
     "status": "authenticated",
     "subject": "device_identifier"
   }
   ```

---

## 3. Canonical Envelope Schema

Every frame transmitted over `/ws/telemetry` adheres to `WsMessageEnvelope`:

```json
{
  "message_id": "msg_1728143523000",
  "correlation_id": "corr_849102",
  "session_id": "sess_849102",
  "device_id": "pixel_8_pro_edge_01",
  "timestamp_ns": 1728143523000000000,
  "event_type": "event.detected",
  "sequence_number": 42,
  "payload": {
    "event": {
      "event_id": "evt_fall_001",
      "session_id": "sess_849102",
      "timestamp_ns": 1728143523000000000,
      "category": "PEDESTRIAN_FALL_OR_IMPACT",
      "severity": "HIGH_RISK",
      "confidence_breakdown": {
        "prediction_confidence": 0.92,
        "input_quality": 0.95,
        "temporal_consistency": 0.88,
        "sensor_reliability": 0.99,
        "cross_expert_agreement": 0.90,
        "geometric_consistency": 0.85,
        "evidence_quality": 0.92,
        "final_decision_confidence": 0.91
      },
      "contributing_evidence_ids": ["ev_accel_peak", "ev_impact_shock"],
      "explanation": "High kinetic deceleration spike detected by MotionExpert.",
      "haptic_pattern": "STRONG_DOUBLE_PULSE",
      "is_dismissed": false
    }
  }
}
```

---

## 4. Ingress Allowlist & Guardrails

### Approved Event Types:
- `sensor.status`: Sensor availability matrix and snapshot readings.
- `device.status`: Hardware battery, thermal state, and network type.
- `expert.completed`: Intermediate expert outcome.
- `inference.completed`: End-to-end edge pipeline inference outcome.
- `event.detected`: Deterministic decision engine confirmed hazard event.
- `alert.triggered`: Edge alerted user via Haptic/Audio/HUD.
- `heartbeat.ping`: Bidirectional liveness probe (receives `heartbeat.pong`).

### Guardrail Error Codes:
| Code | Error Condition | Gateway Action |
| :--- | :--- | :--- |
| `4413` | Frame size exceeds 64 KB limit | Closes socket |
| `4429` | Rate limit exceeds 1200 msgs/min (20 Hz) | Closes socket |
| `4400` | Malformed JSON or schema validation failure | Closes socket |
| `4403` | `envelope.device_id != token.subject` (Identity spoofing) | Closes socket |
| `4400` | Clock skew exceeds 300 seconds | Drops frame, emits error |
| `4409` | `sequence_number <= previous seen` (Replay / Out-of-order) | Drops frame, emits error |
| `4400` | Session not found or does not belong to sending device | Drops frame, emits error |

---

[Back to Wiki Home](Home)
