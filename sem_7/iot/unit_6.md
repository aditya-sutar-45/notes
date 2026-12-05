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

# Exam answer bank — Questions 41–60

> Answers are grouped where questions overlap, to avoid learning the same material twice. Expand each point briefly to match the marks. The answers use the case studies and examples in `resources/IOT Unit 6.pdf`.

## Smart home — Q41, Q42, Q45, Q48, Q55

### Q41. Explain the objectives of an IoT-based smart home system. (8 marks)

An IoT smart home connects household devices so they can be monitored and controlled automatically or remotely. Its main objectives are to **automate appliances** such as lights and fans; enable **remote monitoring and control** through a phone or voice interface; **reduce energy consumption** using sensing and schedules; and improve **home safety** through sensors and real-time alerts. It also aims to improve comfort and convenience—for example, adjusting air conditioning based on room temperature or switching on lights when motion is detected at night.

### Q42. Describe the smart-home components and their functions. (8 marks)

- **Sensors** (temperature, motion, light, gas, door): detect conditions or events.
- **Microcontroller/gateway** (e.g., Arduino, Raspberry Pi, ESP8266): processes sensor inputs and communicates with the cloud.
- **Actuators** (relays, motors, switches): operate appliances, such as turning a light on or off.
- **Connectivity** (Wi-Fi, Bluetooth, ZigBee): carries data between devices and the cloud.
- **Cloud platform** (e.g., AWS IoT, Firebase, ThingSpeak): stores and processes sensor data.
- **User interface** (mobile app/web dashboard or voice assistant): allows remote monitoring and control.

### Q45. List six benefits of IoT in smart homes. (6 marks)

1. Better energy efficiency through automatic control.
2. Remote access to appliances from anywhere with an internet connection.
3. Improved security and alerts for gas/fire hazards or unauthorised entry.
4. Convenience through app- or voice-based control.
5. Custom schedules and personalised automation.
6. Improved comfort, for example automatic temperature adjustment.

### Q48. Explain smart-home operation from sensing to monitoring and automation. (8 marks)

Sensors continuously collect data such as temperature, light, and motion. A microcontroller processes the readings and applies programmed rules. Connectivity, such as Wi-Fi, sends readings to a cloud platform for storage/processing and remote access. A mobile app or voice assistant lets the user see the home state and control appliances. If an automation rule is met, the controller operates an actuator: for example, a motion sensor can trigger a light at night, or room temperature can trigger an AC adjustment. The cycle is **sense → process → communicate → monitor/decide → actuate**.

### Q55. Analyze smart-home benefits and challenges with examples. (8 marks)

Smart homes can reduce energy waste by switching lights according to motion or adjusting AC to room temperature. Remote app/voice control increases convenience, and gas, fire, or door sensors can provide safety alerts. However, operation depends on a stable internet connection; a connection failure can limit remote features. Connected devices also raise security and privacy risks if data or access is compromised. Initial installation can be costly, and devices from different manufacturers may not work together. Good planning should therefore balance automation benefits against connectivity, security, cost, and compatibility needs. Examples in the unit include Google Nest, Amazon Alexa/Echo, and Samsung SmartThings.

## Smart city — Q43, Q46, Q49, Q56

### Q43. Explain smart-city IoT components and their functions. (8 marks)

- **Sensors and actuators:** monitor traffic, pollution, bins, and lighting; actuators carry out control actions.
- **Connectivity network:** sends data using options such as Wi-Fi, LoRaWAN, 5G, or NB-IoT.
- **IoT gateway:** aggregates and filters readings from field sensors.
- **Cloud/data centre:** stores and processes large volumes of city data.
- **Analytics/AI:** extracts insights and predictions to support decisions.
- **User interfaces:** dashboards give city administrators and citizens access to information.

### Q46. State six objectives of IoT in smart-city applications. (6 marks)

1. Improve efficiency of city management and public services.
2. Improve mobility and reduce traffic congestion.
3. Increase public safety and support emergency response.
4. Improve energy/resource use and reduce wastage.
5. Monitor environmental health and reduce pollution.
6. Improve citizens' quality of life and access to urban information/services.

