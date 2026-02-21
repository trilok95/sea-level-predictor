# 🌊 Sea Level Predictor

A data analysis and visualization project that predicts future global sea level rise using historical data and linear regression.

This project is part of the **freeCodeCamp Data Analysis with Python Certification** and focuses on time-series analysis, regression modeling, and scientific visualization using Python.

---

## 🚀 Project Overview

In this project, we analyze historical global average sea level data from 1880 onward and use statistical modeling to predict sea level rise through the year 2050.

The project demonstrates how real-world environmental datasets can be analyzed and used to generate future predictions using regression techniques. :contentReference[oaicite:1]{index=1}

---

## 📊 Objectives

- Analyze historical sea level change data  
- Build predictive models using linear regression  
- Visualize past trends and future projections  
- Understand climate data analysis workflows  

---

## 📂 Dataset

- **Source:** US Environmental Protection Agency (EPA)  
- **Time Range:** 1880 – 2014  
- **Key Columns:**
  - `Year`
  - `CSIRO Adjusted Sea Level`
  - Error bounds and NOAA measurements (optional fields)

The dataset represents global average absolute sea level change measurements. :contentReference[oaicite:2]{index=2}

---

## 📈 Visualizations

### 1️⃣ Scatter Plot
Shows historical sea level measurements across years.

---

### 2️⃣ First Line of Best Fit (1880–2050)
- Uses all historical data  
- Predicts long-term sea level rise trend  

---

### 3️⃣ Second Line of Best Fit (2000–2050)
- Uses modern data only  
- Shows accelerated sea level rise in recent years  

---

## 🧠 Methodology

- Data loaded using **Pandas**
- Scatter plot created with **Matplotlib**
- Predictions generated using:
  - Linear regression (`scipy.stats.linregress`)
- Two regression models:
  - Full historical trend
  - Modern accelerated trend :contentReference[oaicite:3]{index=3}

---

## 🛠️ Tech Stack

- Python 🐍  
- Pandas  
- Matplotlib  
- SciPy  

---

### Project Structure
```
 .
├── epa-sea-level.csv
├── sea_level_predictor.py
├── test_module.py
└── sea_level_plot.png
```

### 📉 Output
- The script generates a visualization that includes:

- Historical sea level scatter plot

- Long-term prediction line (1880–2050)

- Modern trend prediction line (2000–2050)

- Saved as: sea_level_plot.png

## ▶️ How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/trilok95/sea-level-predictor.git
cd sea-level-predictor
