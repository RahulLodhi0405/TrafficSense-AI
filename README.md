# TrafficSense AI 🚦

### AI-Based Smart Traffic Management and Emergency Vehicle Priority System

**An intelligent traffic monitoring and adaptive signal control system powered by Artificial Intelligence, Computer Vision and Deep Learning.**

**7th Semester B.Tech Major Project | Academic Year 2026–27**

---

## 📌 Project Overview

**TrafficSense AI** is an AI-powered smart traffic management system designed to improve traffic monitoring, congestion analysis and traffic signal management using Artificial Intelligence, Computer Vision and Deep Learning.

The system monitors four traffic approaches — North, South, East and West — through separate video feeds. It uses YOLO-based object detection and OpenCV to detect and classify vehicles, estimate traffic density and provide information to an adaptive traffic signal management engine.

A dedicated emergency vehicle detection model is also incorporated to identify ambulances, fire trucks and police vehicles and support emergency vehicle prioritization.

The application provides a centralized web-based dashboard developed using Flask, while MySQL is used for database management and system configuration.

The primary objective is to demonstrate how AI-driven traffic monitoring and intelligent signal management can help improve traffic flow and support faster emergency response.

## ✨ Key Features

### 1. Multi-Camera Traffic Monitoring

- Monitor four traffic approaches: North, South, East and West.
- Display separate video feeds for each approach.
- Process traffic footage through a centralized dashboard.
- Support prerecorded traffic videos for demonstration and testing.

### 2. AI-Based Vehicle Detection

- YOLO-based vehicle detection.
- Detect and classify common vehicle categories:
  - Cars
  - Buses
  - Trucks
  - Motorcycles
- Display bounding boxes around detected vehicles.
- Show detection confidence scores.
- Process video frames using OpenCV.

### 3. Vehicle Tracking and Counting

- Track detected vehicles across video frames.
- Maintain object tracking information and tracking IDs.
- Calculate vehicle counts from detection results.
- Support traffic-demand analysis using vehicle information.

### 4. Traffic Density Estimation

The system estimates traffic density based on detected vehicle information.

Traffic conditions are classified into three categories:

- **Low:** Lower traffic demand.
- **Medium:** Moderate traffic demand.
- **High:** Higher traffic demand.

The estimated density is used by the traffic signal management engine to determine signal allocation.

### 5. Adaptive Traffic Signal Control

The traffic engine manages signal phases for all four approaches.

Green signal duration is allocated according to the estimated traffic density.

| Traffic Density | Green Signal Duration |
| --------------- | --------------------: |
| Low             |            15 seconds |
| Medium          |            25 seconds |
| High            |            40 seconds |

Additional signal timings:

| Signal Phase      |  Duration |
| ----------------- | --------: |
| Yellow Clearance  | 3 seconds |
| All-Red Clearance |  1 second |

The system is designed to adjust green signal durations according to changing traffic conditions while managing signal transitions.

### 6. Emergency Vehicle Detection

A dedicated YOLO-based emergency vehicle detection model is included.

The model identifies three emergency vehicle categories:

- Ambulance
- Fire Truck
- Police Vehicle

The emergency detection module is designed to support emergency vehicle prioritization within the traffic signal management system.

### 7. Emergency Vehicle Priority

- Identify emergency vehicles approaching monitored traffic routes.
- Associate emergency detections with their corresponding traffic approaches.
- Support priority-based signal scheduling.
- Manage signal transitions when emergency priority is requested.
- Resume normal traffic scheduling after emergency handling.

Emergency priority behavior should be validated using dedicated test videos before real-world deployment.

### 8. Interactive Web Dashboard

The Flask-based dashboard provides a centralized interface for traffic monitoring.

Dashboard capabilities include:

- Four traffic camera panels.
- Vehicle detection visualization.
- Vehicle count information.
- Traffic density status.
- Traffic signal status and countdown.
- Emergency detection information.
- Traffic analytics and system information.

### 9. Reports and Analytics

- Traffic measurement information.
- Vehicle count statistics.
- Traffic density analysis.
- Historical traffic information.
- API-based analytics and reporting.

### 10. Database Integration

- MySQL database connectivity.
- Database-backed system configuration.
- Storage and retrieval of application information.
- Structured database schema for traffic management.

---

## 🛠️ Technology Stack

| Category                  | Technologies            |
| ------------------------- | ----------------------- |
| Programming Language      | Python                  |
| Backend Framework         | Flask                   |
| Frontend                  | HTML, CSS, JavaScript   |
| Database                  | MySQL                   |
| Object Detection          | Ultralytics YOLO        |
| Deep Learning             | PyTorch                 |
| Computer Vision           | OpenCV                  |
| Object Tracking           | Vehicle Tracking Module |
| Data Visualization        | Chart.js                |
| Environment Configuration | Python dotenv           |
| Development Tools         | VS Code                 |
| Version Control           | Git and GitHub          |

