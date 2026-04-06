# **Cross-Tabulation & Aggregation Analysis**

### **2.1 Group-based Aggregation**

### **Definition**

Group-based Aggregation is a data analysis technique used to **group data based on one or more categorical variables and compute summary statistics for each group**.

It follows the **Split → Apply → Combine** paradigm:

* **Split** → Divide data into groups
* **Apply** → Perform computations on each group
* **Combine** → Merge results into a structured output

In EDA, this is a fundamental operation to uncover **patterns, trends, and segment-wise insights**.

---
hideInToc: true
transition: fade
---


### **Key Concepts / Components**

#### **1. Split–Apply–Combine Paradigm**

* **Split:** Data is divided into subsets based on unique values of a feature
* **Apply:** Aggregation functions are applied to each subset
* **Combine:** Results are merged into a new summarized dataset

This concept forms the backbone of grouping operations in tools like Pandas.

---
hideInToc: true
transition: fade
---


#### **2. Grouping Variables**

* Single-level grouping → Based on one column
* Multi-level grouping → Based on multiple columns

**Example:**

* Group by *Department*
* Group by *Department + Gender*

---
hideInToc: true
transition: fade
---


#### **3. Aggregation Functions**

Common statistical operations applied on grouped data:

* **Count** → Number of observations
* **Sum** → Total value
* **Mean** → Average
* **Min / Max** → Extremes
* **Median** → Central value

These functions help summarize large datasets efficiently.

---
hideInToc: true
transition: fade
---


#### **4. Multiple Aggregations**

Applying **multiple functions simultaneously** on grouped data.

* Enables deeper analysis
* Produces multi-dimensional summaries

---
hideInToc: true
transition: fade
---


### **Why It Matters**

* Identifies **segment-wise behavior**
* Helps answer questions like:

  * Which category performs best?
  * How does one group differ from another?
* Essential for:

  * Business insights
  * Feature engineering
  * Data summarization

---
hideInToc: true
transition: fade
---


### **Common Methods / Techniques**

Using **Pandas GroupBy**:

```python
import pandas as pd

data = pd.DataFrame({
    "Department": ["IT", "HR", "IT", "HR", "Finance"],
    "Salary": [50000, 40000, 60000, 45000, 70000]
})

# Group by Department
grouped = data.groupby("Department")["Salary"].mean()
print(grouped)
```


### **Sample Output**

```text
Department
Finance    70000.0
HR         42500.0
IT         55000.0
Name: Salary, dtype: float64
```

---
hideInToc: true
transition: fade
---


### **Multiple Aggregations Example**

```python
agg_result = data.groupby("Department")["Salary"].agg(["mean", "min", "max", "count"])
print(agg_result)
```

### **Sample Output**

```text
            mean    min    max  count
Department                            
Finance   70000  70000  70000      1
HR        42500  40000  45000      2
IT        55000  50000  60000      2
```

---
hideInToc: true
transition: fade
---


### **Examples & Interpretation**

* IT department has higher average salary than HR
* Finance has highest salary but only one record
* HR shows lower salary distribution

**Insight:**
Grouping reveals **hidden structure in categorical segmentation**.

---
hideInToc: true
transition: fade
---


### **Best Practices / Considerations**

* Always check **group size (count)** before interpreting results
* Use multiple aggregations for **better insight depth**
* Avoid misleading conclusions from **small sample groups**
* Combine with visualization (bar plots, boxplots) for clarity
* Ensure correct data types before grouping

---
hideInToc: true
transition: fade
---


### **Key Insight**

* Raw data → Hard to interpret
* Grouped data → Clear patterns emerge

Group-based aggregation transforms data into **decision-ready summaries**, making it one of the most powerful tools in EDA.




---
hideInToc: true
transition: fade
---

### **2.2 Cross-Tabulation (Contingency Tables)**

### **Definition**

Cross-Tabulation (or Contingency Table) is a statistical technique used to **analyze the relationship between two or more categorical variables** by displaying their **frequency distribution in a matrix format**.

It helps answer questions like:

