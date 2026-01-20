# Professional Impact of Mid-Career Team Transitions in the NFL

This project analyzes the **career impact of NFL players switching teams** using historical league data and machine learning.  
The goal is to quantify how team transitions affect player performance, career longevity, and postseason participation, and to identify performance attributes associated with being traded.

---

## Easy Viewing
If you would like to skip the setup and see the final rendered version of this project, simply click this link:
[https://nfl-trade-impact.netlify.app/](https://nfl-trade-impact.netlify.app/)

## Installation and Setup Instructions

1. **Clone the Repository**  
```bash
git clone git@github.com:BernardScottIII/nfl-trade-impact.git
```

2. Press run. The required packages are listed at the top of the Jupyter notebook, and will install automatically.

## Overview

In the NFL, players frequently change teams through trades or free agency. While anecdotal evidence suggests that these transitions can significantly alter a player’s career trajectory, there has been limited quantitative analysis of their long-term impact.

This project uses **publicly available NFL statistics (1920–2016)** to study how playing for multiple teams influences:
- Games started
- Salary and career longevity
- Postseason participation
- Likelihood of being traded, based on on-field performance

---

## Research Questions

This repository investigates the following questions:

1. **Games Started**  
   How does transitioning teams impact the number of games a player starts?

2. **Postseason Participation**  
   How does switching teams affect the number of seasons a player plays in the postseason?

3. **Career Length**  
   Does playing for multiple teams influence the total length of a player’s career?

4. **Trade Predictors (Supervised Learning)**  
   Which on-field performance statistics most strongly influence whether a player is traded?

5. **Common Traits (Unsupervised Learning)**  
   Do players who are traded share common performance characteristics?

---

## Data

### Source
- **NFL Statistics Dataset** (Kaggle)
- Scraped from publicly available NFL records
- Covers player data from **1920 to 2016**

### Structure
The dataset consists of **19 CSV files**, grouped into:

- **Basic_Stats**  
  Player demographics and physical attributes
- **Career_Stats**  
  Aggregated season-level performance
- **Game_Logs**  
  Game-by-game performance statistics

In total, the dataset contains **381 columns** across all files.

---

## Data Cleaning & Preprocessing

Key preprocessing steps include:

- Removing or imputing missing values
- Standardizing numeric fields (e.g., years played)
- Modernizing team names and handling relocations
- Excluding defunct teams with no modern equivalent
- Resolving WWII-era team mergers by assigning players to the Pittsburgh Steelers
- Creating a binary `Transferred` label indicating whether a player played for more than one team

---

## Exploratory Data Analysis

Exploratory analysis focused primarily on the `Basic_Stats` dataset, including:

- Distribution analysis of age, height, weight, and career length
- Position-based grouping to account for positional constraints
- Time-series analysis of offensive trends (passing vs rushing attempts)
- Visualization of career duration and game participation for single-team vs multi-team players

Key findings suggest that players who switch teams:
- Start more regular-season games on average
- Tend to have longer overall careers
- Do not necessarily experience increased postseason success

---

## Machine Learning Methods

### Supervised Learning: Random Forest Classifier

**Objective:**  
Predict whether a player played for multiple teams based on on-field performance.

**Approach:**
- Separate models trained per position group
- Features derived from game-level performance statistics
- Target variable: `Transferred` (True / False)

**Results:**
- Accuracy ranged from **82% to 97%**, depending on position
- Feature importance scores highlight position-specific performance metrics
- Models effectively distinguish single-team vs multi-team players

---

### Unsupervised Learning: PCA + K-Means Clustering

**Objective:**  
Identify shared characteristics among players who have been traded.

**Approach:**
- Applied PCA to reduce dimensionality of career statistics
- Used k-means clustering (k=2) to separate traded vs non-traded players
- Analysis performed per position group

**Findings:**
- PCA preserved 41%–79% of variance across datasets
- Clusters showed partial separation but no definitive universal traits
- Results suggest trade decisions depend heavily on context and position

---

## Limitations

- No distinction between **team-initiated trades** and **player-initiated free agency**
- Players may switch teams multiple times within a single season
- Dataset is not updated beyond 2016
- Unsupervised results are limited by labeling ambiguity

---

## Future Work

Potential extensions include:
- Comparing player performance before vs after first team transition
- Incorporating contract and salary cap data
- Using sequence models to track career trajectories over time
- Improving trade classification by distinguishing trade types

---

## Conclusion

This project demonstrates that:
- Team transitions are associated with increased playing time and longer careers
- Postseason success is not strongly influenced by individual player movement
- Machine learning models can effectively identify trade-related performance patterns
- Player trades are complex, context-dependent decisions with no single defining trait

---

## Author

**Bernard Scott**  

---

## License

This project is for academic and research purposes.  
All data is derived from publicly available NFL statistics.
