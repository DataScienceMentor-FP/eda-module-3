# **Descriptive Statistics**

### **1.1 Measures of Central Tendency**

### **Definition**

Measures of Central Tendency are statistical techniques used to determine the **central or representative value** of a dataset. They provide a single summary value that describes the **typical observation** within a distribution.

In EDA, these measures help quickly understand **where the data is centered**, forming the basis for further statistical analysis and decision-making.

---
hideInToc: true
transition: fade
---

### **Key Concepts / Components**

#### **1. Mean (Arithmetic Mean)**

The mean is the **average of all observations** in a dataset.

$$\bar{x} = \frac{\sum x_i}{n}$$


* Incorporates every data point in the dataset
* Highly sensitive to outliers and extreme values
* Best suited for symmetric (normal) distributions

---
hideInToc: true
transition: fade-out
---

#### **2. Weighted Mean**

The weighted mean assigns **different importance (weights)** to each data point.

$$\bar{x}_w = \frac{\sum (x_i w_i)}{\sum w_i}$$

* Used when some observations contribute more than others
* Common in scoring systems, finance, and analytics

---
hideInToc: true
transition: slide-up
---

#### **3. Median**

The median is the **middle value** of a sorted dataset.

* Divides the dataset into two equal halves
* Not affected by extreme values
* Ideal for skewed distributions

**Cases:**

* Odd number of values → middle element
* Even number of values → average of two middle elements

---
hideInToc: true
transition: fade-out
---

#### **4. Mode**

The mode is the **most frequently occurring value** in a dataset.

* Can have:

  * One mode (unimodal)
  * Two modes (bimodal)
  * Multiple modes (multimodal)
* Suitable for both numerical and categorical data

---
hideInToc: true
transition: fade
---

#### **5. Robustness to Outliers**

Outliers significantly impact central tendency measures:

* **Mean** → Highly affected
* **Median** → Resistant
* **Mode** → Unaffected

This property is critical in real-world datasets where noise and anomalies are common.

---
hideInToc: true
transition: slide-down
---

### **Why It Matters**

* Provides a **quick summary of numerical features**
* Helps identify **data skewness and anomalies**
* Supports **data cleaning decisions** (e.g., imputation strategies)
* Acts as a foundation for **statistical modeling and feature engineering**

---
hideInToc: true
transition: slide-up
---

### **Common Methods / Techniques**

Using **Pandas**:

```python {monaco-run}
import pandas as pd

data = pd.Series([10, 20, 20, 30, 100])

mean_value = data.mean()
median_value = data.median()
mode_value = data.mode()

weights = [1, 2, 2, 1, 1]
weighted_mean = (data * weights).sum() / sum(weights)
print("Mean = ",mean_value)
print("Median = ",median_value)
print("Mode = ",mode_value)
print("weighted mean = ",weighted_mean)
```

---
hideInToc: true
transition: slide-left
---

### **Examples**

Dataset:
`[10, 20, 20, 30, 100]`

* Mean = 36
* Median = 20
* Mode = 20

**Interpretation:**
The presence of an outlier (100) increases the mean, while median and mode remain stable, making them better indicators of central tendency in this case.

---
hideInToc: true
transition: fade
---

### **Best Practices / Considerations**

* Use **mean** for clean, normally distributed data
* Use **median** when data is skewed or contains outliers
* Use **mode** for categorical or frequency-based insights
* Always compare **mean vs median** to detect skewness
* Combine multiple measures for **reliable interpretation**


---
hideInToc: true
transition: fade
---

### **1.2 Measures of Dispersion**

### **Definition**

Measures of Dispersion quantify the **spread or variability** of data points in a dataset. While central tendency identifies the “center,” dispersion explains **how far the data deviates from that center**.

In EDA, dispersion is critical for understanding **data consistency, reliability, and variability**, which directly impacts modeling and decision-making.

---
hideInToc: true
transition: fade
---

### **Key Concepts / Components**



#### **1. Range**

The range is the **difference between the maximum and minimum values** in a dataset.

$$\text{Range} = X_{max} - X_{min}$$

* Simplest measure of spread
* Highly sensitive to outliers
* Does not reflect distribution between extremes

---
hideInToc: true
transition: fade
---

#### **2. Variance**

Variance measures the **average squared deviation from the mean**, indicating how data points are spread out.

$$\sigma^2 = \frac{\sum (x_i - \bar{x})^2}{n}$$

* Uses all data points
* Squaring penalizes larger deviations
* Units are squared (less interpretable directly)

---
hideInToc: true
transition: fade
---

#### **3. Standard Deviation**

Standard deviation is the **square root of variance**, representing dispersion in the **same units as the data**.

$$\sigma = \sqrt{\frac{\sum (x_i - \bar{x})^2}{n}}$$

* Most commonly used dispersion metric
* Indicates average deviation from mean
* Sensitive to outliers

---
hideInToc: true
transition: fade
---

#### **4. Interquartile Range (IQR)**