### Q49. Describe smart street lighting, parking, and waste management. (8 marks)

- **Smart street lighting:** motion/daylight sensors detect activity and lighting conditions; lights adjust brightness when needed, saving energy.
- **Smart parking:** sensors detect whether spaces are available and transmit the information to an app, helping drivers find parking.
- **Waste management:** sensors in bins detect when bins are full and alert collection services, allowing collection routes to be optimised.

The unit uses Barcelona as an example and reports reduced lighting energy use and improved waste-collection efficiency.

### Q56. Evaluate how traffic, parking, lighting, and waste IoT improve city resources/services. (8 marks)

Traffic sensors and connected signals can support better traffic flow and help reduce congestion. Parking sensors show available spaces, reducing time spent searching. Adaptive lighting uses movement/daylight information to avoid unnecessary energy use. Smart bins report fill levels so collection can be scheduled and routes optimised instead of relying only on fixed schedules. Together these systems can use staff, energy, road space, and collection vehicles more efficiently and provide timely information to citizens. Benefits depend on reliable infrastructure and integration; high cost, privacy/security risks, legacy-system compatibility, and government/private-sector coordination are deployment challenges.

## Environmental monitoring — Q44, Q47, Q50, Q54, Q57

### Q44. Describe environmental-monitoring components and functions. (8 marks)

- **Sensors:** measure air pollutants (e.g., CO₂, PM2.5, NO₂), water indicators (pH, turbidity), soil conditions, temperature, humidity, or noise.
- **Microcontroller/IoT node** (e.g., Arduino, ESP8266, Raspberry Pi): collects and processes sensor readings.
- **Connectivity** (Wi-Fi, GSM, or LoRa): transmits readings from the monitoring location.
- **Cloud platform:** stores and analyses measurements and can compare them with environmental standards.
- **Dashboard/mobile app:** displays values, graphs, maps, and alerts for authorities and the public.

### Q47. Identify environmental parameters and give examples. (6 marks)

IoT sensors can monitor **air quality** (PM2.5, PM10, CO₂, NO₂, SO₂), **water quality** (pH and turbidity), **soil moisture/condition**, **temperature**, **humidity**, and **noise level**. For example, the Delhi case measures PM2.5, PM10, CO₂, NO₂, and SO₂; water monitoring can use pH and turbidity measurements.

### Q50. Explain data collection, transmission, analysis, and alert generation. (8 marks)

Sensors continuously collect readings at different locations. A microcontroller/IoT node gathers and processes them. Wi-Fi, GSM, or LoRa transmits readings to a cloud platform. Cloud applications store and analyse the data, comparing measurements with relevant environmental standards. If a reading exceeds a defined safe limit, the system generates an alert for authorities or displays it on a dashboard. Graphs, maps, and reports make trends understandable. Thus the stages are **measure → transmit → analyse/compare → alert → visualise/report**.

### Q54. Explain how pollution information reaches authorities and citizens. (6 marks)

Sensors at locations measure pollutants such as PM2.5, PM10, CO₂, NO₂, and SO₂. A node and network transmit readings to a cloud/platform for analysis. In the Delhi example, information is sent for real-time analysis by the Central Pollution Control Board (CPCB). Results can be shown as dashboards, maps, graphs, or reports, while mobile apps and websites make air-quality information accessible to citizens. Alerts can notify authorities when levels exceed limits.

### Q57. Analyze environmental-monitoring reliability challenges and measures. (8 marks)

**Challenges:** sensor calibration and maintenance problems can make readings inaccurate; weather/environmental conditions can affect sensor performance; network outages can interrupt transmission; and high setup/operating costs can limit coverage. Large systems also face data integration and privacy concerns.

**Measures based on the system:** calibrate sensors regularly and maintain/replace faulty units; use suitable sensors and protect/place them appropriately for local conditions; monitor device/network status and restore connectivity when readings stop arriving; use the gateway/node to check and organise readings before sending; and compare cloud data with environmental standards and trends to flag implausible results. Provide secure access to dashboards and plan integration between devices/platforms. These steps improve data quality and continuity, though they require ongoing maintenance and investment.

