# Crowd IQ – College Event Crowd Intelligence & Analytics

### Turning Campus Event Data into Actionable Crowd Insights

![Python](https://img.shields.io/badge/Python-Data_Analytics-3776AB?style=flat-square&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-Data_Cleaning-150458?style=flat-square&logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-167D9A?style=flat-square) ![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Analysis-536FA8?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-Web_Dashboard-E8B931?style=flat-square&logo=javascript&logoColor=black) ![Status](https://img.shields.io/badge/Status-Completed-238636?style=flat-square)

### 🚀 [VIEW LIVE DASHBOARD](https://mithumithun919-droid.github.io/College-Event-Crowd-Analysis/)

An end-to-end data analytics project that explores college event attendance, visitor movement, zone utilisation, event popularity, peak hours and crowd density. Crowd IQ combines Python-based data cleaning and exploratory analysis with professional visualisations and an interactive web dashboard.

<p align="center">
  <a href="https://mithumithun919-droid.github.io/College-Event-Crowd-Analysis/"><strong>🚀 Open the Live Crowd IQ Dashboard</strong></a>
</p>
<p align="center">
  <a href="https://mithumithun919-droid.github.io/College-Event-Crowd-Analysis/"><img src="College_Event_Crowd_Final_Dashboard.png" alt="Crowd IQ analytical dashboard preview" width="100%"></a>
</p>

*Static preview of the Python dashboard. Click the image to explore the interactive website.*

---

## 📥 Download the Dataset & Explore the Website

[![Download CSV](https://img.shields.io/badge/DOWNLOAD-CLEANED_DATASET-238636?style=for-the-badge&logo=files&logoColor=white)](https://raw.githubusercontent.com/mithumithun919-droid/College-Event-Crowd-Analysis/main/College_Event_Crowd_Cleaned.csv) [![Open Dashboard](https://img.shields.io/badge/OPEN-LIVE_DASHBOARD-0969DA?style=for-the-badge&logo=github&logoColor=white)](https://mithumithun919-droid.github.io/College-Event-Crowd-Analysis/)

**Try the analysis yourself:**

1. Download [College_Event_Crowd_Cleaned.csv](College_Event_Crowd_Cleaned.csv?raw=true). If the raw CSV opens as text, use **Ctrl + S** to save it as a `.csv` file.
2. Open the [Crowd IQ website](https://mithumithun919-droid.github.io/College-Event-Crowd-Analysis/).
3. Use the website's dataset upload control to select the downloaded CSV.
4. Explore the KPI cards, interactive charts and event/zone filters.

The website is designed to load the repository's cleaned dataset automatically; manual upload is also available. No Python installation is needed to view the website. An internet connection is required for its external chart libraries.

| Dataset | Records | Download |
| :--- | ---: | :--- |
| Raw practice dataset | 50,000 | [Raw CSV](College_Event_Crowd_Raw_50000.csv?raw=true) |
| Cleaned analytical dataset | 12,500 | [Cleaned CSV](College_Event_Crowd_Cleaned.csv?raw=true) |

---

## 📊 Project at a Glance

| Metric | Result |
| :--- | ---: |
| Initial records | 50,000 |
| Cleaned records | 12,500 |
| Duplicate records removed | 37,500 |
| Data reduction | 75% |
| Original / final columns | 14 / 23 |
| Missing values in cleaned CSV | 0 |
| Duplicate record IDs in cleaned CSV | 0 |
| Campus zones | 5 |
| Event categories | 4 |
| Featured charts | 7 |
| Dashboard KPIs | 6 |

**Data coverage:** 5 January 2026 – 19 April 2026.

> This is a synthetic educational dataset with deliberately introduced duplicates and formatting issues. The analysis is a portfolio demonstration, not live campus monitoring or a validated crowd-safety system.

## 🎯 Project Objectives

- Identify the busiest college zones and most popular event categories.
- Understand visitor trends and peak crowd periods.
- Compare recorded entry and exit counts.
- Examine crowd density relative to zone capacity.
- Develop an accessible dashboard that supports exploratory analysis.

## 🧹 Data Preparation & Analytics Workflow

```mermaid
flowchart LR
    A[Raw CSV] --> B[Python cleaning]
    B --> C[Feature engineering]
    C --> D[Exploratory analysis]
    D --> E[Charts and KPIs]
    E --> F[Web dashboard]
```

The Python workflow removes duplicates, handles missing values, standardises category labels, converts date/time and numerical fields, validates capacity and visitor counts, and recalculates crowd density. Nine analytical features were added: Year, Month, Day, Hour, Time Session, Available Capacity, Occupancy Status, Crowd Risk Level and Net Crowd Flow.

**Crowd density (%)** = Visitor Count ÷ Zone Capacity × 100.

## 📈 Featured Visualisations

### 01 — Zone-wise Visitor Distribution
**Horizontal Bar Chart** · Compares recorded visitor volume across campus zones.

![Zone-wise Visitor Distribution](Professional_Charts/01_Zone_Visitor_Distribution.png)

### 02 — Event Popularity Analysis
**Vertical Bar Chart** · Compares event categories by recorded visitor volume.

![Event Popularity](Professional_Charts/02_Event_Popularity.png)

### 03 — Monthly Visitor Performance
**Line Chart** · Tracks recorded visitor trends across months.

![Monthly Visitor Performance](Professional_Charts/04_Monthly_Visitor_Performance.png)

### 04 — Crowd Risk Distribution
**Donut Chart** · Displays the distribution of illustrative density-based risk categories.

![Crowd Risk Distribution](Professional_Charts/05_Crowd_Risk_Distribution.png)

### 05 — Peak-Hour Crowd Density
**Heatmap** · Compares mean crowd density by weekday and hour.

![Peak-Hour Crowd Density](Professional_Charts/10_Peak_Hour_Heatmap.png)

### 06 — Entry and Exit Comparison
**Grouped Bar Chart** · Compares recorded entry and exit totals by zone.

![Entry and Exit Comparison](Professional_Charts/11_Entry_Exit_Comparison.png)

### 07 — Zone Capacity vs Visitor Count
**Scatter Plot** · Examines recorded visitor counts against zone capacity.

![Capacity vs Visitor Count](Professional_Charts/09_Capacity_vs_Visitors.png)

---

## 🔍 Key Findings

| KPI | Result |
| :--- | ---: |
| Total recorded visitor count | 3,291,563 |
| Total recorded entries | 653,334 |
| Total recorded exits | 543,504 |
| Average crowd density | 24.40% |
| Maximum crowd density | 79.4% |
| Records above 100% capacity | 0 |

- **College Ground** recorded the highest visitor total (1,472,690), and the highest mean crowd density (32.69%).
- **Cultural events** led recorded visitor volume (1,913,490).
- **10:00** was the hour with the highest average density; **26 March 2026** had the highest daily recorded visitor total.
- Under the project's illustrative rules, 12,023 records are labelled Safe and 477 Moderate. These labels are not evidence of actual safety.

Recorded visitor totals are sums of observations, not unique individuals. Entry and exit totals do not establish actual occupancy without comparable observation periods.

## 💡 Business Recommendations

- Review staffing and venue allocation for high-traffic zones and event categories.
- Examine peak-hour patterns when planning event schedules.
- Monitor capacity utilisation and review any unusually dense observations.
- Validate findings against real attendance and operational data before applying them in practice.

## 🛠️ Technology Stack

| Layer | Tools |
| :--- | :--- |
| Data preparation & analysis | Python, Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Development | VS Code, Jupyter Notebook |
| Website | HTML, CSS, JavaScript, Chart.js |
| Hosting | GitHub Pages |

## 📁 Project Files

| File | Description |
| :--- | :--- |
| [Python notebook](College_Event_Crowd_Analysis.ipynb) | Data cleaning, EDA and visualisation |
| [Raw dataset](College_Event_Crowd_Raw_50000.csv) | Original practice data |
| [Cleaned dataset](College_Event_Crowd_Cleaned.csv) | Ready-to-analyse data |
| [Professional charts](Professional_Charts/) | Seven featured visualisations |
| [Dashboard image](College_Event_Crowd_Final_Dashboard.png) | Combined Python dashboard |
| [Project presentation](College_Event_Crowd_Professional_Presentation.pptx?raw=true) | Editable PowerPoint |
| [Website source](index.html) | Interactive web application |

## ▶️ Run the Python Project

Download or clone the repository, install the required libraries and run the notebook from top to bottom with the raw CSV in the same directory.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

To run the website locally from the repository directory:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## 🏁 Conclusion

Crowd IQ demonstrates an end-to-end Python analytics workflow, combining data preparation, exploratory analysis, visual storytelling and interactive dashboard development. The synthetic dataset and illustrative crowd-risk thresholds limit real-world interpretation, but provide a practical environment for demonstrating data analytics skills.

---

<p align="center"><strong>Crowd IQ · College Event Crowd Intelligence</strong><br>Python Data Analytics Portfolio Project<br><a href="https://mithumithun919-droid.github.io/College-Event-Crowd-Analysis/">Explore the Live Dashboard</a></p>
