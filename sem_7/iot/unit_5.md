# Unit 5 — IoT Physical Servers and Cloud Offerings

> **Source:** `resources/IOT Unit 5.pdf` (23 slides). These notes expand the slide points for revision. The AWS component image is extracted from slide 19.

## 1. Cloud storage

**Cloud storage** stores data on remote servers operated by a cloud provider and accessed over the internet, rather than on a device's local drive. Applications can store, retrieve, and manage data through the provider's services.

### Main storage models — learn the differences

| Model | How data is organised | Typical access | Best suited to | Examples in slides |
|---|---|---|---|---|
| **Object** | Individual objects, each with data, metadata (descriptive information), and a unique ID | APIs, commonly REST | Unstructured data: images, video, backups, logs | Amazon S3, Google Cloud Storage, Azure Blob Storage |
| **File** | Files arranged in a shared file system/folders | Network file protocols such as NFS or SMB | Shared files, content management, development environments | Amazon EFS, Google Filestore, Azure Files |
| **Block** | Data split into fixed-sized blocks, like a disk | Attached to a virtual machine as a storage volume | Low-latency, high-performance workloads such as databases and VMs | Amazon EBS, Google Persistent Disk, Azure Managed Disks |

**Quick memory cue:** object = flexible internet-accessed items; file = familiar shared folders; block = disk-like storage for performance.

Cloud storage offers **scalability** (can grow with demand), broad **accessibility**, **durability/redundancy** (copies help protect against loss), security controls such as encryption and authentication, and **pay-as-you-go** pricing. Actual resilience and cost depend on configuration and provider terms.

## 2. Cloud communication APIs

An **API (Application Programming Interface)** is a defined way for software to request services from another system and receive a response. Cloud APIs commonly use HTTP/HTTPS; messages may use formats such as JSON or XML.

- **REST APIs:** an architectural style commonly used for cloud services. Uses HTTP methods such as `GET` (retrieve), `POST` (submit/create), `PUT` (update/replace), and `DELETE` (remove). Often a natural fit for web and IoT applications.
- **SOAP:** a protocol with structured XML messages and formal standards. The slides describe it as suited to enterprise integrations.
- **SDK (Software Development Kit):** provider-supplied libraries/tools for languages such as Python, Java, or C#. An SDK wraps common API operations so developers need not construct every HTTP request themselves.

Examples listed in the slides include AWS S3/EC2/Lambda APIs, Google Cloud Storage and Compute Engine APIs, Azure Blob Service REST API, and IBM Cloud Object Storage API. In IoT, a device can upload sensor data to cloud storage through an API; cloud services can then support analysis, monitoring, and automated responses. Example: a smart camera uploads footage to object storage.

## 3. WAMP and Autobahn

**WAMP (Web Application Messaging Protocol)** is a protocol for real-time communication between applications/devices. In the unit material, it runs over **WebSocket**, which supports full-duplex communication: both ends can send messages without taking turns in a one-way request cycle.

### Client–router–client arrangement

1. A **client** (device, app, or service) sends or receives messages.
2. A **router** acts as the central hub, directing messages.
3. Other clients receive messages or provide services through that router.

### Two WAMP patterns — likely comparison question

- **Publish–Subscribe (PubSub):** event distribution. A publisher sends an event to a **topic**; clients subscribed to that topic receive it. Example: a temperature sensor publishes readings and a dashboard displays updates.
- **Remote Procedure Call (RPC):** request–response interaction. One client asks another to run a named procedure and return a result. Example: an app requests `turnOnLight()` from a smart bulb.

**Difference to remember:** PubSub distributes events to subscribers; RPC asks for a particular operation to be performed.

**Autobahn** is presented in the slides as an open-source WAMP implementation associated with Crossbar.io. It provides language libraries (including Python and JavaScript) and supports WebSocket/WAMP applications. In an IoT system, Autobahn can connect devices, sensors, apps, and backend services; Crossbar.io Router can provide the central routing function.

**Smart-home flow:** temperature sensor publishes → router forwards to dashboard subscribers → dashboard shows live reading. Separately, the app issues an RPC to control a light or fan.

Benefits highlighted: real-time, bidirectional messaging; lightweight communication; language independence; both PubSub and RPC patterns; and security support such as TLS and authentication (when configured).

## 4. AWS for IoT

**AWS IoT** is Amazon's cloud offering for connecting IoT devices, securely exchanging data, and integrating device information with storage, analytics, and other cloud services.

![AWS IoT components and descriptions from Unit 5 slide 19](assets/unit5-aws-iot-components.png)

The slide lists these components and roles:

| Component | Role in the slide material |
|---|---|
| AWS IoT Core | Secure connection point for devices; supports MQTT, HTTPS, or WebSockets |
| Device Management | Register, organise, monitor, and remotely manage device fleets |
| Device Defender | Audit configurations, detect anomalies, and help prevent unauthorised access |
| IoT Analytics | Process and analyse IoT data to produce insights |
| IoT Events | Detect events/changes (for example, high temperature) and trigger actions |
| Greengrass | Extend cloud capabilities to edge devices for local compute, messaging, and ML, including offline operation |
| SiteWise | Collect and organise industrial equipment data for monitoring and analysis |
| TwinMaker | Create digital twins—virtual models of real-world systems—for simulation and monitoring |
| FleetWise | Collect and analyse vehicle data for automotive IoT solutions |

