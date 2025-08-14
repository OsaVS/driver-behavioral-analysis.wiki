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