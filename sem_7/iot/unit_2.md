# Unit 2 — Fundamental IoT Mechanisms & Key Technologies

> Compact revision notes from *IOT Unit 2.pdf* (75 PDF pages/slides). Page references below refer to PDF page/slide numbers.

## 1. Identification of IoT objects and services (pp. 2–7)

- **Object identifier (OID):** identifies the thing itself; intended to be permanent and unique.
- **Network address (NAdr):** identifies a network location/interface used for communication; may change with time, location, or situation. Slides propose IPv6 for durable unique network addresses.
- An object can be represented as **(OID, NAdr)**. Keep identity distinct from a changeable address to support mobility. In a fixed/static environment the two may coincide; a moved object may receive a new network address.
- Identification-code categories:
  - **Object IDs:** RFID/Electronic Product Code (EPC), content ID.
  - **Communication IDs:** telephone number, URI/URL, MAC address, network-layer/IP address, session/protocol ID.
- Identification schemes should support global uniqueness; hierarchical grouping helps handle large populations. IPv6 provides hierarchical address structure. Communication architectures need identifiers at multiple layers (data link, network, transport/protocol, session/application).
- **EPC:** numeric identifier associated with a product/RFID tag. It includes a header denoting EPC version, an EPC manager number (company/organization), and an object-class number (product type). EPC can be associated with information such as manufacture date and shipment origin/destination. A reader prompts the tag to transmit its data.
  - **EPC ≠ RFID:** EPC is an identifier; RFID is the tag/communication technology that can carry it.
- **Name-based identification:** DNS maps human-friendly computer hostnames to IP addresses. IoT **Object Name Service (ONS)** is described as mapping “thing-friendly” names from heterogeneous namespaces (e.g., EPC, uCode, self-defined codes) to machine-friendly addresses or related information.
- Some applications may use different naming/identification schemes; not every object category necessarily requires the same global scheme.

## 2. Structural aspects of IoT (pp. 8–19)

### Basic structure and layers

- IoT systems contain devices/sensors; practical component counts are constrained by device I/O, Internet, and electrical-power/network limits.
- Three layers given in the slides:

| Layer | Role |
|---|---|
| IoT Device (client) layer | Client-side things/devices |
| IoT Gateway layer | Operators on the server side; gateway functions |
| IoT Platform layer | Pathway connecting clients and operators |

### Design issues

- **Environment characteristics:** many IoT/M2M nodes have low power (possibly years on batteries), low cost, high device counts, limited code/RAM, and unobtrusive or unusual configuration interfaces. Simple wireless communication is needed; IEEE 802.15.4 is noted as a promising PHY/link option. The slides illustrate environmental monitoring (air/water pollution, waste management, vehicle tracking, extreme weather).
- **Traffic characteristics:** unlike human-oriented cellular traffic (interactive voice/video, browsing, downloads), IoT/M2M often means many devices, long idle intervals, small messages, relaxed delay requirements, and paramount energy efficiency. Smart transportation is illustrated as an IoT use case.
- **Scalability:** expand without discarding deployed systems/protocols; capabilities such as addressing, communication, and service discovery should work efficiently at small and large scale.
- **Interoperability:** common/reused standards across applications, suppliers, and stakeholders enable faster, more cost-effective deployment.
- **Security and privacy:** maintain system-wide confidentiality, identity integrity, and trustworthiness, especially for critical systems (power, goods distribution, transport/traffic, e-health).
- **Open architecture:** support diverse applications on common infrastructure, preferably a service-oriented architecture (SOA) over an open service platform and overlay/logical networks on physical infrastructure.

## 3. Key IoT technologies (pp. 20–41)

The slide’s technology list: **device intelligence, communication capabilities, mobility support, device power, sensor technology, RFID technology, and satellite technology.**

### Device intelligence (pp. 21–22)

