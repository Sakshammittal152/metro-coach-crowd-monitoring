# Smart Metro Coach Crowd Monitoring System

## 🚀 Overview

A computer vision-based system designed to estimate real-time passenger density in metro coaches using video input. The system helps passengers choose less crowded coaches, improving comfort and reducing congestion.

---

## 🎯 Problem Statement

During peak hours, metro coaches become unevenly crowded, causing discomfort and inefficiency. Passengers often lack visibility into which coach is less crowded.

---

## 💡 Solution

This project uses video-based crowd estimation to:

* Detect number of passengers in each coach
* Calculate occupancy levels
* Recommend the least crowded coach

---

## ⚙️ Features

* 👁️ Human detection using OpenCV / YOLO (planned)
* 📊 Occupancy classification (Low / Medium / High)
* 📈 Crowd density estimation per coach
* 🔁 Simulation of passenger boarding and deboarding
* 📍 Recommendation of least crowded coach

---

## 🛠️ Tech Stack

* Python
* OpenCV
* YOLO (planned)
* NumPy

---

## 🏗️ System Architecture

1. Video input (simulated CCTV feed)
2. Person detection
3. Count estimation
4. Occupancy calculation
5. Recommendation engine

---

## 📊 Example Output

Coach 1: 🔴 90%
Coach 2: 🟡 60%
Coach 3: 🟢 30% ← Recommended

---

## 🚧 Current Status

🔧 In Progress

* Basic simulation and logic under development
* Integrating computer vision pipeline

---

## 🔮 Future Enhancements

* Real-time video processing
* Web dashboard for visualization
* Predictive crowd modeling using historical data
* Integration with real-world CCTV systems

---

## 📌 Use Cases

* Metro systems
* Public transportation optimization
* Smart city infrastructure

---

## 🤝 Contributions

This is an individual project. Suggestions and feedback are welcome!
