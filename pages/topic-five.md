# **Statistical Testing for Feature Importance**

### **5.1 Introduction to Hypothesis Testing**


### **Definition**

Hypothesis Testing is a statistical method used to **make decisions or draw conclusions about a population based on sample data**. It involves testing an assumption (hypothesis) to determine whether there is **enough statistical evidence to support or reject it**. 

At its core, hypothesis testing compares two competing statements:

* A **default assumption (null hypothesis)**
* An **alternative claim (alternative hypothesis)**


---
hideInToc: true
---

### **Key Concepts / Components**



#### **1. Hypothesis (Basic Concept)**

A hypothesis is a **testable statement about a population parameter**. 

Example:

* “The average salary is 30,000”
* “There is no relationship between study time and marks”


---
hideInToc: true
---

#### **2. Null Hypothesis (H₀)**

* Represents the **default assumption**
* Usually states:

  * No effect
  * No difference
  * No relationship

**Example:**

$$
H_0: \mu = 30
$$

👉 Assumed to be true unless evidence suggests otherwise 


---
hideInToc: true
---

#### **3. Alternative Hypothesis (H₁ / Hₐ)**

* Opposes the null hypothesis
* Represents what we want to **prove or support**

**Example:**
$$
H_a: \mu \neq 30
$$

👉 Indicates:

* Difference exists
* Relationship exists 

---
hideInToc: true
---

#### **4. Significance Level (α)**

* Threshold used to decide whether to reject ($H_0$)
* Common values:

  * 0.05 (5%)
  * 0.01 (1%)

👉 Represents probability of making a **Type I error** (false rejection) 


---
hideInToc: true
---

#### **5. p-value**

* Probability of obtaining results **assuming the null hypothesis is true**
* Decision rule:

  * If **p-value < α → Reject ($H_0$)**
  * If **p-value ≥ α → Fail to reject ($H_0$)**

👉 Smaller p-value = stronger evidence against ($H_0$) 


---
hideInToc: true
---

#### **6. Types of Errors**

* **Type I Error (False Positive):**

  * Rejecting ($H_0$) when it is true

* **Type II Error (False Negative):**

  * Not rejecting ($H_0$) when it is false 


---
hideInToc: true
---

### **Why It Matters (in EDA context)**

* Validates whether observed patterns are **statistically significant**
* Helps identify:

  * Important features
  * Meaningful relationships
* Prevents decisions based on:

  * Random noise
  * Coincidental patterns


---
hideInToc: true
---

### **Step-by-Step Hypothesis Testing Process**

1. Define **Null (H₀) and Alternative (H₁)**
2. Choose **Significance Level (α)**
3. Select appropriate **statistical test**
4. Compute **test statistic & p-value**
5. Make decision:

   * Reject or fail to reject ($H_0$)


---
hideInToc: true
---

### **Common Methods / Techniques**

Using **Scipy (T-test example)**:

```python
import numpy as np
from scipy import stats

# Sample data
data = [40, 50, 60, 70, 80]

# Hypothesis: mean = 50
t_stat, p_value = stats.ttest_1samp(data, 50)

print("T-statistic:", t_stat)
print("P-value:", p_value)
```


### **Sample Output (Approx)**

```
T-statistic: 1.414
P-value: 0.23
```


---
hideInToc: true
---

### **Example & Interpretation**

* α = 0.05
* p-value = 0.23

👉 Since **0.23 > 0.05 → Fail to reject H₀**

**Insight:**
There is **not enough evidence** to conclude that the mean is different from 50.


---
hideInToc: true
---

### **Best Practices / Considerations**

* Always define hypotheses **clearly and logically**

* Do not interpret:

  * “Fail to reject” as “accept”

* Use appropriate test based on:

  * Data type
  * Distribution

* Avoid:

  * Blind reliance on p-values

* Combine with:

  * Domain knowledge
  * Effect size


---
hideInToc: true
---

### **Key Insight for EDA**

* Hypothesis testing separates:

  * **Real patterns** vs **random noise**

It transforms exploratory findings into **statistically validated insights**, making it a crucial step before:

* Feature selection
* Model building

---
hideInToc: true
---

### **5.2 T-Test**

### **Definition**

A T-Test is a statistical test used to **determine whether there is a significant difference between the means of one or two groups**. It is commonly used when the **sample size is small** and the population standard deviation is unknown.

In hypothesis testing, it helps answer:
👉 *“Is the observed difference real or just due to random chance?”*

---
hideInToc: true
---

### **Key Concepts / Components**


#### **1. Core Idea of T-Test**

The T-test evaluates whether the **difference between means is statistically significant** by comparing it against variability in the data.

* Null Hypothesis $((H_0))$ → No difference in means
* Alternative Hypothesis $((H_a))$ → Significant difference exists

---
hideInToc: true
---

#### **2. T-Statistic Formula (Conceptual)**

$$
t = \frac{\text{Difference in Means}}{\text{Standard Error}}
$$

* Numerator → Difference between groups
* Denominator → Variability (uncertainty)

👉 Larger (t)-value → stronger evidence against ($H_0$)

---
hideInToc: true
---

#### **3. Types of T-Tests**


##### **a. One-Sample T-Test**

* Compares **sample mean vs known value**

**Example:**

* Is average salary ≠ 30,000?


##### **b. Independent T-Test (Two-Sample)**

* Compares **means of two independent groups**

**Example:**

* Marks of students using Method A vs Method B


##### **c. Paired T-Test**

