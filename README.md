<div align="center">

# 🏥 Haberman's Survival Analysis

### *"Every Data Point Is a Patient."* 🎗️

An **Exploratory Data Analysis** project using **Python** to study **patient age 👤, survival status ❤️, outliers 📦 and feature correlations 🔗** among breast cancer surgery patients.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)



</div>

<div align="center">

    
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical_Computing-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Visualization-4C72B0)
![Project](https://img.shields.io/badge/Project-EDA-success)

</div>
---

## 📖 Project Overview
This project focuses on Exploratory Data Analysis (EDA) of the Haberman's Survival Dataset using Python.

The objective is to explore patient information and understand patterns associated with survival status through statistical analysis and data visualization.

The analysis examines patient age, year of operation, positive axillary lymph nodes and survival status.

This project demonstrates practical data analysis skills, including data inspection, descriptive statistics, data filtering, distribution analysis, outlier detection and correlation analysis.

---

## 🎯 Business Problem & Objectives

**❓ Problem:** Hospitals and researchers need a clear view of how patient factors relate to survival after breast cancer surgery, so they can see which patients may need closer follow-up.

**✅ Objectives**

📏 Summarize patient age, operation year and positive axillary nodes across the dataset
⚖️ Measure the proportion of patients who survived 5 years or longer versus those who did not
🔎 Compare the statistics of both survival groups to spot key differences
📦 Understand the age distribution, spread and outliers
🔗 Examine correlations between patient features and survival status
💡 Turn the findings into clear insights that can guide further research

---

🏥 Haberman's Survival Dataset — Exploratory Data Analysis
Turning historical healthcare data into clear, evidence-based insights with Python.

---
📌 Project Overview
This project performs Exploratory Data Analysis (EDA) on the Haberman's Survival Dataset. The notebook uses Python to inspect the data, assess data quality, identify and remove exact duplicate rows, summarize patient characteristics, and visualize distributions and relationships.
The analysis focuses on four recorded variables: patient age, operation year, number of positive axillary nodes, and survival status.
> **Project tagline:** Turning Healthcare Data into Meaningful Insights Through Python and Data Visualization.
🎯 Objectives
Understand the dataset's structure, columns, and data types.
Check for missing values and exact duplicate rows.
Remove exact duplicate records and verify the cleaned data.
Explore survival-status counts.
Compare descriptive statistics across survival groups.
Visualize patient age and survival-status distributions.
Inspect potential outliers and correlations.
📊 Dataset at a Glance
Item	Details
Source file	`haberman.csv`
Original records	306
Exact duplicate rows identified	17
Records after exact-duplicate removal	289
Number of columns	4
Missing values in the supplied file	0
Column descriptions
Column	Description
`patient_age`	Patient age in years
`operation_year`	Operation year recorded in the dataset (two-digit year)
`positive_axillary_nodes`	Number of positive axillary nodes recorded
`Survival_status`	Encoded outcome: `1` = Survived, `2` = Not Survived
Data-quality note: The dataset has no unique patient identifier. Therefore, identical rows are treated as exact duplicate records for this exercise, but identical values do not prove that two rows refer to the same person. The original CSV should be retained so the cleaning decision is reproducible.
🧰 Tools and Libraries
Python — analysis workflow.
Pandas — loading, inspecting, filtering, summarizing, and cleaning tabular data.
NumPy — numerical computing.
Matplotlib — plotting.
Seaborn — statistical visualizations.
Jupyter Notebook — interactive analysis.
📁 Repository Structure
```text
Haberman-Survival-EDA/
│
├── Dataset/
│   └── haberman.csv
│
├── Hospital_Dataset_Habermann.ipynb
├── README.md
└── requirements.txt
```
Keep `haberman.csv` in the `Dataset` folder if you update the notebook's load path to `Dataset/haberman.csv`. Alternatively, place the CSV beside the notebook and keep the notebook's existing `pd.read_csv("haberman.csv")` line unchanged.
🔬 Step-by-Step Analysis Workflow
The steps below follow the supplied notebook's workflow.
1️⃣ Import the required libraries
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```
2️⃣ Load the dataset
The supplied notebook expects the CSV to be named `haberman.csv` and located in the notebook's working directory.
```python
data = pd.read_csv("haberman.csv")
```
3️⃣ Explore the first records
```python
data.head(10)
```
Review the first rows to understand the data layout and values.
4️⃣ Check dataset dimensions
```python
print("Number of rows:", data.shape[0])
print("Number of columns:", data.shape[1])
```
The original file contains 306 rows and 4 columns.
5️⃣ Inspect data types and non-null counts
```python
data.info()
```
The four supplied columns are integer-valued, and all 306 rows have non-null values.
6️⃣ Check missing values
```python
missing_values = data.isnull().sum()
print(missing_values)
```
No missing values are present in the supplied CSV.
7️⃣ Identify exact duplicate rows
```python
print("Total duplicate records:", data.duplicated().sum())
```
This identifies rows that repeat a previous row across all columns.
8️⃣ Display duplicate rows
```python
duplicates = data[data.duplicated()]
print(duplicates)
```
Inspect the repeated rows before deciding how to handle them.
9️⃣ Remove exact duplicates
```python
data = data.drop_duplicates()
```
`drop_duplicates()` keeps the first occurrence by default and removes subsequent identical rows.
🔟 Verify the cleaning and reset the index
```python
print("Duplicates after removal:", data.duplicated().sum())
print("Dataset shape:", data.shape)

data = data.reset_index(drop=True)

print("Shape after cleaning:", data.shape)
print("Remaining duplicates:", data.duplicated().sum())
```
After removing 17 exact duplicate rows, the working dataset contains 289 rows and 4 columns.
1️⃣1️⃣ Analyze survival status
```python
data["Survival_status"].value_counts()
```
For readable chart labels, the notebook maps the encoded values to text:
```python
data["Survival_status"] = data["Survival_status"].replace({
    1: "Survived",
    2: "Not Survived"
})
```
1️⃣2️⃣ Generate descriptive statistics and compare groups
```python
data.describe()

survive = data[data["Survival_status"] == "Survived"]
not_Survived = data[data["Survival_status"] == "Not Survived"]

survive.describe()
not_Survived.describe()
```
This summarizes numerical variables overall and separately for each survival group.
1️⃣3️⃣ Visualize survival distribution with a pie chart
```python
piechart = data["Survival_status"].value_counts()

plt.figure(figsize=(10, 6))
plt.pie(
    piechart,
    labels=piechart.index,
    autopct="%.2f%%"
)
plt.title("Survived Vs Not Survived")
plt.show()
```
1️⃣4️⃣ Explore patient age with a Matplotlib histogram
```python
plt.figure(figsize=(10, 5))
plt.hist(data["patient_age"], bins=10, edgecolor="black")
plt.title("Distribution of Patient Age")
plt.xlabel("Patient Age")
plt.ylabel("Number of Patients")
plt.show()
```
1️⃣5️⃣ Explore patient age with a Seaborn histogram
```python
plt.figure(figsize=(10, 5))
sns.histplot(
    x="patient_age",
    data=data,
    bins=8,
    edgecolor="black"
)
plt.title("Distribution of Patient Age")
plt.xlabel("Patient Age")
plt.ylabel("Number of Patients")
plt.show()
```
1️⃣6️⃣ Inspect age spread with a boxplot
```python
plt.figure(figsize=(10, 7))
sns.boxplot(x="patient_age", data=data)
plt.xlabel("Age")
plt.ylabel("Count")
plt.show()
```
A boxplot helps inspect the distribution and flag potential outliers. A flagged value should be investigated, not automatically deleted.
1️⃣7️⃣ Compare survival categories with a countplot
```python
plt.figure(figsize=(8, 4))
sns.countplot(x="Survival_status", data=data)
plt.title("Survival Status Distribution")
plt.xlabel("Survival Status")
plt.ylabel("Patient Count")
plt.show()
```
1️⃣8️⃣ Encode survival status and create a correlation heatmap
The notebook converts the labels back to their original numeric codes before calculating correlations.
```python
data["Survival_status"] = data["Survival_status"].replace({
    "Survived": 1,
    "Not Survived": 2
})

cor = data.corr()

plt.figure(figsize=(10, 5))
sns.heatmap(cor, annot=True, cmap="coolwarm")
plt.title("Correlation Matrix")
plt.show()
```
Because survival status is a binary category encoded as 1 and 2, interpret its Pearson correlations cautiously. Correlation does not establish causation.
📈 Findings from the Deduplicated Dataset
The following figures are calculated from the supplied CSV after removing exact duplicate rows.
Survival-status distribution
Survival status	Records	Share
Survived (`1`)	210	72.66%
Not Survived (`2`)	79	27.34%
Total	289	100.00%
Numerical summary
Variable	Mean	Median	Minimum	Maximum
Patient age	52.42	52	30	83
Operation year	62.91	63	58	69
Positive axillary nodes	4.22	1	0	52
Comparison by encoded survival status
Metric	Survived (`1`)	Not Survived (`2`)
Records	210	79
Average patient age	51.87	53.89
Median patient age	52	53
Average positive axillary nodes	2.99	7.51
Median positive axillary nodes	1	4
Key observation: In this deduplicated dataset, the not-survived group has a higher average number of positive axillary nodes (about 7.51) than the survived group (about 2.99). This is a descriptive association in this dataset, not evidence of causation or a clinical prediction.
Correlation observations
Using the original numeric survival encoding (`1` and `2`), the correlation between:
`positive_axillary_nodes` and `Survival_status` is approximately 0.276.
`patient_age` and `Survival_status` is approximately 0.083.
`operation_year` and `Survival_status` is approximately -0.006.
A positive correlation with the encoded survival column points toward the category coded `2`; it should not be interpreted as a direct measure of survival probability.
🧠 Skills Demonstrated
Data loading and inspection
Data-quality checks
Exact duplicate identification and removal
Descriptive statistics
Filtering and group-wise analysis
Histograms, pie charts, countplots, and boxplots
Correlation analysis and heatmaps
Communicating data findings responsibly
▶️ How to Run the Project
1. Clone the repository
```bash
git clone https://github.com/Pratikkohad1999/Haberman-Survival-EDA.git
```
2. Move into the project folder
```bash
cd Haberman-Survival-EDA
```
3. Install dependencies
```bash
python -m pip install -r requirements.txt
```
4. Open Jupyter Notebook
```bash
jupyter notebook
```
Open `Hospital_Dataset_Habermann.ipynb` and run the cells from top to bottom.
Before running: Make sure the CSV path in the notebook matches the location of `haberman.csv`. The uploaded notebook currently uses `pd.read_csv("haberman.csv")`.
⚠️ Limitations and Responsible Use
The supplied data has no unique patient identifier, so identical rows cannot be confirmed as the same patient.
Removing exact duplicates changes the record counts and descriptive statistics; this project reports results after that cleaning step.
This is exploratory analysis, not a predictive model.
The dataset is historical and should not be used for diagnosis, treatment, or individual medical decisions.
Observed associations do not imply causation.
🚀 Possible Next Steps
Investigate duplicate-row provenance if a source with patient identifiers becomes available.
Explore feature distributions and survival groups in more depth.
Use suitable statistical methods to test group differences.
If developing a predictive model, create a separate, carefully validated project and document its limitations.
👨‍💻 Author
Pratik Kohad
Aspiring Data Analyst | Python | SQL | Power BI | Tableau | Data Science
GitHub: @Pratikkohad1999
---
⭐ If you find this project useful, consider starring the repository.
Thanks for visiting! Happy Learning and Happy Analyzing! 📊