---

## 🏗️ System Architecture

TrafficSense AI follows a modular architecture consisting of video processing, AI-based detection, traffic analysis, signal management and dashboard visualization.

```text
                 TRAFFIC VIDEO INPUTS
                          |
                          v
                  OPENCV VIDEO PROCESSING
                          |
                          v
                  YOLO OBJECT DETECTION
                          |
                +---------+---------+
                |                   |
                v                   v
          NORMAL VEHICLES     EMERGENCY VEHICLES
                |                   |
                v                   v
         VEHICLE TRACKING    EMERGENCY DETECTION
                |                   |
                v                   v
         VEHICLE COUNTING    EMERGENCY PRIORITY
                |                   |
                v                   |
        TRAFFIC DENSITY              |
          ESTIMATION                 |
                |                   |
                +---------+---------+
                          |
                          v
                 TRAFFIC SIGNAL ENGINE
                          |
                          v
                ADAPTIVE SIGNAL CONTROL
                          |
                          v
                    FLASK BACKEND
                          |
                +---------+---------+
                |                   |
                v                   v
           WEB DASHBOARD       MYSQL DATABASE
                |
                v
          TRAFFIC ANALYTICS
```

### System Workflow

1. **Video Input:** The system receives video feeds for four traffic approaches.
2. **Frame Processing:** OpenCV captures and processes individual video frames.
3. **Vehicle Detection:** YOLO identifies vehicles and generates bounding boxes.
4. **Vehicle Tracking:** The tracking module maintains information about detected vehicles across frames.
5. **Vehicle Counting:** Vehicle detection and tracking information are used to estimate traffic demand.
6. **Density Estimation:** Traffic conditions are classified as Low, Medium or High.
7. **Adaptive Signal Control:** The traffic engine manages signal phases and allocates green signal duration based on traffic density.
8. **Emergency Detection:** A dedicated YOLO model identifies ambulances, fire trucks and police vehicles.
9. **Emergency Priority:** Emergency detections are used by the traffic management system to support priority handling.
10. **Dashboard and Database:** Flask provides the dashboard and application APIs, while MySQL stores system information.

---

## 🚦 Traffic Signal Management

The system uses configurable signal durations based on estimated traffic density.

### Normal Traffic Scheduling

| Traffic Condition | Green Duration |
| ----------------- | -------------: |
| Low Density       |     15 seconds |
| Medium Density    |     25 seconds |
| High Density      |     40 seconds |

### Signal Transition

| Phase   |  Duration |
| ------- | --------: |
| Yellow  | 3 seconds |
| All-Red |  1 second |

The traffic engine manages signal transitions between approaches and uses traffic-demand information to support adaptive scheduling.

### Emergency Vehicle Handling

The emergency vehicle module is designed to detect emergency vehicles and support priority-based signal handling.

This feature is intended to override normal scheduling when an emergency vehicle is identified. Its complete behavior, including safe transitions and return to normal scheduling, must be validated through testing.

---

## 📂 Project Structure

The main application modules are organized as follows:

```text
TrafficSense-AI/
│
├── ai/
│   └── Vehicle detection and AI processing modules
│
├── control/
│   ├── traffic_engine.py
│   └── system_config.py
│
├── models/
│   └── Emergency detection model
│
├── data/
│   ├── traffic_videos/
│   └── emergency_videos/
│
├── db/
│   └── schema.sql
│
├── app/
│   └── Flask application modules
│
├── dashboard_routes.py
├── run.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

*Note: This is a simplified representation of the main project components. Refer to the repository for the complete source-code structure.*

---

## 💻 Installation and Setup

Follow these steps to run TrafficSense AI locally.

### Prerequisites

Make sure the following are installed:

- Python 3.10 or compatible version.
- MySQL Server 8.0 or compatible.
- Git.
- Visual Studio Code (recommended).
- Modern web browser.
- Compatible NVIDIA GPU and CUDA environment (optional, for GPU acceleration).

### Step 1: Clone the Repository

```bash
git clone https://github.com/RahulLodhi0405/TrafficSense-AI.git
```

Navigate to the project directory:

```bash
cd TrafficSense-AI
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

### Step 4: Configure MySQL Database

1. Install and start MySQL Server.
2. Create a database named `traffic_system`.
3. Import the SQL schema provided in the `db` directory.

Create the database:

```sql
CREATE DATABASE traffic_system;
```

Import the schema using MySQL Workbench or the MySQL command line.

### Step 5: Configure Environment Variables

