# **Correlation & Relationship Analysis**

### **3.1 Covariance**

### **Definition**

Covariance is a statistical measure that indicates the **direction of the relationship between two numerical variables**. It tells us whether variables **increase or decrease together**.

* If both variables move in the **same direction**, covariance is **positive**
* If they move in **opposite directions**, covariance is **negative**

However, covariance does **not indicate the strength** of the relationship—only the direction.

---
hideInToc: true
transition: fade
---

### **Key Concepts / Components**


#### **1. Mathematical Representation**

$$
\text{Cov}(X,Y) = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{n}
$$

* (x_i, y_i): Individual data points
* (\bar{x}, \bar{y}): Means of variables
* (n): Number of observations

---
hideInToc: true
transition: fade
---

#### **2. Interpretation of Covariance**

* **Cov(X, Y) > 0** → Positive relationship

  * As X increases, Y tends to increase

* **Cov(X, Y) < 0** → Negative relationship

  * As X increases, Y tends to decrease

* **Cov(X, Y) ≈ 0** → No linear relationship

---
hideInToc: true
transition: fade
---

#### **3. Scale Dependency**

* Covariance is **not standardized**
* Its value depends on the **units of variables**
* Difficult to interpret magnitude directly

👉 This limitation leads to the use of **correlation** (next topic)

---
hideInToc: true
transition: fade
---

### **Why It Matters (in EDA context)**

* Helps detect **basic relationships between variables**
* Used as a foundation for:

  * Correlation analysis
  * Feature selection
* Identifies whether variables move **together or inversely**
* Useful in:

  * Finance (asset relationships)
  * Trend analysis

---
hideInToc: true
transition: fade
---

### **Common Methods / Techniques**

Using **Pandas**:

```python
import pandas as pd

data = pd.DataFrame({
    "Hours_Studied": [1, 2, 3, 4, 5],
    "Marks": [40, 50, 60, 70, 80]
})

covariance = data["Hours_Studied"].cov(data["Marks"])
print("Covariance:", covariance)
```


### **Sample Output**

```text
Covariance: 50.0
```

---
hideInToc: true
transition: fade
---

### **Examples & Interpretation**

#### **Example 1: Positive Covariance**

* Hours Studied ↑ → Marks ↑
* Covariance = Positive

**Insight:** Strong directional relationship (but magnitude unclear)

---
hideInToc: true
transition: fade
---

#### **Example 2: Negative Covariance**

```python 
data = pd.DataFrame({
    "Screen_Time": [1, 2, 3, 4, 5],
    "Sleep_Hours": [8, 7, 6, 5, 4]
})

print(data["Screen_Time"].cov(data["Sleep_Hours"]))
```

**Output:**

```text
-2.5
```

**Insight:**
As screen time increases, sleep decreases → negative relationship

---
hideInToc: true
transition: fade
---

### **Best Practices / Considerations**

* Use covariance only to understand **direction**, not strength
* Always follow up with **correlation analysis**
* Be cautious when variables have **different units/scales**
* Normalize data when comparing multiple variable pairs

---
hideInToc: true
transition: fade
---

### **Key Insight for EDA**

* **Covariance → Direction of relationship**
* **Correlation → Direction + Strength (standardized)**

Covariance acts as a **preliminary step** in understanding relationships, but for practical interpretation, it must be extended to correlation.



---
hideInToc: true
transition: fade
---

### **3.2 Correlation Coefficients (Pearson, Spearman, Kendall)**

### **Definition**

Correlation Coefficients are standardized statistical measures that quantify the **strength and direction of the relationship between two variables**.

Unlike covariance, correlation values are **scale-independent** and always lie within a fixed range:

$$
-1 \leq r \leq 1
$$

* **+1** → Perfect positive relationship
* **-1** → Perfect negative relationship
* **0** → No relationship

---
hideInToc: true
transition: fade
---

### **Key Concepts / Components**


#### **1. Pearson Correlation (Linear Relationship)**

$$
r = \frac{\text{Cov}(X,Y)}{\sigma_X \sigma_Y}
$$

* Measures **linear relationship** between variables
* Assumes:

  * Normal distribution (ideally)
  * Linear dependency

**Characteristics:**

* Sensitive to outliers
* Most commonly used correlation measure

---
hideInToc: true
transition: fade
---

#### **2. Spearman Rank Correlation (Monotonic Relationship)**

* Based on **rank of values instead of actual values**
* Measures **monotonic relationships** (not strictly linear)

**Characteristics:**

* Works with non-linear but ordered relationships
* Less sensitive to outliers
* Suitable for skewed data

---
hideInToc: true
transition: fade
---

#### **3. Kendall’s Tau (Rank Correlation - Advanced)**

