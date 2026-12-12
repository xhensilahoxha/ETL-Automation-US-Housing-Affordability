
# Housing Affordability | Automated ETL Pipeline

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-red?style=flat)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![ETL](https://img.shields.io/badge/ETL-Automation-purple?style=flat)

## Overview

This project implements an automated data pipeline for analyzing housing affordability across the United States.

The pipeline handles data acquisition, cleaning, transformation and database loading, providing a structured foundation for analyzing the relationship between household income, essential living expenses and housing prices.

The project was developed to investigate the following question:

**How do essential living expenses affect the ability of U.S. households to afford housing?**

---

## Objectives

- Automate data collection and processing from multiple external datasets.
- Reduce manual intervention in data preparation.
- Establish a consistent and repeatable data processing workflow.
- Validate processed data through automated testing.
- Analyze housing affordability across U.S. states using financial indicators.

---

## Pipeline Architecture

```mermaid
flowchart TD
    A[Cost of Living Dataset] --> C[Kaggle API]
    B[Housing Listings Dataset] --> C

    C --> D[Automated Data Extraction]
    D --> E[Data Cleaning]
    E --> F[Data Transformation]
    F --> G[SQLite Database]

    G --> H[Data Analysis]
    G --> I[Automated Testing]

    H --> J[Affordability Indicators]
    J --> K[Data Visualization]
```

The ETL pipeline and analytical components are implemented separately, allowing the processed data to be reused for further analysis.

---

## Workflow Automation

### 1. Data Extraction

- Authentication and dataset retrieval through the Kaggle API.
- Automatic downloading and extraction of source datasets.
- Identification and loading of CSV files into Pandas DataFrames.

### 2. Data Cleaning

- Identification and handling of missing values.
- Median-based imputation of missing income information.
- Filtering of invalid property prices and property sizes.
- Removal of irrelevant attributes.

### 3. Data Transformation

- Standardization of column names.
- Extraction of household composition from existing attributes.
- Transformation of financial and housing data into a consistent structure.
- Preparation of datasets for subsequent analysis.

### 4. Database Integration

- Automatic initialization of an SQLite database.
- Replacement of outdated database records during pipeline execution.
- Loading of processed datasets through SQLAlchemy.

The database contains two main tables:

| Table | Description |
|---|---|
| `cost_of_living` | Household income, living expenses and household composition |
| `house_listings` | Property prices, property sizes and geographical information |

### 5. Pipeline Execution

The pipeline is implemented in Python and supported by a Bash script that:

- Installs the required pipeline dependencies.
- Checks whether Kaggle API credentials are available.
- Initiates pipeline execution.
- Stops execution when a command fails.

---

## Affordability Analysis

The processed datasets are used to investigate geographical differences in living expenses, household income and housing prices.

Three financial indicators are considered.

### Essential Cost of Living to Income Ratio (ECLIR)

Measures the proportion of household income required to cover essential living expenses.

$$
ECLIR = \frac{\text{Median Essential Living Expenses}}{\text{Median Household Income}} \times 100
$$

### Housing Cost Burden (HCB)

Measures the proportion of household income spent on housing-related expenses.

$$
HCB = \frac{\text{Median Housing Expenses}}{\text{Median Household Income}} \times 100
$$

A housing cost burden above 30% is commonly used as an indicator of housing affordability challenges.

### Price-to-Income Ratio (PIR)

Compares median property prices with annual household income.

$$
PIR = \frac{\text{Median House Price}}{\text{Median Annual Household Income}}
$$

---

## Results and Visualization

### Essential Cost of Living to Income Ratio

![Essential Cost of Living to Income Ratio](images/eclir.png)

### Price-to-Income Ratio

![Price-to-Income Ratio](images/p1r.png)

The analysis compares affordability indicators across U.S. states and examines differences in household expenses, income and property prices.

Further analysis and project findings are available in the project reports.

- [Analysis Report](reports/analysis-report.pdf)
- [Data Report](reports/data-report.pdf)
- [Project Presentation](reports/slides.pdf)

---

## Automated Testing

The project includes a testing framework implemented using Pytest.

The tests are designed to validate different stages of the pipeline, including:

| Test area | Purpose |
|---|---|
| Data quality | Check selected fields for missing values |
| Database structure | Verify that required tables exist |
| Data transformation | Validate expected column names |
| Schema validation | Verify database column types |
| Pipeline execution | Check whether the pipeline executes and produces its expected output |

The testing framework covers component, integration and end-to-end testing scenarios.

---

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── LICENSE
│
├── src/
│   ├── pipeline.py
│   └── data_analysis.py
│
├── scripts/
│   ├── pipeline.sh
│   └── tests.sh
│
├── tests/
│   └── test_pipeline.py
│
├── images/
│   ├── eclir.png
│   └── p1r.png
│
├── reports/
│   ├── analysis-report.pdf
│   ├── data-report.pdf
│   └── slides.pdf
│
└── docs/
    ├── project-plan.md
    └── presentation-video.md
```

---

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/xhensilahoxha/U.S.-Housing-Affordability--Prediction.git

cd U.S.-Housing-Affordability--Prediction
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
pip install numpy matplotlib seaborn plotly pytest
```

### 4. Configure Kaggle API credentials

Download your Kaggle API credentials and place the
`kaggle.json` file in the appropriate credentials directory.

Linux/macOS:

```text
~/.kaggle/kaggle.json
```

Windows:

```text
%USERPROFILE%\.kaggle\kaggle.json
```

### 5. Execute the pipeline

```bash
python src/pipeline.py
```

### 6. Run the analysis

```bash
python src/data_analysis.py
```

### 7. Run automated tests

```bash
python -m pytest tests/test_pipeline.py
```

**Note:** The current scripts require consistent database
and execution paths across the pipeline, analysis and
testing components before the complete workflow can be
executed from the repository root.

---

## Technologies

| Category | Technologies |
|---|---|
| Programming | Python |
| Pipeline Automation | Bash, Kaggle API |
| Data Processing | Pandas, NumPy |
| Database Management | SQLite, SQLAlchemy |
| Visualization | Matplotlib, Seaborn, Plotly |
| Automated Testing | Pytest |

---

## Data Sources

- [US Cost of Living Dataset](https://www.kaggle.com/datasets/asaniczka/us-cost-of-living-dataset-3171-counties)
- [US House Listings Dataset 2023](https://www.kaggle.com/datasets/febinphilips/us-house-listings-2023)

---

## Future Improvements

- Integrate data analysis into the automated pipeline.
- Introduce configurable pipeline parameters.
- Implement structured logging and error handling.
- Improve automated data quality checks.
- Schedule recurring pipeline execution.
- Develop predictive models for housing affordability assessment.

---

## Acknowledgements

This individual project was developed as part of the
Methods of Advanced Data Engineering (MADE) module
at FAU Erlangen–Nürnberg.

## License

This project is released under the [MIT License](LICENSE).
