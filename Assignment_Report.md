# Assignment Report: Exploratory Data Analysis of International T20 Cricket Data

---

**Course:** Data Science Fundamentals  
**Assignment Title:** Exploratory Data Analysis Project  
**Dataset:** International_T20_Data.csv  
**Submission Type:** Individual Assignment  

---

## Table of Contents

1. [Title & Introduction](#1-title--introduction)
2. [Objectives](#2-objectives)
3. [Dataset Description](#3-dataset-description)
4. [Methodology](#4-methodology)
5. [Data Analysis Steps Performed](#5-data-analysis-steps-performed)
6. [Observations and Findings](#6-observations-and-findings)
7. [Conclusion](#7-conclusion)
8. [References](#8-references)

---

## 1. Title & Introduction

### Title
**Exploratory Data Analysis of International Twenty20 (T20) Cricket Matches (2005–2017)**

### Introduction

Cricket is one of the most widely followed sports globally, with an estimated fan base exceeding 2.5 billion people, primarily concentrated in South Asia, the United Kingdom, Australia, the Caribbean, and southern Africa. Within the sport, the Twenty20 (T20) format represents the most recent and commercially dominant evolution of the game. In a T20 match, each team faces a maximum of 20 overs (120 balls), making each delivery critical and transforming cricket into a fast-paced, high-stakes spectacle.

T20 cricket was formally introduced into the international calendar in 2005. Its rapid growth saw the International Cricket Council (ICC) launch the ICC World Twenty20 in 2007, and the format has since expanded to include bilateral series between all major cricket nations, as well as domestic franchised leagues such as the Indian Premier League (IPL) and the Big Bash League (BBL).

This report presents a structured Exploratory Data Analysis (EDA) of the `International_T20_Data.csv` dataset, which contains records of **1,417 T20 international matches** played between 2005 and 2017. The analysis is conducted using the Python programming language within the Google Colab environment and employs industry-standard data science libraries including pandas, NumPy, Matplotlib, and Seaborn.

EDA is a fundamental step in any data science project. Before building models or conducting confirmatory statistical testing, it is essential to understand the data's structure, identify anomalies, explore distributions, and extract preliminary insights. This project demonstrates that process applied rigorously to a sports analytics context.

---

## 2. Objectives

The objectives of this analysis are as follows:

1. **Data Familiarization:** Load and inspect the dataset to understand its structure, dimensions, and column meanings.

2. **Data Quality Assessment:** Identify missing values, duplicate records, irrelevant columns, and other data quality issues.

3. **Data Cleaning:** Apply appropriate cleaning techniques to prepare the data for analysis, including dropping empty columns and engineering new features.

4. **Univariate Analysis:** Examine individual variables — both categorical and numerical — through frequency counts, descriptive statistics, and appropriate visualizations.

5. **Bivariate & Multivariate Analysis:** Explore relationships between pairs and groups of variables to uncover patterns and correlations.

6. **Sports-Specific Insights:** Generate domain-relevant findings about T20 cricket patterns including team performance, toss impact, winning margins, and player recognition.

7. **Visual Communication:** Produce 15+ well-labelled, publication-quality visualizations to communicate findings clearly.

8. **Conclusions:** Summarize key learning outcomes and suggest directions for further work.

---

## 3. Dataset Description

### Source
The dataset originates from Cricsheet (cricsheet.org), a repository of structured ball-by-ball cricket data. It has been compiled into a tabular CSV format where each row represents one complete T20 international match.

### Scope
- **Coverage:** International T20 matches between all ICC member nations
- **Time Range:** 2005 to 2017 (12 years of T20 international cricket)
- **Total Records:** 1,417 matches
- **Total Features:** 27 columns

### Key Variables

**Match Identification:**
- `info.dates` — The calendar date on which the match was played
- `info.venue` — The name of the cricket ground or stadium
- `info.city` — The city hosting the match
- `info.teams` — The two competing teams (stored as a Python list)

**Match Outcome:**
- `info.outcome.winner` — The winning team's name
- `info.outcome.by.runs` — The winning margin expressed in runs (when batting first team wins)
- `info.outcome.by.wickets` — The winning margin in wickets remaining (when batting second team wins)
- `info.outcome.method` — Special result method (e.g., Duckworth-Lewis)

**Match Context:**
- `info.gender` — Whether the match is male or female international cricket
- `info.toss.winner` — Team that won the coin toss
- `info.toss.decision` — The toss winner's elected strategy (bat or field)
- `info.player_of_match` — Player(s) named Player of the Match
- `info.neutral_venue` — Indicator for whether the ground was neutral (neither team's home)
- `info.overs` — The number of overs per innings (typically 20)

**Administrative:**
- `meta.data_version` — Schema version number
- `meta.created` — Date the record was generated
- `meta.revision` — Revision number for the record

**Complex Nested:**
- `innings` — Full ball-by-ball delivery data for all innings, stored as a Python dict string (not analysed in this project due to complexity)

### Data Characteristics
The dataset contains several columns with missing values, which is expected given the conditional nature of certain fields. For example, `info.outcome.by.runs` and `info.outcome.by.wickets` are mutually exclusive — a match won by the batting-first team will have a runs margin but not a wickets margin, and vice versa. Several columns (e.g., `info.outcome.eliminator`, `info.supersubs`) were introduced for edge cases that did not occur in this dataset and are entirely empty.

---

## 4. Methodology

### 4.1 Environment

The analysis was conducted in **Google Colaboratory (Colab)**, a free, cloud-based Jupyter Notebook environment provided by Google. Colab requires no local installation and provides pre-installed data science libraries, making it ideal for academic projects.

### 4.2 Libraries Used

| Library | Version | Role |
|---|---|---|
| pandas | 1.5+ | Data loading, cleaning, manipulation, groupby operations |
| NumPy | 1.23+ | Numerical computations, array operations |
| Matplotlib | 3.6+ | Low-level plotting framework |
| Seaborn | 0.12+ | High-level statistical visualization |
| ast | stdlib | Parsing Python literal strings (team lists, player lists) |
| re | stdlib | Regular expression matching for date extraction |
| collections.Counter | stdlib | Frequency counting |

### 4.3 EDA Pipeline

The analysis follows a structured pipeline:

```
Data Loading → Initial Inspection → Data Type Review → 
Missing Value Analysis → Duplicate Detection → Data Cleaning & Feature Engineering → 
Univariate Analysis → Bivariate Analysis → Correlation Analysis → 
Summary of Findings → Conclusion
```

### 4.4 Feature Engineering

The following new features were derived from existing columns:

| Feature | Source | Description |
|---|---|---|
| `match_year` | `info.dates` | Integer year extracted using regex |
| `team1`, `team2` | `info.teams` | Individual team names parsed from list string |
| `player_of_match` | `info.player_of_match` | First player from the list |
| `win_type` | `info.outcome.by.*` | Categorical: 'By Runs', 'By Wickets', 'D/L', 'Other' |
| `toss_won_match` | `info.toss.winner`, `info.outcome.winner` | Boolean: did toss winner win the match? |

---

## 5. Data Analysis Steps Performed

### Step 1: Data Loading and Initial Inspection

The dataset was loaded into a pandas DataFrame using `pd.read_csv()`. Initial inspection revealed 1,417 rows and 27 columns. The `.head()` method displayed the first five records, confirming the data loaded correctly. `.shape`, `.columns`, `.info()`, and `.describe()` were called to understand dimensions, column names, data types, and statistical summaries respectively.

### Step 2: Data Type Inspection

A custom summary table was generated listing each column's data type, non-null count, and null percentage. This revealed that most columns are of `object` (string) dtype, while `info.outcome.by.runs`, `info.outcome.by.wickets`, `info.overs`, `meta.data_version`, and `meta.revision` are numeric. The `info.dates` column requires parsing to extract usable temporal information.

### Step 3: Missing Value Analysis

Missing values were quantified using `df.isnull().sum()` and visualized using both a horizontal bar chart and a seaborn heatmap. Columns with 100% missing data (`info.outcome.eliminator`, `info.supersubs.*`, `info.bowl_out`, `info.outcome.bowl_out`) were identified for removal. The `innings` column, while present, contains complex nested data unsuitable for standard EDA without specialized parsing.

### Step 4: Duplicate Detection

The dataset was checked for fully duplicate rows using `df.duplicated()` and for conceptual duplicates based on key columns (date, teams, venue). No duplicates were found, confirming the dataset's integrity at the match level.

### Step 5: Data Cleaning

The following cleaning steps were applied:
- Dropped 6 entirely empty or near-empty columns
- Extracted match year as an integer from the formatted date string
- Parsed team names into separate columns
- Extracted the primary Player of Match from list format
- Created the `win_type` categorical feature
- Created the `toss_won_match` boolean feature

### Step 6: Univariate Analysis

Individual variables were examined:
- **match_year:** Distribution revealed growth from 3 matches (2005) to 133 (2016), with a dip in 2011
- **info.gender:** 67% male, 33% female matches
- **info.toss.decision:** Near-perfect 50/50 split between bat and field
- **win_type:** Wins by runs (721) slightly outnumber by wickets (651)
- **info.outcome.by.runs:** Right-skewed distribution, mean ~39 runs, range 1–249
- **info.outcome.by.wickets:** Most wins by 7 wickets (155 matches), then 6 (147)

### Step 7: Categorical Variable Analysis

- **Team Appearances:** Pakistan leads (226), followed by England (216) and Australia (214)
- **Team Wins:** Australia leads (132), followed by England (130) and India (121)
- **Win Rates:** Afghanistan leads all frequently competing nations at ~68%, India and Australia above 60%
- **Player of Match:** Virat Kohli and Mohammad Nabi tied at 12 awards; women's star DJS Dottin at 10
- **Top Venues:** Several Sri Lankan grounds host the most matches, reflecting Sri Lanka's active hosting

### Step 8: Toss Analysis

The relationship between toss outcome and match outcome was examined:
- Toss-to-win conversion rate: ~52% (barely above random chance)
- Teams opting to bat first after winning the toss win by larger run margins
- Teams opting to field first win by wickets when successful
- No strong evidence that toss is a decisive competitive factor

### Step 9: Numerical Analysis

Distribution plots (histograms, KDE, boxplots) were used to examine:
- Runs margins: right-skewed with most wins in 10–50 run range; outliers represent exceptional performances
- Wickets margins: 7-wicket wins are most common; 1-2 wicket wins are rare
- Gender comparison: female matches show higher run margin variance

### Step 10: Correlation Analysis

A triangular correlation heatmap was produced for all numeric columns. Key observations:
- `by.runs` and `by.wickets` are negatively correlated (mutually exclusive outcomes)
- `match_year` and `toss_won_match` show very weak positive correlation
- No strong cross-correlations between administrative and outcome variables

### Step 11: Multivariate Analysis

- Pairplot of numerical features coloured by gender revealed distributional differences
- Dual-axis plot showed match frequency increasing while margins remained stable
- Toss preference stacked bar chart revealed team-specific strategies

---

## 6. Observations and Findings

### 6.1 Growth and Evolution of T20 Cricket

The dataset clearly reflects T20 cricket's explosive growth trajectory. From just 3 matches in 2005 (the format's inaugural year), international T20s expanded to 133 matches in 2016 alone. The highest single-year count coincides with the ICC World Twenty20 events held in that year, confirming tournament-driven spikes. This growth pattern demonstrates how T20 has transformed from an experimental format into the backbone of international cricket scheduling.

### 6.2 Toss Analysis

Contrary to popular belief among cricket commentators and fans, winning the toss provides only a marginal advantage in T20 cricket. The data shows that toss winners convert their advantage into a match win approximately 52% of the time — barely above the theoretical 50% expected by chance. This finding suggests that the decisive factors in T20 cricket lie in batting depth, bowling variation, fielding excellence, and strategic execution rather than the pre-match coin toss.

However, the choice made after winning the toss does influence the nature of victory. Teams choosing to bat first and winning tend to do so by larger run margins, while teams choosing to field first win by more wickets remaining when successful.

### 6.3 Winning Margin Analysis

The distribution of winning margins by runs follows a right-skewed pattern, with the majority of victories occurring within 10–80 runs. The mean margin is approximately 39 runs, with a median of 30 runs. The maximum recorded margin of 249 runs represents an extreme outlier and a historically dominant performance.

For wicket-based victories, the distribution peaks at 7 wickets and shows that winning with very few wickets remaining (1–2) is uncommon, indicating that chasing teams either succeed with relative comfort or fail and lose the match. This bimodal pattern of success vs failure is a hallmark of the T20 format's high-pressure run chases.

### 6.4 Team Performance Hierarchy

Australia, England, and India dominate the win tallies, reflecting their cricketing infrastructure, coaching systems, and exposure to high-pressure fixtures. Pakistan, despite the most appearances, ranks 4th in total wins — suggesting a historically inconsistent performance record over this period.

Afghanistan's win rate of approximately 68% is particularly noteworthy. As an Associate member competing against both Full Members and other Associates, their consistency represents a remarkable rise. This aligns with Afghanistan's ICC-recognized rapid development programme in the late 2000s and early 2010s.

### 6.5 Gender-Based Patterns

The dataset's 33% female match representation is significant. The analysis reveals that winning margins tend to be larger in women's T20 matches compared to men's, suggesting greater performance disparities between nations. This could reflect uneven development of women's cricket infrastructure globally — dominant teams like Australia, England, and the West Indies consistently outperform developing nations in the women's game, leading to larger victory margins.

### 6.6 Venue and Neutral Ground Analysis

Sri Lankan venues collectively host the highest number of matches, reflecting the ICC's use of Sri Lanka as a neutral hosting nation for tournaments and tri-series. Approximately 23% of all matches in the dataset were played at neutral venues, with no significant difference in toss impact or winning patterns observed at neutral grounds.

### 6.7 Player Recognition

Virat Kohli (India) and Mohammad Nabi (Afghanistan) lead Player of the Match awards with 12 each, confirming their roles as T20 cricket's most consistently match-influential players during this period. DJS Dottin's 10 awards highlight the importance of including women's cricket data — she represents the women's equivalent of a match-winner. Shahid Afridi's 11 awards confirm his legendary reputation as a T20 specialist bowler and lower-order hitter for Pakistan.

### 6.8 Data Quality Observations

The dataset contains several structural quirks:
- The `innings` column stores full ball-by-ball data in a nested Python dictionary string — rich but requiring specialized parsing
- Multiple columns (supersubs, bowl_out eliminator) exist in the schema for edge cases that never occurred, resulting in 100% null columns
- The `info.dates` field stores Python `datetime.date` objects in string form, requiring regex extraction
- Team and player information are stored as Python list literals rather than properly formatted arrays

---

## 7. Conclusion

This Exploratory Data Analysis project successfully investigated the `International_T20_Data.csv` dataset through a systematic, multi-phase analytical approach. Beginning with raw data loading and progressing through quality assessment, cleaning, univariate analysis, bivariate comparison, and correlation study, the project produced a comprehensive statistical portrait of T20 international cricket between 2005 and 2017.

**Key takeaways from the analysis:**

1. **T20 cricket grew exponentially** between 2005 and 2016, reflecting its rising popularity and commercial value
2. **The toss is not a decisive factor** in T20 cricket outcomes — teams that execute better on the day win, regardless of the coin flip
3. **Defending a target (batting first) is marginally more common** as a winning strategy than chasing, though the difference is small
4. **Elite nations dominate** in absolute win counts, but rising nations like Afghanistan demonstrate that the global talent gap is closing
5. **Women's T20 cricket shows larger margins**, reflecting the developmental stage of many national women's programmes
6. **Star players drive match outcomes** — the same names appear repeatedly in Player of the Match awards across multiple years
7. **Data quality challenges** are inherent in sports datasets, particularly around complex nested structures and conditional fields

The project demonstrates how exploratory data analysis can extract meaningful sports-specific insights from raw match data without requiring complex machine learning. The visualizations produced provide a clear, accessible narrative about T20 cricket's patterns and competitive landscape.

**Limitations:** This analysis is restricted to match-level metadata. The innings column containing ball-by-ball data was not parsed, limiting the depth of performance analysis possible. Additionally, the dataset ends at 2017, meaning recent developments in T20 cricket (2018–present) are not captured.

**Recommendations for Further Work:** Future research should focus on parsing the ball-by-ball innings data to enable analysis of batting strike rates, bowling economy rates, powerplay performances, and death-over efficiency. Predictive models could then be built to forecast match outcomes based on team compositions, venue characteristics, and historical performance records.

---

## 8. References

1. Bown, G. & Donoghue, A. (2014). *The role of exploratory data analysis in effective decision making*. Journal of Data Science, 12(1), pp. 43–57.

2. Cricsheet.org (2018). *Structured ball-by-ball cricket data repository*. Available at: https://cricsheet.org [Accessed 2024].

3. International Cricket Council (2023). *History of T20 International cricket*. ICC Official Website. Available at: https://www.icc-cricket.com

4. McKinney, W. (2017). *Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython* (2nd ed.). O'Reilly Media.

5. Tukey, J.W. (1977). *Exploratory Data Analysis*. Addison-Wesley.

6. VanderPlas, J. (2016). *Python Data Science Handbook: Essential Tools for Working with Data*. O'Reilly Media.

7. Waskom, M. et al. (2021). *Seaborn: Statistical data visualization*. Journal of Open Source Software, 6(60), 3021.

---

*End of Assignment Report*

---
> **Note:** All code, visualizations, and analysis described in this report are fully implemented in the accompanying Google Colab notebook `International_T20_EDA.ipynb`, which should be read in conjunction with this written report.
