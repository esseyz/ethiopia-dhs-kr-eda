# Ethiopia DHS - Kid Recode (KR) Exploratory Data Analysis: A Public Health Data Science Portfolio Project

**📌 Project Overview**

This project performs an exploratory data analysis (EDA) on the Ethiopia Demographic and Health Survey (DHS) Kids Recode (KR) dataset.
The goal is to understand key patterns in child health, nutrition, maternal factors, and socio-economic determinants using Python and Tableau.
The results of this project are fully open-source, while respecting DHS data-use restrictions (raw data is never uploaded).

This project is part of my personal learning journey in Data Science and contributes to my public health–focused portfolio.

**🎯 Objectives**

- Explore the structure and content of the Ethiopia DHS KR dataset
- Clean and prepare the data for analysis
- Analyze major health indicators such as:

      - Stunting, wasting, underweight

      - Vaccination coverage

      - Child age and sex distributions

      - Maternal education and health behaviors

      - Wealth index and environmental factors

- Visualize insights through charts and dashboards
- Build an interactive Tableau public dashboard
- Document insights and interpretations

**🧪 Research Themes**

Below are the potential areas of focus (may adjust as the analysis evolves):

    Child Malnutrition (HAZ, WHZ, WAZ z-scores)

    Maternal Factors (education, age, antenatal visits)

    Socio-economic Determinants (wealth, region, urban/rural)

    Child Immunization

    Breastfeeding & Early Nutrition

    Disease prevalence (e.g., diarrhea) and care-seeking behavior

**🛠 Tools & Technologies**

- Python: pandas, numpy, matplotlib, seaborn
- Jupyter Notebook
- Tableau Public (for dashboard creation)
- GitHub (version control & portfolio showcase)

**📁 Project Structure**

    ethiopia-dhs-kr-eda/
    │
    ├── data_raw/            # DHS raw files (NOT uploaded to GitHub)
    ├── data_clean/          # Processed CSVs (safe to share)
    ├── notebooks/
    │     ├── 01_load_data.ipynb
    │     ├── 02_clean_prepare.ipynb
    │     ├── 03_analysis.ipynb
    │     ├── 04_visualization.ipynb
    │     └── 05_tableau_export.ipynb
    │
    ├── visuals/             # Saved plots & Tableau exports
    ├── docs/                # Notes, variable dictionary references
    │
    ├── README.md            # Project documentation (this file)
    └── LICENSE              # MIT License

**🔍 Workflow Summary**

1. Data Access

- The DHS dataset is accessed via the official DHS Program portal.
- Raw datasets are not included in this repository as required by DHS policy.

2. Data Cleaning

- Handle missing values
- Convert DHS-coded categories into readable labels
- Recode variables (e.g., wealth index, maternal education)
- Create z-score indicators (if needed)

3. Exploratory Data Analysis

- Summary statistics
- Cross-tabulations
- Regional comparisons
- Trend insights (if applicable)

4. Visualization

- Distribution plots
- Bar charts, boxplots
- Correlation heatmaps
- Regional maps (Tableau)

5. Dashboard

- A final interactive Tableau dashboard will be published publicly.

**📊 Final Outputs**

- Cleaned dataset (public-safe CSV)
- Jupyter notebooks with analysis
- Visualizations exported as PNGs
- Tableau dashboard (public link)
- Insight summary + interpretation

**⚖️ DHS Data Use Disclaimer**

This project complies with DHS data-use rules:

    Raw DHS data is never uploaded or shared publicly.
    Only aggregated, de-identified results and visualizations are included.
    The project is strictly for educational and research purposes.
    For more information: DHS Program — Data Use Policy

**📬 Contact**

  - GitHub: [Click Here](https://github.com/esseyz)
  - LinkedIn: [Click Here](https://www.linkedin.com/in/esseyzebene/)
