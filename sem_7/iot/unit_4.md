# Unit 4 — Building IoT Systems with Arduino, Raspberry Pi, and Logical Design

> **Source:** `resources/IOT Unit 4.pdf` (35 slides). These notes condense its Arduino, Raspberry Pi, IoT architecture, data design, security, ACL, reliability, and example-project material.

## 1. Arduino for IoT

**Arduino** is an affordable, open-source microcontroller platform used to connect sensors and actuators and run small control programs. An IoT setup typically needs:

- **Arduino board:** e.g., Uno, Nano, or MKR WiFi 1010.
- **Connectivity:** Wi-Fi/Ethernet modules or boards such as ESP8266/ESP32, or an Ethernet shield; the slides also mention GSM for connectivity.
- **Sensors:** inputs such as temperature, humidity, motion, and light.
- **Actuators:** outputs such as relays, motors, and LEDs.
- **Power supply:** battery or adapter.
- **Software/platform:** Arduino IDE or PlatformIO, plus a cloud/app service such as ThingSpeak, Blynk, Arduino Cloud, Adafruit IO, or Firebase.

### Typical Arduino IoT project steps

1. Define what to monitor or control.
2. Connect sensors and actuators to GPIO (General Purpose Input/Output) pins.
3. Add network connectivity.
4. Program sensor reading and control logic using suitable libraries.
5. Send data to an IoT platform for storage/visualisation/analysis.
6. Build a dashboard or app for monitoring and remote control.

**Example — temperature monitoring:** a DHT11 sensor measures room temperature/humidity; an Arduino reads it; an ESP8266 sends values over Wi-Fi; a ThingSpeak/Blynk dashboard displays them. The example slides also mention Arduino Uno, DHT11, and ESP8266.

**Platforms listed in the slides:** ThingSpeak (graphs/MATLAB analysis), Blynk (app dashboard/control), Arduino IoT Cloud (Arduino integration), and Adafruit IO (dashboards/MQTT support).

## 2. Raspberry Pi for IoT

**Raspberry Pi** is a small, low-cost, Linux-capable computer. Compared with a microcontroller, it can run a full operating system and higher-level programs, making it useful for gateway and edge-computing tasks.

### Main capabilities and components

- Newer models such as Pi 4/5 include Wi-Fi and Bluetooth; Ethernet is also an option.
- **GPIO pins** connect sensors and actuators.
- Requires a board, power supply, microSD card for the OS, sensors/actuators, and network access.
- Supports languages such as Python and Node.js (also C++/Java).
- Libraries named in the slides: `RPi.GPIO`/`gpiozero` for pin control, `paho-mqtt` for MQTT, and `requests` for REST calls.

### Raspberry Pi IoT layers

```text
Sensors / actuators → Raspberry Pi device layer → Wi-Fi/Ethernet
                    → MQTT/HTTP → cloud platform → app/dashboard
```

The Pi can collect sensor data, process it locally, communicate with the cloud, and support remote monitoring/control. The unit's smart-home example uses temperature/humidity/motion sensors, a relay-controlled light or fan, MQTT or HTTP, and ThingSpeak/Blynk.

### Arduino vs Raspberry Pi — key distinction

| Arduino | Raspberry Pi |
|---|---|
| Microcontroller board; suited to direct sensor reading and control | Small Linux computer; suited to richer processing and gateway tasks |
| Runs a program focused on embedded input/output | Can run an OS and languages/tools such as Python, MQTT clients, and REST clients |
| Often paired with a separate connectivity module | Newer boards commonly offer built-in Wi-Fi/Bluetooth, plus Ethernet options |

Choose based on the work needed: direct, simple device control versus a more capable local computer/gateway. A project may also combine a microcontroller with a gateway.

## 3. Logical design of an IoT system

**Logical design** describes system components, their responsibilities, interfaces, data flows, and message formats—not the physical location or brand of each device. Goals highlighted in the slides include reliable telemetry, secure communication, scalability, and separation of responsibilities.

### Main logical components

1. **Devices/sensors:** produce telemetry (measurements) and receive commands for actuators.
2. **Gateway/edge:** translates protocols, aggregates data, applies local rules, and can buffer data during network loss.
3. **Network/broker:** transports messages using options such as MQTT, HTTP, or WebSockets.
4. **Ingestion/message bus:** receives device data centrally (e.g., a cloud IoT service or broker).
5. **Stream processing/rules:** filters or transforms events, applies real-time rules, and can detect anomalies.
6. **Storage:** time-series databases for measurements; object storage for files; SQL databases for metadata.
7. **API/control plane:** exposes services to apps and user interfaces, commonly through REST/GraphQL.
8. **Dashboard/analytics:** visualises data and supports alerts/analysis.
9. **Device management:** supports provisioning, firmware updates, and device state/twin information.

```text
Device → Gateway/Edge → Network/Broker → Ingest & Rules → Storage
                                                   └→ API → Dashboard/Analytics
Commands/configuration may travel back to the device.
```

