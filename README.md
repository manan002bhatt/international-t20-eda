# 🏏 International T20 Cricket — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter%2FColab-orange?logo=jupyter)
![pandas](https://img.shields.io/badge/pandas-1.5%2B-lightblue?logo=pandas)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

> **A professional, academic-level Exploratory Data Analysis project on International T20 Cricket match data (2005–2017), suitable for college submission and GitHub portfolio.**

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset Description](#-dataset-description)
- [Objectives](#-objectives)
- [Tools & Technologies](#-tools--technologies)
- [Methodology](#-methodology)
- [Key Insights](#-key-insights)
- [Visualizations Produced](#-visualizations-produced)
- [Repository Structure](#-repository-structure)
- [How to Run in Google Colab](#-how-to-run-in-google-colab)
- [Future Work](#-future-work)
- [License](#-license)

---

## 🔍 Project Overview

This project performs a comprehensive Exploratory Data Analysis (EDA) on a dataset of **1,417 International T20 Cricket matches** spanning from 2005 to 2017. The analysis covers match outcomes, toss patterns, team performance metrics, venue distributions, player awards, and winning margin statistics.

T20 (Twenty20) cricket is the shortest format of international cricket, where each team faces a maximum of 20 overs. Introduced in 2005, it has grown into the most commercially successful cricket format globally. This dataset captures a significant period of T20 cricket's evolution and provides rich material for statistical exploration.

The notebook is designed to run fully in **Google Colab** and follows best practices for academic data science reporting.

---

## 📊 Dataset Description

**File:** `International_T20_Data.csv`  
**Records:** 1,417 T20 International matches  
**Period:** 2005 – 2017  
**Source:** Structured cricket scorecards (Cricsheet format)

### Column Descriptions

| Column | Type | Description |
|---|---|---|
| `innings` | Object | Ball-by-ball delivery data (nested JSON) |
| `meta.data_version` | Float | Schema version number |
| `meta.created` | Object | Record creation date |
| `meta.revision` | Float | Record revision number |
| `info.dates` | Object | Match date(s) |
| `info.gender` | Object | Gender of players (male/female) |
| `info.match_type` | Object | Match format (T20) |
| `info.outcome.by.wickets` | Float | Win margin in wickets (if applicable) |
| `info.outcome.winner` | Object | Winning team |
| `info.overs` | Float | Overs per innings |
| `info.player_of_match` | Object | Player of the Match |
| `info.teams` | Object | Both teams in the match |
| `info.toss.decision` | Object | Toss winner's decision (bat/field) |
| `info.toss.winner` | Object | Team winning the toss |
| `info.venue` | Object | Stadium/ground name |
| `info.city` | Object | Host city |
| `info.outcome.by.runs` | Float | Win margin in runs (if applicable) |
| `info.neutral_venue` | Float | Whether played at neutral venue |
| `info.outcome.method` | Object | Special outcome method (D/L) |

---

## 🎯 Objectives

1. Understand the structure, volume, and coverage of T20 international match data
2. Identify and quantify missing values and develop a cleaning strategy
3. Analyze the growth trajectory of T20 cricket over time
4. Investigate team performance metrics: appearances, wins, and win rates
5. Examine the impact of toss decisions on match outcomes
6. Analyze winning margin distributions by runs and wickets
7. Compare male and female T20 cricket match patterns
8. Identify top-performing players through Player of the Match awards
9. Explore venue usage and neutral venue patterns
10. Generate 15+ statistical visualizations with analytical commentary

---

## 🛠 Tools & Technologies

| Tool | Version | Purpose |
|---|---|---|
| Python | 3.10+ | Core programming language |
| pandas | 1.5+ | Data manipulation and analysis |
| NumPy | 1.23+ | Numerical operations |
| Matplotlib | 3.6+ | Base visualization engine |
| Seaborn | 0.12+ | Statistical visualization |
| Jupyter Notebook | 6.5+ | Notebook environment |
| Google Colab | — | Cloud execution platform |

---

## 🔬 Methodology

The analysis follows the standard EDA pipeline:

### Phase 1: Data Loading & Exploration
- Load the CSV file using `pandas.read_csv()`
- Inspect shape, columns, data types, and first/last records
- Generate descriptive statistics using `.describe()` and `.info()`

### Phase 2: Data Quality Assessment
- Count and visualize missing values per column
- Check for duplicate records using `.duplicated()`
- Identify columns that are entirely empty or near-empty

### Phase 3: Data Cleaning & Feature Engineering
- Drop irrelevant or fully-empty columns
- Extract match year from the `info.dates` string field
- Parse the `info.teams` list to create individual `team1` and `team2` columns
- Extract primary Player of Match from list format
- Create `win_type` feature classifying how each match was decided
- Create `toss_won_match` boolean flag to analyze toss impact

### Phase 4: Univariate Analysis
- Distribution of matches per year (bar chart)
- Gender split (pie chart)
- Win type distribution (bar chart)
- Toss decision distribution (bar chart)

### Phase 5: Bivariate & Multivariate Analysis
- Team win rates vs appearances
- Toss decision vs match outcome
- Winning margins by gender
- Yearly trends in match count and run margins
- Toss preference by team
- Correlation heatmap of numerical variables
- Pairplot of key numerical features by gender

### Phase 6: Insight Generation
- Each visualization accompanied by a **💡 Insight** commentary block
- Summary of 15 key findings compiled into a findings table
- Final conclusion section synthesizing all analysis

---

## 💡 Key Insights

| # | Insight |
|---|---|
| 1 | T20 cricket grew from 3 matches in 2005 to **133 in 2016**, driven by ICC World T20 events |
| 2 | Toss winner wins only **~52% of the time** — toss is not a reliable predictor of match outcome |
| 3 | **Wins by runs (721)** outnumber wins by wickets (651), suggesting batting-first is marginally advantageous |
| 4 | The most common wicket victory margin is **7 wickets**; most run victories fall in **10–50 runs** range |
| 5 | **Australia leads total wins (132)**, but Afghanistan leads in win rate (~68%) among regular participants |
| 6 | **Virat Kohli and Mohammad Nabi** jointly top Player of the Match awards with 12 each |
| 7 | Female T20 matches produce **larger average run margins**, indicating greater performance disparity |
| 8 | Teams choosing **to bat first win by larger runs** when successful; fielding-first wins come by wickets |
| 9 | India, South Africa, and Australia show different toss preference patterns reflecting their playing styles |
| 10 | Numerical variables exhibit **very low inter-correlations**, suggesting match outcomes are driven by multiple independent factors |

---

## 📊 Visualizations Produced

| Plot # | Visualization | Type |
|---|---|---|
| 1 | Missing Value Analysis | Bar Chart + Heatmap |
| 2 | Matches Per Year | Bar Chart |
| 3 | Gender Distribution | Pie Chart |
| 4 | Toss Decision Distribution | Bar Chart (Overall + By Gender) |
| 5 | Win Type Distribution | Bar Chart |
| 6 | Top 15 Teams by Appearances | Horizontal Bar Chart |
| 7 | Top 15 Teams by Wins | Horizontal Bar Chart |
| 8 | Win Rates by Team | Horizontal Bar Chart |
| 9 | Winning Margin by Runs | Histogram + KDE |
| 10 | Winning Margin by Wickets + Runs Boxplot | Count Plot + Boxplot |
| 11 | Runs Margin by Gender | KDE Comparison |
| 12 | Toss Impact on Match Outcome | Pie Chart + Bar Chart |
| 13 | Top 15 Venues | Horizontal Bar Chart |
| 14 | Top 15 POM Award Winners | Horizontal Bar Chart |
| 15 | Correlation Heatmap | Seaborn Heatmap |
| 16 | Runs/Wickets Margin by Toss Decision | Dual Boxplot |
| 17 | Yearly Trends: Matches + Avg Runs | Dual-Axis Line + Bar |
| 18 | Toss Preference by Top Teams | Stacked Bar Chart |
| 19 | Pairplot of Numerical Features | Seaborn Pairplot |

---

## 📁 Repository Structure

```
International-T20-EDA/
│
├── 📓 International_T20_EDA.ipynb    # Main Google Colab notebook
├── 📋 README.md                       # This file
├── 📝 Assignment_Report.md            # Written assignment report
│
├── data/
│   └── International_T20_Data.csv    # Dataset (upload to Colab)
│
├── plots/                             # Saved visualization outputs
│   ├── plot_missing_values.png
│   ├── plot_matches_per_year.png
│   ├── plot_gender_distribution.png
│   ├── plot_toss_decisions.png
│   ├── plot_win_types.png
│   ├── plot_team_appearances.png
│   ├── plot_team_wins.png
│   ├── plot_win_rates.png
│   ├── plot_runs_dist.png
│   ├── plot_wickets_dist.png
│   ├── plot_runs_gender.png
│   ├── plot_toss_impact.png
│   ├── plot_top_venues.png
│   ├── plot_top_pom.png
│   ├── plot_correlation_heatmap.png
│   ├── plot_margin_by_toss.png
│   ├── plot_yearly_trends.png
│   ├── plot_toss_preference.png
│   └── plot_pairplot.png
│
└── requirements.txt                   # Python dependencies
```

---

## 🚀 How to Run in Google Colab

### Method 1: Direct Upload

1. Go to [Google Colab](https://colab.research.google.com/)
2. Click **File → Upload Notebook**
3. Upload `International_T20_EDA.ipynb`
4. Once the notebook opens, click the **Files** icon (📁) in the left sidebar
5. Click **Upload** and select `International_T20_Data.csv`
6. Run all cells: **Runtime → Run All**

### Method 2: GitHub Import

1. Push this repository to your GitHub account
2. Go to [Google Colab](https://colab.research.google.com/)
3. Click **File → Open Notebook → GitHub tab**
4. Enter your GitHub repository URL and select the notebook
5. Upload the CSV file as described in Method 1
6. Run all cells

### Method 3: Google Drive Mount

```python
from google.colab import drive
drive.mount('/content/drive')

FILE_PATH = '/content/drive/MyDrive/International_T20_Data.csv'
df = pd.read_csv(FILE_PATH)
```

### Requirements

All required libraries are pre-installed in Google Colab. For local execution:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

---

## 🔮 Future Work

- **Ball-by-ball Analysis:** Parse the nested `innings` JSON column to compute team totals, run rates, powerplay performance, death-over efficiency, and individual batting/bowling statistics
- **Predictive Modelling:** Build a machine learning classifier to predict match winners based on toss, venue, teams, and historical performance
- **Time Series Analysis:** Track team and player performance trends across seasons
- **Venue-specific Analysis:** Compute home vs away win rates for different teams at different grounds
- **NLP:** Analyze umpire patterns and decision trends

---

## 📄 License

This project is licensed under the MIT License. See `LICENSE` for details.

---

*Made with ❤️ for Academic Submission | Data Science Fundamentals Project*