Create a `.env` file in the project root directory.

Add the following configuration:

```env
DB_HOST=127.0.0.1
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=traffic_system
```

Replace `your_mysql_password` with your own local MySQL password.

**Important:** Never upload `.env` or database credentials to GitHub.

### Step 6: Add Required YOLO Model Weights

Place the required model weights in their expected locations:

```text
TrafficSense-AI/
│
├── yolo11n.pt
│
└── models/
    └── emergency_model.pt
```

Model weights are not included in the GitHub repository and must be obtained separately.

The general vehicle detection model is used for normal vehicle detection, while the dedicated emergency model identifies emergency vehicle categories.

### Step 7: Add Traffic Video Datasets

Place the required traffic videos in:

```text
data/
│
├── traffic_videos/
│   ├── traffic1.mp4
│   ├── traffic2.mp4
│   ├── traffic4.mp4
│   └── north_night.mp4
│
└── emergency_videos/
```

The filenames above represent the current local demonstration setup. You can use other compatible videos by updating their paths in:

```text
control/traffic_engine.py
```

### Step 8: Run the Application

Start the Flask application and traffic engine:

```bash
python -B run.py
```

Open your browser:

```text
http://127.0.0.1:5000
```

The TrafficSense AI dashboard should now be available locally.

---

## 📊 Project Scope

TrafficSense AI is developed as a software-based prototype for intersection-level traffic monitoring and management.

The project demonstrates:

- Multi-camera traffic monitoring.
- AI-based vehicle detection and classification.
- Vehicle tracking and traffic counting.
- Traffic density estimation.
- Adaptive traffic signal scheduling.
- Emergency vehicle detection and priority handling.
- Web-based monitoring and analytics.

The current implementation uses video-based camera feeds for demonstration and testing. It does not include physical traffic signal hardware or city-wide traffic infrastructure integration.

---

## 🔮 Future Enhancements

The project can be extended with the following capabilities:

- Fine-tuning YOLO models using larger annotated traffic datasets.
- Improving vehicle detection accuracy under different weather and lighting conditions.
- More robust vehicle tracking and duplicate-count prevention.
- Lane-based traffic density estimation.
- Improved emergency vehicle detection and false-positive reduction.
- Integration with real-time CCTV camera streams.
- Advanced traffic congestion prediction using machine learning.
- Multi-intersection traffic coordination.
- Cloud-based traffic monitoring and reporting.
- Integration with IoT-enabled physical traffic signal hardware.
- Performance evaluation using detection, tracking and traffic-control metrics.

---

## 👥 Project Team

### Submitted as a 7th Semester B.Tech Major Project

**Submitted to:**

**Department of Artificial Intelligence and Machine Learning**

**Lakshmi Narain College of Technology (LNCT)**
Bhopal, Madhya Pradesh, India

### Project Members

| S. No. | Enrollment Number | Name             |
| ------ | ----------------- | ---------------- |
| 1      | 0103AL231160      | Rahul Lodhi      |
| 2      | 0103AL231140      | Parshvi Goyal    |
| 3      | 0103AL231156      | Priyanshu Lohani |
| 4      | 0103AL231137      | Om Yadav         |

**Official Project Title:** Smart AI Vision System

**Project Name:** TrafficSense AI

**Project Area:** Artificial Intelligence, Machine Learning and Computer Vision

**Academic Programme:** B.Tech – Computer Science and Engineering (Artificial Intelligence and Machine Learning)

**Semester:** 7th Semester

---

## ⚠️ Important Notes

- TrafficSense AI is an academic prototype developed for educational and demonstration purposes.
- Actual vehicle detection accuracy depends on video quality, camera angle, model weights and configuration.
- The camera feeds can use prerecorded demonstration videos rather than live CCTV streams.
- Model weights and large video datasets are maintained separately from the GitHub source-code repository.
- GPU acceleration requires compatible NVIDIA drivers, CUDA libraries and PyTorch configuration.
- Emergency vehicle priority and adaptive signal behavior require validation under different traffic scenarios.
- The system must not be connected to public-road traffic signals without extensive safety testing, regulatory approval and appropriate hardware safeguards.

---

## 🙏 Acknowledgement

We express our sincere gratitude to the Department of Artificial Intelligence and Machine Learning, Lakshmi Narain College of Technology (LNCT), Bhopal, for providing us with the opportunity and academic environment to develop this project.

This project represents our practical application of Artificial Intelligence, Machine Learning, Computer Vision and Software Development concepts as part of our B.Tech 7th Semester Major Project.

---

\<p align="center">   \<strong>TrafficSense AI\</strong>\<br>   Smarter Traffic. Adaptive Signals. Faster Emergency Response. \</p>