- Things should sense and interact intelligently with the environment, store passive/acquired data, and communicate with the surrounding world.
- Object-to-gateway and direct object-to-object communication are desirable.
- These capabilities underpin ubiquitous interconnection of people and things; the slides label the aspiration **“S-Any”**: Any Services, Any Time, Any Where, Any Devices, Any Networks.

### Communication capabilities (p. 23)

- Aim for ubiquitous end-to-end human–object and object–object communication; networking capability should be implemented in things.
- IP is considered a key capability. Automatic self-configuration without human intervention is desirable.
- IPv6 auto-configuration, multihoming, and scope-based addressing are noted as useful.

### Mobility support (p. 24)

- Mobile objects may move independently or as a group, requiring tracking methods suited to movement patterns.
- Maintain seamless communication while tracking location. **Mobile IPv6 (MIPv6)** is noted as offering capabilities for this requirement.

### Device power (pp. 25–26)

- Power is especially important for mobile or non-mains-powered things. M2M/IoT constraints include ultra-low power, low cost, small size, and low weight.
- Battery selection factors listed:
  - operating voltage; load current/profile; continuous or intermittent duty cycle;
  - service life and shelf life;
  - physical size, shape, weight;
  - environmental conditions (temperature, pressure, humidity, vibration, shock);
  - safety/reliability; maintenance/replacement; environmental impact/recycling; cost.

### Sensor technology (pp. 27–30)

- A **sensor network** is an infrastructure involving sensing/measuring, computing, communication, data collection, monitoring, surveillance, and medical telemetry.
- Embedded networked sensing examples: structural fault detection in ships, aircraft, and buildings (e.g., fatigue-induced cracks); earthquake sensors to locate survivors/assess damage; tsunami alerts; battlefield reconnaissance and surveillance.
- Slides include wireless sensor network/environmental sensing illustrations (pp. 28–30).

### RFID technology (pp. 31–40)

- **RFID** devices associated with things transmit identity (usually a serial number) by radio. A tag commonly has a read-only chip storing a unique number and little/no processing capability.
- RFID and barcodes support global supply chains and related systems, including MRP (material requirements planning), JIT (just in time), EDI (electronic data interchange), and EC (electronic commerce).
- **Operation:** reader generates electromagnetic waves when a tag/contactless smart card enters range; its antenna receives the signal, activates the chip, and a wireless channel transfers pertinent data.
- Contactless smart cards are more sophisticated than RFID tags; RFID tags are typically less expensive.
- Standards/frequencies cited:

| Standard | Details stated in slides |
|---|---|
| ISO 14443 | 13.56 MHz; embeds a CPU; about 10 mW power consumption; about 100 Kbps throughput; maximum working distance around 10 cm |
| ISO 15693 | 13.56 MHz; range up to 1 m; throughput a few Kbps |
| ISO 18000 | Frequencies include 135 kHz, 13.56 MHz, 2.45 GHz, 5.8 GHz, 860–960 MHz, and 433 MHz |
| ISO 18000-6 | 860–960 MHz; basis for EPCglobal Class-1 Generation-2 UHF RFID |

- **Privacy:** EPC codes for active RFID or IP addresses may be transmitted in clear form. The slides note the Host Identity Protocol (HIP) as a way for active RFIDs to protect identity values (e.g., EPC) using cryptographic procedures.
- Logical RFID layers:
  1. **Tag/device:** architecture and EPCglobal Gen2 tag finite-state machine.
  2. **Air/media interface:** frequency bands, antennas, read range, modulation, encoding, data rates.
  3. **Reader:** architecture, antenna configurations, Gen2 sessions.
- EPCglobal environment standards shown include EPC Information Services (EPCIS), Core Business Vocabulary (CBV), Application Level Events (ALE), Discovery Configuration & Information (DCI), Reader Management (RM), Low Level Reader Protocol (LLRP), and EPC UHF/HF tag protocols. The slide distinguishes standards from those still in development.
- Terms in the EPCglobal diagram: **interface** = UHF Class-1 Gen-2 tag air-interface protocol; **component** = RFID tag product from a specific manufacturer; **EPC Network Service** = ONS registry associating an EPC with information services.
- Slide 34 contains a dense RFID basic-concepts table that is not legible enough to transcribe reliably at this scale; no uncertain table wording has been inferred.