### Common logical patterns

- **Publish–Subscribe (Pub/Sub):** devices publish telemetry to topics; interested consumers subscribe. MQTT commonly uses this pattern.
- **Request–Response:** a client asks for a response, often for configuration or commands; can use HTTP or MQTT request/response.
- **Device twin:** cloud representation of a device's **desired** state (what it should be) and **reported** state (what it says it currently is).
- **Edge-first:** place time-critical rules near devices to reduce delay and network use.
- **Event sourcing:** retain events as an append-only log so they can be replayed or audited.

## 4. Telemetry, state, and MQTT topics

**Telemetry** is a stream of measurements/events, usually time-stamped and append-only. Example fields:

```json
{
  "device_id": "sensor-001",
  "ts": "2025-10-10T04:12:30Z",
  "type": "temperature",
  "value": 28.7,
  "unit": "C"
}
```

A **device twin/state** instead describes device condition and desired configuration. For example, it may store reported firmware/battery values and a desired sampling interval.

Example hierarchical MQTT topic structure from the slides:

```text
org/<org-id>/site/<site-id>/device/<device-id>/telemetry
org/<org-id>/site/<site-id>/device/<device-id>/events
org/<org-id>/site/<site-id>/device/<device-id>/cmd/request
org/<org-id>/site/<site-id>/device/<device-id>/cmd/response
```

**MQTT QoS (Quality of Service):** the slides suggest QoS 0 for frequent telemetry that can tolerate loss, and QoS 1 or 2 for critical messages. Select based on the importance of delivery versus communication overhead.

## 5. Security and Access Control Lists (ACLs)

### IoT security measures listed

- Use TLS for transport encryption; mutual TLS can authenticate both ends.
- Give each device its own credentials or token and rotate credentials when appropriate.
- Apply **least privilege**: each identity should have only the access it needs, for example topic-level permissions.
- Establish device identity (e.g., certificates/attestation where available).
- Sign firmware updates and check integrity.

### ACL definition and operation

An **Access Control List (ACL)** is a set of rules that allows or denies access to a resource or network traffic. Rules are evaluated in order; a matching rule permits or denies the request. The slides describe an **implicit deny**: if no rule matches, access is denied.

- **Filesystem ACL:** controls user/group permissions to read, write, or execute files.
- **Network ACL:** filters traffic based on packet information.
- **Standard network ACL:** filters using source IP address.
- **Extended network ACL:** can also use destination IP, ports, and protocol for more specific filtering.

**Why ACLs matter in IoT:** restrict which devices can publish or subscribe to particular topics and reduce unauthorised access.

## 6. Reliability, scaling, and observability

- **Buffer at the gateway** during network outages, then forward readings when connectivity returns.
- Use a durable queue/message bus in the ingestion path when messages must be retained.
- **Partition by site/device** to distribute processing as the system grows.
- Use **idempotency keys** (identifiers that help avoid processing the same event twice) and sequence numbers to detect duplicates/order issues.
- Emit structured logs and metrics; monitor device `last_seen` and generate alerts for devices that stop reporting.
- Correlation IDs can help trace a message through multiple system components.

## 7. Example project and practical flow

A simple sensor-to-cloud project can be designed as follows:

1. A sensor measures a value at a defined interval.
2. A microcontroller or Raspberry Pi reads and formats the measurement.
3. The device publishes a JSON telemetry message to an MQTT topic, or sends it to an HTTP endpoint.
4. A broker/ingestion service receives and routes the message.
5. A consumer or cloud service stores it and applies rules/analytics.
6. A dashboard displays measurements; alerts or commands can be sent back to devices.

For local testing, the slides suggest running an MQTT broker (e.g., Mosquitto), starting a publisher and consumer, and inspecting topics with a client such as `mosquitto_sub` or MQTT.fx. Their Python example uses `paho-mqtt` to publish simulated temperature data; credentials and broker settings must be configured for the actual environment.

## Likely exam points to memorise

1. Distinguish Arduino from Raspberry Pi and state suitable IoT uses for each.
2. Explain the sensor → controller/gateway → network → cloud → dashboard/actuator flow.
3. Define logical design and identify its main components and responsibilities.
4. Compare Pub/Sub, request–response, device twin, and edge-first patterns.
5. Distinguish telemetry (time-series events) from device state/twin.
6. Explain MQTT topic hierarchy and why QoS varies by message importance.
7. Define ACL, implicit deny, and least privilege; give examples of IoT permissions.
8. Describe security, buffering, scaling, and monitoring practices that improve an IoT system.

## Source map

- Arduino hardware, build steps, platforms, and temperature example: slides 1–10.
- Raspberry Pi capabilities, setup, architecture, and example: slides 11–19.
- Logical architecture, patterns, telemetry/state, MQTT topics, and security: slides 20–28.
- ACLs, reliability/scaling, project layout, sample publisher/testing, and observability: slides 29–35.
