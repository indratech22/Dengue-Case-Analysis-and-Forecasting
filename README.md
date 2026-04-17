# 🦟 Dengue Case Analysis & Classification

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Looker Studio](https://img.shields.io/badge/Google%20Looker%20Studio-Analytics-blue?logo=google-cloud&logoColor=white)](https://lookerstudio.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

An advanced data analytics and predictive modeling project designed to monitor, visualize, and forecast Dengue Hemorrhagic Fever outbreaks. This repository integrates environmental, demographic, and infrastructure metrics to provide actionable insights for public health authorities.

---

## 📊 Dashboard Preview
![Dengue Surveillance Dashboard](dashboard_preview.png)
*Figure 1: Interactive Looker Studio dashboard showcasing outbreak rates, temporal trends, and geographic hotspots.*

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Data Architecture](#-data-architecture)
- [Machine Learning Implementation](#-machine-learning-implementation)
- [Technologies & Tools](#-technologies--tools)
- [Getting Started](#-getting-started)
- [Disclaimer](#-disclaimer)

---

## 📖 Project Overview
This project provides a comprehensive data science solution for infectious disease surveillance. By analyzing high-dimensional environmental data (temperature, rainfall, humidity) alongside urban infrastructure parameters, the system identifies critical risk factors that correlate with dengue outbreaks.

The goal is to move from **reactive** crisis management to **proactive** epidemiological forecasting.

---

## ✨ Key Features
- **🌡️ Multi-Factor Correlation:** Analyze how average temperature and extreme rainfall impact mosquito breeding cycles.
- **🕒 Temporal Forecasting:** Identification of seasonal peaks (June–October) to optimize resource allocation.
- **🗺️ Geospatial Intelligence:** Mapping outbreak clusters using latitude/longitude data across major urban hubs.
- **🤖 Predictive Analytics:** Automated classification of outbreak risk levels using tuned ML models.
- **📈 Interactive UI:** A high-level executive dashboard for real-time surveillance summary.

---

## 🏗️ Data Architecture
The pipeline follows a standard Data Science Lifecycle:
1. **Data Ingestion:** Sourcing environmental and demographic CSV data.
2. **Preprocessing:** Feature engineering (Month/Year extraction), handling class imbalance, and normalization.
3. **EDA:** Exploratory analysis using high-frequency visualization.
4. **Modeling:** Training **KNN** (instance-based) and **Naive Bayes** (probabilistic) classifiers.
5. **Deployment:** Exporting clean data to Looker Studio for visual reporting.

---

## 🧠 Machine Learning Implementation
We compared two distinct algorithmic approaches to ensure robust classification:
*   **K-Nearest Neighbors (KNN):** Captures spatial and local pattern similarities in climate data.
*   **Naive Bayes:** Analyzes independent probability distributions of environmental variables to predict outbreak likelihood.

---

## 🛠️ Technologies & Tools
| Category | Technology |
| :--- | :--- |
| **Language** | Python 3.x |
| **Analysis** | Google Looker Studio |
| **Visualization** | Google Looker Studio |
| **ML Framework** | Scikit-learn |
| **Data Handling** | Pandas, NumPy |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- (Optional) Google account to access Looker Studio report

### Quick Start
1. **Clone the repository:**
   ```bash
   git clone https://github.com/indratech22/Dengue-Case-Analysis-and-Forecasting.git
   cd Dengue-Case-Analysis-and-Forecasting
   ```
2. **Explore the Notebooks:**
   - Run `Dengue_Case_Analysis.ipynb` for complete Exploratory Data Analysis.
   - Run `KNN_and_Naive_Bayes_for_Dengue_Data_Prediction.ipynb` for model performance evaluation.

---

## 📝 Disclaimer
> [!NOTE]
> All data presented in this repository is **synthetic data** developed for simulation, research, and model demonstration purposes. The information contained herein does not directly represent actual medical records, real-world events, or any specific governmental health records.

---
Developed by [Indra Wijaya S](https://github.com/indratech22) | 2026