* *How are two variables related?*
* *What is the distribution of one variable across another?*

---
hideInToc: true
transition: fade
---

### **Key Concepts / Components**

#### **1. Frequency Table (Basic Cross-Tab)**

A cross-tab shows **counts of occurrences** for combinations of categories.

* Rows → One categorical variable
* Columns → Another categorical variable
* Values → Frequency (count)

<br/>

#### **2. Two-Variable Cross-Tabulation**

Analyzes interaction between **two categorical variables**.

**Example:**

* Gender vs Department
* Product Category vs Region

---
hideInToc: true
transition: fade
---

#### **3. Multi-Dimensional Cross-Tabulation**

* Extends analysis to **more than two variables**
* Provides deeper segmentation
* Often used in advanced EDA and reporting

<br/>

#### **4. Normalized Cross-Tabulation**

Instead of raw counts, values are converted into **proportions or percentages**.

Types:

* Row-wise normalization → Percentage within each row
* Column-wise normalization → Percentage within each column
* Overall normalization → Percentage of total dataset

---
hideInToc: true
transition: fade
---

### **Why It Matters (in EDA context)**

* Reveals **relationships between categorical variables**
* Helps identify **patterns, trends, and dependencies**
* Forms the foundation for:

  * Feature engineering
  * Statistical testing (e.g., Chi-Square)
* Useful in:

  * Market analysis
  * Behavioral segmentation

---
hideInToc: true
transition: fade
---

### **Common Methods / Techniques**

Using **Pandas `crosstab()`**:

```python
import pandas as pd

data = pd.DataFrame({
    "Gender": ["Male", "Female", "Male", "Female", "Male"],
    "Department": ["IT", "HR", "IT", "Finance", "HR"]
})

# Basic cross-tab
ct = pd.crosstab(data["Gender"], data["Department"])
print(ct)
```


### **Sample Output**

```text
Department  Finance  HR  IT
Gender                     
Female            1   1   0
Male              0   1   2
```

---
hideInToc: true
transition: fade
---

### **Normalized Cross-Tab (Row-wise %)**

```python
ct_norm = pd.crosstab(data["Gender"], data["Department"], normalize='index')
print(ct_norm)
```

### **Sample Output**

```text
Department  Finance   HR    IT
Gender                        
Female        0.5    0.5   0.0
Male          0.0    0.33  0.67
```

---
hideInToc: true
transition: fade
---

### **Examples & Interpretation**

From the output:

* Males are mostly in IT (67%)
* Females are equally distributed between HR and Finance
* No females in IT (in this dataset)

**Insight:**
Cross-tabulation clearly shows **category-wise distribution differences**.

---
hideInToc: true
transition: fade
---

### **Best Practices / Considerations**

* Use **normalized tables** for better comparison

* Avoid interpreting raw counts when group sizes differ

* Combine with:

  * Heatmaps
  * Bar charts

* Ensure categorical variables are **clean and consistent**

* Use cross-tab before applying **Chi-Square tests**

---
hideInToc: true
transition: fade
---

### **Key Insight**

* **GroupBy → Summarizes numeric data**
* **Cross-Tab → Analyzes categorical relationships**

Cross-tabulation transforms categorical data into a **structured analytical view**, making relationships immediately visible.


---
hideInToc: true
transition: fade
---

### **2.3 Pivot Tables**

### **Definition**

A Pivot Table is a powerful data summarization tool used to **reorganize, aggregate, and analyze data across multiple dimensions**. It allows you to **reshape data dynamically** by specifying rows, columns, values, and aggregation functions.

Unlike simple group-based aggregation, pivot tables provide a **multi-dimensional view** of data, making them essential for advanced EDA.


---
hideInToc: true
transition: fade
---

### **Key Concepts / Components**


#### **1. Structure of a Pivot Table**

A pivot table consists of four main components:

* **Index (Rows):** Categories used to group data vertically
* **Columns:** Categories used to group data horizontally
* **Values:** Numerical data to be aggregated
* **Aggregation Function:** Operation applied (mean, sum, count, etc.)


