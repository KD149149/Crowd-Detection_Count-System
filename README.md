# Public Event Headcount Automation System

## Overview

The Public Event Headcount Automation System is an AI-powered computer vision solution designed to automatically detect, track, and count people in public spaces in real time. The system assigns unique IDs to each detected individual, avoids duplicate entries, provides gender-wise population analytics, and visualizes data through a minimal and intuitive dashboard.

This solution is built to support crowd monitoring, safety management, and data-driven decision-making in high-traffic public environments.

---

## Key Features

* Real-time human detection using deep learning
* Unique ID-based tracking (no duplicate counting)
* Gender-wise classification (Male / Female)
* Total population count displayed live
* Detection limited to a defined Region of Interest (ROI)
* Minimal and smart UI layout with:

  * Large main detection feed
  * Small live camera feed
  * Tiny analytical visualization view
  * Bottom bar with live counts
* Subtle, non-intrusive detection highlights
* Automatic video recording with date and time
* CSV report generation for analytics and auditing

---

## System Architecture

1. Camera feed acquisition
2. Person detection using YOLOv8
3. Object tracking using Deep SORT
4. Gender inference (placeholder logic, extendable)
5. UI rendering and analytics visualization
6. Video recording and report generation

---

## Applications

* Public events and concerts
* Airports, railway stations, and metro platforms
* Smart city surveillance systems
* Stadiums and large venues
* Retail footfall analysis
* Crowd safety and monitoring solutions

---

## Technology Stack

* Python
* Computer Vision
* Deep Learning
* YOLOv8
* Object Tracking
* OpenCV
* Real-time Video Processing

---

## Installation & Setup

### Prerequisites

* Python 3.9 or above
* Webcam or IP camera

### Required Libraries

```bash
pip install ultralytics opencv-python deep-sort-realtime pandas numpy
```

### Run the Project

```bash
python public_count_system.py
```

Press **Q** to stop execution.

---

## Output

* Recorded video saved with date and time
* CSV report containing:

  * Unique ID
  * Gender
  * Timestamp

---

## Future Enhancements

* AI-based gender classification model
* Age group estimation
* Heatmap visualization
* Web-based dashboard
* Multi-camera support
* Cloud data integration

---

## Developer Details

**Developer Name:** Kajal Dadas
**Email:** [kajaldadas149@gmail.com](mailto:kajaldadas149@gmail.com)
**Role:** AI / Machine Learning / Computer Vision Engineer

---


