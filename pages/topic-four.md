# **Feature Engineering Fundamentals**

### **4.1 Feature Creation**

### **Definition**

Feature Creation is the process of **generating new variables (features)** from existing data to improve the **predictive power, interpretability, and analytical value** of a dataset.

In EDA, feature creation helps uncover **hidden patterns and relationships** that are not directly visible in raw data.

---
hideInToc: true
---

### **Key Concepts / Components**

#### **1. Derived Features**

Derived features are created by applying **mathematical or logical transformations** to existing variables.

**Examples:**

* Total Price = Quantity × Unit Price
* Age from Date of Birth
* Profit = Revenue − Cost

**Purpose:**

* Simplify relationships
* Capture meaningful insights

---
hideInToc: true
transition: fade
---

#### **2. Domain-Based Feature Engineering**

Features created using **domain knowledge** about the dataset.

**Examples:**

* In finance → Debt-to-Income ratio
* In e-commerce → Customer Lifetime Value
* In education → Performance categories (Pass/Fail)

**Importance:**

* Adds real-world relevance
* Improves model interpretability

---
hideInToc: true
transition: fade
---

#### **3. Interaction Features**

Interaction features capture the **combined effect of two or more variables**.

**Examples:**

* Study Hours × Sleep Hours
* Price × Discount
* Age × Experience

**Purpose:**

* Capture non-linear relationships
* Improve model performance

---
hideInToc: true
transition: fade
---

#### **4. Transformation-Based Features**

Applying transformations to modify data distribution:

* Log transformation
* Square / square root transformation
* Scaling-based transformations

**Purpose:**

* Handle skewness
* Normalize data

---
hideInToc: true
transition: fade
---

### **Why It Matters (in EDA context)**

* Enhances **data representation**
* Improves **model performance**
* Reveals **hidden relationships**
* Reduces reliance on raw features

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

### **Common Methods / Techniques**

Using **Pandas**:

```python 
import pandas as pd

data = pd.DataFrame({
    "Quantity": [2, 5, 3],
    "Unit_Price": [100, 200, 150],
    "Revenue": [500, 1200, 700],
    "Cost": [300, 800, 400]
})

# Derived Feature
data["Total_Price"] = data["Quantity"] * data["Unit_Price"]
# Profit Feature
data["Profit"] = data["Revenue"] - data["Cost"]
# Interaction Feature
data["Value_Interaction"] = data["Quantity"] * data["Revenue"]

print(data)
```

:: right ::

### **Sample Output**

```text
   Quantity  Unit_Price  Revenue  Cost  Total_Price  Profit  Value_Interaction
0         2         100      500   300          200     200               1000
1         5         200     1200   800         1000     400               6000
2         3         150      700   400          450     300               2100
```


---
hideInToc: true
---

### **Examples & Interpretation**

* **Total_Price** → Combines quantity and price for better insight
* **Profit** → More meaningful than revenue alone
* **Interaction Feature** → Captures combined effect

**Insight:**
New features provide **richer information than original variables alone**.


---
hideInToc: true
---

### **Best Practices / Considerations**

* Focus on **relevance, not quantity** of features

* Avoid creating:

  * Redundant features
  * Highly correlated duplicates

* Use **domain knowledge wherever possible**

* Validate feature usefulness using:

  * Correlation
  * Statistical tests

* Keep features:

  * Interpretable
  * Scalable


---
hideInToc: true
---

### **Key Insight for EDA**

* Raw data → Limited insight
* Engineered features → Enhanced understanding

Feature creation is a **bridge between raw data and meaningful analysis**, and plays a crucial role in both:

* EDA
* Machine Learning pipelines

---
hideInToc: true
---

### **4.2 Binning (Discretization)**


### **Definition**

Binning (Discretization) is the process of **converting continuous numerical variables into discrete categories (bins or intervals)**. It simplifies data by grouping values into ranges, making patterns easier to analyze and interpret.

In EDA, binning helps transform complex numerical distributions into **structured categorical insights**.

---
hideInToc: true
---


### **Key Concepts / Components**

#### **1. Equal-Width Binning**

* Divides the data range into **intervals of equal size**

$$
\text{Bin Width} = \frac{X_{max} - X_{min}}{k}
$$

* (k) = number of bins

**Characteristics:**

* Simple and easy to implement
* Sensitive to outliers
* May create uneven data distribution across bins

---
hideInToc: true
---


#### **2. Equal-Frequency Binning (Quantile Binning)**

* Divides data such that **each bin contains approximately equal number of observations**

**Characteristics:**

* Balanced distribution across bins
* Handles skewed data better
* Bin widths may vary

---
hideInToc: true
---


#### **3. Custom Binning**

* User-defined bins based on:

  * Domain knowledge
  * Business rules

**Examples:**

* Age groups:

  * 0–18 → Child
  * 19–60 → Adult
  * 60+ → Senior

