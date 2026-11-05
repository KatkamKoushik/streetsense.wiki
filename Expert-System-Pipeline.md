# Selective Multi-Expert System & Evidence Fusion

Rather than executing a monolithic deep neural network across all camera frames and sensor streams, StreetSense implements an **evidence-driven multi-expert architecture**. Inexpensive deterministic baseline specialists run continuously; compute-heavy modalities are invoked only when justified by anomalous kinetic triggers.

---

## 1. Multi-Tier Expert Hierarchy

```mermaid
graph TD
    Raw["Raw Sensor Inputs (Acc, Gyro, Mag, Light, GPS)"] --> L0["Level 0: SensorQualityExpert"]
    L0 -->|Quality >= 0.70| L1["Level 1: MotionExpert"]
    L0 -->|Quality < 0.70| Degraded["Degraded Quality Tagging"]

    L1 -->|Magnitude < 24.5 m/s²| Idle["Low-Power Idle State"]
    L1 -->|Magnitude >= 24.5 m/s² (Kinetic Shock)| Escalate["Escalate to Tier 2 Specialists"]

    Escalate --> L2Loc["Level 2: LocationExpert"]
    Escalate --> L2Lux["Level 2: IlluminationExpert"]
    Escalate --> L2Vis["Level 2: ObjectExpert (Vision)"]

    L1 --> L3Fusion["Level 3: Multi-Modal Evidence Fusion"]
    L2Loc --> L3Fusion
    L2Lux --> L3Fusion
    L2Vis --> L3Fusion

    L3Fusion --> L3Arb["Level 3: Conflict Arbitration Engine"]
    L3Arb --> L3Reason["Level 3: Local Reasoning Expert"]
    L3Arb --> Haptics["Trigger Local Haptics"]
    L3Arb --> Broadcast["Emit Over WSS to Gateway"]
```

---

## 2. Standardized Expert Tiers

### Level 0: SensorQualityExpert
- **Function**: Assesses hardware accuracy flags, timestamp jitter, and sample variance.
- **Output**: Returns a reliability metric in the range $[0.0, 1.0]$. If quality drops below 0.70, downstream decisions are penalized or tagged with degraded confidence.

### Level 1: MotionExpert
- **Function**: Calculates 3D Euclidean kinetic magnitude:
  $$a_{\text{mag}} = \sqrt{a_x^2 + a_y^2 + a_z^2}$$
- **Threshold**: Normal walking baseline produces $9.8 \pm 4.0\text{ m/s}^2$. A kinetic spike exceeding $24.5\text{ m/s}^2$ ($\approx 2.5g$) generates a `PEDESTRIAN_FALL` candidate evidence item and triggers Level 2 escalation.

### Level 2: LocationExpert
- **Function**: Evaluates GPS accuracy fences, satellite count, and Doppler velocity profiles.
- **Classification**: Stationary ($\le 0.5\text{ m/s}$), Pedestrian ($0.5 - 3.0\text{ m/s}$), or Vehicular ($> 7.0\text{ m/s}$).

### Level 2: IlluminationExpert
- **Function**: Assesses ambient lux from the device photodiode.
- **Classification**: Pitch Black ($< 1\text{ lux}$), Low Light ($< 10\text{ lux}$), Indoor ($10 - 500\text{ lux}$), or Bright Daylight ($> 1,000\text{ lux}$).

### Level 2: ObjectExpert (Vision)
- **Function**: On-device object detection analyzing hazard proximity.
- **Zero-Mock Policy**: In the absence of loaded neural weights, this expert returns `ExecutionStatus.UNAVAILABLE` with setup prerequisites rather than fabricating fake bounding boxes.

---

## 3. 8-Factor Evidence Fusion Formula

The `EvidenceFusionEngine` fuses corroborating evidence across independent modalities to calculate an overall decision confidence score:

$$C_{\text{final}} = \frac{1}{\sum w_i} \sum_{i=1}^8 w_i \cdot c_i$$

Where the 8 evaluated factors are:
1. **Prediction Confidence ($c_1$)**: Individual expert output confidence.
2. **Input Sensor Quality ($c_2$)**: Physical hardware accuracy score from Level 0.
3. **Temporal Consistency ($c_3$)**: Evidence persistence over consecutive sliding-window ticks.
4. **Sensor Reliability ($c_4$)**: Long-term hardware health and variance history.
5. **Cross-Expert Agreement ($c_5$)**: Degree of consensus among concurrently executed experts.
6. **Geometric Consistency ($c_6$)**: Spatial sanity check (e.g., GPS speed vs accelerometer integration).
7. **Evidence Quality ($c_7$)**: Absence of sensor glitching or extreme sample dropouts.
8. **Arbitration Agreement ($c_8$)**: Resolution metric from the conflict arbitration engine.

---

[Back to Wiki Home](Home)