## Smart agriculture — Q51, Q52, Q59

### Q51. Explain an IoT smart-irrigation system. (8 marks)

Soil-moisture and temperature sensors collect field readings. A microcontroller (e.g., Arduino or ESP32) processes the data and sends it using GSM, Wi-Fi, or LoRaWAN to a cloud platform. The platform or controller compares soil moisture with a chosen threshold. If moisture is too low, an actuator operates a pump, sprinkler, or valve; irrigation stops when the required condition is reached. A mobile app/dashboard lets the farmer monitor the field and control irrigation remotely. The Maharashtra example uses soil-moisture/temperature sensors, GSM-enabled Arduino, pumps, and ThingSpeak.

### Q52. Explain how soil-moisture readings automate irrigation. (6 marks)

A soil-moisture sensor measures water content and sends the reading to a controller. The controller compares it with a set threshold (the slides give below 30% as an example). If moisture is below the threshold, the system activates a pump or valve; when the moisture reaches the desired level, irrigation can be stopped. The reading and system status can be sent to a cloud dashboard so the farmer can monitor the process. This supplies water when needed and reduces unnecessary use.

### Q59. Compare agriculture and smart-city IoT by data, actions, and benefits. (6 marks)

| Aspect | Smart agriculture | Smart city |
|---|---|---|
| Data | Soil moisture, temperature, humidity, light, crop/weather conditions | Traffic, parking occupancy, bin fill, lighting, air/noise pollution |
| Automated action | Start/stop pumps, sprinklers, or valves based on readings | Adjust lights/signals, optimise waste collection, share parking/pollution updates |
| Expected benefit | Efficient water/resource use, less manual work, improved crop productivity | Better urban resource use, reduced congestion/waste, improved public services and environmental awareness |

Both use sensors, connectivity, data processing, and dashboards; the monitored setting and resulting actions differ.

## Industrial productivity / predictive maintenance — Q53, Q58, Q60

### Q53. Describe sensors, gateway, analytics, and dashboards in predictive maintenance. (6 marks)

Machine sensors measure conditions such as vibration, temperature, speed, and energy use. An edge device/gateway (e.g., Raspberry Pi or PLC) collects/processes readings and sends them through Ethernet, Wi-Fi, or industrial protocols to a cloud/server. Analytics detects trends or abnormal conditions that may indicate a fault. A dashboard displays machine status and alerts to technicians/managers so maintenance can be planned.

### Q58. Analyze how predictive maintenance detects abnormal conditions and reduces downtime. (8 marks)

Sensors continuously monitor machine vibration, motor temperature, and usage. A gateway sends these readings to a cloud/server, where analytics looks for unusual values or patterns compared with normal operation. When an abnormal condition or likely failure is detected, the system sends an alert to the maintenance team through a dashboard or app. Staff can inspect or service the machine before it breaks down, rather than waiting for failure. This can reduce unplanned downtime, repair costs, and safety risks while extending equipment life. The unit's smart-factory example reports a 25% reduction in unplanned downtime.

### Q60. Evaluate implementation challenges for a factory productivity application and their effects. (6 marks)

- **High setup/integration costs:** can delay deployment or restrict the number of machines monitored.
- **Network security requirements:** weak security can expose operational data or systems to attack, so secure infrastructure is needed.
- **Data overload and lack of skilled analysts:** large volumes can slow analysis or hide useful fault signals, reducing the quality of decisions.
- **Legacy compatibility:** older machines may not connect easily to new IoT platforms, causing gaps in monitoring or extra integration work.

These challenges can reduce coverage, reliability, and the speed or accuracy of productivity improvements unless planned for.

## Source guide

- Smart home: Unit 6 PDF, smart-home objectives, components, operation, benefits, and challenges.
- Smart city: Unit 6 PDF, smart-city components, Barcelona applications, objectives, and challenges.
- Environment: Unit 6 PDF, monitoring components, Delhi example, data flow, and reliability issues.
- Agriculture: Unit 6 PDF, smart irrigation system design and Maharashtra example.
- Industrial productivity: Unit 6 PDF, IIoT components, predictive-maintenance example, benefits, and challenges.
