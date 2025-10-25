# System Design
<img width="auto" height="auto" alt="Blank diagram (1)" src="https://github.com/user-attachments/assets/27c66acc-5cd4-438e-b08e-2b130caddc59" />



<img width="auto" height="auto" alt="Screenshot 2025-08-05 085207" src="https://github.com/user-attachments/assets/4bc4fa83-63eb-4b18-a31a-e2b5181dc98c" />


## System Architecture Overview
### Vehicle Level
- **Components:** ESP32-WROOM-32, TJA1050 CAN transceiver, SD module
- **Function:** OBD-II/CAN data acquisition, local processing, store locally and secure wireless transmission

### Network/Communication
- **MQTT Broker** (Mosquitto)
- **Function:** Efficient, lightweight, publish/subscribe messaging for secure, reliable data transfer

### Cloud and Dashboard
- **Cloud databases:** Storage and analytics
- **Web dashboards:** Visualizations

## Hardware Components

| Component            | Role                                             |
| -------------------- | ------------------------------------------------ |
| **ESP32-WROOM-32**   | MCU for processing, WiFi, Bluetooth connectivity |
| **TJA1050**          | CAN transceiver for OBD-II/CAN bus communication |
| **OBD-II Port**      | Data interface with vehicle ECUs                 |
| **Optional Add-ons** | GPS, inertial sensors (for advanced analytics)   |
| **SD Card Module**   | Storing data when WiFi is not connected          |
### Hardware Integration

-  **TJA1050 Connections:**
    - CAN_H (OBD-II pin 6) ↔ TJA1050 CANH   
    - CAN_L (OBD-II pin 14) ↔ TJA1050 CANL    
    - TJA1050 RX/TX ↔ ESP32 UART/CAN GPIO    
    - Power: ESP32 (3.3V), TJA1050 (5V)    
    
- **ESP32 Connectivity:** WiFi for MQTT
- **SD Card Module:** 
	- Connectivity: SPI
	- Power: ESP32 (3.3V)

## Software Architecture Overview

### Embedded Software (ESP32-WROOM-32)

- **CAN Communication**: Using ESP32 CAN controller to talk to TJA1050 and manage OBD-II PID queries (ISO 15765-4)
- **Data Processing:** Local preprocessing, event detection, and data validation
- **MQTT Client:** Publish structured data (JSON) to MQTT broker
- **Power:** Have to cutoff vehicle battery when it's not running
- **Time:** NTP(Network Time Protocol) - used to synch time
- **Libraries:** esp32_obd2 _(provide a platform to interpret data received from obd-II and request data)_, esp32_can _(base library used for esp32_obd2)_
- **To be decided:** How to connect ESP32 to a given WiFi
 
### MQTT Communication
- **Security:** TLS/SASL over MQTT for encrypted and authenticated data -
_Security is important because data retrieved from the OBDII port can be sensitive._
- **Broker:** Mosquitto - 
_A fully open-source and a lightweight MQTT broker, which can be easy to setup. Throughout and number of connections are not limited. Supports basic TLS and authentication. Google Cloud Platform will be use to host this broker._
- **Topic format:** `vehicle/<vehicleID>/` 
Data is published in JSON format, in which for a timestamp data retrieved from the OBD-II port.
This topic structure is used for more scalability. Otherwise there could be at least 5 topics for one vehicle not going to scale well with the number of vehicles.