### Satellite technology (p. 41)

- Supports mobility in all geographical environments (including Antarctica), global reach, and commercial possibilities.

## 4. Constrained Application Protocol (CoAP) (pp. 42–55)

- **CoAP:** specialized web transfer protocol for constrained nodes/networks; developed in the IETF CoRE group; proposed standard **RFC 7252**. A lightweight, fast HTTP-like protocol for manipulating resources on constrained networks; enables RESTful sensor services within power limits.
- Supports request/response and publish/subscribe models (as stated in the slides).
- **Transport/reliability:** runs over UDP rather than HTTP’s commonly used TCP; supplies a lightweight reliability mechanism.
- Two sublayers:
  - **Messaging:** reliability and duplicate-message handling.
  - **Request/Response:** communication semantics.
- Message types/modes:

| Mode | Meaning/use |
|---|---|
| Confirmable (CON) | Reliable transmission; recipient acknowledges; retransmission/reliability behavior is at messaging layer |
| Non-confirmable (NON) | Unreliable transmission where acknowledgement is not required |
| Piggyback | Server returns response directly in the acknowledgement to a request |
| Separate | Response arrives in a message separate from the acknowledgement (e.g., delayed response) |

- CoAP request methods: **GET, POST, PUT, DELETE**.
- Key functionality: URI/resource addressing, XML/JSON content-type support, built-in discovery, multicast, asynchronous exchanges, extensibility.
- **CoAP–HTTP proxy:** enables interaction between constrained CoAP endpoints and HTTP-based web clients/services.
- Message-format diagram depicts a compact fixed header with version, type, token length, code, message ID, followed by token, options, and optional payload (pp. 53–55).

![CoAP request/response and message exchange illustration (PDF slide 48)](assets/unit2/slide-48.jpg)

## 5. REST (pp. 56–61)

- **REST = Representational State Transfer**, a term coined by Roy Fielding for an architectural style of networked systems.
- Elements:
  - **Components:** e.g., proxy, gateway.
  - **Connectors:** e.g., client, server.
  - **Data elements:** e.g., resource, representation.
- REST abstracts away component implementation details; emphasizes component roles, interactions, and interpretation of data.
- **Resource** identified by a **URI** (Uniform Resource Identifier; URL is a familiar form); a web page is an HTML representation of a resource.
- State-transfer intuition: a client selects links in a web of pages, causing a state transition; the next representation is transferred and rendered. Example slide: client requests `http://weather.example.com/oaxaca`; resource representation shown as `OaxacaWeather.html`.
- REST is the underlying architectural model of the World Wide Web and guides web protocol standards. Example REST web services: online shopping, search, dictionary services.

## 6. LoWPAN / 6LoWPAN (pp. 62–75)

### Overview and characteristics (pp. 62–66)

- **LoWPAN:** simple, low-throughput wireless network of typically low-cost, low-power devices; often links the physical environment to applications (e.g., wireless sensor networks).
- Common topologies: **star, mesh, and combinations**. PHY/MAC conform to **IEEE 802.15.4-2003**.
- Typical applications: equipment health, environment monitoring, security, home, building automation. Usage examples also include networked transducers (sensing/actuation) and simple/complex controls.
- 6LoWPAN characteristics: small packets; 16-bit short or IEEE 64-bit extended MAC addresses; low bandwidth (250/40/20 kbps); low power/battery operation; low cost; ad-hoc networks with limited device accessibility/UI; wireless-medium unreliability.
- Assumptions: IEEE 802.15.4-2003 devices; typically small data amounts; constrained computing, power, cost, and memory.

![LoWPAN topology and architecture illustration (PDF slide 63)](assets/unit2/slide-63.jpg)

