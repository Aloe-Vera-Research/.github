# AloeGreen

**AI-driven smart agriculture platform for Aloe Vera cultivation.**

AloeGreen is an integrated AI-IoT system designed to support Aloe Vera farmers through data-driven decision-making. The platform combines real-time IoT sensing, machine learning inference, and a mobile-first application to deliver actionable insights across the full cultivation lifecycle — from disease detection and nutrient management to yield prediction and market analysis.

The system addresses the limitations of fragmented agricultural tools by consolidating multiple analytical components into a unified decision-support framework.

---

## Repositories

### 1. Mobile Application — `aloeGreen/`

Farmer-facing mobile interface for real-time farm monitoring, image-based disease detection, and AI-powered recommendations.

- **Framework:** React Native (Expo)
- **Features:** Disease detection via image upload · Fertilizer recommendations · Yield insights and dashboards · Price forecasting · Real-time environmental monitoring

---

### 2. API Services — `aloeGreen-BE/`

Core backend responsible for IoT data ingestion, machine learning inference, business logic, and module orchestration.

- **Framework:** FastAPI (Python)
- **Database:** MongoDB

| Module | Approach |
|---|---|
| Disease Detection | CNN-based image classification |
| Yield Prediction | XGBoost, Random Forest |
| Fertilizer Recommendation | Hybrid rule-based and ML logic |
| Price Forecasting | Market trend analysis |
| Environmental Forecasting | IoT sensor time-series processing |

---

### 3. Commercial Website — `AloeGreenWeb/`

Public-facing site for product presentation, project information, and user onboarding.

- **Stack:** HTML, CSS, JavaScript

---

## System Architecture

AloeGreen follows a four-layer architecture spanning sensing, communication, processing, and application concerns.

| Layer | Components | Role |
|---|---|---|
| Sensing | ESP32 sensors | Collect temperature, humidity, soil moisture, pH, and nutrient data |
| Communication | MQTT (HiveMQ Cloud) | Secure, real-time data transmission to the backend |
| Processing | FastAPI backend | Data preprocessing, model execution, and API management |
| Application | React Native mobile app | Deliver insights and recommendations to farmers |

This architecture enables continuous data collection, real-time monitoring, and adaptive model updates as new data becomes available.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React Native (Expo) |
| Backend | FastAPI (Python) |
| Machine Learning | TensorFlow, Scikit-learn, XGBoost |
| Database | MongoDB |
| IoT | MQTT (HiveMQ), ESP32 |
| Web | HTML, CSS, JavaScript |

---

## Key Capabilities

- **Real-time monitoring** — Continuous environmental and soil sensing via IoT devices
- **Disease detection** — Image-based classification with treatment guidance
- **Yield prediction** — Forecast-informed modelling integrating future climate projections
- **Fertilizer recommendation** — Soil-data-driven suggestions with historical tracking
- **Price forecasting** — Market analysis to support harvest and sales decisions

The system draws from multiple data sources — IoT sensor streams, image data, structured agricultural datasets, and market records — to generate integrated, context-aware insights.

---

## Purpose

AloeGreen is developed as part of an undergraduate research initiative at SLIIT, focused on the practical application of Artificial Intelligence and IoT in precision agriculture.

The objective is to improve productivity, reduce cultivation uncertainty, and support sustainable Aloe Vera farming through intelligent, data-driven decision support.

---

## Research

This platform is based on the study:

> *AloeGreen: Smart IoT-Based System for Aloe Vera* — demonstrating how the integration of real-time IoT sensing with machine learning can enhance agricultural decision-making by combining continuous monitoring with predictive analytics.