* Measures similarity in **ordering of data pairs**
* Based on concordant and discordant pairs

**Characteristics:**

* More robust for small datasets
* Computationally heavier
* Often used in statistical research

---
hideInToc: true
transition: fade
---

### **Why It Matters (in EDA context)**

* Identifies **strength of relationships between variables**
* Helps detect:

  * Strong predictors
  * Redundant features (multicollinearity)
* Guides:

  * Feature selection
  * Model building
* Essential for:

  * Regression analysis
  * Data interpretation

---
hideInToc: true
transition: fade
---

### **Common Methods / Techniques**

Using **Pandas**:

```python
import pandas as pd

data = pd.DataFrame({
    "Hours_Studied": [1, 2, 3, 4, 5],
    "Marks": [40, 50, 60, 70, 80]
})

# Pearson Correlation
pearson_corr = data["Hours_Studied"].corr(data["Marks"], method='pearson')
# Spearman Correlation
spearman_corr = data["Hours_Studied"].corr(data["Marks"], method='spearman')

print("Pearson:", pearson_corr)
print("Spearman:", spearman_corr)
```

### **Sample Output**

```
Pearson: 1.0
Spearman: 1.0
```

---
hideInToc: true
transition: fade
---

### **Examples & Interpretation**

#### **Case 1: Strong Positive Correlation**

* Values increase together
* Correlation close to +1

#### **Case 2: Strong Negative Correlation**

```python
data = pd.DataFrame({
    "Screen_Time": [1, 2, 3, 4, 5],
    "Sleep_Hours": [8, 7, 6, 5, 4]
})

print(data.corr())
```

**Output:**

```
             Screen_Time  Sleep_Hours
Screen_Time          1.0         -1.0
Sleep_Hours         -1.0          1.0
```

**Insight:** Perfect inverse relationship

---
hideInToc: true
transition: fade
---

### **Correlation Strength Guide**

| Correlation Value | Interpretation |
| ----------------- | -------------- |
| 0.0 – 0.3         | Weak           |
| 0.3 – 0.7         | Moderate       |
| 0.7 – 1.0         | Strong         |

---
hideInToc: true
transition: fade
---

### **Best Practices / Considerations**

* Use **Pearson** for linear relationships

* Use **Spearman** when:

  * Data is skewed
  * Relationship is monotonic but not linear

* Always visualize relationships (scatter plots)

* Beware:

  * Correlation ≠ Causation

* Check for outliers before interpreting results

---
hideInToc: true
transition: fade
---

### **Key Insight for EDA**

* **Covariance → Direction only**
* **Correlation → Direction + Strength + Standardization**

Correlation transforms raw relationships into **interpretable metrics**, making it a core step in identifying meaningful patterns in data.


---
hideInToc: true
transition: fade
---

### **3.3 Correlation Matrix**

### **Definition**

A Correlation Matrix is a **tabular representation of correlation coefficients between multiple variables**, where each cell shows the relationship between a pair of variables.

It provides a **comprehensive view of all pairwise relationships** in a dataset, making it a key tool for identifying patterns and dependencies.


---
hideInToc: true
transition: fade
---

### **Key Concepts / Components**

#### **1. Matrix Structure**

* Rows → Variables
* Columns → Variables
* Cell values → Correlation coefficients

**Properties:**

* Diagonal values = **1** (variable perfectly correlated with itself)
* Matrix is **symmetric**
  $$
  Corr(X, Y) = Corr(Y, X)
  $$


---
hideInToc: true
transition: fade
---

#### **2. Types of Correlation in Matrix**

* Pearson (default) → Linear relationships
* Spearman → Rank-based relationships
* Kendall → Order-based relationships


---
hideInToc: true
transition: fade
---

#### **3. Multicollinearity Detection**

Multicollinearity occurs when **independent variables are highly correlated**.

* High correlation (e.g., > 0.8 or < -0.8)
* Leads to:

  * Redundant features
  * Model instability


---
hideInToc: true
transition: fade
---

#### **4. Redundancy Identification**

* Highly correlated features often carry **similar information**
* One of them can be:

  * Removed
  * Transformed


---
hideInToc: true
transition: fade
---

### **Why It Matters**

* Provides a **holistic view of relationships**
* Helps:

  * Detect multicollinearity
  * Select important features
* Improves:

  * Model interpretability
  * Performance

---
hideInToc: true
transition: fade
---

### **Common Methods / Techniques**

Using **Pandas**:

```python 
import pandas as pd

data = pd.DataFrame({
    "Hours_Studied": [1, 2, 3, 4, 5],
    "Marks": [40, 50, 60, 70, 80],
    "Sleep_Hours": [8, 7, 6, 5, 4]
})

# Correlation Matrix
corr_matrix = data.corr()
print(corr_matrix)
```

