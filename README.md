# 📊 Mapping the Indian Research Ecosystem Using the VIDWAN Dataset

> **An Exploratory Data Analysis (EDA) Approach**  
> *A comprehensive data analytics project mapping institutional strengths, academic disciplines, geographic distributions, and research recognitions across India.*

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Key Features & Highlights](#-key-features--highlights)
- [Dataset Summary](#-dataset-summary)
- [Key Analytical Insights](#-key-analytical-insights)
  - [1. Institutional Representation](#1-institutional-representation)
  - [2. Academic & Departmental Concentration](#2-academic--departmental-concentration)
  - [3. Experience & Career Onboarding Trends](#3-experience--career-onboarding-trends)
  - [4. Geographical Distribution](#4-geographical-distribution)
  - [5. Recognition & Awards Analysis](#5-recognition--awards-analysis)
- [Tech Stack & Tools](#-tech-stack--tools)
- [Repository Structure](#-repository-structure)
- [Getting Started & Installation (Anaconda)](#-getting-started--installation-anaconda)
- [Project Metadata & Academic Details](#-project-metadata--academic-details)
- [References](#-references)
- [License](#-license)

---

## 📌 Project Overview

This repository contains an extensive **Exploratory Data Analysis (EDA)** on the **VIDWAN Expert Database and National Researcher’s Network**, developed by the **INFLIBNET Centre** under the **Ministry of Education, Government of India**.

The objective of this project is to use data-driven approaches to map the structure of the Indian academic and research ecosystem. By leveraging statistical exploration and data visualization techniques in Python within an **Anaconda** environment, the project evaluates institutional strengths, subject area dominance, regional disparities, career experience trends, and award distributions across 15,500 expert profiles.

---

## ✨ Key Features & Highlights

- 🧹 **Data Preprocessing & Cleaning:** Handled missing values, removed duplicate profiles, and standardized category formatting across qualifications and departments.
- 🏛️ **Institutional Benchmarking:** Analyzed researcher representation across 1,100+ universities, highlighting top contributing central, state, and private institutes.
- 🔬 **Disciplinary Focus:** Mapped researcher concentration across core STEM domains vs. Social Sciences and Humanities.
- 📅 **Temporal Career Analysis:** Tracked faculty recruitment trends from 1969 to 2024, uncovering hiring surges, pandemic impacts, and career progression models.
- 📍 **Geographic Mapping:** Evaluated state-wise and city-wise academic concentration to identify key regional research hubs.
- 🏆 **Award & Achievement Modeling:** Examined the relationship between highest qualifications, years of experience, and award recognition rates.

---

## 📊 Dataset Summary

| Metric / Feature | Count / Details |
| :--- | :--- |
| **Total Profiles (Researchers)** | 15,500 |
| **Total Attributes (Features)** | 16 |
| **Unique Universities** | 1,166 |
| **Unique Departments** | 2,230 |
| **Academic Positions / Ranks** | 189 |
| **Unique Locations (States/Cities)** | 108 |
| **Temporal Span** | 1969 – 2024 |

---

## 📈 Key Analytical Insights

### 1. Institutional Representation
- **Top Research Hubs:** The **Indian Institute of Science (IISc), Bangalore** leads with **420 researchers**, followed closely by premier IITs (**IIT Delhi: 351**, **IIT Madras: 304**, **IIT Bombay: 301**, and **IIT Kharagpur: 279**).
- **Beyond IITs:** Private and state universities such as **SRM Institute of Science & Technology** (226 experts) and **Tamil Nadu Agricultural University** (177 experts) show prominent research activity.

### 2. Academic & Departmental Concentration
- **Core STEM Dominance:** The top departments by researcher count are **Physics** (809), **Chemistry** (803), **Mechanical Engineering** (739), **Computer Science & Engineering** (647), and **Electrical Engineering** (497).
- **Specialization Strengths:** Cross-tabulation shows IISc leading in fundamental physics and specialized engineering (Materials, Aerospace, ECE), whereas IITs focus heavily on applied engineering and computer science.

### 3. Experience & Career Onboarding Trends
- **Workforce Maturity:** Average professional experience is **~12 years** (ranging from 0 to 55 years).
- **Career Segmentation:** 
  - `0–5 Years` (Early-Career): 4,811 profiles (Largest segment)
  - `11–20 Years` (Mid-Senior): 4,545 profiles
  - `6–10 Years` (Junior-Mid): 3,126 profiles
  - `21–40 Years` (Senior): 2,642 profiles
- **Recruitment Trends:** A sharp rise in onboarding occurred post-2017, peaking in **2022 (1,057 entries)**, after a noticeable slowdown during the 2020–2021 COVID-19 pandemic.

### 4. Geographical Distribution
- **State Leaders:** **Tamil Nadu** leads significantly with **2,804 researchers**, followed by **Karnataka** (1,603), **Uttar Pradesh** (1,290), **West Bengal** (1,180), and **Delhi** (1,010).
- **Seniority by Region:** Cities like Coimbatore, Dindigul, and Hubli show higher average experience per researcher (~32–36 years), indicating established hubs of senior academia.

### 5. Recognition & Awards Analysis
- **Award Ratio:** Approximately **45.7%** of researchers hold award recognitions.
- **Top Award-Winning Institutions:** Tamil Nadu Agricultural University (140 winners), IISc Bangalore (138 winners), and Anna University (124 winners).
- **Qualification Correlation:** Doctorate/Ph.D. holders display the highest award ratio (**>91%** for Doctorate entries), confirming that recognition strongly correlates with advanced doctoral research.

---

## 🛠️ Tech Stack & Tools

- **Environment & Distribution:** Anaconda / Conda Navigator
- **Programming Language:** Python 3.8+
- **Data Analysis & Processing:** `pandas`, `numpy`
- **Data Visualization:** `matplotlib`, `seaborn`
- **IDE / Interface:** Jupyter Notebook / JupyterLab (via Anaconda Navigator)

---

## 🚀 Getting Started & Installation (Anaconda)

### Prerequisites
Make sure you have **[Anaconda Distribution](https://www.anaconda.com/download)** or **[Miniconda](https://docs.conda.io/en/latest/miniconda.html)** installed on your machine.

---

### Option A: Using Anaconda Navigator (GUI)

1. **Clone or Download** this repository.
2. Open **Anaconda Navigator**.
3. Select your environment (or use `base`) and click **Launch** under **Jupyter Notebook** or **JupyterLab**.
4. Navigate to the `notebooks/` folder and open `VIDWAN_EDA_Analysis.ipynb`.

---

### Option B: Using Anaconda Prompt / Terminal (CLI)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/mapping-indian-research-ecosystem-vidwan.git
   cd mapping-indian-research-ecosystem-vidwan
   ```

2. **Create and activate a new Conda environment:**
   ```bash
   conda create --name vidwan-eda python=3.10 -y
   conda activate vidwan-eda
   ```

3. **Install dependencies via Conda:**
   ```bash
   conda install pandas numpy matplotlib seaborn jupyter -y
   ```

4. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook notebooks/VIDWAN_EDA_Analysis.ipynb
   ```

---

## 🎓 Project Metadata & Academic Details

This project was conducted as part of the academic requirement for the award of the Master's degree.

- **Title:** Mapping the Indian Research Ecosystem Using the VIDWAN Dataset: An EDA Approach
- **Author:** Jaspreet Singh (Roll No. 4623/25)
- **Degree:** Master of Science (Information Technology, Specialization in Data Analytics)
- **Department:** Department of Professional Studies
- **College:** Post Graduate Government College, Sector 11, Chandigarh
- **Affiliation:** Panjab University, Chandigarh
- **Academic Session:** 2025–2027
- **Project Supervisor:** Mrs. Nisha Gupta, M.Sc. (Hons.) CS, MCA, Assistant Professor

---

## 📜 References

1. **Dataset Source:** [Kaggle - VIDWAN: Indian Researchers Database](https://www.kaggle.com/datasets/mannacharya/vidwan-indian-faculty-and-researcher-dataset)
2. **Official Network:** [VIDWAN: Expert Database & National Researcher Network (INFLIBNET)](https://vidwan.inflibnet.ac.in/)
3. **Libraries & Tools:** 
   - Hunter, J. D. (2007). *Matplotlib: A 2D Graphics Environment*. Computing in Science & Engineering.
   - Waskom, M. (2021). *Seaborn: Statistical Data Visualization*. Journal of Open Source Software.

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE). Feel free to use, modify, and distribute this work with proper attribution.
README-anaconda.md
Displaying README-anaconda.md.