**Advantages:**

* Highly interpretable
* Domain-specific relevance

---
hideInToc: true
---


#### **4. Labeling Bins**

* Each bin can be assigned a **meaningful label**
* Converts numeric data into categorical form

---
hideInToc: true
---


### **Why It Matters (in EDA context)**

* Simplifies complex data distributions

* Helps identify:

  * Trends
  * Patterns
  * Segments

* Useful for:

  * Visualization
  * Feature engineering
  * Handling non-linear relationships

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

### **Common Methods / Techniques**

Using **Pandas**:

```python
import pandas as pd

data = pd.Series([10, 20, 30, 40, 50, 60, 70, 80])

# Equal-width binning
bins = pd.cut(data, bins=3)
print("Equal-width bins:\n", bins)

# Equal-frequency binning
qbins = pd.qcut(data, q=3)
print("\nEqual-frequency bins:\n", qbins)

# Custom binning
custom_bins = pd.cut(data, bins=[0, 30, 60, 100], labels=["Low", "Medium", "High"])
print("\nCustom bins:\n", custom_bins)
```

:: right ::

### **Sample Output**

```text
Equal-width bins:
(9.92, 33.33]     10, 20, 30
(33.33, 56.67]    40, 50
(56.67, 80.0]     60, 70, 80

Equal-frequency bins:
(9.999, 30.0]
(30.0, 60.0]
(60.0, 80.0]

Custom bins:
Low     10, 20, 30
Medium  40, 50, 60
High    70, 80
```

---
hideInToc: true
---


### **Examples & Interpretation**

* Equal-width → uniform intervals but uneven distribution
* Equal-frequency → balanced data points per bin
* Custom → meaningful segmentation

**Insight:**
Different binning methods serve different analytical purposes.

---
hideInToc: true
---


### **Best Practices / Considerations**

* Avoid:

  * Too many bins → overfitting
  * Too few bins → loss of information

* Use:

  * Equal-frequency for skewed data
  * Custom bins for business insights

* Always label bins clearly for interpretability

* Validate bin effectiveness using:

  * Visualization
  * Distribution checks

---
hideInToc: true
---


### **Key Insight for EDA**

* Continuous data → Detailed but complex
* Binned data → Simplified and interpretable

Binning is a powerful technique to **convert raw numerical data into meaningful segments**, making it easier to analyze trends and patterns.


---
hideInToc: true
---

### **4.3 Encoding Categorical Variables**

### **Definition**

Encoding Categorical Variables is the process of **converting categorical (non-numeric) data into numerical format** so that it can be used in statistical analysis and machine learning models.

Since most algorithms require **numerical input**, encoding transforms categories into a **machine-readable representation** while preserving their meaning.


---
hideInToc: true
---

### **Key Concepts / Components**

#### **1. One-Hot Encoding (Dummy Encoding)**

* Converts each category into a **separate binary column (0 or 1)**

**Example:**

| Color | Red | Blue | Green |
| ----- | --- | ---- | ----- |
| Red   | 1   | 0    | 0     |
| Blue  | 0   | 1    | 0     |

**Characteristics:**

* No ordinal relationship assumed
* Increases dimensionality
* Most commonly used method


---
hideInToc: true
---

#### **2. Label Encoding**

* Assigns a **unique integer to each category**

**Example:**

* Red → 0
* Blue → 1
* Green → 2

**Characteristics:**

* Simple and memory-efficient
* Introduces **false ordinal relationship**
* Not suitable for nominal data in most models


---
hideInToc: true
---

#### **3. Ordinal Encoding**

* Used when categories have a **natural order**

**Example:**

* Low → 1
* Medium → 2
* High → 3

**Characteristics:**

* Preserves ranking information
* Suitable for ordered categories


---
hideInToc: true
---

#### **4. Dummy Variable Trap**

* Occurs when one-hot encoded variables are **highly correlated (multicollinearity)**

**Example:**

* If all dummy variables are included, one can be predicted from others

**Solution:**

* Drop one dummy column:

  * `k` categories → use `k-1` columns


---
hideInToc: true
---

### **Why It Matters (in EDA context)**

* Converts categorical data into **usable numerical format**
* Enables:

  * Correlation analysis
  * Statistical modeling
* Helps uncover:

  * Category-based patterns
* Essential for:

  * Machine learning pipelines


---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

### **Common Methods / Techniques**

Using **Pandas & Scikit-learn**:

```python 
import pandas as pd
from sklearn.preprocessing import LabelEncoder

data = pd.DataFrame({
    "Color": ["Red", "Blue", "Green", "Red"]
})

# One-Hot Encoding
one_hot = pd.get_dummies(data["Color"])
print("One-Hot Encoding:\n", one_hot)

# Label Encoding
le = LabelEncoder()
data["Label_Encoded"] = le.fit_transform(data["Color"])
print("\nLabel Encoding:\n", data)
```