---
hideInToc: true
transition: fade
---

#### **2. Multi-Dimensional Aggregation**

* Supports grouping across **multiple variables simultaneously**
* Enables deeper insights compared to simple groupby

**Example:**

* Salary by Department (rows) and Gender (columns)


---
hideInToc: true
transition: fade
---

#### **3. Aggregation Flexibility**

Pivot tables allow multiple aggregation functions:

* Mean
* Sum
* Count
* Min / Max

You can apply:

* Single aggregation
* Multiple aggregations on the same dataset


---
hideInToc: true
transition: fade
---

#### **4. Handling Missing Values**

* Missing combinations in pivot tables result in **NaN values**
* Can be handled using:

  * `fill_value`
  * Data imputation techniques


---
hideInToc: true
transition: fade
---

### **Why It Matters**

* Enables **multi-level data analysis**
* Helps compare:

  * Categories across multiple dimensions
* Useful for:

  * Business reporting
  * Trend analysis
  * Feature engineering
* More flexible and expressive than groupby


---
layout: two-cols
layoutClass: gap-5
hideInToc: true
transition: fade
---

### **Common Methods / Techniques**

Using **Pandas `pivot_table()`**:

```python 
import pandas as pd

data = pd.DataFrame({
    "Department": ["IT", "HR", "IT", "HR", "Finance"],
    "Gender": ["Male", "Female", "Male", "Female", "Male"],
    "Salary": [50000, 40000, 60000, 45000, 70000]
})

# Basic Pivot Table
pivot = pd.pivot_table(
    data,
    values="Salary",
    index="Department",
    columns="Gender",
    aggfunc="mean"
)

print(pivot)
```

:: right ::

### **Sample Output**

```text
Gender       Female     Male
Department                  
Finance         NaN  70000.0
HR         42500.0      NaN
IT             NaN  55000.0
```


---
hideInToc: true
transition: fade
---

### **Pivot Table with Multiple Aggregations**

```python
pivot_multi = pd.pivot_table(
    data,
    values="Salary",
    index="Department",
    columns="Gender",
    aggfunc=["mean", "count"]
)

print(pivot_multi)
```

### **Sample Output**

```text
             mean             count       
Gender      Female     Male  Female Male
Department                              
Finance        NaN  70000.0      0     1
HR         42500.0      NaN      2     0
IT             NaN  55000.0      0     2
```

---
hideInToc: true
transition: fade
---

### **Handling Missing Values**

```python
pivot_filled = pd.pivot_table(
    data,
    values="Salary",
    index="Department",
    columns="Gender",
    aggfunc="mean",
    fill_value=0
)

print(pivot_filled)
```



### **Sample Output**

```text
Gender       Female   Male
Department                
Finance           0  70000
HR            42500      0
IT                0  55000
```


---
hideInToc: true
transition: fade
---

### **Examples & Interpretation**

* IT department → only male employees in this dataset
* HR → only female employees
* Finance → highest salary but limited data

**Insight:**
Pivot tables clearly show **multi-dimensional relationships** and **data gaps**.


---
hideInToc: true
transition: fade
---

### **Pivot Table vs GroupBy**

| Feature         | GroupBy           | Pivot Table       |
| --------------- | ----------------- | ----------------- |
| Output Format   | Series/DataFrame  | Structured matrix |
| Multi-Dimension | Limited           | Strong            |
| Readability     | Moderate          | High              |
| Use Case        | Basic aggregation | Advanced analysis |


---
hideInToc: true
transition: fade
---

### **Best Practices / Considerations**

* Use pivot tables for **multi-dimensional insights**
* Always handle **missing values explicitly**
* Avoid over-complicating with too many dimensions
* Combine with visualization (heatmaps)
* Ensure correct aggregation function is used


---
hideInToc: true
transition: fade
---

### **Key Insight**

* **GroupBy → Linear aggregation**
* **Cross-Tab → Categorical relationships**
* **Pivot Table → Multi-dimensional analysis**

Pivot tables transform raw data into a **highly structured analytical format**, making them indispensable for **deep EDA and reporting**.

