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

- **System purpose:** connect household devices for automatic or remote monitoring and control.
- **Automate appliances:** control lights, fans, and other devices.
- **Enable remote access:** monitor/control through a phone or voice interface.
- **Reduce energy use:** apply sensing and schedules.
- **Improve safety:** use sensors and real-time alerts.
- **Increase comfort/convenience:** e.g., adjust AC to room temperature or switch on lights when motion is detected at night.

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

1. **Sense:** collect temperature, light, and motion data.
2. **Process:** the microcontroller applies programmed rules to readings.
3. **Communicate:** Wi-Fi sends readings to the cloud for storage/processing and remote access.
4. **Monitor/control:** the user checks home status and controls appliances through an app or voice assistant.
5. **Actuate:** when a rule is met, an actuator responds—for example, motion triggers a light at night or high room temperature triggers an AC adjustment.

**Cycle:** sense → process → communicate → monitor/decide → actuate.

### Q55. Analyze smart-home benefits and challenges with examples. (8 marks)

- **Benefits:** motion-based lighting and temperature-based AC control can reduce energy waste; remote app/voice control adds convenience; gas, fire, or door sensors can provide safety alerts.
- **Challenges:** unstable internet can limit remote features; connected devices create security/privacy risks; installation can cost more; devices from different manufacturers may not be compatible.
- **Evaluation:** plan for connectivity, security, cost, and compatibility while capturing automation benefits.
- **Unit examples:** Google Nest, Amazon Alexa/Echo, Samsung SmartThings.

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

- **Barcelona example:** the unit reports reduced lighting energy use and improved waste-collection efficiency.

### Q56. Evaluate how traffic, parking, lighting, and waste IoT improve city resources/services. (8 marks)

- **Traffic:** sensors and connected signals support flow and help reduce congestion.
- **Parking:** sensors show available spaces, reducing search time.
- **Lighting:** movement/daylight information helps avoid unnecessary energy use.
- **Waste:** smart bins report fill levels so collection and routes can be optimised.
- **Overall benefit:** use staff, energy, road space, and collection vehicles more efficiently; provide timely citizen information.
- **Challenges:** benefits depend on reliable infrastructure/integration; deployment faces high cost, privacy/security risks, legacy compatibility, and coordination needs.

## Environmental monitoring — Q44, Q47, Q50, Q54, Q57

### Q44. Describe environmental-monitoring components and functions. (8 marks)

- **Sensors:** measure air pollutants (e.g., CO₂, PM2.5, NO₂), water indicators (pH, turbidity), soil conditions, temperature, humidity, or noise.
- **Microcontroller/IoT node** (e.g., Arduino, ESP8266, Raspberry Pi): collects and processes sensor readings.
- **Connectivity** (Wi-Fi, GSM, or LoRa): transmits readings from the monitoring location.
- **Cloud platform:** stores and analyses measurements and can compare them with environmental standards.
- **Dashboard/mobile app:** displays values, graphs, maps, and alerts for authorities and the public.

### Q47. Identify environmental parameters and give examples. (6 marks)

- **Air:** PM2.5, PM10, CO₂, NO₂, SO₂.
- **Water:** pH and turbidity.
- **Other parameters:** soil moisture/condition, temperature, humidity, and noise level.
- **Examples:** Delhi monitors PM2.5, PM10, CO₂, NO₂, and SO₂; water monitoring can measure pH and turbidity.

### Q50. Explain data collection, transmission, analysis, and alert generation. (8 marks)

1. **Collect:** sensors continuously measure readings at different locations.
2. **Process:** a microcontroller/IoT node gathers and processes readings.
3. **Transmit:** Wi-Fi, GSM, or LoRa sends data to a cloud platform.
4. **Analyse:** cloud applications store data and compare it with environmental standards.
5. **Alert:** unsafe readings trigger alerts to authorities or dashboards.
6. **Visualise:** graphs, maps, and reports show trends.

**Stages:** measure → transmit → analyse/compare → alert → visualise/report.

### Q54. Explain how pollution information reaches authorities and citizens. (6 marks)

1. Sensors measure pollutants such as PM2.5, PM10, CO₂, NO₂, and SO₂.
2. A node and network send readings to a cloud/platform for analysis.
3. **Delhi example:** data is sent for real-time analysis by the Central Pollution Control Board (CPCB).
4. Dashboards, maps, graphs, or reports display results; mobile apps/websites provide citizen access.
5. Alerts notify authorities when levels exceed limits.

### Q57. Analyze environmental-monitoring reliability challenges and measures. (8 marks)

**Challenges:**
- Calibration/maintenance problems can make readings inaccurate.
- Weather and environmental conditions can affect sensor performance.
- Network outages interrupt transmission; high setup/operating costs can limit coverage.
- Large systems also face data-integration and privacy concerns.

