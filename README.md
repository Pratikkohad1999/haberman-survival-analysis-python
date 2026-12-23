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

 
**🎯 Goal** : understand how age, year of operation and the number of positive axillary nodes relate to patient survival.

---


**🔬 Step-by-Step Analysis Workflow**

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
## 📈 6. Key Analysis Areas

### Univariate Analysis
Understanding individual variables through frequency distributions, value counts, countplots and histograms.

### Bivariate Analysis
Exploring relationships between two variables using barplots, scatterplots and boxplots.

### Multivariate Analysis
Using a numerical correlation matrix and heatmap to examine relationships among numerical variables.

### Trend Analysis
Grouping selling prices by manufacturing year to observe year-wise average selling-price patterns.

## 💡 7. Key Observations

Based on the original dataset:

- The dataset contains 306 records and 4 columns.
- No missing values were identified.
- 17 duplicate records were detected and removed, leaving 289 records.
- Survived is the most frequent survival category, with 225 records.
- Not Survived has 81 records.
- The median number of positive axillary nodes is 1.
- Patient age ranges from 30 to 83 years.
- Positive axillary nodes show a weak positive correlation with survival status, where a higher status value means not survived.


## 📈 6. Key Analysis Areas

### Univariate Analysis
Understanding individual variables through value counts, histograms, a boxplot, a pie chart and a countplot.

### Bivariate Analysis
Comparing patient age, operation year and positive axillary nodes between survivors and non-survivors using descriptive statistics.

### Multivariate Analysis
Using a numerical correlation matrix and heatmap to examine relationships among all four variables.

---

## 🎯 Key Takeaways

- 🔬 **Positive axillary nodes matter most:** of the three features, they have the strongest link with survival, although it is weak (r ≈ 0.28).
- 📉 **More nodes, poorer survival:** non-survivors averaged 7.5 positive nodes, compared with 3.0 for survivors.
- 👤 **Age alone says little:** average age was similar for survivors (51.9) and non-survivors (53.9).
- 📅 **Operation year shows almost no linear relationship** with survival (r ≈ -0.01).
- ⚖️ **The data is imbalanced:** 72.7% survived and 27.3% did not, so accuracy alone would be misleading in a future prediction model.
- 🧹 **Cleaning changed the counts:** removing 17 duplicate rows reduced the dataset from 306 to 289 records.


---
▶️ 8. How to Run This Project
Step 1: Clone the repository.
```bash
git clone https://github.com/Pratikkohad1999/Haberman-Survival-Analysis.git
```
Step 2: Open the project folder.
```bash
cd Haberman-Survival-Analysis
```
Step 3: Install the required libraries.
```bash
pip install -r requirements.txt
```
Step 4: Start Jupyter Notebook.
```bash
jupyter notebook
```
Step 5: Open the notebook:
`Hospital_Dataset_Habermann.ipynb`
Run the cells sequentially.
Important: Keep `haberman.csv` in the same folder as the notebook.

---
## 📁 9. Repository Structure

```text
Haberman-Survival-Analysis/
│
├── Hospital_Dataset_Habermann.ipynb
├── haberman.csv
├── requirements.txt
└── README.md
```



---

## 👨‍💻 Author

**Praatik Kohadd**
- 💼 GitHub: [@Pratikkohad1999](https://github.com/Pratikkohad1999)
- 🔗 LinkedIn: [@pratik-kohad-🇮🇳-ab865719a](linkedin.com/in/pratik-kohad-🇮🇳-ab865719a/)

---