:: right ::

### **Sample Output**

```text
One-Hot Encoding:
   Blue  Green  Red
0     0      0    1
1     1      0    0
2     0      1    0
3     0      0    1

Label Encoding:
   Color  Label_Encoded
0   Red              2
1  Blue              0
2 Green              1
3   Red              2
```

---
hideInToc: true
---

### **Examples & Interpretation**

* One-hot encoding → no relationship between categories
* Label encoding → assigns numbers but may mislead models

**Insight:**
Choosing the wrong encoding method can introduce **bias or incorrect assumptions**.

---
hideInToc: true
---

### **Best Practices / Considerations**

* Use **One-Hot Encoding** for:

  * Nominal (unordered) categories

* Use **Ordinal Encoding** for:

  * Ordered categories

* Avoid **Label Encoding** unless:

  * Categories have meaning in order
  * Or model can handle it (e.g., tree-based models)

* Handle:

  * High cardinality → may need alternative techniques

* Always avoid:

  * Dummy variable trap (drop one column)

---
hideInToc: true
---

### **Key Insight for EDA**

* Raw categorical data → Not usable by models
* Encoded data → Structured, analyzable

Encoding is a critical step that ensures **data compatibility with analytical methods**, while preserving meaningful relationships.


---
hideInToc: true
---

### **4.4 Feature Scaling (Normalization & Standardization)**

### **Definition**

Feature Scaling is the process of **transforming numerical features to a common scale** without distorting their relative differences. It ensures that variables with different units or magnitudes contribute **equally** during analysis and modeling.

In EDA, scaling is important for understanding data behavior and preparing it for algorithms that are sensitive to **feature magnitude**.


---
hideInToc: true
---


### **Key Concepts / Components**



#### **1. Normalization (Min-Max Scaling)**

Normalization rescales data to a **fixed range**, typically ([0, 1]).

$$
X' = \frac{X - X_{min}}{X_{max} - X_{min}}
$$

**Characteristics:**

* Preserves relative relationships
* Sensitive to outliers
* Useful when data has known bounds


---
hideInToc: true
---


#### **2. Standardization (Z-Score Scaling)**

Standardization transforms data to have:

* Mean = 0
* Standard Deviation = 1

$$
Z = \frac{X - \mu}{\sigma}"
$$

**Characteristics:**

* Centers data around zero
* Less affected by scale differences
* Preferred for normally distributed data


---
hideInToc: true
---


#### **3. When Scaling is Required**

Scaling is essential for algorithms that rely on **distance or gradient calculations**:

* K-Nearest Neighbors (KNN)
* Support Vector Machines (SVM)
* Gradient Descent-based models
* Principal Component Analysis (PCA)


---
hideInToc: true
---


#### **4. Effect of Scaling**

* Prevents features with large values from **dominating the model**
* Improves:

  * Model convergence speed
  * Numerical stability


---
hideInToc: true
---


### **Why It Matters (in EDA context)**

* Ensures **fair comparison between features**
* Improves **visual interpretation**
* Prepares data for:

  * Machine learning models
  * Statistical analysis


---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---


### **Common Methods / Techniques**

Using **Scikit-learn**:

```python
import pandas as pd
from sklearn.preprocessing import MinMaxScaler, StandardScaler

data = pd.DataFrame({
    "Age": [20, 30, 40, 50],
    "Salary": [20000, 50000, 80000, 100000]
})

# Normalization
min_max_scaler = MinMaxScaler()
normalized = min_max_scaler.fit_transform(data)

# Standardization
std_scaler = StandardScaler()
standardized = std_scaler.fit_transform(data)

print("Normalized:\n", normalized)
print("\nStandardized:\n", standardized)
```

:: right ::

### **Sample Output**

```text
Normalized:
[[0.   0.  ]
 [0.33 0.38]
 [0.66 0.75]
 [1.   1.  ]]

Standardized:
[[-1.34 -1.34]
 [-0.45 -0.45]
 [ 0.45  0.45]
 [ 1.34  1.34]]
```


---
hideInToc: true
---


### **Examples & Interpretation**

* Before scaling:

  * Salary dominates due to large values

* After scaling:

  * Both Age and Salary contribute equally

**Insight:**
Scaling removes **bias caused by magnitude differences**.


---
hideInToc: true
---


### **Best Practices / Considerations**

* Use **Normalization** when:

  * Data has fixed bounds
  * Required for neural networks

* Use **Standardization** when:

  * Data follows normal distribution
  * Using distance-based models

* Always:

  * Fit scaler on training data only
  * Apply same transformation to test data

* Be cautious:

  * Scaling does not remove outliers
  * Normalize after handling missing values


---
hideInToc: true
---


### **Key Insight for EDA**

* Unscaled data → Biased analysis
* Scaled data → Balanced interpretation

Feature scaling ensures that all variables operate on a **common platform**, making analysis and modeling more reliable.