IQR measures the **spread of the middle 50% of data**, reducing the impact of outliers.

IQR = Q_3 - Q_1

* $(Q_1)$: 25th percentile
* $(Q_3)$: 75th percentile
* Robust to extreme values

---
hideInToc: true
transition: fade
---

### **Why It Matters**

* Identifies **data variability and consistency**
* Helps detect **outliers and anomalies**
* Supports **feature scaling decisions**
* Crucial for understanding **distribution behavior**
* Influences model performance (high variance → instability)

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
transition: fade
---

### **Common Methods / Techniques**

Using **Pandas**:

```python id="c9p3rk"
import pandas as pd

data = pd.Series([10, 20, 20, 30, 100])
# Range
data_range = data.max() - data.min()
# Variance
variance = data.var()
# Standard Deviation
std_dev = data.std()
# IQR
Q1 = data.quantile(0.25)
Q3 = data.quantile(0.75)
iqr = Q3 - Q1

print("Range:", data_range)
print("Variance:", variance)
print("Standard Deviation:", std_dev)
print("IQR:", iqr)
```

::right::

### **Sample Output**

```text
Range: 90
Variance: 1300.0
Standard Deviation: 36.06
IQR: 10.0
```

---
hideInToc: true
transition: fade
---

### **Examples & Interpretation**

Dataset:
`[10, 20, 20, 30, 100]`

* Range = 90 → Large spread due to outlier
* Standard Deviation ≈ 36 → High variability
* IQR = 10 → Middle values are tightly grouped

**Insight:**
Even though the dataset appears spread out (due to 100), the IQR reveals that most data points are concentrated within a smaller range.

---
hideInToc: true
transition: fade
---

### **Best Practices / Considerations**

* Use **Range** for quick spread estimation (not reliable alone)
* Use **Standard Deviation** for general variability analysis
* Use **IQR** when data contains **outliers or skewness**
* Always combine **central tendency + dispersion** for full understanding
* Prefer **IQR over variance** in noisy real-world datasets

<br/>

### **Key Insight**

* **Low dispersion** → Data is consistent
* **High dispersion** → Data is highly variable
* **Mismatch between SD and IQR** → Presence of outliers

---
hideInToc: true
transition: fade
---

### **1.3 Shape of Distribution**

### **Definition**

Shape of Distribution describes the **form and structure of how data values are distributed** across a dataset. It provides insight into **symmetry, tail behavior, and concentration of values**, going beyond central tendency and dispersion.

In EDA, understanding distribution shape is essential for identifying **data patterns, skewness, and the presence of extreme values**, which directly influence statistical modeling and transformation decisions.

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
transition: fade
---

### **Key Concepts / Components**

#### **1. Skewness**

Skewness measures the **asymmetry of a distribution** around its mean.

$$
\text{Skewness} = \frac{\sum (x_i - \bar{x})^3}{n \cdot \sigma^3}
$$


##### **Types of Skewness**

* **Positive Skew (Right-Skewed):**

  * Tail extends toward higher values
  * Mean > Median
  * Common in income, sales data

:: right ::

* **Negative Skew (Left-Skewed):**

  * Tail extends toward lower values
  * Mean < Median

* **Zero Skew (Symmetrical Distribution):**

  * Mean ≈ Median ≈ Mode
  * Balanced distribution

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
transition: fade
---

#### **2. Kurtosis**

Kurtosis measures the **tailedness or peakedness** of a distribution.

$$
\text{Kurtosis} = \frac{\sum (x_i - \bar{x})^4}{n \cdot \sigma^4}
$$


##### **Types of Kurtosis**

* **Leptokurtic (High Kurtosis):**

  * Sharp peak
  * Heavy tails
  * More outliers

:: right ::

* **Platykurtic (Low Kurtosis):**

  * Flat distribution
  * Light tails
  * Fewer extreme values

* **Mesokurtic:**

  * Normal distribution shape (benchmark)


---
hideInToc: true
transition: fade
---

### **Why It Matters**

* Identifies **data asymmetry and bias**
* Helps detect **extreme values and tail risks**
* Guides **data transformation techniques** (log, normalization)
* Influences **choice of statistical tests and models**
* Essential for validating assumptions (e.g., normality)



---
hideInToc: true
transition: fade
---

### **Common Methods / Techniques**

Using **Pandas**:

```python
import pandas as pd

data = pd.Series([10, 20, 20, 30, 100])

# Skewness
skewness = data.skew()

# Kurtosis
kurtosis = data.kurt()

print("Skewness:", skewness)
print("Kurtosis:", kurtosis)
```

### **Sample Output**

```
Skewness: 1.48
Kurtosis: 1.84
```

---
hideInToc: true
transition: fade
---

### **Examples & Interpretation**

Dataset:
`[10, 20, 20, 30, 100]`

* **Skewness > 0** → Positively skewed
* **Kurtosis > 0** → Heavy tails (presence of outlier)

