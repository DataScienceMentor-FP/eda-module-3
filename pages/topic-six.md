# **Outlier Detection & Treatment**

### **6.1 What are Outliers?**


### **Definition**

Outliers are data points that **significantly differ from the rest of the observations** in a dataset. They lie **far away from the central pattern** and may indicate **variability, anomalies, or errors**.

👉 In simple terms:
*Outliers are unusual or extreme values that do not follow the general trend of the data.*

---
hideInToc: true
---

### **Key Concepts / Components**



#### **1. Types of Outliers**



##### **a. Global (Point) Outliers**

* Individual data points far from the majority

**Example:**

* Dataset: `[10, 12, 15, 18, 100]`
* Here, **100** is an outlier

---
hideInToc: true
---

##### **b. Contextual Outliers**

* Data points that are unusual in a **specific context**

**Example:**

* Temperature of 30°C:

  * Normal in summer
  * Outlier in winter

<br/>

##### **c. Collective Outliers**

* A group of data points that behave abnormally together

**Example:**

* Sudden spike in network traffic

---
hideInToc: true
---

#### **2. Causes of Outliers**

* Data entry errors
* Measurement errors
* Natural variability
* Rare events
* System faults

<br/>

#### **3. Impact of Outliers**

Outliers can significantly affect:

* **Mean** → Highly sensitive
* **Standard deviation** → Increases
* **Model performance** → Can distort results
* **Statistical tests** → May become unreliable

---
hideInToc: true
---

### **Why It Matters (in EDA context)**

* Helps identify:

  * Data quality issues
  * Rare but important events
* Improves:

  * Data accuracy
  * Model performance
* Essential for:

  * Reliable statistical analysis

---
hideInToc: true
---

### **Simple Detection Intuition**

Outliers are typically:

* Far from:

  * Mean
  * Median
* Located in:

  * Extreme tails of distribution

---
hideInToc: true
---

### **Common Methods (Overview)**

Outliers are detected using:

* Statistical methods:

  * Z-score
  * IQR (Interquartile Range)

* Visualization:

  * Boxplots
  * Scatter plots

---
hideInToc: true
---

### **Example**

Dataset:
`[10, 12, 15, 18, 100]`

* Most values lie between 10–20
* Value **100** is far away → Outlier

---
hideInToc: true
---

### **Code Example (Basic Detection)**

```python
import pandas as pd

data = pd.Series([10, 12, 15, 18, 100])

# Simple threshold method
outliers = data[data > 50]

print("Outliers:\n", outliers)
```


### **Sample Output**

```
Outliers:
4    100
```

---
hideInToc: true
---

### **Best Practices / Considerations**

* Do not remove outliers blindly

* First identify:

  * Error or valid extreme value

* Use domain knowledge before deciding

* Consider:

  * Impact on analysis
  * Business relevance

---
hideInToc: true
---

### **Key Insight for EDA**

* Outliers are not always "bad data"
* They can be:

  * Errors → Should be corrected/removed
  * Insights → Should be investigated


---
hideInToc: true
---

### **6.2 Detecting Outliers (IQR Method)**

### **Definition**

The IQR (Interquartile Range) Method is a statistical technique used to **detect outliers based on the spread of the middle 50% of the data**. It identifies values that fall **significantly below or above the typical range**.

👉 It is one of the most **robust and widely used methods** for outlier detection.


---
hideInToc: true
---

### **Key Concepts / Components**

#### **1. Quartiles**

Quartiles divide data into **four equal parts**:

* **Q1 (25th percentile)** → Lower quartile
* **Q2 (Median / 50th percentile)**
* **Q3 (75th percentile)** → Upper quartile


---
hideInToc: true
---

#### **2. Interquartile Range (IQR)**

$$
IQR = Q3 - Q1
$$

* Represents the **spread of the middle 50%** of data
* Resistant to outliers

<br/>

#### **3. Outlier Boundaries**

$$
\text{Lower Bound} = Q1 - 1.5 \times IQR

\text{Upper Bound} = Q3 + 1.5 \times IQR
$$

* Values outside this range are considered **outliers**


---
hideInToc: true
---

### **Why It Matters (in EDA context)**

* Detects outliers **without being affected by extreme values**
* More reliable than mean-based methods
* Works well for:

  * Skewed data
  * Real-world datasets


---
hideInToc: true
---

### **Step-by-Step Process**

1. Sort the data
2. Calculate:

   * Q1 and Q3
