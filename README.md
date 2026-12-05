# India's Heatwave Crisis (2011–2021): A Policy Analytics Study

[![Research Platform](https://img.shields.io/badge/Platform-The%20LokLens-8c3839)](https://github.com/manasa-m-23/TheLokLens.github.io)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](notebook/Heatwave_Analysis.ipynb)
[![Data Source](https://img.shields.io/badge/Data-data.gov.in-2b4743)](data/)
[![License](https://img.shields.io/badge/Code-MIT-blue)](#license)
[![Content License](https://img.shields.io/badge/Reports-CC%20BY--NC--ND%204.0-lightgrey)](LICENSE.md)

A policy analytics study examining state-wise heatwave frequency across India (2011–2021) and its relationship with heatwave-related mortality (2010–2018). Using publicly available government datasets from **data.gov.in**, this project combines exploratory data visualization, quartile-based risk classification, and correlation analysis to support evidence-based heat preparedness.

> **Quick Links:** [Open the Analysis Notebook](notebook/Heatwave_Analysis.ipynb) · [Explore the Datasets](data/) · [View All Figures](Figures/)

---

## Key Findings

- **Sharp Regional Concentration:** Heatwave exposure varies dramatically across Indian states. **Rajasthan (119 days)**, **Andhra Pradesh (106 days)**, and **Odisha (103 days)** recorded the highest cumulative heatwave days between 2011 and 2021—with Rajasthan experiencing roughly **8×** as many heatwave days as Karnataka (15 days).
- **Quartile Risk Classification:** Grouping states into four exposure quartiles (`Low`, `Moderate`, `High`, `Very High`) highlights:
  - **Very High Risk:** Rajasthan (119), Andhra Pradesh (106), Odisha (103), Jharkhand (81), Punjab (81), Haryana (77)
  - **High Risk:** Uttar Pradesh (73), Uttarakhand (72), Bihar (70), Madhya Pradesh (65), Maharashtra (64)
  - **Moderate Risk:** Delhi (61), Tamil Nadu (56), Telangana (55), West Bengal (38), Chhattisgarh (26)
  - **Low Risk:** Gujarat (24), Karnataka (15), Assam, Himachal Pradesh *(Kerala & Mizoram had missing/NA entries)*
- **Uneven Annual Trends:** Reported heatwave days spiked sharply in **2012 (201 days)**, **2019 (174 days)**, and **2016 (150 days)**, while dropping in 2011 (40), 2020 (42), and 2021 (36).
- **Mortality Spikes & Non-Linear Relationship:** Heatwave mortality peaked in **2015 (2,081 deaths)** and **2013 (1,433 deaths)** compared to a low of **12 deaths in 2011** (mean: **685 deaths/year**, 2010–2018). The weak linear correlation between national heatwave day counts and deaths (`r = 0.052`, 2011–2018) underscores that mortality is heavily shaped by localized severity, population vulnerability, and state preparedness—not just raw day counts.

---

## Repository Structure

```text
Heatwave-Data_Stories/
├── data/
│   ├── days.csv                    # State/UT-wise annual heatwave days (22 states/UTs, 2011–2021)
│   └── deaths.csv                  # Annual national heatwave mortality counts (2010–2018)
├── notebook/
│   └── Heatwave_Analysis.ipynb     # Python EDA, correlation analysis, quartile risk zoning & plots
├── Figures/
│   ├── Fig. 1.png                  # Heatwave Deaths in India (2010–2018)
│   ├── Fig. 2.png                  # Total Heatwave Days Reported by State (2011–2021)
│   ├── Fig. 3.png                  # Total Heatwave Days Reported Across India (2011–2021)
│   ├── Fig. 4.png                  # Relationship Between Heatwave Days and Deaths (OLS)
│   ├── Fig 5.png                   # Heatwave Days by State and Year (Heatmap)
│   ├── Fig  6.png                  # Heatwave Exposure by State (Risk Quartiles)
│   ├── Fig 7.png                   # Total Heatwave Days by State (Lollipop Chart)
│   └── Fig. 8.png                  # Heatwave Exposure Across Indian States (Polar Chart)
├── LICENSE.md                      # Content & publication license
└── README.md                       # Project documentation
```

---

## Datasets & Tools

| Dataset | Scope | Source |
| :--- | :--- | :--- |
| [`data/days.csv`](data/days.csv) | State/UT-wise heatwave days across 22 states/UTs (2011–2021) | data.gov.in |
| [`data/deaths.csv`](data/deaths.csv) | Annual national deaths due to heatwaves (2010–2018) | data.gov.in |

- **Tools & Libraries:** `Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Plotly` · `Jupyter / Google Colab`

---

## Visualizations

| Heatwave Deaths in India (2010–2018) | Total Heatwave Days by State (2011–2021) |
| :---: | :---: |
| ![Heatwave Deaths](Figures/Fig.%201.png) | ![Heatwave Days by State](Figures/Fig.%202.png) |

| National Heatwave Days Trend (2011–2021) | Heatwave Days vs. Mortality (OLS Trendline) |
| :---: | :---: |
| ![National Trend](Figures/Fig.%203.png) | ![Days vs Deaths](Figures/Fig.%204.png) |

| Heatwave Days Heatmap (State × Year) | State Risk Level Exposure |
| :---: | :---: |
| ![State-Year Heatmap](Figures/Fig%205.png) | ![Exposure by Risk Level](Figures/Fig%20%206.png) |

| Cumulative Heatwave Days Ranking | Polar Exposure Profile Across States |
| :---: | :---: |
| ![Lollipop Chart](Figures/Fig%207.png) | ![Polar Chart](Figures/Fig.%208.png) |

---

## Policy Recommendations

- **Strengthen State-Specific Heat Action Plans (HAPs):** Prioritize tailored interventions in `Very High` and `High` risk states rather than relying solely on uniform national guidelines.
- **Expand Early Warning Systems:** Pair meteorological alerts with local last-mile public health advisories and hospital readiness ahead of peak summer windows.
- **Urban Planning & Vulnerable Groups:** Integrate heat resilience (cooling shelters, shaded workspaces, hydration access, revised outdoor work hours) into municipal planning to protect outdoor workers and low-income communities.
- **Continuous Data Monitoring:** Maintain standardized, granular, state-level mortality and exposure reporting to track adaptation effectiveness over time.

---

## Reproducing the Analysis

1. Clone the repository:
   ```bash
   git clone https://github.com/manasa-m-23/Heatwave-Data_Stories.git
   cd Heatwave-Data_Stories
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly statsmodels jupyter
   ```
3. Run [`notebook/Heatwave_Analysis.ipynb`](notebook/Heatwave_Analysis.ipynb) in Jupyter or Google Colab (point the CSV paths to `../data/days.csv` and `../data/deaths.csv` if running from `notebook/`).

---

## License

### Code
The source code in this repository is licensed under the **MIT License**.

### Reports and Publications
All policy briefs, data stories, infographics, and written content are **© 2026 Manasa M. (The LokLens)** and licensed under the **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)** License. See [`LICENSE.md`](LICENSE.md) for details.