**Measures based on the system:**
- Calibrate sensors regularly; maintain or replace faulty units.
- Choose suitable sensors and protect/place them for local conditions.
- Monitor device/network status and restore connectivity when readings stop.
- Use the gateway/node to check and organise readings before sending.
- Compare cloud data with standards and trends to flag implausible results.
- Secure dashboard access and plan integration between devices/platforms.

- **Trade-off:** these steps improve data quality and continuity but require ongoing maintenance and investment.

## Smart agriculture — Q51, Q52, Q59

### Q51. Explain an IoT smart-irrigation system. (8 marks)

1. **Sense:** soil-moisture and temperature sensors collect field readings.
2. **Process/transmit:** an Arduino/ESP32 processes the data and sends it by GSM, Wi-Fi, or LoRaWAN to the cloud.
3. **Decide:** the platform/controller compares moisture with a threshold.
4. **Act:** if moisture is too low, an actuator runs a pump, sprinkler, or valve; irrigation stops when the required level is reached.
5. **Monitor:** a mobile app/dashboard lets the farmer view conditions and control irrigation remotely.

**Maharashtra example:** soil-moisture/temperature sensors, GSM-enabled Arduino, pumps, and ThingSpeak.

### Q52. Explain how soil-moisture readings automate irrigation. (6 marks)

1. A soil-moisture sensor measures water content and sends the reading to a controller.
2. The controller compares it with a threshold (the slides give below 30% as an example).
3. If moisture is below the threshold, a pump or valve is activated.
4. Irrigation stops when moisture reaches the desired level.
5. Readings/status can be sent to a cloud dashboard for farmer monitoring.

- **Benefit:** supplies water when needed and reduces unnecessary use.

### Q59. Compare agriculture and smart-city IoT by data, actions, and benefits. (6 marks)

| Aspect | Smart agriculture | Smart city |
|---|---|---|
| Data | Soil moisture, temperature, humidity, light, crop/weather conditions | Traffic, parking occupancy, bin fill, lighting, air/noise pollution |
| Automated action | Start/stop pumps, sprinklers, or valves based on readings | Adjust lights/signals, optimise waste collection, share parking/pollution updates |
| Expected benefit | Efficient water/resource use, less manual work, improved crop productivity | Better urban resource use, reduced congestion/waste, improved public services and environmental awareness |

- **Shared pattern:** both use sensors, connectivity, data processing, and dashboards; the monitored setting and resulting actions differ.

## Industrial productivity / predictive maintenance — Q53, Q58, Q60

### Q53. Describe sensors, gateway, analytics, and dashboards in predictive maintenance. (6 marks)

1. **Sensors:** measure machine vibration, temperature, speed, and energy use.
2. **Gateway:** a Raspberry Pi/PLC collects and processes readings.
3. **Connectivity:** Ethernet, Wi-Fi, or industrial protocols send readings to a cloud/server.
4. **Analytics:** detects trends or abnormal conditions that may indicate a fault.
5. **Dashboard:** displays machine status and alerts so technicians/managers can plan maintenance.

### Q58. Analyze how predictive maintenance detects abnormal conditions and reduces downtime. (8 marks)

1. Sensors continuously monitor machine vibration, motor temperature, and usage.
2. A gateway sends readings to a cloud/server.
3. Analytics identifies unusual values/patterns compared with normal operation.
4. When abnormal conditions or likely failure are detected, an alert goes to the maintenance team via a dashboard/app.
5. Staff inspect/service the machine before breakdown.
6. This can reduce unplanned downtime, repair costs, and safety risks while extending equipment life.

**Unit example:** the smart factory reports a 25% reduction in unplanned downtime.

### Q60. Evaluate implementation challenges for a factory productivity application and their effects. (6 marks)

- **High setup/integration costs:** can delay deployment or restrict the number of machines monitored.
- **Network security requirements:** weak security can expose operational data or systems to attack, so secure infrastructure is needed.
- **Data overload and lack of skilled analysts:** large volumes can slow analysis or hide useful fault signals, reducing the quality of decisions.
- **Legacy compatibility:** older machines may not connect easily to new IoT platforms, causing gaps in monitoring or extra integration work.

- **Effect:** without planning, these challenges can reduce coverage, reliability, and the speed or accuracy of productivity improvements.

## Source guide

- Smart home: Unit 6 PDF, smart-home objectives, components, operation, benefits, and challenges.
- Smart city: Unit 6 PDF, smart-city components, Barcelona applications, objectives, and challenges.
- Environment: Unit 6 PDF, monitoring components, Delhi example, data flow, and reliability issues.
- Agriculture: Unit 6 PDF, smart irrigation system design and Maharashtra example.
- Industrial productivity: Unit 6 PDF, IIoT components, predictive-maintenance example, benefits, and challenges.
