# MediCare

### AI-Based Smart Blood Pressure Monitoring and Medication Tracking System

**Project Association:** FOSSEE, IIT Bombay Project

**An integrated AI, IoT, hardware, and full-stack healthcare monitoring solution.**

---

## 1. Project Overview

MediCare is an AI-powered healthcare monitoring system that integrates smart wearable hardware, Internet of Things (IoT), cloud computing, and digital healthcare management.

The system is designed to monitor blood pressure readings, analyze health data, manage digital prescriptions, and support medication tracking. It aims to provide a connected healthcare solution for patients and healthcare professionals through hardware and software integration.

## 2. Problem Statement

Traditional blood pressure monitoring and medication management often depend on manual measurements and record keeping. These approaches can result in irregular monitoring, missed medication schedules, delayed identification of abnormal readings, and fragmented health records.

MediCare addresses these challenges through an integrated healthcare platform combining smart hardware monitoring, cloud-based data management, and AI-assisted analytics.

## 3. Project Objectives

- Develop an IoT-enabled blood pressure monitoring system.
- Collect and transmit patient health readings.
- Apply AI techniques to analyze blood pressure patterns.
- Implement digital prescription processing using OCR.
- Provide medication schedule tracking and reminders.
- Enable cloud-based patient health record management.
- Support remote access to patient monitoring information.

## 4. Key Features

| Feature | Description |
|---|---|
| Smart BP Monitoring | Collects blood pressure readings through the hardware device. |
| IoT Connectivity | Uses ESP32 and Wi-Fi for data communication. |
| AI Analytics | Analyzes blood pressure patterns and identifies unusual readings. |
| Digital Prescription | Extracts prescription information using OCR technology. |
| Medication Tracking | Organizes medication schedules and reminders. |
| Cloud Integration | Maintains digital patient health information. |
| Monitoring Dashboard | Presents patient readings and health-related information. |
| Alert System | Supports notifications for configured abnormal readings. |

## 5. System Architecture

The proposed system follows a four-layer architecture.

### 5.1 Hardware Layer

Responsible for collecting patient blood pressure data and providing device-level notifications.

### 5.2 Communication Layer

Transfers readings between the ESP32 device and cloud platform using Wi-Fi and suitable communication protocols.

### 5.3 Cloud Layer

Manages patient information, monitoring records, and digital healthcare data.

### 5.4 AI Analytics Layer

Analyzes blood pressure patterns and supports abnormal-reading detection and alert generation.

## 6. Hardware Components

| Component | Function |
|---|---|
| ESP32 Microcontroller | Main processing unit and Wi-Fi communication. |
| Blood Pressure Sensor Module | Measures systolic and diastolic blood pressure. |
| OLED/LCD Display | Displays patient readings. |
| Buzzer | Provides audible alerts. |
| LED Indicators | Provides visual notifications. |
| Power Supply | Supplies power to the hardware system. |

## 7. Software and Technology Areas

- Artificial Intelligence and Machine Learning
- Internet of Things (IoT)
- Full-Stack Web Development
- Cloud Database Management
- Optical Character Recognition (OCR)
- Embedded Systems Programming

## 8. Digital Prescription Processing Using OCR

MediCare incorporates an OCR-based prescription processing feature.

The system is designed to extract relevant prescription information, including medicine names, dosage details, and timing, from uploaded prescription images.

The extracted information supports digital medication schedule management and reminders. Prescription details should be verified by an appropriate healthcare professional before use.

## 9. AI-Based Blood Pressure Analysis

The AI analytics module is designed to analyze collected blood pressure readings and identify unusual patterns.

Its intended capabilities include:

- Blood pressure pattern analysis.
- Identification of readings outside configured ranges.
- Risk-pattern classification support.
- Alert generation for further attention.

AI-generated results are intended to support healthcare professionals and are not a substitute for clinical diagnosis.

## 10. Team Contributions

### 1. L. G. Dhesikaa

**Role: AI Analysis and System Integration**

- Responsible for AI-based blood pressure data analysis.
- Development of abnormal-reading detection logic.
- Implementation of alert-generation logic.
- Integration of hardware, cloud, and software modules.

### 2. S. Hariharan

**Role: Software and Cloud System Development**

- Responsible for software development and cloud implementation.
- Monitoring dashboard development.
- Patient health data management.
- Integration of software and cloud services.

### 3. A. Ashiviniya

**Role: Hardware and IoT Development**

- Responsible for hardware design and IoT device integration.
- Blood pressure sensor and ESP32 integration.
- Wi-Fi connectivity and health data collection.
- Hardware functionality and testing.

## 11. Development Timeline

| Phase | Activities |
|---|---|
| Month 1 | Research on hypertension monitoring, wearable devices, and IoT healthcare solutions. |
| Month 2 | Hardware and software architecture design, sensor research, and AI technology study. |
| Month 3 | Prototype implementation, system integration, and experimental testing. |

## 12. Innovation and Impact

MediCare brings together AI, IoT, cloud computing, and digital prescription management in a unified healthcare solution.

Its intended benefits include:

- Improved access to patient monitoring information.
- Better organization of medication schedules.
- Centralized digital health records.
- Support for remote healthcare monitoring.
- Data-driven insights for healthcare professionals.

## 13. Future Enhancements

- Dedicated mobile application.
- Long-term blood pressure trend analysis.
- Doctor teleconsultation integration.
- Hospital Electronic Health Record (EHR) integration.
- Enhanced wearable-device compatibility.
- Expanded AI-based health analytics.

## 14. Project Links

- **Live Application:** https://indhulakshesika-glitch.github.io/IIT/
- **GitHub Repository:** https://github.com/indhulakshesika-glitch/IIT

## 15. Conclusion

MediCare demonstrates the potential of combining Artificial Intelligence, Internet of Things, embedded hardware, and cloud-based software to support modern healthcare monitoring.

By integrating smart blood pressure monitoring with digital prescription and medication tracking, the project aims to contribute to more connected, accessible, and data-driven healthcare management.

---

## Disclaimer

MediCare is an educational technology project. Its monitoring and analytical features are not intended to replace professional medical advice, diagnosis, or treatment.
