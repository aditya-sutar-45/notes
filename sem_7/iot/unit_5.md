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

![Simple comparison of object, file, and block storage](assets/storage-types.svg)

Cloud storage offers **scalability** (can grow with demand), broad **accessibility**, **durability/redundancy** (copies help protect against loss), security controls such as encryption and authentication, and **pay-as-you-go** pricing. Actual resilience and cost depend on configuration and provider terms.

## 2. Cloud communication APIs

An **API (Application Programming Interface)** is a defined way for software to request services from another system and receive a response. Cloud APIs commonly use HTTP/HTTPS; messages may use formats such as JSON or XML.

- **REST APIs:** an architectural style commonly used for cloud services. Uses HTTP methods such as `GET` (retrieve), `POST` (submit/create), `PUT` (update/replace), and `DELETE` (remove). Often a natural fit for web and IoT applications.
- **SOAP:** a protocol with structured XML messages and formal standards. The slides describe it as suited to enterprise integrations.
- **SDK (Software Development Kit):** provider-supplied libraries/tools for languages such as Python, Java, or C#. An SDK wraps common API operations so developers need not construct every HTTP request themselves.

Examples listed in the slides include AWS S3/EC2/Lambda APIs, Google Cloud Storage and Compute Engine APIs, Azure Blob Service REST API, and IBM Cloud Object Storage API. In IoT, a device can upload sensor data to cloud storage through an API; cloud services can then support analysis, monitoring, and automated responses. Example: a smart camera uploads footage to object storage.

![How applications use REST or SOAP APIs, with an SDK helping make requests](assets/communication-apis.svg)

