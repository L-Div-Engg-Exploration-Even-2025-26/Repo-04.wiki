

5.# Task 3: Justification for the Scores Given

| Design No. | Objective                | Score Allocated | Justification for the Score                                  |
|------------|-------------------------|-----------------|--------------------------------------------------------------|
| 1          | Safety and Reliability  | (-)             | Less safety due to basic sensors and no redundancy           |
|            | Surveillance Capacity   | (-)             | Limited camera/sensor coverage                               |
|            | Mobility and Terrain    | (+)             | Can move on moderate terrain                                 |
|            | Portability            | (+)             | Lightweight and easy to carry                                |
|            | Detection Accuracy     | (-)             | Low accuracy in detecting mines/metals                       |
| 2          | Safety and Reliability  | (+)             | Better safety with improved sensor integration               |
|            | Surveillance Capacity   | (+)             | Good camera and monitoring system                            |
|            | Mobility and Terrain    | (+)(+)          | Works well on rough terrain                                  |
|            | Portability            | (-)             | Moderate weight, manageable                                 |
|            | Detection Accuracy     | (+)(+)          | High accuracy using advanced detection sensors               |
| 3          | Safety and Reliability  | 0               | Standard reference design                                    |
|            | Surveillance Capacity   | 0               | Average surveillance capability                              |
|            | Mobility and Terrain    | 0               | Normal terrain adaptability                                  |
|            | Portability            | 0               | Standard weight and size                                     |
|            | Detection Accuracy     | 0               | Baseline detection performance                               |
| 4          | Safety and Reliability  | (-)             | Slightly lower reliability in harsh conditions               |
|            | Surveillance Capacity   | (+)             | Improved surveillance system                                 |
|            | Mobility and Terrain    | (+)             | Good terrain handling                                        |
|            | Portability            | (+)             | Compact design                                               |
|            | Detection Accuracy     | (+)             | Good detection but not highest                               |
| 5          | Safety and Reliability  | (+)(+)          | Highly safe and reliable                                     |
|            | Surveillance Capacity   | (+)             | Good monitoring system                                       |
|            | Mobility and Terrain    | (+)(+)          | Works well on all terrains                                   |
|            | Portability            | (+)(+)          | Easy to carry and deploy                                     |
|            | Detection Accuracy     | (+)             | Accurate detection system                                    |

## Task 2: Pugh Chart for Alternative Designs

| Design Objectives                 | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 |
|----------------------------------|---------|----------|----------|----------|----------|----------|
| Safety and Reliability           | 9       | (-)      | (+)      | Datum    | (-)      | (+)(+)   |
| Surveillance Capacity            | 7       | (-)      | (+)      | Datum    | (+)      | (+)      |
| Mobility and Terrain Adaptability| 8       | (+)      | (+)(+)   | Datum    | (+)      | (+)(+)   |
| Portability                      | 8       | (+)      | (-)      | Datum    | (+)      | (+)(+)   |
| Detection Accuracy               | 7       | (-)      | (+)(+)   | Datum    | (+)      | (+)      |
| **Score (+)**                    |         | 16       | 46       | 0        | 30       | 64       |
| **Score (-)**                    |         | 26       | 8        | 0        | 9        | 0        |
| **Total**                        |         | 10       | 38       | 0        | 21       | 64       |

<img width="1026" height="669" alt="image" src="https://github.com/user-attachments/assets/1ff43e38-ff76-4141-8dcf-50ca89c59e57" />

## Activity 2.2: Subsystem List

| SL. No. | Subsystem                         |
|---------|----------------------------------|
| 1       | Detection system                 |
| 2       | Mobility System                  |
| 3       | Control and communication system |

---

## Activity 3: Interaction Details

### 🔴 Subsystem 1 Interactions

| Type     | Subsystem 2                                      | Subsystem 3                              |
|----------|--------------------------------------------------|------------------------------------------|
| Spatial  | Mounted at front of robot for ground scanning    | Connected to control unit internally     |
| Data     | Sends detection signals for movement decision    | Transfers sensor data to controller      |
| Material | Sensor casing fixed to chassis                   | Wired connections (circuits, cables)     |

---

### 🔵 Subsystem 2 Interactions

| Type     | Subsystem 1                          | Subsystem 3                         |
|----------|--------------------------------------|-------------------------------------|
| Spatial  | Carries detector across terrain      | Connected with control unit         |
| Data     | Receives signals to move             | Gets commands from controller       |
| Material | Mechanical support for sensors       | Motors connected via wiring         |

---

### 🟢 Subsystem 3 Interactions

| Type     | Subsystem 1                                | Subsystem 2                         |
|----------|--------------------------------------------|-------------------------------------|
| Spatial  | Central unit placed inside robot           | Connected to motor drivers          |
| Data     | Receives and processes sensor data         | Sends movement commands             |
| Material | Electronic circuit and microcontroller     | Electrical connections to motors    |
