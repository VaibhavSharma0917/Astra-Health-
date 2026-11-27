# Astra-Health
### Astronaut Health Monitoring & Intelligent Decision Support

A health monitoring and decision-support platform designed to support astronaut well-being during space missions by integrating health indicators, mission-related hazards, data analysis, and machine-learning-driven insights.

Developed as a project for the **NASA International Space Apps Challenge 2026** by Team **Antariksh**, Silicon University.

---

## Overview

Space missions expose astronauts to complex environmental and physiological challenges that can affect their health, performance, and overall mission safety. Factors such as radiation exposure, isolation, altered gravity, distance from Earth, and confined environments create unique monitoring and decision-making requirements.

**Astra-Health** aims to bring health-related data and mission risk context together into a unified platform. It is designed to analyze astronaut health indicators, identify potential concerns, and provide insights that can support informed monitoring and decision-making during space missions.

---

## Problem Statement

Astronauts operating in space face health challenges that are significantly different from those encountered in terrestrial environments. Continuous monitoring alone may not be sufficient when multiple health indicators and mission hazards need to be interpreted together.

Astra-Health addresses this challenge by exploring an integrated approach to:

- Monitor astronaut health indicators.
- Analyze health-related data.
- Identify potential health risks and anomalies.
- Incorporate mission environmental hazards into health interpretation.
- Support timely and informed decisions through data-driven insights.

---

## Key Features

- **Health Monitoring:** Track important physiological and health-related indicators.
- **Data-Driven Analysis:** Analyze astronaut health data to identify meaningful patterns.
- **Machine Learning Integration:** Utilize machine-learning models to support health-risk analysis.
- **Risk Insights:** Highlight potentially concerning health conditions or indicator patterns.
- **Mission Hazard Awareness:** Consider the environmental challenges associated with space missions.
- **Decision Support:** Present analytical insights to support astronaut health monitoring and mission decisions.
- **Integrated Dashboard:** Provide a unified interface for viewing health information and analytical outputs.

---

## Space Mission Hazards

Astra-Health considers five major challenges associated with space exploration:

| Hazard | Potential Impact |
|---|---|
| Space Radiation | May affect biological systems and astronaut health |
| Isolation & Confinement | May influence psychological well-being and behavior |
| Distance from Earth | Creates challenges for communication and timely medical support |
| Gravity Fields | Changes in gravitational conditions can affect physiological systems |
| Hostile & Closed Environments | Environmental constraints increase the complexity of health monitoring |

---

## System Workflow

Astra-Health follows a structured health-data workflow:

**Capture → Connect → Interpret → Act**

1. **Capture** — Collect relevant astronaut health indicators and associated data.
2. **Connect** — Integrate health information with relevant mission context.
3. **Interpret** — Analyze the information using data processing and machine-learning approaches.
4. **Act** — Present insights, alerts, and decision-support information to help users respond to potential concerns.

---

## Health Monitoring Parameters

The platform is designed around multiple health-related indicators, including:

- Heart Rate
- Blood Pressure
- Body Temperature
- Blood Glucose
- Sleep Duration
- Mood and Well-being

These indicators can be considered together to provide a more comprehensive understanding of astronaut health rather than interpreting individual measurements in isolation.

---

## Technology Stack

### Frontend
- React.js
- Vite
- JavaScript
- HTML5
- CSS3

### Backend
- Python
- FastAPI

### Machine Learning & Data Analysis
- Python
- Pandas
- NumPy
- Scikit-learn

### Development Tools
- Git
- GitHub
- Visual Studio Code

---

## System Architecture

```mermaid
flowchart TD
    A[Astronaut Health Data] --> B[Frontend Interface]
    B --> C[FastAPI Backend]
    C --> D[Data Processing]
    D --> E[Machine Learning Models]
    E --> F[Health Analysis]
    F --> G[Risk Insights]
    G --> H[Dashboard & Decision Support]
```

---

## Project Structure

```text
Astra-Health/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── app/
│   ├── models/
│   ├── data/
│   ├── requirements.txt
│   └── ...
│
├── ASTRA_HEALTH/
│
├── AstrA_Health_Presentation.pptx
├── start.sh
├── Running_Procedure.txt
└── README.md
```

*Note: The directory structure may evolve as the project continues to develop.*

---

## Getting Started

Follow these instructions to run Astra-Health locally.

### Prerequisites

Ensure you have the following installed:

- Python 3.11
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/VaibhavSharma0917/Astra-Health.git
cd Astra-Health
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Activate on macOS/Linux:

```bash
source .venv/bin/activate
```

Install backend dependencies:

```bash
pip install -r requirements.txt
```

Start the backend server:

```bash
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend API:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### 3. Frontend Setup

Open a new terminal from the project root:

```bash
cd frontend
npm install
npm run dev
```

Open the frontend in your browser:

```text
http://localhost:5173
```

---

## Machine Learning

Machine learning is incorporated into Astra-Health to support the analysis of astronaut health data and identify patterns that may be relevant to health monitoring.

The ML component is intended to complement data visualization and health monitoring by providing analytical insights from available health-related data.

Machine-learning outputs should be interpreted as **decision-support information**, not as definitive medical diagnoses.

---

## Future Scope

Potential future enhancements include:

- Integration with real-time wearable and physiological monitoring systems.
- Improved astronaut-specific health analytics.
- Advanced anomaly detection.
- Personalized health trend analysis.
- Enhanced mission-environment contextualization.
- Real-time alerting and notification systems.
- Improved visualization of long-term health trends.
- Integration with additional space-health datasets and research sources.

---

## Limitations

- The current implementation is a prototype intended for demonstration and exploration.
- Model performance depends on the quality, availability, and representativeness of the underlying data.
- Demonstration data and model outputs should not be interpreted as validated clinical assessments.
- The platform is not a replacement for professional medical evaluation or astronaut medical protocols.

---

## Team

### Team Antariksh
**Silicon University**

Developed for the **NASA International Space Apps Challenge 2026**.

---

## Acknowledgements

We acknowledge NASA and the NASA International Space Apps Challenge for providing an opportunity to explore real-world challenges associated with space exploration, astronaut health, and the development of innovative technological solutions.

---

<p align="center">
  <strong>Astra-Health — Supporting astronaut well-being through intelligent health monitoring.</strong>
</p>
