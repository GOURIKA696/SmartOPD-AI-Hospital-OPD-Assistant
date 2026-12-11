# SmartOPD AI – Intelligent Hospital OPD Assistant 🏥

### AI-Powered Outpatient Department Management System

SmartOPD AI is a web-based intelligent OPD operational assistant developed for **Aarogya Multispeciality Hospital**. It aims to improve the outpatient experience by simplifying patient queries, managing appointment queues, monitoring waiting times, and providing hospital management with operational insights.

The application combines Conventional Automation, Data Analytics, and Artificial Intelligence to support efficient OPD operations.

---

## 🎯 Project Objectives

- Improve patient experience through automated OPD assistance.
- Provide transparent token status and estimated waiting times.
- Support receptionists in managing patient queues and doctor delays.
- Monitor hospital performance through operational KPIs.
- Identify OPD bottlenecks and suggest management improvements.
- Promote responsible AI through privacy and clinical safety guardrails.

## 🚀 Key Features

### 1. Patient Assistant
- Interactive AI-powered chat interface.
- Supports English and Hinglish queries.
- Provides OPD timings and department information.
- Offers token status and estimated waiting times.
- Provides registration, billing, and room navigation information.
- Includes privacy and clinical safety restrictions.

### 2. Receptionist Dashboard
- Live OPD token queue monitoring.
- Department-wise patient filtering.
- Doctor delay management and broadcasting.
- Walk-in appointment slot balancing.
- Manual control over patient queue status.

### 3. Hospital Administration Dashboard
Provides seven operational KPIs to support hospital management decisions, including:

- Average Patient Waiting Time.
- Patient Turnaround Time.
- Doctor Utilization.
- Scheduled Appointment No-Show Rate.
- Peak-Hour Congestion.
- Walk-In Patient Analysis.
- Patients Leaving Without Being Seen (LWBS).

### 4. Synthetic Dataset Explorer
- Contains 500 synthetic OPD visit records.
- 225 Scheduled Appointments.
- 275 Walk-In Visits.
- Search and filter functionality.
- Pagination for dataset exploration.
- CSV upload and download options.

### 5. Acceptance Testing
Includes seven automated acceptance tests to evaluate:
- Operational functionality.
- Patient privacy protection.
- Clinical safety guardrails.
- Token and waiting-time calculations.
- Human oversight and delay management.

---

## 🤖 AI Integration

SmartOPD AI supports two operating modes:

**1. Built-in SmartOPD Engine**
- Works without an internet connection.
- Uses rule-based logic and natural language processing.
- Handles common OPD operational queries.

**2. Google Gemini API Integration**
- Optional integration through Google AI Studio.
- Supports contextual AI-generated responses.
- Helps generate hospital operational insights and recommendations.

A Google AI Studio API key can be entered through the application interface.

**Security Note:** Avoid publishing API keys in GitHub repositories. For production deployment, use a secure backend to manage API credentials.

---

## 🛠️ Technologies Used

- HTML5 – Application structure.
- CSS3 – User interface and responsive design.
- JavaScript – Application logic and interactivity.
- Google Gemini API – Optional AI integration.
- CSV – Synthetic dataset management.

---

## 📊 Dataset Information

The project uses a deterministic synthetic dataset containing 500 OPD visits.

| Visit Category | Records |
|---|---:|
| Scheduled Appointments | 225 |
| Walk-In Visits | 275 |
| Total Visits | 500 |

The dataset is artificially generated for demonstration, testing, and operational analysis.

No real patient information is used.

---

## ▶️ How to Run the Project

### Option 1: Run Locally

1. Download or clone this repository.
2. Open the project folder.
3. Locate `index.html`.
4. Double-click the file.
5. Open it in Google Chrome or another modern web browser.

No additional software installation is required.

### Option 2: Run Through GitHub Pages

1. Upload the project files to a GitHub repository.
2. Rename the main HTML file to `index.html`.
3. Open repository Settings.
4. Navigate to Pages.
5. Select Deploy from a branch.
6. Choose the `main` branch and `/root` folder.
7. Click Save.

GitHub will generate a public website link for your application.

---

## 🔐 Responsible AI & Patient Safety

SmartOPD AI is designed exclusively for non-clinical OPD operational support.

It does not:
- Diagnose diseases.
- Recommend medicines or dosages.
- Evaluate medical symptoms.
- Make clinical triage decisions.
- Require confidential patient information.

Emergency-related queries are directed towards the hospital's emergency services.

The application uses synthetic patient records to maintain a zero-PII demonstration environment.

---

## 🎓 Project Context

**Project:** SmartOPD AI – Intelligent Hospital OPD Assistant

**Hospital:** Aarogya Multispeciality Hospital (Fictional Project Hospital)

**Domain:** Healthcare Management | Hospital Operations | Artificial Intelligence

**Application Type:** Web-Based Interactive Prototype

**Developed as part of:** MBA Healthcare Management – AI, ML and Hospital Operations Learning Project.

---

## 🔮 Future Scope

- Integration with Hospital Information Management Systems (HIMS).
- Real-time appointment and queue synchronization.
- Secure patient registration and authentication.
- Multilingual chatbot support.
- Advanced predictive analytics for OPD congestion.
- Secure cloud-based deployment.

---

## ⚠️ Disclaimer

This project is an educational prototype developed for healthcare management learning and demonstration purposes.

Aarogya Multispeciality Hospital and its patient dataset are fictional. The application is not intended for actual clinical decision-making or direct use in live hospital operations.

---

**SmartOPD AI – Making OPD Operations Smarter, Faster and More Patient-Friendly.**
