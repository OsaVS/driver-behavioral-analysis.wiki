### Data Collection
- Data is retrieved from OBD-II port through requests sent to the vehicle ECU

#### Data retrieved
- Engine RPM (0x0C)
- Vehicle Speed (0x0D)
- Throttle Position (0x11)
- Engine Coolant Temperature (0x67)

reference: [OBD-II_PIDs](https://en.wikipedia.org/wiki/OBD-II_PIDs#CAN_(11-bit)_bus_format)

Datasets: [OBD-II_DataSet_by_Cephas Barreto](https://www.kaggle.com/datasets/cephasax/obdii-ds3)

### Data format
- Data retrieved from the OBD-II port are collected for an instance and formatted using JSON
- MQTT is used to transfer data 
```JSON
{
  "timestamp": "2025-08-11T09:20:00Z",
  "rpm": 2500,
  "speed": 72,
  "throttle": 45,
  "fuel_level": 60,
  "engine_temp": 88
}
```

### Data Processing
- Still to be finalized