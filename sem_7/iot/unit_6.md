# Unit 6 — Case Studies Illustrating IoT Design

> **Source:** `resources/IOT Unit 6.pdf` (Chapter 6). Notes summarise the case studies and their stated components, operation, benefits, and challenges.

## Core IoT system pattern — memorise

Most case studies follow this flow:

**Sensors → IoT node/gateway → network → cloud/platform and analytics → dashboard/app → decision or actuator action**

- **Sensors** measure physical conditions or machine activity.
- **IoT node/gateway** gathers and may process or aggregate readings.
- **Connectivity** sends data to other devices or a cloud service.
- **Cloud/analytics** stores and interprets data; thresholds or analysis can trigger decisions.
- **Dashboard/app** lets people view information, alerts, or control the system.
- **Actuators** carry out actions such as operating a pump, light, or valve.

## 1. Smart home

**Purpose:** Automate household appliances and enable remote monitoring/control to improve comfort, energy efficiency, security, and convenience.

- **Components:** temperature, motion, light, gas, and door sensors; microcontroller/gateway (e.g., Arduino, Raspberry Pi, ESP8266); actuators (relays, motors, switches); Wi-Fi/Bluetooth/ZigBee; cloud platform; mobile/web interface.
- **Operation:** Sensors collect readings → controller processes them → data is sent over the network to the cloud → user monitors/controls through an app or voice assistant → rules can automate actions.
- **Examples:** lights switch on when motion is detected at night; AC responds to room temperature; doors lock when nobody is home.
- **Example build in slides:** Arduino UNO + ESP8266; PIR, LDR, DHT11 sensors; Blynk or ThingSpeak.
- **Benefits:** lower energy waste, remote access, alerts for hazards/entry, convenience, custom schedules.
- **Challenges:** reliable internet needed; security/privacy risks; installation cost; device compatibility.
- **Examples named:** Google Nest, Amazon Alexa/Echo, Samsung SmartThings.

## 2. Smart city

**Purpose:** Use connected systems to improve city services, sustainability, mobility, safety, and quality of life.

- **Components:** sensors and actuators; connectivity (e.g., Wi-Fi, LoRaWAN, 5G, NB-IoT); IoT gateways; cloud/data centres; analytics/AI; dashboards and citizen interfaces.
- **Operation:** Urban sensors collect data → network transmits it → platform stores and analyses it → authorities/systems make decisions (e.g., traffic signal changes, power management, alerts) → dashboards inform officials and citizens.
- **Applications:** traffic and parking management, smart lighting, waste collection, pollution monitoring, public safety.
- **Barcelona example in slides:** adaptive street lighting; sensors identify parking spaces; smart bins signal when full; air/noise sensors track pollution.
- **Benefits:** better resource use, reduced congestion and waste, environmental monitoring, public safety, citizen access to services.
- **Challenges:** expensive infrastructure and long-term investment; privacy/security; integration with legacy systems; coordination between government and businesses.
- **Examples named:** Singapore Smart Nation, Amsterdam Smart City, Pune Smart City.

## 3. Environmental monitoring

**Purpose:** Continuously measure environmental conditions and provide data/alerts to support protection, planning, and public awareness.

- **Parameters:** air quality (e.g., CO₂, PM2.5, NO₂), water quality (pH, turbidity), soil conditions, temperature, humidity, and noise.
- **Components:** sensors; microcontroller/IoT node; Wi-Fi, GSM, or LoRa; cloud platform; dashboard/mobile app.
- **Operation:** Sensors collect readings → readings are transmitted to cloud → data is analysed and compared with standards → unsafe levels trigger alerts → graphs/maps/reports communicate results.
- **Delhi air-quality example in slides:** sensors measure PM2.5, PM10, CO₂, NO₂, and SO₂; readings are sent for analysis; citizens can view information on apps/websites.
- **Benefits:** real-time monitoring, early warning, evidence for decisions and policy, public awareness, support for sustainability.
- **Challenges:** sensor calibration and maintenance; environmental effects on accuracy; large-scale cost; privacy and integration issues.
- **Examples named:** urban AQI systems; Ganga water-quality monitoring; wildlife and forest monitoring.

## 4. Smart agriculture

**Purpose:** Apply connected sensing and automation to improve crop productivity and use water and other resources efficiently; also called data-driven or precision agriculture.

- **Components:** soil/weather/crop sensors; microcontroller or node (e.g., Arduino, Raspberry Pi, ESP32); GSM/Wi-Fi/LoRaWAN; cloud platform; mobile/web app; actuators such as pumps, sprinklers, and valves.
- **Operation:** Sensors measure soil moisture, temperature, humidity, and light → controller/cloud interprets readings → thresholds guide decisions → actuators automate irrigation → farmer monitors remotely.
- **Example rule:** if soil moisture falls below a set threshold (the slides give 30% as an example), irrigation can start.
- **Maharashtra irrigation example in slides:** soil-moisture and temperature sensors; GSM-enabled Arduino controls pumps; data is monitored using ThingSpeak.
- **Technologies named:** DHT11, YL-69 soil-moisture sensor, Arduino UNO, SIM900 GSM module.
- **Benefits:** water efficiency, potentially improved yield and soil health, less manual work and energy use, data for planning.
- **Challenges:** initial device cost; rural connectivity; technical skills and maintenance; privacy/reliability concerns.
- **Examples named:** John Deere Precision Agriculture, Climate FieldView, Fasal, CropIn, KisanHub.

## 5. Productivity applications / Industrial IoT (IIoT)

**Purpose:** Connect machines and use operational data to improve efficiency, reduce downtime/costs, and support better management decisions.

- **Components:** machine sensors (temperature, vibration, speed, energy); edge device/gateway (e.g., Raspberry Pi or PLC); Ethernet/Wi-Fi and industrial protocols (e.g., MQTT, Modbus); cloud/server; analytics; dashboards/mobile apps.
- **Operation:** Sensors monitor machines → data goes to gateway/cloud → analytics detects trends or abnormalities → alerts or maintenance actions are triggered → staff monitor performance on dashboards.
- **Key idea — predictive maintenance:** Use condition data and analytics to identify likely equipment failures before breakdown, allowing maintenance to be planned.
- **Example:** factory sensors track vibration, motor temperature, and usage; analytics predicts failure; maintenance teams receive alerts.
- **Benefits:** increased productivity, less unplanned downtime, reduced repair/energy costs, better planning, earlier detection of unsafe conditions.
- **Challenges:** setup/integration cost; network security; large volumes of data and need for skilled analysis; compatibility with legacy equipment.
- **Examples named:** Siemens MindSphere, GE Predix, Bosch Connected Industry, Tata Steel.

## High-value comparison / exam points

| Case study | Main data measured | Typical action or outcome |
|---|---|---|
| Smart home | Motion, temperature, light, gas, door status | Control appliances; automate comfort/security |
| Smart city | Traffic, parking, waste, pollution, lighting | Optimise public services and city resources |
| Environment | Air, water, soil, noise, weather | Detect pollution and alert authorities/public |
| Agriculture | Soil moisture, temperature, humidity, light | Automate irrigation and improve resource use |
| IIoT/productivity | Machine vibration, temperature, speed, energy | Predict faults and reduce downtime |

**Likely exam focus:** explain the system flow; identify components and their roles; give one use-case example; state benefits and challenges. For any case study, connect **measured data → analysis/decision → practical action**.
