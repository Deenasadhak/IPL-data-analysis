# 🏏 IPL Data Analysis (2008–2025) using Pandas & Matplotlib

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) and Data Visualization on Indian Premier League (IPL) datasets from 2008 to 2025 using Python, Pandas, and Matplotlib.

The goal of this project is to analyze match trends, player performance, team statistics, and scoring patterns using real-world cricket data.

This project follows a complete data analysis pipeline:
Data Loading → Data Cleaning → Data Processing → EDA → Visualization → Insights

---

## 🎯 Objectives

* Analyze IPL match trends across seasons
* Identify top performing batsmen and teams
* Study run scoring patterns over the years
* Visualize key insights using Matplotlib
* Build a portfolio-ready data analysis project

---

## 🗂️ Dataset Information

This project uses two Kaggle datasets:

1. IPL Ball-by-Ball Dataset (Detailed match deliveries)
2. IPL All Matches Dataset (2008–2025 match summaries)

### Key Files:

* `matches.csv` → Match-level data (teams, winner, venue, season)
* `deliveries.csv` → Ball-by-ball data (runs, wickets, players)

---

## 🛠️ Tech Stack

* Python 🐍
* Pandas (Data Cleaning & Processing)
* Matplotlib (Data Visualization)
* Jupyter Notebook (Analysis Environment)

---

## 🏗️ Project Architecture

```
IPL-Data-Analysis/
│
├── data/
│   ├── raw/                # Original datasets
│   └── processed/          # Cleaned datasets
│
├── notebooks/
│   └── ipl_analysis.ipynb  # Main analysis notebook
│
├── outputs/
│   └── plots/              # Saved visualizations
│
└── README.md
```

---

## 🔄 Data Analysis Workflow

### 1️⃣ Data Loading

* Loaded matches and ball-by-ball datasets using Pandas
* Verified dataset structure and columns

### 2️⃣ Data Cleaning

* Handled missing values in winner, city, and target columns
* Filled null values in wicket-related columns
* Removed duplicate rows
* Converted date columns to datetime format
* Dropped irrelevant umpire and administrative columns

### 3️⃣ Data Processing

* Created clean dataset copies (`matches_clean`, `deliveries_clean`)
* Performed feature engineering (year extraction from date)
* Aggregated runs, wickets, and player statistics
* Saved processed datasets for reproducibility

### 4️⃣ Exploratory Data Analysis (EDA)

* Matches per season analysis
* Team performance analysis
* Player performance (Top batsmen)
* Runs and wickets trend analysis
* Venue distribution analysis

### 5️⃣ Data Visualization (Matplotlib)

Created multiple visualizations including:

* Line Charts (Trends over seasons)
* Bar Charts (Team & player performance)
* Pie Charts (Toss decision analysis)

---

## 📊 Key Visualizations

* Number of Matches Per Season
* Top 10 Run Scorers in IPL
* Total Runs Per Year
* Team-wise Total Runs
* Toss Decision Distribution
* Most Popular IPL Venues
* Wickets Per Year Trend

---

## 📈 Key Insights

* IPL matches increased significantly over the years, showing league growth.
* Modern IPL seasons show higher total runs, indicating a batting-friendly format.
* A few top batsmen dominate total run scoring across seasons.
* Teams often prefer fielding after winning the toss.
* Certain venues host a majority of IPL matches.

---

## 🧠 Skills Demonstrated

* Data Cleaning & Preprocessing
* Exploratory Data Analysis (EDA)
* Data Visualization with Matplotlib
* Real-world dataset handling
* Feature Engineering
* Analytical Thinking

---

## 💾 How to Run This Project

### 1. Clone the Repository

```
git clone https://github.com/your-username/ipl-data-analysis.git
cd ipl-data-analysis
```

### 2. Install Dependencies

```
pip install pandas matplotlib jupyter
```

### 3. Run Jupyter Notebook

```
jupyter notebook
```

Open:

```
notebooks/ipl_analysis.ipynb
```

---

## 📌 Future Improvements

* Advanced player performance analysis
* Team win prediction model (Machine Learning)
* Interactive dashboard using Plotly/Streamlit
* Automated data pipeline for live cricket data

---

## 👨‍💻 Author

**Deenasadhak**
BTech AI & Data Engineering Student
Aspiring Data Analyst & AI Engineer

---

## ⭐ Project Status

✅ Completed: Data Cleaning, Processing, EDA & Visualization
🚀 Ready for Portfolio & Resume Use