Reference: [AWS storage types](https://aws.amazon.com/compare/the-difference-between-block-file-object-storage/); [REST](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm); [SOAP](https://www.w3.org/TR/soap12/).

## 3. WAMP and Autobahn

**WAMP (Web Application Messaging Protocol)** is a protocol for real-time communication between applications/devices. In the unit material, it runs over **WebSocket**, which supports full-duplex communication: both ends can send messages without taking turns in a one-way request cycle.

### Client–router–client arrangement

1. A **client** (device, app, or service) sends or receives messages.
2. A **router** acts as the central hub, directing messages.
3. Other clients receive messages or provide services through that router.

### Two WAMP patterns — likely comparison question

- **Publish–Subscribe (PubSub):** event distribution. A publisher sends an event to a **topic**; clients subscribed to that topic receive it. Example: a temperature sensor publishes readings and a dashboard displays updates.

![WAMP PubSub: publisher sends an event through a router to subscribers](assets/wamp-pubsub.svg)

- **Remote Procedure Call (RPC):** request–response interaction. One client asks another to run a named procedure and return a result. Example: an app requests `turnOnLight()` from a smart bulb.

![WAMP RPC: caller requests a procedure through the router and receives a result](assets/wamp-rpc.svg)

Reference: [Crossbar.io WAMP concepts](https://crossbario.readthedocs.io/en/latest/Basic-Concepts.html).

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



# Exam answer bank — Questions 21–40

> The questions overlap, so answers are grouped where one complete answer covers several question numbers. In an exam, use the matching answer and expand or shorten it to suit the mark allocation. Answers below follow the Unit 5 slides; where a practical detail is an example/design choice, it is identified as such.

## Cloud storage — Q21, Q25, Q26, Q35

### Q21. Define cloud storage and explain any four key features. (8 marks)

**Cloud storage** is a service in which data is kept on remote servers managed by a cloud provider and accessed over the internet instead of being stored only on a local drive.

1. **Scalability:** storage can grow as the amount of IoT data increases, for example when more sensors are added.
2. **Accessibility:** authorised users and applications can access stored data over the network from different locations.
3. **Durability and redundancy:** providers use replication/copies to help keep data available and reduce the risk of loss if a component fails.
4. **Security:** encryption, authentication, and access controls help protect data and restrict access.
5. **Pay-as-you-go:** users pay according to service use, which can avoid having to buy and maintain all storage infrastructure upfront.

Together, these features let an IoT system retain and access growing sensor data without relying only on storage attached to each device.

### Q25. State what cloud storage is and name any two models. (6 marks)

Cloud storage keeps data on remote provider-managed servers and makes it accessible through the internet. Two models are **object storage** (data stored as objects and commonly accessed through APIs) and **file storage** (data organised as shared files and folders). A third model is **block storage**, which stores data in disk-like blocks.

### Q26. List any four key advantages of cloud storage. (6 marks)

Any four: **scalability** as data grows; **accessibility** over the internet; **durability and redundancy** through replicated data; **security** controls such as encryption and authentication; and **pay-as-you-go** pricing. Briefly explain each selected point for full marks.

### Q35. Analyze how cloud storage features support an IoT application. (8 marks)

Consider a system collecting readings from many distributed sensors. **Scalability** allows capacity to grow as device numbers and data volumes increase. **Accessibility** lets authorised dashboards and analysis applications retrieve readings from different locations. **Durability** helps preserve data over time, while **redundancy** (keeping copies) helps maintain availability if storage components fail. **Security** measures—encryption, authentication, and access controls—help protect readings and limit who can view or change them. **Pay-as-you-go** can also make variable storage demand more economical. Thus cloud storage supports collecting, retaining, and using IoT data beyond the limits of an individual device.

## Storage models — Q22 and Q28

### Q22. Describe object, file, and block storage with one example each. (8 marks)

- **Object storage:** stores each item as an object containing data, metadata, and a unique identifier. It is suited to unstructured data such as images, video, backups, and logs. **Example:** Amazon S3.
- **File storage:** organises data into files and folders in a shared file system. It is accessed over a network using protocols such as NFS or SMB and suits shared content. **Example:** Amazon EFS.
- **Block storage:** splits data into blocks and presents them like a disk volume, often attached to a virtual machine. It suits high-performance workloads such as databases and VMs. **Example:** Amazon EBS.

### Q28. Compare the three models by data type, access, and use case. (8 marks)

| Model | Data type / organisation | Access method | Suitable use case | Example |
|---|---|---|---|---|
| Object | Unstructured items, each with metadata and an ID | API, commonly REST | Backups, media, logs | Amazon S3 |
| File | Files and folders in a shared file system | Network file access such as NFS/SMB | Shared files or content management | Amazon EFS |
| Block | Data divided into disk-like blocks | Volume attached to a VM | Databases or VM storage | Amazon EBS |

**Conclusion:** choose object for API-accessed items, file for shared folders, and block for disk-like performance.

## Cloud communication APIs — Q23, Q29, Q32

### Q23. What is a communication API? List common APIs from AWS, Google Cloud, Azure, and IBM Cloud. (8 marks)

A **communication API (Application Programming Interface)** defines how an application sends requests to a cloud service and receives responses, commonly over HTTP/HTTPS using data formats such as JSON or XML.

Examples named in the Unit 5 slides:
- **AWS:** S3 API, EC2 API, Lambda API.
- **Google Cloud:** Cloud Storage API, Compute Engine API.
- **Microsoft Azure:** Blob Service REST API, Cognitive Services API.
- **IBM Cloud:** Object Storage API, Watson API.

### Q29. Explain REST APIs, SOAP APIs, and SDKs. (8 marks)

- **REST API:** a common lightweight approach for cloud communication, usually using HTTP methods such as GET, POST, PUT, and DELETE. It is widely usable in web and IoT applications.
- **SOAP API:** a protocol using structured XML messages and formal standards; the slides describe it as appropriate for enterprise integrations.
- **SDK:** a provider's set of language-specific libraries/tools (for example, Python or Java). It simplifies API use by wrapping common requests, so developers do not have to manually build every HTTP request.

**Distinction:** REST and SOAP describe ways to communicate with a service; an SDK is a toolkit that makes using an API easier.

### Q32. Explain the purpose of REST APIs and name two HTTP methods. (6 marks)

REST APIs let an application request or modify cloud resources through a standard HTTP-based interface. They provide a lightweight way for IoT/web applications to communicate with cloud services. Common methods include **GET** to retrieve data and **POST** to submit data; **PUT** and **DELETE** are also used.

### Q36. Evaluate REST, SOAP, and SDK suitability for connecting an IoT app to cloud services. (8 marks)

For a typical web-connected IoT application, a **REST API** is a strong default: the slides describe it as common, lightweight, and suitable for web/IoT use, with familiar HTTP methods. **SOAP** can be more suitable when an integration needs its structured XML messages and formal enterprise standards, but it may be less lightweight for a constrained IoT exchange. An **SDK** is useful when the cloud provider offers a library for the app's language: it simplifies API calls and reduces manual HTTP handling, but it is not a separate communication protocol and still relies on an underlying API. Therefore, choose REST for a simple lightweight cloud connection, SOAP where formal enterprise integration is required, and an SDK where available to simplify implementation. The best choice depends on the application requirements.

## WAMP — Q24, Q27, Q30, Q33, Q37, Q40

### Q24. What is WAMP? Explain client and router roles. (8 marks)

**WAMP** means **Web Application Messaging Protocol**. It is used for real-time communication between applications or devices and, in the unit material, works over WebSocket for bidirectional messaging. A **client** is a device, app, sensor, or service that sends or receives data or requests. The **router** is the central hub: it routes events to interested clients and forwards procedure calls between clients. For example, a sensor client can publish readings and a dashboard client can receive them through the router.

### Q27. Expand WAMP and name its two communication models. (6 marks)

WAMP stands for **Web Application Messaging Protocol**. Its two communication models are **Publish–Subscribe (PubSub)** for event distribution and **Remote Procedure Call (RPC)** for requesting a procedure and receiving a response.

### Q33. Describe the client–router–client architecture. (6 marks)

A client (such as a sensor or app) connects to the WAMP **router**. The router acts as a communication hub and forwards messages to another client. The receiving client may be a subscriber receiving an event or a service/callee handling a procedure request. Clients communicate through the router rather than needing a direct connection to every other client. WAMP uses WebSocket for full-duplex messaging in the slide description.

### Q30. Explain PubSub and RPC with IoT examples. (8 marks)

- **PubSub:** a publisher sends an event on a topic; the router forwards it to clients subscribed to that topic. Example: a temperature sensor publishes readings and one or more dashboards subscribed to the temperature topic receive them.
- **RPC:** a caller requests that a callee run a named procedure; the router forwards the request and returns the result or error. Example: a mobile app calls `turnOnLight()` on a smart bulb.

PubSub is suitable for distributing updates to interested clients; RPC is suitable for a specific request/action that needs a response.

### Q37. Analyze how WAMP supports smart-home monitoring and control. (8 marks)

A temperature sensor acts as a **publisher** and publishes readings to a topic. The WAMP **router** forwards each event to subscribed clients, such as a mobile dashboard, enabling live monitoring without the sensor sending separately to every display. For control, the app acts as an **RPC caller** and requests an operation such as `turnOnLight()` or turning on a fan. The router forwards it to the smart device (the **callee**), which performs the procedure and returns a result. Thus PubSub delivers ongoing sensor updates, while RPC handles direct control requests and responses.

### Q40. Design a WAMP smart-home interaction for temperature updates and light control. (6 marks)

1. Connect a temperature sensor, dashboard, app, and smart bulb as WAMP clients through a router.
2. Sensor publishes temperature readings on a topic; the router forwards events to the dashboard subscribed to that topic.
3. The app sends an RPC request (for example, `turnOnLight()`) through the router to the bulb.
4. The bulb executes the procedure and the result returns through the router to the app.

**Model:** sensor → PubSub topic → router → dashboard; app → RPC call → router → bulb → result.

## AWS IoT — Q31, Q34, Q38, Q39

### Q31. Explain how AWS IoT Core processes messages and integrates with storage/analysis. (8 marks)

Devices connect securely to **AWS IoT Core** using protocols such as MQTT, HTTPS, or WebSockets and send messages containing sensor data. The **Rules Engine** evaluates/routs messages according to configured rules and can direct data to other services or trigger actions. Data can be stored in services such as **Amazon S3** or **DynamoDB**, and processed using **AWS Lambda** or analytics services. Results can support alerts, dashboards, automation, or machine-learning analysis. The flow is: **device → IoT Core → Rules Engine → storage/processing → action or insight**.

### Q34. Explain three ways AWS IoT supports applications: secure communication, scalability, integration. (6 marks)

1. **Secure communication:** IoT Core provides a secure connection for devices to exchange data with AWS services.
2. **Scalability:** the platform is designed to manage IoT deployments from a small number of devices to very large fleets.
3. **Integration:** device data can connect to storage, databases, analytics, AWS Lambda, and AI/ML services, enabling processing and automated responses.

### Q38. Design a smart-agriculture solution using IoT Core, Rules Engine, S3, and SageMaker. (8 marks)

1. Soil-moisture and temperature sensors collect field readings.
2. Sensors send readings securely to **AWS IoT Core** using a supported device protocol.
3. The **Rules Engine** routes incoming readings based on defined conditions; for example, low soil moisture can trigger an irrigation action.
4. Configure the rules/data flow to store readings in **Amazon S3** for longer-term analysis.
5. Use **Amazon SageMaker** with the collected data to build or run a model that identifies patterns or supports prediction (the slides give predictive maintenance as an example of ML use).
6. Present readings or insights to farmers through a dashboard and use the rule-triggered action to support irrigation.

This design combines real-time action from rules with later analysis of stored data.

### Q39. Trace the smart-agriculture data flow from sensors to action. (6 marks)

Soil-moisture and temperature sensors send readings to **AWS IoT Core**. The **Rules Engine** routes messages and can trigger an action, such as starting irrigation when moisture is low. Readings are stored in **Amazon S3** for analysis; analytics or **SageMaker** can use the accumulated data to produce insights/predictions. Farmers can view information on a mobile dashboard. The flow is: **sensors → IoT Core → Rules Engine → action and/or S3 → analysis/insight → dashboard**.

## Coverage checklist

| Questions | Covered above |
|---|---|
| Q21, Q25, Q26, Q35 | Cloud storage definition, models, features, IoT application analysis |
| Q22, Q28 | Storage model descriptions and comparison |
| Q23, Q29, Q32 | API definition/provider examples and REST/SOAP/SDK |
| Q24, Q27, Q30, Q33, Q37, Q40 | WAMP definition, architecture, PubSub, RPC, smart-home design |
| Q31, Q34, Q38, Q39 | AWS IoT flow, benefits, smart-agriculture design and data trace |