3. Compute IQR
4. Determine bounds:

   * Lower bound
   * Upper bound
5. Identify values outside bounds


---
hideInToc: true
---

### **Example**

Dataset:
`[10, 12, 15, 18, 100]`

* Q1 = 12

* Q3 = 18

* IQR = 6

* Lower Bound = 12 − 1.5×6 = 3

* Upper Bound = 18 + 1.5×6 = 27

👉 Outlier: **100** (since > 27)


---
hideInToc: true
---

### **Common Methods / Techniques**

Using **Pandas**:

```python
import pandas as pd

data = pd.Series([10, 12, 15, 18, 100])

Q1 = data.quantile(0.25)
Q3 = data.quantile(0.75)
IQR = Q3 - Q1

lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR

outliers = data[(data < lower_bound) | (data > upper_bound)]

print("Outliers:\n", outliers)
```


### **Sample Output**

```text
Outliers:
4    100
```

---
hideInToc: true
---


### **Visualization Insight (Boxplot Logic)**

* Box → IQR (Q1 to Q3)
* Line inside box → Median
* Whiskers → Boundaries
* Points outside whiskers → Outliers

---
hideInToc: true
---


### **Best Practices / Considerations**

* Use IQR for:

  * Non-normal or skewed distributions

* Adjust multiplier if needed:

  * 1.5 → standard
  * 3.0 → extreme outliers

* Combine with:

  * Visualization (boxplots)
  * Domain knowledge

---
hideInToc: true
---


### **Limitations**

* May misclassify:

  * Valid extreme values as outliers
* Less effective for:

  * Very small datasets

---
hideInToc: true
---


### **Key Insight for EDA**

* IQR focuses on **middle data (robust region)**
* Outliers are detected based on **deviation from this stable region**


---
hideInToc: true
---

### **6.3 Detecting Outliers (Z-Score Method)**

### **Definition**

The Z-Score Method is a statistical technique used to **detect outliers by measuring how far a data point is from the mean in terms of standard deviations**.

👉 In simple terms:
*It tells how unusual a value is compared to the average.*

---
hideInToc: true
---

### **Key Concepts / Components**


#### **1. Z-Score Formula**

$$
Z = \frac{X - \mu}{\sigma}
$$

* $(X)$ → Data point
* $(\mu)$ → Mean of the dataset
* $(\sigma)$ → Standard deviation

---
hideInToc: true
---

#### **2. Interpretation of Z-Score**

| Z-Score Value | Meaning            |
| ------------- | ------------------ |
| 0             | Exactly at mean    |
| ±1            | Close to mean      |
| ±2            | Moderate deviation |
| ±3 or beyond  | Potential outlier  |

👉 Common rule:

* (|Z| > 3) → Outlier

---
hideInToc: true
---

#### **3. Standardization Concept**

* Z-score converts data into a **standard normal scale**
* Makes values **comparable across datasets**

---
hideInToc: true
---

### **Why It Matters**

* Identifies **extreme values based on statistical distance**
* Useful when:

  * Data is normally distributed
* Helps in:

  * Data cleaning
  * Anomaly detection

---
hideInToc: true
---

### **Step-by-Step Process**

1. Compute mean $((\mu))$
2. Compute standard deviation $((\sigma))$
3. Calculate Z-score for each value
4. Identify values where:

   * (|Z| > 3)

---
hideInToc: true
---

### **Example**

Dataset:
`[10, 12, 15, 18, 100]`

* Mean ≈ 31

* Standard deviation ≈ large (due to 100)

* Z-score of 100 → very high

👉 Identified as outlier

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

### **Common Methods / Techniques**

Using **Scipy**:

```python
import numpy as np
from scipy import stats

data = np.array([10, 12, 15, 18, 100])

z_scores = stats.zscore(data)

# Identify outliers
outliers = data[np.abs(z_scores) > 3]

print("Z-scores:", z_scores)
print("Outliers:", outliers)
```

:: right ::

### **Sample Output (Approx)**

```
Z-scores: [-0.62 -0.56 -0.47 -0.36  2.01]
Outliers: []
```

<br/>

### **Important Observation**

* In small datasets, extreme values may **not exceed ±3 threshold**
* Hence, Z-score may sometimes **miss obvious outliers**

---
hideInToc: true
---

### **Best Practices / Considerations**

* Use Z-score when:

  * Data is approximately **normally distributed**

