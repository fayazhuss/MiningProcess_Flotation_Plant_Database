# Mining Process Quality Analysis & Optimization ⛏️

## 📌 Project Overview
The objective of this project is to analyze data from an **Iron Ore Flotation Plant** to predict and control the level of impurity (% Silica Concentrate). By analyzing real-time sensor data, I identified the key process variables that impact the final quality of the ore.

## 🛠️ Tools & Technologies
* **Language:** Python 3.x
* **Libraries:** Pandas (Data Manipulation), Matplotlib & Seaborn (Visualization), NumPy (Numerical Analysis)
* **Environment:** Google Colab / Jupyter Notebook

## 📊 Data Cleaning & Preprocessing
Mining data often contains sensor noise and formatting inconsistencies. I performed the following steps to ensure data integrity:
1. **Formatting:** Converted European decimal format (commas) to standard float periods for numerical analysis.
2. **Deduplication:** Identified and removed **1,171 duplicate rows** to prevent biased results.
3. **Temporal Alignment:** Transformed the date column into a proper `datetime` object to enable time-series analysis.
4. **Outlier Management:** Utilized Box Plots to detect and analyze abnormal sensor readings and process disturbances.

## 💡 Key Insights & Findings
* **Strong Inverse Correlation:** Discovered a significant negative correlation of **-0.80** between `% Iron Concentrate` and `% Silica Concentrate`, confirming that higher iron quality directly reduces impurity levels.
* **Process Drivers:** Identified that **Flotation Column Air Flow** has a notable inverse relationship with silica levels, suggesting that optimizing air flow can enhance output quality.
* **Chemical Influence:** Observed a positive correlation (+0.16) with **Amina Flow**, indicating that excessive chemical usage may lead to higher impurity concentration.
* **Operational Spikes:** Time-series analysis revealed specific periods of high volatility in Silica levels, pinpointing exact timestamps where process adjustments were needed.

## 📈 Visualizations Included
- **Correlation Heatmap:** To visualize the multi-variable relationships between 20+ sensors.
- **Box Plots:** To evaluate the distribution and spread of key process variables.
- **Time-Series Plot:** To track quality fluctuations over time and identify operational anomalies.

## 📂 Dataset Source
The data was sourced from the [Kaggle Mining Process Dataset](https://www.kaggle.com/datasets/edumagalhaes/quality-prediction-in-a-mining-process).

---
**Author:** Fayaz Hussain
**Role:** Aspiring Data Analyst
