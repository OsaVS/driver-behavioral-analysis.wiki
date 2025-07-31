# System Design

<img width="4091" height="1876" alt="Blank diagram - Page 1 (1)" src="https://github.com/user-attachments/assets/289b2a48-5e27-4ea7-adf1-4a32e0f2994c" />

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

