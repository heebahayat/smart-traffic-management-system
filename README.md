# 🚦 AI-Powered Smart Traffic Management System

An intelligent traffic management dashboard that uses Machine Learning to assess traffic risk levels and recommend adaptive traffic signal timings based on simulated traffic and environmental conditions.

Built using Python, Streamlit, and XGBoost, the system provides interactive traffic analytics, risk predictions, and visual insights to demonstrate smarter traffic management.

## 🚀 Features

- **Machine Learning-Based Risk Prediction:** Uses a trained XGBoost model to classify traffic conditions into Low, Medium, and High risk levels.
- **Adaptive Signal Recommendations:** Suggests traffic signal timing adjustments based on predicted risk levels.
- **Interactive Traffic Simulation:** Allows users to modify vehicle density, visibility, time of day, wind speed, temperature, and humidity.
- **Traffic Risk Analytics:** Displays predicted risk levels and a machine learning severity gauge.
- **Traffic Density Visualization:** Provides hourly traffic density trends using interactive Plotly charts.
- **Data-Driven Insights:** Uses Pandas and NumPy for traffic data processing and analysis.
- **Cached Model and Data Loading:** Uses Streamlit caching to improve application performance.

## 🧠 How It Works

1. Users adjust traffic and environmental parameters through the Streamlit sidebar.
2. The application converts the selected inputs into a feature dataset.
3. The trained XGBoost model predicts the traffic risk category.
4. The prediction is mapped to a corresponding risk level.
5. The system recommends an appropriate traffic signal timing adjustment.
6. Interactive charts display traffic risk severity and hourly traffic density trends.

## 🚦 Risk Classification

| Risk Level | Recommended Signal Action |
|---|---|
| Low Risk | Normal signal timing (30 seconds green) |
| Medium Risk | Extended green light (+15 seconds) |
| High Risk | Maximum extension (+30 seconds) and caution alert |

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web dashboard |
| XGBoost | Machine learning-based risk prediction |
| Pandas | Data processing and manipulation |
| NumPy | Numerical operations |
| Plotly | Interactive charts and visualizations |
| Joblib | Loading the trained ML model |
| Folium | Map visualization support |
| Streamlit-Folium | Folium integration with Streamlit |

## 📂 Project Structure

```text
smart-traffic-management-system/
│
├── app.py
│
├── models/
│   └── xgb_traffic_model.pkl
│
├── data/
│   └── traffic_data.csv
│
├── README.md
└── requirements.txt
```

The model and dataset must be available in their respective directories for the complete application to work.

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/heebahayat/smart-traffic-management-system.git
```

### 2. Navigate to the Project Directory

```bash
cd smart-traffic-management-system
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

Alternatively:

```bash
pip install streamlit pandas numpy plotly folium streamlit-folium joblib xgboost scikit-learn
```

### 5. Run the Application

```bash
streamlit run app.py
```

Open the local URL provided by Streamlit in your browser.

## 📊 Dashboard Insights

The dashboard provides:

- Vehicle density monitoring.
- ML-based traffic risk classification.
- Recommended traffic signal adjustments.
- Traffic risk severity gauge.
- Hourly average vehicle density trends.

## 🎯 Project Objective

The objective of this project is to explore how Machine Learning and data visualization can support intelligent traffic management. By analyzing simulated traffic and environmental parameters, the system demonstrates how predictive analytics can help identify potentially risky traffic conditions and recommend adaptive signal timing strategies.

## 🔮 Future Enhancements

- Integrate real-time traffic data from cameras and IoT sensors.
- Add live traffic congestion monitoring.
- Implement geographical traffic visualization.
- Integrate real-world traffic signal controllers.
- Explore reinforcement learning for dynamic signal optimization.

## 👩‍💻 Author

**Heeba Hayat Shaik**

GitHub: [heebahayat](https://github.com/heebahayat)

---

*An academic project exploring Machine Learning, predictive analytics, and intelligent transportation systems.*