### **Sample Output**

```text
               Hours_Studied  Marks  Sleep_Hours
Hours_Studied             1.0    1.0        -1.0
Marks                     1.0    1.0        -1.0
Sleep_Hours              -1.0   -1.0         1.0
```

---
hideInToc: true
transition: fade
---

### **Examples & Interpretation**

* **Hours_Studied & Marks → 1.0**

  * Strong positive correlation
  * More study → higher marks

* **Hours_Studied & Sleep_Hours → -1.0**

  * Strong negative correlation
  * More study → less sleep


---
hideInToc: true
transition: fade
---

### **Advanced Usage: Selecting Strong Correlations**

```python
# Filter strong correlations
strong_corr = corr_matrix[(corr_matrix > 0.7) | (corr_matrix < -0.7)]
print(strong_corr)
```

---
hideInToc: true
transition: fade
---

### **Best Practices / Considerations**

* Focus on correlations:

  * `> 0.7` → Strong positive
  * `< -0.7` → Strong negative

* Remove or handle:

  * Highly correlated independent variables

* Always combine with:

  * Domain knowledge
  * Visualization (heatmaps)

* Avoid:

  * Blind feature removal without understanding context


---
hideInToc: true
transition: fade
---

### **Key Insight for EDA**

* Correlation matrix = **relationship map of dataset**
* Helps move from:

  * Raw variables → Structured insights


---
hideInToc: true
transition: fade
---

### **Limitations**

* Only captures **linear relationships** (for Pearson)
* Cannot detect:

  * Non-linear dependencies
* Sensitive to:

  * Outliers



---
hideInToc: true
transition: fade
---

### **3.4 Heatmaps for Correlation**

### **Definition**

A Heatmap for Correlation is a **visual representation of a correlation matrix**, where values are encoded using **color gradients**. It transforms numerical correlation values into an intuitive visual format, making it easier to **identify patterns, strengths, and relationships** at a glance.


---
hideInToc: true
transition: fade
---


### **Key Concepts / Components**

#### **1. Color Encoding**

* Colors represent correlation values:

  * **Dark/Intense color** → Strong correlation
  * **Light color** → Weak correlation

Typical interpretation:

* Positive correlation → One color spectrum (e.g., blue)
* Negative correlation → Opposite spectrum (e.g., red)


---
hideInToc: true
transition: fade
---


#### **2. Value Range**

* Heatmap values range from:

$
  -1 ; \text{to} ; +1
$

* Helps quickly identify:

  * Strong positive relationships
  * Strong negative relationships
  * No relationship


---
hideInToc: true
transition: fade
---


#### **3. Annotations**

* Numeric values displayed inside cells
* Improves interpretability alongside colors

<br/>

#### **4. Masking**

* Used to hide redundant values (upper/lower triangle)
* Makes visualization cleaner and more focused


---
hideInToc: true
transition: fade
---


### **Why It Matters (in EDA context)**

* Enables **quick pattern recognition**
* Helps detect:

  * Multicollinearity
  * Strong predictors
* Improves:

  * Data interpretation speed
  * Communication of insights


---
hideInToc: true
transition: fade
---


### **Common Methods / Techniques**

Using **Seaborn**:

```python 
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np

data = pd.DataFrame({
    "Hours_Studied": [1, 2, 3, 4, 5],
    "Marks": [40, 50, 60, 70, 80],
    "Sleep_Hours": [8, 7, 6, 5, 4]
})

corr_matrix = data.corr()

# Create mask (hide upper triangle)
mask = np.triu(corr_matrix)

# Plot heatmap
sns.heatmap(corr_matrix, annot=True, mask=mask)
plt.title("Correlation Heatmap")
plt.show()
```


---
hideInToc: true
transition: fade
---


### **Examples & Interpretation**

From the dataset:

* **Hours_Studied vs Marks → Strong Positive**
* **Hours_Studied vs Sleep_Hours → Strong Negative**

**Insight:**
Heatmap allows immediate identification of **key relationships without reading numbers individually**.


---
hideInToc: true
transition: fade
---


### **Best Practices / Considerations**

* Use **masking** to remove redundancy

* Always enable **annotations (`annot=True`)** for clarity

* Choose appropriate **color maps** (e.g., diverging palettes)

* Avoid clutter:

  * Too many variables → unreadable heatmap

* Combine with:

  * Statistical thresholds (e.g., > 0.7)


---
hideInToc: true
transition: fade
---


### **Key Insight for EDA**

* Correlation matrix → Numeric insight
* Heatmap → Visual insight

Heatmaps convert complex relationships into **quick, interpretable visuals**, making them indispensable in EDA workflows.
