# Agriculture Data Analysis Portfolio Project

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/library-pandas-orange.svg)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/library-matplotlib-green.svg)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/library-seaborn-blue.svg)](https://seaborn.pydata.org/)
[![PowerBI](https://img.shields.io/badge/dashboard-Power%20BI-yellow.svg)](https://powerbi.microsoft.com/)

An end-to-end Data Analyst portfolio project using **Python** (Pandas, Numpy, Seaborn, Matplotlib, SQLAlchmey) and **Power BI** to analyze crop performance, soil chemistry, and weather dynamics to help farmers make data-driven decisions.

## Project Goal
Uncover actionable insights for precision agriculture by combining a Kaggle crop recommendation dataset (2,200 observations) with simulated SQLite database transactional logs (farms, crops, soil daily readings, weather logs) from the `Agri-proj` production system.

## Key Insights & Actionable Findings
* **Critical Phosphorus Deficiency**: Phosphorus (P) is deficient across all monitored farms, averaging only **17.27 mg/kg** (which is significantly below the standard optimal threshold of **>25 mg/kg**). Farmers should apply phosphate-rich fertilizers (like DAP) to stimulate root development.
* **Optimal pH Growth Window**: Crops show high health and successful harvest rates when soil pH is kept within the narrow band of **6.0 to 6.6**. Soil acidity below 5.9 or alkalinity above 7.0 results in slower growth rates and prolonged monitoring phases.
* **Nitrogen & Potassium Cycle Depletion**: Over a 30-day crop vegetative cycle, soil N and K levels show a gradual downward slope. This directly tracks crop nutrient absorption and indicates a need for structured, cyclical fertilizer top-dressing.

---

## Repository Folder Structure
```text
agriculture-analysis/
├── data/
│   ├── raw/                  # Original unprocessed datasets (CSV and DB exports)
│   │   ├── crop_recommendation.csv
│   │   ├── farms.csv
│   │   ├── crops.csv
│   │   ├── soil_records.csv
│   │   └── weather_logs.csv
│   └── processed/            # Cleaned and merged analytical datasets
│       ├── cleaned_crop_recommendation.csv
│       └── combined_agri_data.csv
├── notebooks/
│   ├── 01_data_collection.ipynb    # SQLite export & Kaggle ingestion pipeline
│   ├── 02_data_cleaning.ipynb      # Date parsing, days_active & Soil Health calculations
│   ├── 03_eda.ipynb                # Render 16 primary visualizations (Seaborn/Matplotlib)
│   └── 04_insights.ipynb           # Executive report & recommendations generation
├── reports/
│   ├── figures/              # High-resolution saved charts & Power BI mockups
│   └── summary.md            # Farmer executive recommendations & limitations
├── powerbi/
│   └── agriculture_dashboard.pbix   # Power BI interactive workbook
└── README.md                 # Project README & guide
```

---

## How to Run Locally

### 1. Clone the repository and install dependencies:
```bash
git clone https://github.com/[username]/agriculture-data-analysis.git
cd agriculture-data-analysis
pip install pandas numpy matplotlib seaborn jupyter openpyxl sqlalchemy
```

### 2. Run the Notebooks:
Open Jupyter Notebook and run the files in the `notebooks/` folder sequentially:
```bash
jupyter notebook
```
* **`01_data_collection.ipynb`**: Extracts SQLite tables and downloads the Kaggle dataset.
* **`02_data_cleaning.ipynb`**: Cleans data and generates `combined_agri_data.csv`.
* **`03_eda.ipynb`**: Generates and saves all 16 agricultural charts.
* **`04_insights.ipynb`**: Prints business insights and writes `reports/summary.md`.

---

## Key Visualizations

### 1. NPK Nutrient Depletion Trend Over 30 Days
Displays the depletion of Nitrogen, Phosphorus, and Potassium levels as crops progress through growth phases.
![NPK Over Time](reports/figures/06_npk_over_time.png)

### 2. Soil pH Distribution and Ideal Crop Range
Identifies the target acidic-to-neutral pH band (6.0–6.6) for optimized growth.
![Soil pH](reports/figures/05_soil_ph_distribution.png)

### 3. Soil pH vs Crop Growth status Box Plot
Demonstrates that crops in growing and harvested phases correlate with tight pH windows.
![pH vs Crop Status](reports/figures/14_ph_vs_crop_status_boxplot.png)

---

## Power BI Dashboard Layouts

The Power BI dashboard contains 4 structured reporting pages:

### Page 1: Executive Overview
* KPI cards (farms, crops, soil, weather), crop status distribution, and farm comparison.
![Page 1 Overview](reports/figures/powerbi_page_1.png)

### Page 2: Soil Health Metrics
* Soil pH gauge, NPK trend line chart over time, and farm selectors.
![Page 2 Soil](reports/figures/powerbi_page_2.png)

### Page 3: Weather Patterns
* Temp trends (30 days), rainfall bar chart, humidity dials.
![Page 3 Weather](reports/figures/powerbi_page_3.png)

### Page 4: Crop Performance
* Days active by crop type, farm status breakdown, success metrics.
![Page 4 Crops](reports/figures/powerbi_page_4.png)

---

## Power BI File Link
The interactive dashboard file is available in the repository at [agriculture_dashboard.pbix](powerbi/agriculture_dashboard.pbix). Open it in **Power BI Desktop** to view and interact with the data slicers.