* Compares **same group at two different times**

**Example:**

* Before vs After training performance

---
hideInToc: true
---

#### **4. Assumptions of T-Test**

* Data is **approximately normally distributed**
* Observations are **independent**
* Variance is **similar across groups** (for independent test) 

---
hideInToc: true
---

#### **5. Degrees of Freedom (df)**

* Represents **number of independent observations**

$$
df = n - 1
$$

* Affects the shape of the **t-distribution**

---
hideInToc: true
---

### **Why It Matters**

* Determines if differences are **statistically meaningful**

* Helps identify:

  * Important features
  * Significant variables

* Used for:

  * Feature selection
  * A/B testing
  * Experimental analysis

---
hideInToc: true
---

### **Common Methods / Techniques**

Using **Scipy**:

```python
import numpy as np
from scipy import stats

# Example data
group_A = [40, 50, 60, 70, 80]
group_B = [30, 40, 50, 60, 70]

# Independent T-Test
t_stat, p_value = stats.ttest_ind(group_A, group_B)

print("T-statistic:", t_stat)
print("P-value:", p_value)
```


### **Sample Output (Approx)**

```
T-statistic: 1.414
P-value: 0.19
```

---
hideInToc: true
---

### **Examples & Interpretation**

* α = 0.05
* p-value = 0.19

👉 Since **p-value > α → Fail to reject H₀**

**Insight:**
No significant difference between the two groups.

---
hideInToc: true
---

### **Real-World Interpretation**

* If p-value < 0.05:

  * Difference is **statistically significant**
* If p-value ≥ 0.05:

  * Difference may be due to **random variation**

---
hideInToc: true
---

### **Best Practices / Considerations**

* Choose correct type:

  * One-sample / Independent / Paired
* Always check assumptions before applying
* Avoid:

  * Using T-test for more than 2 groups → use ANOVA
* Handle outliers carefully (they affect results)


---
hideInToc: true
---

### **Key Insight for EDA**

* T-Test = **Decision tool for mean comparison**
* Converts:

  * Observed differences → Statistical conclusions

It is one of the most widely used methods to **validate feature importance and relationships** in data.


---
hideInToc: true
---

### **5.3 Chi-Square Test**

### **Definition**

The Chi-Square Test is a statistical test used to **determine whether there is a significant association between categorical variables**. It compares the **observed frequencies** in the data with the **expected frequencies** under the assumption of independence.

👉 In simple terms:
*It checks whether two categorical variables are related or independent.*

---
hideInToc: true
---


### **Key Concepts / Components**


#### **1. Core Idea**

* Compare:

  * **Observed values (O)** → Actual data
  * **Expected values (E)** → What we expect if variables are independent

* If the difference is large → variables are likely **dependent**

---
hideInToc: true
---


#### **2. Chi-Square Statistic Formula**

$$
\chi^2 = \sum \frac{(O - E)^2}{E}
$$

* (O) → Observed frequency
* (E) → Expected frequency

👉 Higher value → stronger deviation from independence

---
hideInToc: true
---


#### **3. Types of Chi-Square Tests**

##### **a. Chi-Square Test of Independence**

* Tests whether **two categorical variables are related**

**Example:**

* Gender vs Product Purchase
* Education Level vs Job Category

<br/>

##### **b. Chi-Square Goodness-of-Fit Test**

* Tests whether observed data fits a **specific distribution**

**Example:**

* Is product preference equally distributed?

---
hideInToc: true
---


#### **4. Expected Frequency Calculation**

$$
E = \frac{(\text{Row Total} \times \text{Column Total})}{\text{Grand Total}}
$$


#### **5. Hypotheses**

* **Null Hypothesis (H₀):**

  * Variables are **independent**

* **Alternative Hypothesis (H₁):**

  * Variables are **dependent (associated)**

---
hideInToc: true
---


### **Why It Matters**

* Identifies **relationships between categorical variables**
* Helps in:

  * Feature selection
  * Detecting important categorical predictors
* Supports:

  * Business insights
  * Decision-making

---
hideInToc: true
---


### **Common Methods / Techniques**

Using **Scipy**:

```python
import pandas as pd
from scipy.stats import chi2_contingency

# Sample data
data = pd.DataFrame({
    "Gender": ["Male", "Female", "Male", "Female", "Male"],
    "Purchase": ["Yes", "No", "Yes", "Yes", "No"]
})

# Create contingency table
table = pd.crosstab(data["Gender"], data["Purchase"])

# Chi-square test
chi2, p, dof, expected = chi2_contingency(table)

print("Chi-square:", chi2)
print("P-value:", p)
```

### **Sample Output (Approx)**

```
Chi-square: 0.83
P-value: 0.36
```

---
hideInToc: true
---

### **Examples & Interpretation**

* α = 0.05
* p-value = 0.36

👉 Since **p-value > α → Fail to reject H₀**

**Insight:**
No significant relationship between Gender and Purchase behavior.

---
hideInToc: true
---

### **Best Practices / Considerations**

* Use only for **categorical variables**

* Ensure:

  * Expected frequency in each cell ≥ 5 (rule of thumb)

* Avoid:

  * Using for small datasets

* Combine with:

  * Cross-tabulation (for better understanding)

---
hideInToc: true
---


### **Key Insight for EDA**

* T-Test → Numerical vs Numerical
* Chi-Square → Categorical vs Categorical

Chi-Square Test is a powerful tool to **validate relationships between categorical features**, making it essential for feature importance analysis.

