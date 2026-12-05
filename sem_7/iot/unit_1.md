# Unit 1 — Internet of Things (IoT): Revision Notes

> Compact notes from **IOT Unit 1.pdf** (50 slides). Page references below are PDF page/slide numbers. The deck uses image-based slides; terms and claims are retained as presented, with obvious spelling normalizations (e.g., MQTT, AMQP).

## 1. IoT: definition and overview (slides 1–10)

- **Internet of Things (IoT):** a system of interrelated, internet-connected objects able to collect and transfer data over a wireless network without human intervention (slide 2).
- Connected objects/devices can sense, communicate, and be monitored or controlled remotely.
- **Evolution shown in the slides:**

| Stage | Main connection / examples highlighted |
|---|---|
| Pre-Internet | Human-to-human: fixed/mobile telephony, SMS |
| WWW / Internet of content | Email, information, entertainment |
| Web 2.0 / Internet of services | E-commerce, e-productivity |
| Social media / Internet of people | Facebook, YouTube, Skype; people connected in real time |
| IoT / machine-to-machine | Identification, tracking, metering, automation, actuation; objects, data and ambient context |

- The slides describe IoT as the next step: machine-to-machine communication, with devices having identities and machine intelligence; they mention AI and machine learning as evolving technologies (slides 8–10).
- **Characteristics:** dynamic and self-adapting; self-configuring; interoperable communication protocols; unique identity; integrated into an information network (slide 3).
- **Challenges:** scalability, interoperability, lack of government support, patient safety, security and personal privacy, and design-based challenges (slide 4).
- **Advantages:** communication, automation, remote control, more information/better decisions, continuous monitoring, time- and money-saving, efficient handling (slide 5).
- **Disadvantages:** lagging standard compatibility, more opportunities for failure, privacy/security loss, greater dependence on technology (slide 6).
- **Applications/examples:** smart-home security, autonomous farming equipment, wearable health monitors, smart factory equipment, wireless inventory trackers, high-speed wireless internet, biometric cybersecurity scanners (slide 7).

## 2. Physical and logical design; protocols (slides 11–19)

- **Physical design** comprises the IoT **things/devices** and the protocols used to build the system (slide 11).
- Device nodes have unique identities and perform remote sensing, actuation and monitoring. Protocols establish communication between node devices and servers over the internet.
- **IoT protocols** enable commands to be sent to devices and data to be received. Protocols operate across application, transport, network and link layers; client- and server-side protocols work together (slide 12).
- **Protocol layers and examples** (slides 13–19):

| Layer | Role stated in slides | Protocols / technologies named |
|---|---|---|
| Application | Defines how application data is sent using lower-layer services | HTTP, WebSocket, MQTT, CoAP, XMPP, DDS, AMQP |
| Transport | Flow/error control for data segments; end-to-end message transfer independent of underlying network | TCP, UDP |
| Network | Sends datagrams between source and destination networks; host identification/addressing | IPv4, IPv6, 6LoWPAN |
| Link | Sends data over physical network; packet coding and signaling | Ethernet, Wi-Fi; diagram also names WiMAX, LR-WPAN (802.15.4), cellular |

- **HTTP:** application-layer media-document transfer; browser/server request-response. The slide describes it as not retaining data between requests.
- **WebSocket:** two-way client/host communication; commonly used by web browsers.
- **MQTT:** machine-to-machine publish/subscribe messaging transport; designed for remote locations and small code footprints.
- **CoAP (Constrained Application Protocol):** specialized web-transfer protocol for constrained nodes/networks; low bandwidth/availability; M2M uses include smart energy and building automation.
- **XMPP:** Extensible Messaging and Presence Protocol (formerly Jabber), XML-based; supports message-oriented middleware and near-real-time messaging/presence information.
- **DDS (Data Distribution Service):** OMG-developed M2M IoT protocol; data exchange uses publish/subscribe.
- **AMQP (Advanced Message Queuing Protocol):** open published standard for asynchronous messaging by wire; encrypted/interoperable messaging; client-server messaging and IoT device management.
- **TCP:** establishes and maintains a network connection for orderly data exchange using IP.
- **UDP:** connectionless; does not require establishing a connection before data transfer.
- **IPv4:** 32-bit address; numerical unique label, used for host and location addressing. **IPv6:** 128-bit successor developed by IETF to address anticipated IPv4 limitations.
- **6LoWPAN:** IPv6 over Low-power Wireless Personal Area Networks; network technology defining encapsulation and header-compression mechanisms, not an IoT application protocol.
- **Ethernet:** technologies/protocols primarily for LANs; defines physical and MAC layers for wired Ethernet. **Wi-Fi:** LAN protocols specifying MAC and physical layers for wireless LANs.

