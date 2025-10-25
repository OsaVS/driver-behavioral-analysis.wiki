# OBD_Device
![IMG_20251023_200647](https://github.com/user-attachments/assets/4e14cf27-6f0a-41c5-8d16-b488ca827eb7)
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/eeed40dd-87bc-4cc3-aeb4-7f0beaa9b169" />

# Web Dashboard
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/ae14053d-b96e-4210-b53d-8d5a0e654dc9" />
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/a1c4325b-7b0a-4905-b94e-cc1b61270f2e" />

# Hardware Implementation
- MCP2515 has been used as the CAN module
- SD card module was not used

# Data Processing
- Chosen features are Engine RPM, speed, engine load ad throttle position.
- Applying clustering algorithms were not successful as there were unable to clearly derive class with clear boundaries. K-Means algorithm has shown only silhouette score of 0.377 and for DBSCAN (Density-Based Spatial Clustering of Applications with Noise) required relatively high epsilon value to form clusters indicating chosen feature set alone was insufficient for robust classification of driving behavior.
- Chen, Shi-Huang, Jeng-Shyang Pan, and Kaixuan Lu. "Driving behavior analysis based on vehicle OBD information and adaboost algorithms." In Proceedings of the international multiconference of engineers and computer scientists, vol. 1, pp.18-20. 2015. Thresholds defined in this research paper has been used to classify driving behavior as 'Normal' and 'Bad'.