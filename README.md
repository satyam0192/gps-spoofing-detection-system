# gps-spoofing-detection-system
## Adversarial Defense and Anti-Spoofing Strategy

### Overview
This project designs a fraud detection system for a delivery platform where some partners use GPS spoofing to manipulate location data. The goal is to detect such behavior while protecting genuine users.

---

### 1. Fake GPS Detection

We detect spoofing using anomaly checks:

- Speed anomalies: unrealistic distance covered in short time  
- Path discontinuity: teleportation instead of continuous movement  
- Behavioral patterns: perfectly straight paths and constant speed  

---

### 2. Data Signals Used

- GPS coordinates  
- Timestamps  
- Device ID  
- IP address  
- Route history  

---

### 3. Sensor-Based Verification

- Accelerometer for motion detection  
- Gyroscope for orientation changes  

Mismatch between GPS movement and sensor data indicates possible spoofing.

---

### 4. Fraud Ring Detection

- Identical routes across multiple users  
- Same timing patterns  
- Shared devices or IPs  

This helps detect coordinated fraud groups.

---

### 5. Risk Scoring System

- Low risk: normal activity  
- Medium risk: monitoring and warnings  
- High risk: manual review or restriction  

No immediate bans to reduce false positives.

---

### 6. Challenge-Based Verification

- Location confirmation prompts  
- Optional manual checks  

Helps verify suspicious users.

---

### 7. Protecting Genuine Users

- No action based on a single anomaly  
- Multiple signals required  
- Manual review for high-risk cases  

---

### Conclusion

The system combines behavioral analysis, sensor validation, and network intelligence to detect fraud while ensuring fairness and scalability.
