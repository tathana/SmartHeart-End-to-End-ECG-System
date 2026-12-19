# SmartHeart Care – End-to-End AI Health Monitoring System

> 🗂️ **This repo is an early system-overview snapshot and is no longer maintained.**
> The full, actively-developed implementation (mobile app, FastAPI + Hybrid AI backend,
> doctor/caregiver dashboard, and a complete README with results) lives here:
> 👉 **https://github.com/tathana/smartheart-care-project**
>
> This page is kept around only for its architecture diagram below.

SmartHeart Care is a **prototype preventive healthcare system** for continuous ECG
monitoring and AI-based heart condition classification.

---

## 🧩 System Overview

The SmartHeart system is designed using a **layered architecture**:

- **Edge Layer**  
  Wearable ECG device and Flutter mobile application for data acquisition and
  preliminary signal monitoring

- **Cloud Layer**  
  Backend API, time-series database, and AI analysis engine for ECG processing
  and heart condition classification

- **Dashboard Layer**  
  Caregiver and doctor dashboards for health summary, alerts, and visualization

---

## 🏗️ System Architecture

![System Architecture](docs/System-Architecture.png)

📄 Detailed system architecture and design documentation:  
- [System Architecture & Requirements (PDF)](docs/System requirement and Architecture.pdf)

---

## 🎯 Purpose of This Repository

This was an early system-overview snapshot, kept here only for the architecture diagram
above. For everything else — source code, setup instructions, AI model results, and
backend/dashboard docs — see **[smartheart-care-project](https://github.com/tathana/smartheart-care-project)**.

---

## ⚠️ Disclaimer
This system is a **research and prototype platform** for preventive health
monitoring and is **not intended for medical diagnosis or clinical use**.
