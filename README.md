# Smart Driver Drowsiness Detection System

## Project Overview

The **Smart Driver Drowsiness Detection System** is a Computer Vision-based project designed to monitor driver fatigue by analyzing facial features and head movements.

The system uses **MediaPipe FaceMesh and OpenCV** to detect facial landmarks and identify potential signs of drowsiness, such as prolonged eye closure, yawning, and head nodding.

By combining multiple facial and behavioral indicators, the system classifies the driver's state as Normal or Drowsy and generates an alert when drowsiness is detected.

## Project Objectives

- Develop a Computer Vision-based driver monitoring system.
- Detect facial landmarks and track eye, mouth, and iris movements.
- Identify signs of fatigue using facial feature analysis.
- Estimate head posture and gaze direction.
- Classify the driver's condition based on multiple indicators.
- Generate alerts when signs of drowsiness are detected.

## Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Facial Landmark Detection | MediaPipe FaceMesh |
| Numerical Processing | NumPy |
| Head Pose Estimation | OpenCV solvePnP |
| Development Environment | Python, VS Code |

## Key Features

- **Real-Time Facial Landmark Detection:** Uses MediaPipe FaceMesh to identify facial landmarks.
- **Eye Closure Detection:** Analyzes eye movements using Eye Aspect Ratio (EAR).
- **Yawning Detection:** Uses Mouth Aspect Ratio (MAR) to identify yawning.
- **Head Pose Estimation:** Calculates roll, pitch, and yaw angles to monitor head movements.
- **Gaze Estimation:** Uses iris landmarks to estimate gaze direction.
- **Driver State Classification:** Combines multiple indicators to identify potential drowsiness.
- **Alert Generation:** Displays a warning when drowsiness persists beyond a defined threshold.

## Methodology

### 1. Facial Landmark Detection

- Uses MediaPipe FaceMesh to detect facial landmarks.
- Identifies important points around the eyes, mouth, and iris.
- Tracks facial movements from video frames.

### 2. Eye Aspect Ratio (EAR)

- Calculates the Eye Aspect Ratio using eye landmark coordinates.
- Monitors eye closure based on a predefined threshold.
- Detects prolonged eye closure as a potential sign of drowsiness.

### 3. Mouth Aspect Ratio (MAR)

- Calculates the Mouth Aspect Ratio using upper and lower lip landmarks.
- Identifies mouth movements associated with yawning.
- Tracks yawning activity using predefined thresholds.

### 4. Head Pose Estimation

- Uses OpenCV's `solvePnP` method to estimate head orientation.
- Calculates three head rotation angles:
  - Roll
  - Pitch
  - Yaw
- Identifies head nodding and looking-away movements.

### 5. Gaze Estimation

- Detects iris positions using facial landmarks.
- Calculates the distance between iris centers and eye centers.
- Uses gaze measurements as an additional indicator of head and eye direction.

### 6. Driver State Classification

The system evaluates multiple indicators, including:

- Eye closure
- Yawning
- Head nodding
- Head orientation

Based on these observations, the driver's state is classified as:

- **Normal:** No detected drowsiness indicators.
- **Drowsy:** One or more defined drowsiness indicators are detected.

### 7. Alert Generation

- Tracks the duration of detected drowsiness.
- Checks whether the drowsiness duration exceeds a predefined threshold.
- Prints a warning message when the threshold is crossed.

## Core Detection Techniques

| Technique | Purpose |
|---|---|
| MediaPipe FaceMesh | Facial landmark detection |
| Eye Aspect Ratio (EAR) | Eye closure detection |
| Mouth Aspect Ratio (MAR) | Yawning detection |
| PERCLOS | Eye closure monitoring over time |
| Head Pose Estimation | Head movement analysis |
| Gaze Estimation | Eye direction analysis |
| OpenCV solvePnP | Head orientation estimation |

## Project Structure

```text
smart-driver-drowsiness-detector/
│
├── README.md
├── main.py
├── face.py
├── pose.py
├── state.py
├── const.py
├── utils.py
└── camera_calibration.py
```

## Installation and Execution

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd smart-driver-drowsiness-detector
```

### 3. Install Required Dependencies

```bash
pip install opencv-python mediapipe numpy
```

### 4. Configure the Input Source

The current implementation uses a video file as its input source.

Update the video path in `main.py` to the location of your video file.

To use a webcam instead, change the video capture source to:

```python
cap = cv2.VideoCapture(0)
```

### 5. Run the Project

```bash
python main.py
```

The system processes the video frames, analyzes facial features, displays the driver's detected state, and generates a warning when the drowsiness threshold is exceeded.

## Applications

- Driver fatigue monitoring.
- Intelligent transportation systems.
- Automotive safety research.
- Computer Vision-based driver assistance.
- Driver behavior analysis.

## Future Enhancements

- Integrate vibration-based alerts using wearable devices.
- Develop a real-time dashboard for driver monitoring.
- Improve detection under different lighting conditions.
- Enhance accuracy using additional fatigue indicators.
- Integrate the system with vehicle safety and monitoring platforms.

## Author

**Vaishnavi Shetty**

- **GitHub:** [Vaishnavishetty07](https://github.com/Vaishnavishetty07)
- **LinkedIn:** [Vaishnavi Shetty](https://www.linkedin.com/in/vaishnavishetty04/)

---

*Developed using Python, OpenCV, and MediaPipe to explore Computer Vision-based driver fatigue monitoring and detection.*