### Typical AWS IoT data path

1. **Connect:** devices connect to AWS IoT Core using a supported protocol (the slides name MQTT, HTTP/HTTPS, and WebSockets).
2. **Ingest and route:** device messages enter IoT Core; the **Rules Engine** routes messages or initiates configured actions.
3. **Store/process:** data may be sent to services such as Amazon S3 or DynamoDB, or processed with Lambda/analytics services.
4. **Act and learn:** rules can trigger alerts or automation; processed information can feed dashboards or machine-learning workflows.

**Example — smart agriculture:** soil-moisture and temperature sensors send readings to IoT Core → a rule reacts to a low-moisture reading and starts irrigation → readings are stored for later analysis → a farmer views status on a dashboard. This illustrates sensing, cloud routing, storage/analysis, and control in one pipeline.

Benefits emphasized in the slides: secure device communication, scaling to large device fleets, integration with analytics/AI/ML and databases, edge computing with Greengrass, and real-time monitoring/automation.

## 5. At-a-glance comparisons

### Choosing a cloud storage model
- Need object IDs/API access for media or backups? **Object storage.**
- Need shared folders and file-level access over a network? **File storage.**
- Need a disk-like volume for a VM/database with low latency? **Block storage.**

### Choosing a communication approach
- Cloud resource request over HTTP? Often a **REST API**.
- Need a language-specific wrapper around API calls? Use an **SDK**.
- Need event updates distributed to interested clients? **WAMP PubSub**.
- Need a client to request a named action from another client? **WAMP RPC**.

## Labelled diagrams for revision

> These are original study diagrams based on Unit 5 and checked against the linked references. They are not copied images; Mermaid-capable Markdown viewers render them as diagrams.

### A. Cloud storage types

```mermaid
flowchart TB
    D[Data to store] --> Q{How will it be used?}
    Q -->|Files + metadata; API access| O[OBJECT STORAGE<br/>Object = data + metadata + unique ID<br/>Example: S3<br/>Images, backups, logs]
    Q -->|Shared folders / file paths| F[FILE STORAGE<br/>Mountable shared file system<br/>NFS / SMB<br/>Example: EFS]
    Q -->|Disk volume for a VM / database| B[BLOCK STORAGE<br/>Data split into blocks<br/>Low-latency disk-like access<br/>Example: EBS]
```

**Exam cue:** identify the access pattern first: API object, shared file system, or attached disk blocks.

### B. Cloud communication APIs

```mermaid
flowchart LR
    APP[IoT application / device] -->|uses interface| API[Cloud API]
    API --> R[REST style<br/>HTTP methods: GET / POST / PUT / DELETE<br/>Often JSON; resource-oriented]
    API --> S[SOAP protocol<br/>Structured XML messages<br/>Formal messaging standards]
    CODE[Application code] --> SDK[SDK library / helper tools]
    SDK -->|makes API calls for the developer| API
    API --> CLOUD[Cloud service<br/>storage / compute / analytics]
```

**Important distinction:** REST and SOAP are communication approaches for APIs; an **SDK** is a developer toolkit that helps code use an API. An SDK is not itself an API protocol.

### C. WAMP architecture and communication patterns

```mermaid
flowchart LR
    P[Publisher client<br/>e.g. temperature sensor] -->|PUBLISH topic + event| R[WAMP Router<br/>WebSocket connection<br/>routes messages]
    R -->|EVENT to topic subscribers| SUB[Subscriber client<br/>e.g. live dashboard]
    CALLER[Caller client<br/>e.g. phone app] -->|CALL procedure| R
    R -->|INVOCATION| CALLEE[Callee client<br/>e.g. smart bulb]
    CALLEE -->|RESULT / ERROR| R
    R -->|RESULT / ERROR| CALLER
```

- **PubSub path:** publisher → router → matching subscribers. This is event distribution; the publisher does not need to call each subscriber directly.
- **RPC path:** caller → router → callee → router → caller. This is a procedure request with a result or error returned.
- **Architecture:** clients connect through a router; WAMP is commonly carried over WebSocket for bidirectional communication.

### Further references for the diagrams

- [AWS: Compare object, file, and block storage](https://aws.amazon.com/compare/the-difference-between-block-file-object-storage/)
- [Crossbar.io: WAMP basic concepts](https://crossbario.readthedocs.io/en/latest/Basic-Concepts.html)
- [W3C: SOAP 1.2 messaging framework](https://www.w3.org/TR/soap12/)
- [Fielding: REST architectural style](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)

## Likely exam points to memorise

1. Define cloud storage and distinguish object, file, and block storage by organisation, access, and use case.
2. Define API; compare REST, SOAP, and SDKs.
3. Draw/explain WAMP's client–router–client architecture and distinguish PubSub from RPC with examples.
4. Explain Autobahn's role in WAMP-based IoT communication.
5. Describe the AWS IoT data flow: device → IoT Core → Rules Engine → storage/processing → action or insight.
6. Match AWS IoT components to their functions; use the component image above as a recall aid.

## Source map

- Cloud storage definition/models/features: slides 1–5.
- APIs and cloud integration: slides 6–10.
- WAMP, PubSub/RPC, and Autobahn: slides 11–17.
- AWS IoT, components, workflow, example, and protocols: slides 18–23.