### Problems and goals (pp. 67–68, 75)

- **MTU mismatch:** worst-case IEEE 802.15.4 PDU is 81 octets in the slides, versus IPv6 minimum MTU requirement of 1280 octets. IPv6 (40 B) + TCP (20 B) + UDP (8 B) plus other layers leave little payload space in a small frame.
- IP and higher layers “as is” may not fit one frame. Some ad-hoc routing approaches may not fit (DSR) or require too much memory (AODV); current service discovery may be too bulky (often XML-based). Configuration/management must be limited; multi-hop security needs consideration.
- Goals listed across the slides:
  - define fragmentation/reassembly adaptation layer for IPv6 MTU requirements;
  - support IPv6 stateless address autoconfiguration and header compression;
  - specify practical IPv6 stack implementation methods;
  - support meshing below IP (one slide marks this as outside the then-current charter);
  - consider lightweight discovery, configuration/management, security/threats and bootstrapping;
  - specify suitable routing, IPv6 enable/disable methods, routing hooks for in-network processing, and any needed L3+ changes.
- Emphasis: reuse existing protocols where possible before creating new ones.

### LoWPAN challenges matrix (p. 70)

| Constraint/impact | Design concerns highlighted |
|---|---|
| Low power (1–2 year battery lifetime) | storage/overhead limits; sleep-aware routing and management; simple low-CPU security |
| Low cost (<$10/unit) | stateless address generation; small/no routing tables; simple bootstrapping; space constraints |
| Low bandwidth (<300 kbps) | compressed addresses; low routing, security, and network overhead |
| High density | large IPv6 address space; scalable/routable addressing; robust security; easy/scalable management |
| IP-network interaction | globally routable addresses, seamless IP routing, end-to-end operation, compatibility with SNMP etc. |

### IEEE 802.15.4 details (p. 71)

- Small packet: 128 bytes including MAC; 103 bytes payload (as stated on slide).
- 64-bit MAC addresses with provision for 16-bit short addresses; supports multiple topologies.
- AES block cipher support in several modes; **AES-CCM-64 mandatory** (slide wording).
- Data rates: **20–250 kbps**; range: **10–30 m**.

### Why IP, IPv6, and not IPv4? (pp. 72–74)

- **Why IP:** mature, proven technologies; pervasive IP infrastructure can be reused; IP intellectual-property conditions are more favorable or better understood than proprietary/new alternatives.
- **IPv6 advantages:** suited to much higher device density (slides say futuristically two orders of magnitude above traditional networks); statelessness mandated; avoids NAT and its gateway cost; permits techniques such as location-aware addressing.
- **IPv6 drawbacks noted:** larger address width (compression can mitigate); complying with IPv6 node requirements, with IPSec cited as mandated in the slides.
- **Why not IPv4:** limited address space; NAT/gateways add cost; statelessness is not mandated.

![LoWPAN challenge matrix (PDF slide 70)](assets/unit2/slide-70.jpg)

## Source coverage and image audit

- **Covered source pages:** pp. 1–75; detailed topical references are given in headings above. Pages 1 is the title slide; pp. 2–41 contain identification, architecture, and technology topics; pp. 42–61 CoAP/REST; pp. 62–75 LoWPAN/6LoWPAN.
- `pdfimages -list` found embedded image objects on pages **2–41** (largely slide imagery), **42, 44–45, 47–52, 55, 58, and 63**. Page 45 also has a soft mask. The meaningful visual/diagram pages inspected include RFID/EPC (pp. 32–40), CoAP architecture/exchanges (pp. 43–55), REST resource/state transfer (pp. 58–60), and LoWPAN architecture/challenges (pp. 63, 70).
- Relevant images are included above from rendered PDF slides with relative links: `assets/unit2/slide-48.jpg`, `assets/unit2/slide-63.jpg`, and `assets/unit2/slide-70.jpg`. The slides are images themselves, so the visual content is already embedded in the source; images are supplementary to the written notes.
