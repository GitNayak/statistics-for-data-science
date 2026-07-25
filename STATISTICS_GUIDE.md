# 📊 YouTube Statistics Lesson: Comprehensive Study Guide

This guide provides a complete, easy-to-understand breakdown of the hypothesis testing methods and outlier detection techniques implemented in your Jupyter Notebooks. 

---

## 🔍 Quick Reference Summary Table

| Test/Method | Notebook | When to Use? | Null Hypothesis ($H_0$) | Alternative Hypothesis ($H_1$) | Verdict in Notebook |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **One-Sample Z-Test** | [`Ztest.ipynb`](file:///c:/Users/SATYAJIT%20NAYAK/Desktop/youtube-Statistics-main/Ztest.ipynb) | Comparing sample mean to population mean when **population standard deviation ($\sigma$) is known**. | Sample mean is equal to population mean ($\mu = 170$). | Sample mean is different from population mean ($\mu \neq 170$). | **Fail to Reject $H_0$** (Accept $H_0$)<br>No significant difference. |
| **One-Sample T-Test** | [`t-test.ipynb`](file:///c:/Users/SATYAJIT%20NAYAK/Desktop/youtube-Statistics-main/t-test.ipynb) | Comparing sample mean to population mean when **population standard deviation ($\sigma$) is unknown**. | Sample mean is equal to population mean ($\mu = 170$). | Sample mean is different from population mean ($\mu \neq 170$). | **Fail to Reject $H_0$** (Accept $H_0$)<br>No significant difference. |
| **Two-Sample Independent T-Test** | [`two_sample_T-test.ipynb`](file:///c:/Users/SATYAJIT%20NAYAK/Desktop/youtube-Statistics-main/two_sample_T-test.ipynb) | Comparing the means of **two independent groups** (e.g., Group A vs. Group B). | Means of the two groups are equal ($\mu_A = \mu_B$). | Means of the two groups are different ($\mu_A \neq \mu_B$). | **Reject $H_0$**<br>Significant difference between groups. |
| **Chi-Square Test of Independence** | [`ChiSquare.ipynb`](file:///c:/Users/SATYAJIT%20NAYAK/Desktop/youtube-Statistics-main/ChiSquare.ipynb) | Testing for an association between **two categorical variables** (e.g., Gender vs. Survival). | The two variables are independent (no association). | The two variables are dependent (associated). | **Reject $H_0$**<br>Significant association exists. |
| **One-Way ANOVA Test** | [`ANNOVA_test.ipynb`](file:///c:/Users/SATYAJIT%20NAYAK/Desktop/youtube-Statistics-main/ANNOVA_test.ipynb) | Comparing the means of **three or more independent groups** (e.g., Age across Passenger Classes). | Means of all groups are equal ($\mu_1 = \mu_2 = \mu_3$). | At least one group mean is different from the others. | **Reject $H_0$**<br>At least one class has a different mean age. |
| **Outlier Detection (IQR Method)** | [`outliers.ipynb`](file:///c:/Users/SATYAJIT%20NAYAK/Desktop/youtube-Statistics-main/outliers.ipynb) | Finding and removing anomalies in a continuous numerical dataset. | N/A | N/A | Identified and removed outlier **`201`**. |

---

## 📓 Detailed Breakdown of Each Notebook

### 1. One-Sample Z-Test (`Ztest.ipynb`)

#### 💡 The Concept
Use the Z-test when you want to compare your sample's average to a known population average, **and you already know the exact standard deviation of the entire population ($\sigma$)**.

#### 📝 Mathematical Formula
$$Z = \frac{\bar{x} - \mu}{\frac{\sigma}{\sqrt{n}}}$$
*   $\bar{x}$: Sample mean
*   $\mu$: Population mean
*   $\sigma$: Population standard deviation
*   $n$: Sample size

#### 🐍 Code Walkthrough with Comments
```python
import numpy as np 
from scipy.stats import norm 

# 1. Define sample data and population parameters
sample = [172, 174, 168, 169, 171, 173, 175, 170, 169, 172]
population_mean = 170
population_std = 3  # Crucial: Population standard deviation is KNOWN

# 2. Compute sample statistics
samp_mean = np.mean(sample) # Calculates the sample mean (171.3)
n = len(sample)             # Sample size (10)

# 3. Calculate Z-Score
# Measures how many standard errors the sample mean is away from the population mean
z_score = (samp_mean - population_mean) / (population_std / np.sqrt(n))
# z_score value: ~1.3703

# 4. Calculate P-value (Two-Tailed Test)
# Tells us the probability of getting a sample mean this extreme by pure chance
p_value = 2 * (1 - norm.cdf(abs(z_score)))
# p_value value: ~0.1706

# 5. Make the Decision
alpha = 0.05
if p_value < alpha:
    print("I will reject the null hypothesis")
else:
    print("i will accept the null hypothesis")
```

#### 📊 Output & Interpretation
*   **Result**: `i will accept the null hypothesis`
*   **Explanation**: The p-value ($\approx 0.171$) is greater than the significance level ($\alpha = 0.05$). This means there is a **17.1% chance** that the difference between our sample mean (171.3) and the population mean (170) is just due to random sampling noise. Therefore, we fail to reject the null hypothesis; the sample is not significantly different from the population.

---

### 2. One-Sample T-Test (`t-test.ipynb`)

#### 💡 The Concept
Exactly like the Z-test, but used when **the population standard deviation ($\sigma$) is UNKNOWN**. Instead, we estimate the variability using the sample's standard deviation ($s$) and adjust for the sample size using **degrees of freedom ($df = n - 1$)**.

#### 📝 Mathematical Formula
$$t = \frac{\bar{x} - \mu}{\frac{s}{\sqrt{n}}}$$
*   $s$: Sample standard deviation (calculated with Bessel's correction: `ddof=1`)
*   $\text{Degrees of Freedom } (df) = n - 1$

#### 🐍 Code Walkthrough with Comments
```python
import numpy as np 
from scipy import stats 

# 1. Define sample data and assumed population mean
sample = [172, 174, 168, 169, 171, 173, 175, 170, 169, 172]
mean_population = 170

# 2. Compute sample statistics
sample_mean = np.mean(sample)
# Compute sample standard deviation with ddof=1 (N-1 in the denominator for an unbiased estimate)
sample_std = np.std(sample, ddof=1) 
n = len(sample)

# 3. Calculate T-Statistic
t_stats = (sample_mean - mean_population) / (sample_std / np.sqrt(n))
# t_stats value: ~1.7782

# 4. Calculate P-value (Two-Tailed Test using t-distribution)
p_value = 2 * (1 - stats.t.cdf(abs(t_stats), df = n - 1))
# p_value value: ~0.1090

# 5. Make the Decision
alpha = 0.05
if p_value < alpha:
    print("reject the null hypothesis")
else:
    print("accept the null hypothesis")
```

#### 📊 Output & Interpretation
*   **Result**: `accept the null hypothesis`
*   **Explanation**: Because we didn't assume we knew the population standard deviation, we used the t-distribution which has fatter tails to account for uncertainty. The p-value ($\approx 0.109$) is still larger than $0.05$, so we conclude that the sample mean is statistically similar to the population mean of 170.

---

### 3. Two-Sample Independent T-Test (`two_sample_T-test.ipynb`)

#### 💡 The Concept
This test compares the means of two independent groups (e.g., scores of Group A vs. Group B) to check if they are statistically different from each other.

#### 📝 Welch's T-Test (Equal Variance = False)
In the notebook, `equal_var=False` is set. This runs **Welch's T-test**, which does not assume the two groups have the same variance. This is the safest and most robust default option in modern statistics.

#### 🐍 Code Walkthrough with Comments
```python
import numpy as np 
from scipy import stats 

# 1. Define two independent groups
group_A = [85, 88, 90, 92, 87, 85, 89, 91, 86, 88] 
group_B = [82, 84, 80, 83, 81, 79, 78, 85, 84, 83]  

# 2. Perform the two-sample independent t-test (Welch's T-test)
t_stats, p_value = stats.ttest_ind(group_A, group_B, equal_var=False)
# t_stats value: ~5.8296

# 3. Make the Decision
alpha = 0.05
if p_value < alpha:
    print("I will reject the null hypothesis ")
else:
    print("i will accept the null hypothesis" )
```

#### 📊 Output & Interpretation
*   **Result**: `I will reject the null hypothesis`
*   **Explanation**: The T-statistic is very large ($5.83$), meaning the difference between the two group means is nearly 6 times the standard error. The resulting p-value is extremely small ($< 0.0001$). Since $p < 0.05$, we reject $H_0$. There is a highly significant difference between Group A (higher mean) and Group B (lower mean).

---

### 4. Chi-Square Test of Independence (`ChiSquare.ipynb`)

#### 💡 The Concept
Used to determine if there is a statistically significant association between **two categorical (nominal) variables**. In this notebook, you tested if a passenger's **Gender (Sex)** is related to their **Survival Status** using the Titanic dataset.

#### 📝 How it works
1.  **Contingency Table**: Counts the observed frequencies.
2.  **Expected Table**: Calculates what counts we *would* expect if Gender and Survival were completely unrelated.
3.  **Chi-Square Formula**:
$$\chi^2 = \sum \frac{(O - E)^2}{E}$$
Where $O$ is Observed and $E$ is Expected.

#### 🐍 Code Walkthrough with Comments
```python
import numpy as np 
import seaborn as sns 
from scipy.stats import chi2_contingency
import pandas as pd 

# 1. Load the Titanic dataset from Seaborn
df = sns.load_dataset('titanic')

# 2. Create a contingency table (cross-tabulation of frequencies)
contingency_table = pd.crosstab(df['sex'], df['survived'])
# Table:
# Sex     | Died (0) | Survived (1)
# ---------------------------------
# Female  | 81       | 233
# Male    | 468      | 109

# 3. Run the Chi-Square Test
chi2, p_value, dof, expected = chi2_contingency(contingency_table)
# chi2 statistic: ~260.72 (Extremely high, indicating a strong deviation from expectation)
# expected table is calculated automatically based on column and row totals

# 4. Make the Decision
alpha = 0.05
if p_value < alpha:
    print("we reject the null hypothesis and there is a significant relationship between gender and survivl")
else:
    print("there is no connenction")
```

#### 📊 Output & Interpretation
*   **Result**: `we reject the null hypothesis and there is a significant relationship between gender and survivl`
*   **Explanation**: If gender had nothing to do with survival, we would expect about 120 females to survive and 221 males to survive (as shown in the `expected` array). However, the observed data shows 233 females survived and only 109 males survived. The Chi-square score of $260.7$ tells us this deviation is massive, and the $p \approx 0$ indicates it is virtually impossible to see this distribution by chance. Gender played a massive role in survival rates ("women and children first").

---

### 5. One-Way ANOVA Test (`ANNOVA_test.ipynb`)

#### 💡 The Concept
ANOVA (Analysis of Variance) compares the means of **three or more independent groups**. In this notebook, you tested whether the **mean Age of passengers differs across the three Passenger Classes (1st, 2nd, and 3rd Class)**.

#### 🐍 Code Walkthrough with Comments
```python
import seaborn as sns
import pandas as pd 
from scipy.stats import f_oneway

# 1. Load data and clean missing values
df = sns.load_dataset('titanic')
df = df[['age', 'pclass']].dropna() # Drops rows with missing ages

# 2. Segment the age variable into 3 distinct class groups
class_1 = df[df['pclass'] == 1]['age']
class_2 = df[df['pclass'] == 2]['age']
class_3 = df[df['pclass'] == 3]['age']

# 3. Perform One-Way ANOVA
f_stats, p_value = f_oneway(class_1, class_2, class_3)
# f_stats: ~57.44
# p_value: ~7.49e-24 (Extremely close to 0)

# 4. Make the Decision
alpha = 0.05
if p_value < alpha:
    print("reject the null hypothesis and there is a signafacant difference in atleat one passenger class")
else:
    print("there is no significant difference ")
```

#### 📊 Output & Interpretation
*   **Result**: `reject the null hypothesis and there is a signafacant difference in atleat one passenger class`
*   **Explanation**: The F-statistic of $57.44$ measures the variance *between* the group averages compared to the variance *within* the groups. A high F-statistic means the differences between group means are too large to be explained by random variation. Since the p-value ($7.49 \times 10^{-24}$) is essentially zero, we conclude that **at least one passenger class has a significantly different mean age** than the others (historically, 1st class passengers tended to be older/wealthier, while 3rd class was younger).

---

### 6. Outlier Detection using IQR (`outliers.ipynb`)

#### 💡 The Concept
Outliers are extreme observations that deviate significantly from the rest of the dataset. The **Interquartile Range (IQR)** method is a standard, robust, non-parametric approach to find outliers.

#### 📝 Mathematical Definition
1.  **IQR** = $Q_3 - Q_1$ (75th percentile minus 25th percentile).
2.  **Lower Fence (LF)** = $Q_1 - 1.5 \times IQR$
3.  **Upper Fence (UF)** = $Q_3 + 1.5 \times IQR$
4.  Any data point $x < LF$ or $x > UF$ is classified as an **outlier**.

#### 🐍 Code Walkthrough with Comments
```python
import numpy as np 
import seaborn as sns

# 1. Define array with an obvious outlier (201)
arr = np.array([2, 3, 4, 6, 7, 8, 9, 12, 13, 16, 17, 23, 25, 27, 34, 37, 201])

# 2. Compute Quartiles
Q1 = np.percentile(arr, 25) # 25% of data is below this value (7.0)
Q3 = np.percentile(arr, 75) # 75% of data is below this value (25.0)

# 3. Compute IQR
IQR = Q3 - Q1 # The range of the middle 50% of the data (18.0)

# 4. Determine Threshold Boundaries (Fences)
UF = Q3 + (1.5 * IQR) # Upper threshold: 25.0 + 27.0 = 52.0
LF = Q1 - (1.5 * IQR) # Lower threshold: 7.0 - 27.0 = -20.0

# 5. Filter out outliers
l = []
for i in arr:
    if i >= LF and i <= UF: # Keep only data within the fences
        l.append(i)
arr2 = np.array(l)

# Output:
# Original: [  2   3   4   6   7   8   9  12  13  16  17  23  25  27  34  37 201]
# Cleaned:  [ 2  3  4  6  7  8  9 12 13 16 17 23 25 27 34 37]

# 6. Visualize the cleaned data
sns.boxplot(x = arr2)
```

#### 📊 Output & Interpretation
*   **Result**: The value **`201`** was correctly detected as an outlier because it is greater than the upper fence ($52.0$). 
*   **Visualization**: The `sns.boxplot` shows a visual representation of the cleaned data, where the box spans from $Q_1$ to $Q_3$, the middle vertical line is the median, and the whiskers extend to the min and max values within the fences.

---

## 🚀 Key Takeaways for your Studies

1.  **Z-Test vs. T-Test**: Always use a **T-test** in real life unless you have a theoretical population standard deviation. If sample size $n$ is very large ($n > 100$), Z-test and T-test yield almost identical results.
2.  **Continuous vs. Categorical**:
    *   If comparing a continuous value (like Age, Test Scores) across groups, use **T-tests** (2 groups) or **ANOVA** (3+ groups).
    *   If comparing frequencies of categories (like Gender vs. Survival), use **Chi-Square**.
3.  **The Significance Level ($\alpha$)**: The standard is $0.05$. If $p < 0.05$, there is a less than 5% chance the observation was a fluke, so we declare the result "statistically significant".