![IoT protocol layers and examples (PDF slide 13)](assets/unit1/slide-13-000.png)

## 3. IoT communication models and APIs (slides 20–31)

The slides identify four communication models: **request–response, publisher–subscriber, push–pull, exclusive pair** (slide 20).

| Model | How it works | Key property |
|---|---|---|
| Request–response | Client requests information; server handles request, obtains data/resources, prepares encoded response and returns it | Client-server; stateless and requests handled independently |
| Publisher–subscriber | Publishers send data to broker-managed topics; consumers subscribe to topics; broker forwards relevant data | Publisher need not know consumers |
| Push–pull | Publisher pushes messages to a queue; consumer pulls them from it | Queue buffers rate mismatches and decouples producer from consumer |
| Exclusive pair | Persistent, full-duplex connection; client and server exchange messages until close | Stateful; server tracks open connections; WebSocket-based API uses this model |

![Request–response model (PDF slide 22)](assets/unit1/slide-22-000.png)

![Publisher–subscriber model (PDF slide 24)](assets/unit1/slide-24-000.png)

![Push–pull model (PDF slide 26)](assets/unit1/slide-26-000.png)

![Exclusive-pair model (PDF slide 28)](assets/unit1/slide-28-000.png)

### Communication APIs

- **REST (Representational State Transfer) API:** architectural principles for web services/APIs focused on system resources and how their states are addressed/transferred; follows request–response. Its constraints apply to components, connectors and data elements in a distributed hypermedia system (slide 29).
- **WebSocket API:** bi-directional, full-duplex; exclusive-pair model. After setup, messages flow continuously over the same connection; suitable for low-latency or high-throughput IoT applications (slide 30).
- **REST API vs WebSocket API** (slide 31):

| Aspect | REST (as compared in slide) | WebSocket (as compared in slide) |
|---|---|---|
| State/model | Stateless; request–response; uni-directional | Stateful; full duplex; bi-directional |
| Connection | New TCP connection for each HTTP request | One TCP connection for continuous exchange |
| Use/performance | Slower message transmission; relies on HTTP methods | Fast transmission; suitable for real-time applications |
| Scaling (slide wording) | Horizontal and vertical | Vertical only |
| Data / addressing (slide wording) | Does not need memory/buffers; HTTP request has headers | Requires memory/buffers; depends on IP address and port |

> Comparison is reproduced from the slide’s table; actual API behavior depends on implementation and protocol details.

## 4. IoT-enabling technologies (slides 32–37)

The deck lists five enabling technologies: **Wireless Sensor Networks, cloud computing, big data analytics, communication protocols, embedded systems** (slide 32).

