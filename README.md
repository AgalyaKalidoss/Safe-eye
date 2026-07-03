# Safe-Eye: AI-Powered Crowd Risk Management System

An AI-powered crowd monitoring and risk assessment platform that leverages **Computer Vision**, **Deep Learning**, and **Real-Time Analytics** to detect crowd density, identify potential stampede risks, and generate instant alerts for improved public safety.

---

## Overview

Safe-Eye is designed to enhance crowd management in high-density public environments such as temples, railway stations, airports, stadiums, shopping malls, and large-scale events. The system processes live video streams from IP cameras, detects people using YOLOv8, estimates crowd density, visualizes high-risk zones, and sends real-time notifications to authorities.

The project demonstrates the integration of **Artificial Intelligence**, **Machine Learning**, **Computer Vision**, **MERN Stack**, and **Real-Time Monitoring** into a scalable public safety solution.

---

## Key Features

* Real-time crowd detection from IP cameras and CCTV feeds
* Person detection using YOLOv8
* Live crowd density estimation
* AI-based crowd risk analysis
* High-risk zone identification
* Real-time monitoring dashboard
* Heatmap visualization
* Instant Telegram alert notifications
* Historical event logging
* Responsive web interface
* REST API integration
* Modular and scalable architecture

---

## Technology Stack

### Frontend

* HTML5
* CSS3
* JavaScript
* React.js

### Backend

* Node.js
* Express.js
* Flask

### Artificial Intelligence & Machine Learning

* Python
* YOLOv8 (Ultralytics)
* OpenCV
* TensorFlow
* NumPy
* Pandas

### Database

* MongoDB

### Tools & Platforms

* Visual Studio Code
* Git
* GitHub
* Postman
* IP Webcam
* Telegram Bot API

---

## Project Architecture

```text
IP Camera / CCTV
        │
        ▼
Video Stream Processing
        │
        ▼
YOLOv8 Person Detection
        │
        ▼
Crowd Density Estimation
        │
        ▼
Risk Analysis Engine
        │
   ┌────┴────┐
   ▼         ▼
Dashboard   Telegram Alerts
```

---

## Project Structure

```text
Safe-eye/
│
├── client/
├── server/
├── ai/
├── models/
├── routes/
├── controllers/
├── public/
├── screenshots/
├── requirements.txt
├── package.json
└── README.md
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/AgalyaKalidoss/Safe-eye.git
```

Navigate to the project directory

```bash
cd Safe-eye
```

Install Node.js dependencies

```bash
npm install
```

Install Python dependencies

```bash
pip install -r requirements.txt
```

Run the backend server

```bash
npm start
```

Run the AI detection service

```bash
python detection.py
```

---

## Workflow

1. Capture live video from an IP camera or CCTV feed.
2. Process video frames using OpenCV.
3. Detect individuals using the YOLOv8 object detection model.
4. Estimate crowd density and identify congestion.
5. Classify crowd risk levels.
6. Display analytics on the monitoring dashboard.
7. Send real-time Telegram alerts when thresholds are exceeded.

---

## Applications

* Crowd Management
* Smart City Surveillance
* Temple Crowd Monitoring
* Stadium Safety
* Railway Station Monitoring
* Airport Security
* Shopping Mall Surveillance
* Public Event Management
* Disaster Prevention Systems
* Emergency Response Support

---

## Future Enhancements

* Crowd movement prediction using LSTM models
* Multi-camera tracking
* Face recognition for missing person detection
* Edge AI deployment
* Drone-assisted monitoring
* Mobile application
* Cloud deployment using Docker and Kubernetes
* Predictive analytics dashboard

---

## Skills Demonstrated

* Artificial Intelligence
* Machine Learning
* Computer Vision
* Deep Learning
* Object Detection
* Real-Time Video Processing
* Full-Stack Web Development
* REST API Development
* MongoDB
* Flask
* Express.js
* React.js
* Node.js
* Git & GitHub
* Data Visualization
* System Integration

---

## Repository Highlights

* Clean and modular codebase
* Scalable architecture
* Real-time AI inference
* RESTful backend services
* Responsive user interface
* Production-oriented project structure
* Easy deployment and extensibility

---

## License

This project is developed for educational, research, and public safety applications.

---

## Author

**Agalya Kalidoss**

B.Tech – Artificial Intelligence and Data Science

Interests: Artificial Intelligence, Machine Learning, Computer Vision, Full-Stack Development, Intelligent Surveillance Systems, and Smart City Technologies.