* Avoid when:

  * Data is heavily skewed
  * Small dataset size

* Combine with:

  * IQR method
  * Visualization

---
hideInToc: true
---

### **Limitations**

* Sensitive to:

  * Outliers (they affect mean & std deviation)
* Assumes:

  * Normal distribution

---
hideInToc: true
---

### **Z-Score vs IQR**

| Feature      | Z-Score         | IQR Method    |
| ------------ | --------------- | ------------- |
| Based on     | Mean & Std Dev  | Quartiles     |
| Distribution | Normal required | No assumption |
| Robustness   | Less robust     | More robust   |

---
hideInToc: true
---

### **Key Insight for EDA**

* Z-score measures **statistical distance from mean**
* Best for:

  * Clean, normally distributed data


---
hideInToc: true
---

### **6.4 Handling Outliers**

### **Definition**

Handling Outliers refers to the process of **treating or managing extreme values** in a dataset to ensure they do not **distort analysis or model performance**, while still preserving meaningful information.

👉 The goal is **not always to remove outliers**, but to handle them appropriately based on context.

---

### **Key Concepts / Approaches**

#### **1. Removal (Trimming)**

* Outliers are **completely removed** from the dataset

**When to use:**

* Data entry or measurement errors
* Clearly irrelevant data

**Limitation:**

* May lead to **loss of important information**
* Can introduce bias if overused 

---
hideInToc: true
---

#### **2. Capping (Winsorization)**

* Replace extreme values with **upper/lower limits (thresholds)**

**Example:**

* Values above 99th percentile → replaced with 99th percentile

**Advantages:**

* Retains all data points
* Reduces extreme influence

👉 Also known as **Winsorization** 

---
hideInToc: true
---

#### **3. Imputation**

* Replace outliers with:

  * Mean
  * Median
  * Mode

**When to use:**

* When outliers are likely due to noise
* Median preferred for skewed data

---
hideInToc: true
---

#### **4. Transformation**

* Apply mathematical transformations:

Examples:

* Log transformation
* Square root transformation

**Purpose:**

* Reduce skewness
* Compress extreme values

---
hideInToc: true
---

#### **5. Binning (Discretization)**

* Convert continuous values into **ranges (bins)**

**Example:**

* Income → Low / Medium / High

**Use case:**

* When exact values are less important than categories

---
hideInToc: true
---

#### **6. Using Robust Methods**

* Use statistical techniques that are **less sensitive to outliers**

Examples:

* Median instead of mean
* IQR instead of standard deviation

👉 These methods reduce the impact without removing data

---
hideInToc: true
---

#### **7. Treating Based on Context**

* Not all outliers should be removed

**Examples:**

* Fraud detection → Outliers are important
* Medical anomalies → Critical insights

👉 Outliers may represent **rare but valuable information**

---
hideInToc: true
---

### **Why It Matters (in EDA context)**

* Prevents:

  * Distorted statistics
  * Misleading insights

* Improves:

  * Model accuracy
  * Data quality

* Ensures:

  * Reliable decision-making

---
hideInToc: true
---

### **Common Methods / Techniques**

```python
import pandas as pd
import numpy as np

data = pd.Series([10, 12, 15, 18, 100])

# Capping using IQR
Q1 = data.quantile(0.25)
Q3 = data.quantile(0.75)
IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

# Apply capping
data_capped = np.where(data > upper, upper,
               np.where(data < lower, lower, data))

print("Capped Data:", data_capped)
```

### **Sample Output**

```
Capped Data: [10 12 15 18 27]
```

---
hideInToc: true
---

### **Best Practices / Considerations**

* Always:

  * Investigate cause before handling

* Do not:

  * Remove blindly

* Choose method based on:

  * Data distribution
  * Business context

* Validate impact:

  * Before vs After comparison

* Document:

  * All transformations applied

---
hideInToc: true
---

### **Comparison of Methods**

| Method         | Data Loss | Robustness | Use Case             |
| -------------- | --------- | ---------- | -------------------- |
| Removal        | High      | Medium     | Errors only          |
| Capping        | None      | High       | Skewed data          |
| Imputation     | Low       | Medium     | Missing/noisy values |
| Transformation | None      | High       | Skewed distributions |

---
hideInToc: true
---

### **Key Insight for EDA**

* Outlier handling is **context-driven, not rule-based**
* The goal is to:

  * Reduce noise
  * Preserve meaningful extremes