**Insight:**
The value `100` creates a long right tail, making the distribution skewed and increasing kurtosis.

---
hideInToc: true
transition: fade
---

### **Visual Interpretation**

* Right-skew → tail on right side
* Left-skew → tail on left side
* High kurtosis → sharp peak + extreme tails
* Low kurtosis → flat and spread out

---
hideInToc: true
transition: fade
---

### **Best Practices / Considerations**

* Compare **mean vs median** to quickly infer skewness

* Use **skewness values**:

  * Between -0.5 and 0.5 → approximately symmetric
  * > 0.5 → positively skewed
  * < -0.5 → negatively skewed

* Use transformations when:

  * Data is heavily skewed (log, square root)

* Be cautious: kurtosis is sensitive to **sample size and outliers**

---
hideInToc: true
transition: fade
---

### **Key Insight**

* **Skewness → Direction of imbalance**
* **Kurtosis → Extremity of values (tails)**

Together, they define the **true shape of the data distribution**, which is critical before applying:

* Statistical models
* Machine learning algorithms


---
hideInToc: true
transition: fade
---

### **1.4 Distribution Understanding**

### **Definition**

Distribution Understanding refers to the process of analyzing **how data values are spread and structured across different ranges**. It provides a complete picture of **frequency, probability, and patterns** within the dataset.

In EDA, this step integrates **central tendency, dispersion, and shape** to give a **holistic view of the dataset**, enabling better interpretation and decision-making.

---
hideInToc: true
transition: fade
---

### **Key Concepts / Components**

#### **1. Frequency Distribution**

A frequency distribution shows **how often each value or range of values occurs** in a dataset.

* Can be:

  * **Ungrouped** → Individual values
  * **Grouped** → Values organized into intervals (bins)

**Example:**

| Value Range | Frequency |
| ----------- | --------- |
| 0–20        | 2         |
| 20–40       | 2         |
| 80–100      | 1         |

* Helps identify **data concentration**
* Forms the basis for histograms

---
hideInToc: true
transition: fade
---

#### **2. Probability Distribution (Basic Intuition)**

A probability distribution describes the **likelihood of different outcomes** in a dataset.

* Converts frequency into probability:


$$
P(x) = \frac{\text{Frequency of } x}{\text{Total Observations}}
$$


* Types (conceptual level):

  * **Discrete Distribution** → Countable values
  * **Continuous Distribution** → Infinite possible values

**Purpose in EDA:**

* Understand uncertainty
* Analyze likelihood of events
* Support statistical inference

---
hideInToc: true
transition: fade
---

#### **3. Histogram Interpretation**

A histogram is a graphical representation of **frequency distribution using bins**.

* X-axis → Value ranges (bins)
* Y-axis → Frequency

---
hideInToc: true
transition: fade
---

### **Common Patterns in Histograms**

* **Normal Distribution** → Symmetrical bell shape
* **Right-Skewed** → Tail on right
* **Left-Skewed** → Tail on left
* **Uniform Distribution** → Even spread
* **Bimodal Distribution** → Two peaks

---
hideInToc: true
transition: fade
---

### **Why It Matters**

* Reveals **data distribution patterns visually**
* Helps detect:

  * Skewness
  * Outliers
  * Data gaps
* Assists in:

  * Choosing transformations
  * Selecting appropriate models
* Validates assumptions (e.g., normality)

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
transition: fade
---

### **Common Methods / Techniques**

Using **Pandas & Matplotlib**:

```python
import pandas as pd
import matplotlib.pyplot as plt

data = pd.Series([10, 20, 20, 30, 100])

# Frequency distribution
freq = data.value_counts().sort_index()
print("Frequency Distribution:\n", freq)

# Histogram
plt.hist(data, bins=5)
plt.xlabel("Value")
plt.ylabel("Frequency")
plt.title("Histogram")
plt.show()
```

:: right ::

### **Sample Output**

**Frequency Distribution:**

```
10     1
20     2
30     1
100    1
```

**Histogram Insight:**

* Most values concentrated around 20–30
* One extreme value at 100 → visible as isolated bar

---
hideInToc: true
transition: fade
---

### **Examples & Interpretation**

Dataset:
`[10, 20, 20, 30, 100]`

* Majority of data lies in lower range
* One extreme value creates imbalance
* Distribution is **right-skewed**

---
hideInToc: true
transition: fade
---

### **Best Practices / Considerations**

* Choose appropriate **bin size**:

  * Too few bins → oversimplified
  * Too many bins → noisy

* Always combine:

  * Histogram + Summary statistics

* Normalize frequencies when comparing datasets

* Use histograms alongside:

  * Boxplots
  * Density plots

---
hideInToc: true
transition: fade
---

### **Key Insight**

* **Frequency Distribution → Raw count view**
* **Probability Distribution → Likelihood view**
* **Histogram → Visual interpretation**

Together, they provide a **complete understanding of how data behaves**, which is essential before:

* Feature engineering
* Statistical testing
* Model building
