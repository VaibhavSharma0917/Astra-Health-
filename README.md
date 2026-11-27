# 🚀 Astra-Health
### Astronaut Health Monitoring & Intelligent Decision Support

> **Supporting astronaut well-being through intelligent health monitoring, data analysis, and mission-aware insights.**

Astra-Health is a health-monitoring and decision-support platform designed to address the challenges astronauts face during space missions. It combines health indicators, mission context, data analytics, and machine-learning-driven insights to help identify potential health concerns and support informed decision-making in space environments.

Developed by **Team Antariksh, Silicon University**, for the **NASA International Space Apps Challenge 2026**.

---

## 🌌 Overview

Space exploration introduces unique challenges to human health. Astronauts operate in environments characterized by microgravity, radiation exposure, isolation, communication delays, and restricted medical resources.

Astra-Health aims to provide an integrated platform where astronaut health information can be monitored, analyzed, and interpreted within the context of mission conditions. By combining data processing with machine-learning capabilities, the platform explores how technology can support health awareness, early identification of potential concerns, and mission decision-making.

---

## 🎯 Problem Statement

Astronauts on long-duration space missions experience physiological and psychological challenges that may impact their health, performance, and mission readiness.

Traditional health monitoring becomes increasingly challenging when communication delays, limited medical resources, and complex spaceflight environments restrict immediate assistance from Earth.

Astra-Health explores an intelligent, integrated approach to astronaut health monitoring by bringing together:

- Health-indicator monitoring
- Data-driven analysis
- Machine-learning-based insights
- Spaceflight hazard awareness
- Health-related alerts and decision support

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🩺 Health Monitoring | Monitor important physiological and health-related indicators. |
| 📊 Health Analytics | Process and analyze health data to identify patterns and meaningful changes. |
| 🤖 Machine Learning Integration | Utilize ML models to support health analysis and risk-related insights. |
| ⚠️ Risk Insights | Highlight potentially concerning health conditions and indicator patterns. |
| 🌌 Mission Hazard Awareness | Consider spaceflight-related hazards when interpreting astronaut health. |
| 📈 Health Visualization | Present health information and analytical outputs through a centralized interface. |
| 🧠 Decision Support | Provide insights that can assist with health monitoring and mission-related decisions. |

---

## 🌍 Spaceflight Hazards

Astra-Health considers the five major hazards associated with human spaceflight.

| Spaceflight Hazard | Description |
|---|---|
| ☢️ Space Radiation | Exposure to radiation beyond Earth's protective atmosphere may affect astronaut health. |
| 🧑‍🚀 Isolation & Confinement | Long periods of isolation may affect psychological well-being, behavior, and performance. |
| 📡 Distance from Earth | Communication delays and distance can complicate medical support and emergency response. |
| 🌑 Gravity Fields | Microgravity and altered gravitational conditions may influence physiological systems. |
| 🛰️ Hostile & Closed Environments | Restricted, isolated, and environmentally controlled habitats introduce additional health-monitoring challenges. |

---

## 🔄 System Workflow

Astra-Health follows a four-stage workflow:

```text
CAPTURE  →  CONNECT  →  INTERPRET  →  ACT
```

| Stage | Function |
|---|---|
| **Capture** | Collect relevant astronaut health indicators and associated information. |
| **Connect** | Integrate health data with relevant mission context. |
| **Interpret** | Process data and utilize analytical and machine-learning approaches to identify insights. |
| **Act** | Present results, alerts, and decision-support information for further assessment. |

---

## 🫀 Health Monitoring Parameters

The platform considers multiple health-related indicators to support a more comprehensive understanding of astronaut well-being.

| Parameter | Monitoring Purpose |
|---|---|
| Heart Rate | Monitor cardiovascular activity and changes in heart rate. |
| Blood Pressure | Observe blood-pressure variations. |
| Blood Glucose | Monitor glucose-related measurements. |
| Body Temperature | Identify variations in body temperature. |
| Sleep Duration | Analyze sleep-related patterns and duration. |
| Mood | Consider psychological well-being and mood-related indicators. |

---

## 🏗️ System Architecture

The platform is organized into interconnected layers, separating the user interface, API communication, analytical processing, machine-learning functionality, and the final presentation of insights.

```mermaid
flowchart TB

    A["Astronaut Health Data & Parameters"]

    subgraph UI["Presentation Layer"]
        B["React Frontend"]
        C["Health Dashboard & Visualizations"]
    end

    subgraph API["Application & API Layer"]
        D["FastAPI Backend"]
        E["API Routing & Request Handling"]
    end

    subgraph ANALYSIS["Data & Intelligence Layer"]
        F["Data Processing"]
        G["Health Indicator Analysis"]
        H["Machine Learning Models"]
    end

    subgraph OUTPUT["Insight & Decision Support Layer"]
        I["Health Insights"]
        J["Risk Indicators & Alerts"]
        K["Mission Decision Support"]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    I --> K
    J --> C
    K --> C
```

