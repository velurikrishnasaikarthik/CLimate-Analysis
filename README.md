# CLimate-Analysis

Exploratory data analysis and visualization of historical global land and ocean average temperature anomalies using Python, `pandas`, `matplotlib`, and `seaborn`.

## Overview

This project examines long-term monthly global temperature anomalies relative to the 1901–2000 baseline period. Using historical records from January 1850 through March 2025, the analysis explores summary statistics, trends over time, and the overall distribution of temperature anomalies.

## Repository Structure

```text
CLimate-Analysis/
├── Climate.ipynb   # Jupyter notebook with data loading, inspection, and visualizations
├── climate.csv     # Monthly global land and ocean temperature anomaly dataset
└── README.md       # Project documentation
```

## Dataset

The data in `climate.csv` contains **Global Land and Ocean Average Temperature Anomalies**:

- **Time Span:** January 1850 (`185001`) – March 2025 (`202503`)
- **Records:** 2,103 monthly observations (0 missing/null values)
- **Units:** Degrees Celsius (°C)
- **Base Period:** 1901–2000
- **Missing Value Marker (header metadata):** `-999`
- **Columns:**
  - `Date` (`int64`): Year and month in `YYYYMM` format
  - `Anomaly` (`float64`): Temperature anomaly in °C relative to the 1901–2000 average

> **Note:** The first 4 lines of `climate.csv` contain metadata comments, so the notebook loads the file using `pd.read_csv('climate.csv', skiprows=4)`.

### Summary Statistics (`Anomaly`)

| Statistic | Value (°C) |
| --- | ---: |
| Count | 2,103 |
| Mean | 0.061 |
| Std. Dev. | 0.380 |
| Min | -0.740 |
| 25% | -0.200 |
| Median (50%) | -0.040 |
| 75% | 0.230 |
| Max | 1.440 |

## Analysis & Visualizations (`Climate.ipynb`)

The notebook walks through the following steps:

1. **Library Imports:** Loads `pandas`, `matplotlib.pyplot`, and `seaborn`.
2. **Data Loading & Inspection:** Reads `climate.csv` (skipping the 4 metadata header rows) and inspects the first rows, data types, summary statistics, and null counts.
3. **Time-Series Line Plot:** Visualizes global temperature anomalies over time (`Date` vs. `Anomaly`) using `seaborn.lineplot`.
4. **Distribution Histogram:** Plots the frequency distribution and kernel density estimate (`bins=30`, `kde=True`) of temperature anomalies using `seaborn.histplot`.

## Getting Started

### Prerequisites

- Python 3.x
- `pandas`
- `matplotlib`
- `seaborn`
- `jupyter` (to open and run `Climate.ipynb`)

### Setup & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/velurikrishnasaikarthik/CLimate-Analysis.git
   cd CLimate-Analysis
   ```

2. **Install dependencies:**
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

3. **Launch the notebook:**
   ```bash
   jupyter notebook Climate.ipynb
   ```
