# driver-behavioral-analysis
Analyse habits of drivers using data collected from vehicle OBD port

### Description:
This project analyzes driver habits by collecting real-time data from a vehicle's OBD-II port. Parameters like speed, RPM, throttle position, and braking patterns are gathered using a Bluetooth OBD scanner. This data is used to classify driving behavior (e.g., safe, aggressive, or risky). The goal is to provide feedback that promotes safer, more efficient driving and supports applications like insurance risk profiling and fleet management.

#### Key Features:
- Real-time OBD-II data logging
- Driving behavior classification
- Feedback for driver awareness
  
#### Technologies and tools
- OBD-II Scanner
- Embedded system for data acquisition
- Cloud platform for data storage and processing

### Timeline:
#### Week 2 - 3:
  - OBD-II port analysis
  - System architecture
  - Technologies and tools

#### Week 3 - 4:
  - Define data structure for each record
  - Hardware components that is going to be used, Clarify libraries that can be used

#### Week 4 - 5:
  - Setup the basic functionalities related to the microcontroller. Create logic to request data and collect the response, format the data according to the data structure which is defined previously

#### Week 5 - 6:
  - connect to the vehicle OBD-II port, simulation, initial testing
  - Possibly use a software like SaavyCAN to check data requests and responses received from the ECU

#### Week 6 - 7:
  - Feature Extraction Method, define how data is processed to extract features relevant to driving behavior

#### Week 7 - 8:
  - choose machine learning models (refer previous )
  - Feedback system development

#### Week 8 - 9:
  - Visualization, dashboard design, data to be shown to the drivers

#### Week 9 - 10:
  - Testing and debugging (Conduct multiple test drives, to check data retrieval, data processing)

#### Week 10 - 11:
  - Optimization and final integration