### Architecture Layers

| Layer | Responsibility |
|---|---|
| **Presentation Layer** | Provides the frontend interface for displaying astronaut health information and visualizations. |
| **Application & API Layer** | Handles application logic, API communication, incoming requests, and backend operations. |
| **Data & Intelligence Layer** | Processes health-related data and performs analytical and machine-learning operations. |
| **Insight & Decision Support Layer** | Presents health insights, potential risk indicators, and information to support further assessment. |

---

## 🛠️ Technology Stack

<table>
<tr>
<td width="50%" valign="top">

### 🎨 Frontend

| Technology | Role |
|---|---|
| React.js | Component-based UI development |
| Vite | Development server and build tooling |
| JavaScript | Frontend application logic |
| HTML5 | Web application structure |
| CSS3 | Styling and responsive interface |

</td>
<td width="50%" valign="top">

### ⚙️ Backend

| Technology | Role |
|---|---|
| Python | Backend development and data processing |
| FastAPI | API development and backend communication |
| Uvicorn | ASGI server for running the backend |

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 🤖 Machine Learning & Analytics

| Technology | Role |
|---|---|
| Scikit-learn | Machine-learning model implementation |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computation |

</td>
<td width="50%" valign="top">

### 🔧 Development & Tools

| Technology | Role |
|---|---|
| Git | Version control |
| GitHub | Source code management and collaboration |
| VS Code | Development environment |
| REST APIs | Frontend–backend communication |

</td>
</tr>
</table>

---

## 📁 Project Structure

```text
Astra-Health/
│
├── frontend/                  # React-based frontend
│   ├── src/                  # Components and application source
│   ├── public/               # Public frontend assets
│   └── package.json           # Frontend dependencies
│
├── backend/                   # Python backend
│   ├── app/                  # Backend application
│   ├── models/                # ML-related files (if applicable)
│   ├── data/                  # Data resources (if applicable)
│   └── requirements.txt        # Python dependencies
│
├── ASTRA_HEALTH/              # Additional project resources
│
├── Astra Presentation.pptx     # Project presentation
├── Running_Procedure.txt        # Detailed setup instructions
├── start.sh                   # Startup script
└── README.md                   # Project documentation
```

---

## 🚀 Getting Started

Follow the steps below to run Astra-Health locally.

### Prerequisites

Make sure the following are installed:

- Python 3.11
- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/VaibhavSharma0917/Astra-Health.git
cd Astra-Health
```

### 2. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Activate the environment on macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend server:

```bash
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend:

```text
http://127.0.0.1:8000
```

API Documentation:

```text
http://127.0.0.1:8000/docs
```

### 3. Set Up the Frontend

Open a second terminal and navigate to the frontend directory from the project root:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

### 4. Detailed Running Procedure

For additional installation details, environment setup, startup instructions, and troubleshooting, refer to:

📄 **`Running_Procedure.txt`**

---

## 🧠 Machine Learning Integration

Machine-learning capabilities form part of Astra-Health's analytical pipeline, helping process health-related information and generate data-driven insights.

The machine-learning component is intended to complement health monitoring by identifying patterns and supporting the interpretation of astronaut health data.

The platform explores the use of data-driven intelligence to assist in:

- Health-related pattern analysis
- Identification of potentially concerning indicator variations
- Risk-related insights
- Analytical decision support

Machine-learning outputs are intended to support interpretation and awareness rather than replace medical expertise.

---

## 🔮 Future Scope

Potential future development directions include:

- Integration with real-time wearable devices and physiological sensors.
- Advanced anomaly-detection capabilities.
- Astronaut-specific health baselines.
- Improved personalized health trend analysis.
- More advanced mission-context-aware health analytics.
- Enhanced alerting and notification mechanisms.
- Integration with additional space-health datasets.
- Improved offline functionality for communication-restricted environments.
- Further validation of analytical models using relevant research datasets.

---

## ⚠️ Limitations & Disclaimer

Astra-Health is a prototype developed for innovation, exploration, and demonstration purposes.

- The platform is not a clinically validated medical system.
- Demonstration data may not represent real astronaut measurements.
- Machine-learning outputs and health-related insights should not be interpreted as medical diagnoses.
- Model performance depends on the quality and representativeness of available data.
- The platform is not intended to replace professional medical judgment or established astronaut medical protocols.

---

## 👥 Team

### Team Antariksh
**Silicon University**

Developed as part of the **NASA International Space Apps Challenge 2026**.

---

## 🙏 Acknowledgements

We acknowledge NASA and the NASA International Space Apps Challenge for inspiring innovation around real-world challenges in space exploration, astronaut health, and human spaceflight.

---

<div align="center">

### 🚀 Astra-Health

**Astronaut Health Monitoring & Intelligent Decision Support**

*Supporting human well-being beyond Earth.*

</div>
