#  CyberSentinel – Cybersecurity Platform

##  Project Overview

CyberSentinel is a cybersecurity platform designed to analyse suspicious IP addresses and assess their potential security risks. It combines IP analysis, threat intelligence, machine learning-based risk prediction, and a web-based interface to support cybersecurity monitoring.

##  Objectives

- Analyse suspicious IP addresses.
- Identify potential security threats.
- Calculate risk scores and threat severity.
- Use machine learning for threat classification.
- Present threat analysis through a web interface.

##  Features

- IP address validation and analysis.
- Threat intelligence and IP reputation checks.
- Risk scoring and severity classification.
- Machine learning-based threat prediction.
- Threat data storage.
- Elasticsearch integration.
- Web-based dashboard.

##  Technologies Used

**Frontend**
- React
- JavaScript
- HTML
- CSS
- Vite
- Recharts
- Axios

**Backend**
- Python
- FastAPI
- SQLAlchemy
- Scikit-learn
- Pandas
- NumPy

**Monitoring and Search**
- Elasticsearch
- Kibana
- Docker Compose

##  Project Structure

```text
CyberSentinel-Project/
│
├── backend/
│   ├── analyzer.py
│   ├── database.py
│   ├── main.py
│   ├── ml_model.py
│   ├── models.py
│   ├── risk_engine.py
│   └── threat_intelligence.py
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── elk/
│   └── docker-compose.yml
│
├── .gitignore
└── README.md
```

##  Main Components

**1. Backend:** Handles IP analysis, threat intelligence, risk calculation, machine learning predictions, and database operations.

**2. Frontend:** Provides the user interface for interacting with the CyberSentinel platform.

**3. ELK Stack:** Uses Elasticsearch and Kibana for search and monitoring infrastructure.

##  Future Scope

- Improve threat detection accuracy.
- Integrate additional threat intelligence sources.
- Enhance real-time monitoring.
- Improve dashboard visualisation.
- Expand security analysis capabilities.

##  Project Purpose

CyberSentinel is developed as an academic cybersecurity project to explore IP threat analysis, machine learning, risk assessment, and web application development.

## 👩‍💻 Contributors

CyberSentinel Project Team
