# 08. IoT Medical Sensors & Telemetry Gateway

The **IoT Medical Sensors Gateway** connects physical and edge health devices—including bedside pulse oximeters, smart blood pressure monitors, continuous glucose monitors (CGM), and digital spirometers—to the central MediPredict AI intelligence pipeline via secure, anti-replay verified ingestion channels.

---

## 1. Unified Sensor Ingestion Topology (Diagram 17)

```mermaid
flowchart TD
    subgraph Devices["Medical Sensor Hardware"]
        POX["Pulse Oximeter (SpO2 & Pulse)"]
        BPM["Digital BP Cuff (Systolic/Diastolic)"]
        CGM["Continuous Glucose Monitor (Intercellular)"]
        TEMP["Infrared Thermometer"]
    end

    subgraph Transport["Transport Protocols"]
        BLE["Bluetooth Low Energy (GATT Service)"]
        MQTT["MQTT Broker (TLS 1.3 / Port 8883)"]
        HTTP["REST Ingestion Endpoint (/api/v1/ingestion/sensor)"]
    end

    Devices --> Transport

    subgraph Security["Ingestion Security Gateway"]
        TIMESTAMP["Anti-Replay Timestamp Validator<br/>(Rejects payloads > 7d old or > 15m in future)"]
        DEV_OWN["Device Ownership Barrier<br/>(Verifies device belongs to authenticated patient)"]
        DEDUP["Deduplication Cache<br/>(Suppresses duplicate hardware re-transmissions)"]
    end

    Transport --> Security

    subgraph Processing["Processing & Storage"]
        ANOMALY["Physiological Threshold Filter"]
        TIME_SERIES["Time-Series Ingestion (PostgreSQL / Timescale)"]
        SOCKET["WebSocket Real-Time Dashboard Broadcaster"]
    end

    Security --> Processing
```

---

## 2. Ingestion Security & Anti-Replay Sequence (Diagram 18)

```mermaid
sequenceDiagram
    autonumber
    participant Sensor as Medical Sensor Gateway
    participant Ingress as FastAPI Ingestion Router
    participant TimeCheck as Anti-Replay Guard
    participant DB as PostgreSQL (sensor_measurements)
    participant WS as WebSocket Hub

    Sensor->>Ingress: POST /api/v1/ingestion/sensor [Device Key + Payload]
    Ingress->>TimeCheck: Verify timestamp (ts) against UTC clock
    
    alt Payload timestamp > 15 minutes in future (Clock Drift / Tampering)
        TimeCheck-->>Ingress: 400 Bad Request ("Timestamp in the future")
        Ingress-->>Sensor: Reject Payload
    else Payload timestamp > 7 days old (Stale Replay Attack)
        TimeCheck-->>Ingress: 400 Bad Request ("Telemetry payload expired")
        Ingress-->>Sensor: Reject Payload
    else Timestamp within Valid Window
        TimeCheck-->>Ingress: Timestamp Verified (UTC Normalized)
        Ingress->>DB: INSERT INTO sensor_measurements (device_id, metric, value, unit)
        DB-->>Ingress: Measurement Committed
        Ingress->>WS: Broadcast Live Telemetry Event (Patient Channel)
        WS-->>Ingress: Broadcast Delivered
        Ingress-->>Sensor: 201 Created (Ingestion Success)
    end
```

---

## 3. Sensor Measurement Protocol Schema

Incoming sensor telemetry conforms to the following strict payload contract:

```json
{
  "device_id": "DEV-OXI-02",
  "patient_id": 1,
  "timestamp": "2026-10-26T15:30:00Z",
  "sensor_type": "pulse_oximeter",
  "readings": [
    {
      "metric_type": "oxygen_saturation",
      "value": 98.4,
      "unit": "%",
      "confidence": 0.99
    },
    {
      "metric_type": "heart_rate",
      "value": 72.0,
      "unit": "bpm",
      "confidence": 0.98
    }
  ],
  "battery_level": 92,
  "firmware_version": "v1.4.0"
}
```

---

## 4. Hardware Fault Tolerance & Offline Buffering

- **Edge Storage Buffer**: If network connectivity is interrupted, IoT gateways buffer up to 48 hours of time-series telemetry in local non-volatile flash memory.
- **Batch Backfill**: Upon reconnection, buffered records are flushed in batches with original hardware timestamps preserved.
- **Duplicate Suppression**: Unique composite indices `(device_id, metric_type, timestamp)` guarantee idempotency during network retries.
