### Data Collection
- Data is retrieved from OBD-II port through requests sent to the vehicle ECU

#### Data retrieved
- Engine RPM (0x0C)
- Vehicle Speed (0x0D)
- Throttle Position (0x11)
- Engine Coolant Temperature (0x67)

reference: 
- [OBD-II_PIDs](https://en.wikipedia.org/wiki/OBD-II_PIDs#CAN_(11-bit)_bus_format)
- Driver Behaviour Classification: A Research using OBD-II Data and Machine Learning Nur Farisya Aqilah Muhamad Fadzil1, Hilda Mohd Fadzir1. Hafizah Mansor1,*, Untung Rahardja2.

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

- Kaggle notebook: [Kaggle_notebookb97b85f9ee](https://www.kaggle.com/code/osandasamaratunge/notebookb97b85f9ee)

#### Dataset

Source: exp1_14drivers_14cars_dailyRoutes.csv

Size: ~60,000 rows × 33 columns

Key features used:
- ENGINE_LOAD
- ENGINE_RPM
- SPEED
- THROTTLE_POS

#### Steps Performed
##### 1. Data Loading & Inspection
- Loaded dataset with pandas
- Checked structure and missing values (df.info())

##### 2. Feature Selection
- Chose core driving features: load, RPM, speed, throttle

##### 3. Feature Engineering
- Speed–RPM ratio = normalized speed / normalized RPM
- Acceleration = change in speed over time

##### 4. Data Cleaning
- Replaced missing values with column means
- Scaled values with StandardScaler

##### 5. Clustering (Unsupervised Learning)
- Applied K-Means (k=2)
- Found two groups of drivers: Cluster 0 → Higher RPM & speed → Aggressive, Cluster 1 → Lower RPM & speed → Safe
- Mapped clusters to driver_label (0 = Safe, 1 = Aggressive)

##### 6. Classification (Supervised Learning)
- Split dataset into training/testing (75/25)
- Trained Decision Tree classifier on engineered features

#### Current Results
- K-Means successfully separated safe vs aggressive driving styles
- Decision Tree provided initial supervised classification performance