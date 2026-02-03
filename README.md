# Data in the Dust: Autonomous Monitoring of Decentralized Sanitation Infrastructure

## 📌 Project Overview
This project focuses on the automated monitoring of sanitation infrastructure at a permanent festival site (hosting up to 75,000 guests). In such high-dynamic settings, manual inspections are inefficient. "Data in the Dust" leverages IoT data and machine learning to ensure operational continuity.

### Key Objectives:
*   **Anomaly Detection:** Using unsupervised learning (**HDBSCAN**) to identify leaks or blockages in real-time.
*   **Logistics Optimization:** Using time-series forecasting (**Darts**) to predict tank fill rates and optimize vacuum truck routing.

## 🛠 Tech Stack
*   **Database:** InfluxDB (Time-series data storage)
*   **Time-Series Modeling:** [Darts](https://unit8co.github.io/darts/) (N-BEATS, TFT, LightGBM, Ridge Regression, Naive Drift)
*   **Machine Learning:** Scikit-learn, LightGBM, HDBSCAN
*   **Data Processing:** Pandas, NumPy
*   **Visualization:** Matplotlib, Seaborn
*   **Deep Learning Backend:** PyTorch Lightning

## 📊 Data Architecture
1.  **Ingestion:** Real-time sensor data is stored in **InfluxDB**.
2.  **Extraction:** Python scripts query InfluxDB and cache data into local CSVs for high-performance training.
3.  **Preprocessing:** Scaling via `StandardScaler`, handling missing values, and feature engineering (time-lags, rolling averages).
4.  **Modeling:** 
    *   Regression models for fill-level prediction.
    *   Clustering/Outlier detection for hardware failure alerts.

## 🚀 Getting Started

### Prerequisites
* Python 3.9+
* Access to an InfluxDB instance (or the provided CSV exports)

### Installation
1. Clone the repo:
   ```bash
   git clone https://github.com/yourusername/tank_clustering_and_forecast.git
   cd tank_clustering_and_forecast