1. **Wireless Sensor Network (WSN):** distributed sensor-equipped devices monitor environmental/physical conditions. Includes end nodes, routers and coordinators; sensors on end nodes send data through routers to a coordinator, which also acts as gateway to the internet. Examples: weather, indoor air quality, soil moisture, surveillance and health monitoring (slide 33).
2. **Cloud computing:** internet access to remotely located resources (e.g., databases, web servers, storage, devices, software) from anywhere. Listed characteristics: broad network access, on-demand self-service, rapid scalability, measured service, pay-per-use. Service models: **IaaS, PaaS, SaaS** (slide 34).
3. **Big data analytics:** study of very large datasets whose volume, velocity or variety makes them difficult to store, manage, process and examine with traditional databases. Sources include social-network videos, digital images, sensors and sales transactions. Listed steps: data cleaning → munging → processing → visualization. Examples: bank transactions; IoT vehicle location/tracking; e-commerce; fitness-band health data (slide 35).
4. **Communication protocols:** backbone of IoT systems; provide network connectivity and links to applications and enable data exchange. Protocols describe different aspects of communication; cooperating protocols form a **protocol suite**, and software implementation is a **protocol stack**. Uses listed: data encoding and addressing schemes (slide 36).
5. **Embedded systems:** hardware/software combination for special tasks; may include microcontroller/microprocessor, memory, networking units (Ethernet/Wi-Fi adapters), I/O units and storage (e.g., flash). Collects data and sends it to the internet. Examples: digital camera, DVD/music player, industrial robot, wireless router (slide 37).

## 5. IoT levels / deployment templates (slides 38–49)

Six deployment templates are presented, ordered by complexity. **Local** denotes device-side functions; **cloud** denotes cloud-side storage, analysis and/or application as stated.

| Level | Architecture in the slides | Suitable use / distinguishing point |
|---|---|---|
| **1** | One node performs sensing/actuation, data storage, analysis and hosts application; all local | Low cost/low complexity; data not big and analysis not computationally intensive |
| **2** | One node senses/acts and analyzes locally; database and application in cloud | Big data, but primary analysis is not computationally intensive and can be local |
| **3** | One node; data stored and analyzed in cloud; cloud-based application | Big data and computationally intensive analysis |
| **4** | Multiple nodes do local analysis; data stored and application in cloud; local and cloud observer nodes can subscribe to/receive cloud-collected information | Multiple nodes, big data and computationally intensive analysis |
| **5** | Multiple sensing/actuating end nodes send to one coordinator; coordinator sends data to cloud; cloud storage, analysis and application | WSN-based solutions with big data and computationally intensive analysis |
| **6** | Multiple independent end nodes send data to cloud; cloud stores/analyzes; results visualized by cloud application; centralized controller tracks nodes and sends control commands | Centralized cloud analytics/control across multiple nodes |

- In short: **Level 1 = all local**; **Levels 2–3 = single node, more cloud roles**; **Levels 4–6 = multiple nodes**, with Level 5 adding a coordinator and Level 6 centralized control/analytics (slides 38–49).

![Level 1 deployment (PDF slide 39)](assets/unit1/slide-39-000.png)

![Level 2 deployment (PDF slide 41)](assets/unit1/slide-41-000.png)

![Level 3 deployment (PDF slide 43)](assets/unit1/slide-43-000.png)

![Level 4 deployment (PDF slide 45)](assets/unit1/slide-45-000.png)

![Level 5 deployment (PDF slide 47)](assets/unit1/slide-47-000.png)

![Level 6 deployment (PDF slide 49)](assets/unit1/slide-49-000.png)

## 6. Domain-specific IoTs (slide 50)

Application domains listed: **home, cities, environment, energy systems, retail, logistics, industry, agriculture, health & lifestyle, building, security, education, transportation**. The slide also depicts factory and cloud computing.

## Embedded images and coverage

- `pdfimages -list` reports **50 embedded raster images—one per PDF slide** (pages 1–50; each is approximately 817–867 pixels wide and 584–750 pixels high). These are full-slide images, not separate photographs or independent figures.
- Extracted and linked the relevant protocol-stack slide (13), communication-model diagrams (22, 24, 26, 28), and deployment-level diagrams (39, 41, 43, 45, 47, 49). They are in the `assets/unit1/` folder. Other slides are represented in the text notes; no additional standalone images were present.
- **Source coverage:** PDF slides 1–50; notes cover definition/evolution and overview (1–10), physical design and protocols (11–19), communication models/APIs (20–31), enabling technologies (32–37), levels 1–6 (38–49), and domain-specific IoTs (50).
