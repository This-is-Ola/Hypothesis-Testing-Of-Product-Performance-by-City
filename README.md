# Hypothesis-Testing-Of-Product-Performance-by-City
This project applies statistical hypothesis testing to investigate customer purchasing patterns across three cities.

# Using Hypothesis Testing to Unravel the Relationship Between Product Performance and City in a Retail Company

## 1. Project Overview

This project applies **statistical hypothesis testing** to investigate customer purchasing patterns across three cities: Mandalay, Naypyitaw, and Yangon.

The objective is to determine whether the differences observed in descriptive visualisations represent statistically significant patterns or simply random variation within the dataset.

Rather than relying on charts alone, the analysis applies non-parametric statistical tests and a Chi-Square Test of Independence to evaluate three business hypotheses.

## 2. Business Problem

A supermarket chain operates across three cities and wants to understand whether customer purchasing behaviour varies by location and gender.

Management initially observed apparent regional differences in product sales and wanted to determine whether these patterns justified localising product assortments.

The business also wanted to understand whether purchasing volume and total transaction spending differ between Male and Female customers.

The central question is:

**Do the observed differences in customer purchasing behaviour represent statistically significant relationships, or are they simply patterns that appear convincing in descriptive analysis?**

## 3. Business Questions

1. Is there a statistically significant difference in Quantity purchased between Female and Male customers?
2. Is there a statistically significant difference in Total amount spent between Female and Male customers?
3. Is there a statistically significant association between Product line and City?

## 4. Dataset

- **Source:** `supermarket_sales.csv`
- **Total observations:** 1,000 transactions
- **Key variables:** Product line, City, Gender, Quantity, Total, Rating.

**Sample Data**

- Mandalay: 332 transactions
- Naypyitaw: 328 transactions
- Yangon: 340 transactions

## 5. Analytical Approach

The analysis followed these stages:

1. Data Loading and Preparation
2. Descriptive Statistics
3. Exploratory Data Analysis (EDA) and Spearman Correlation
4. Statistical Test Selection
5. Hypothesis Formulation
6. Mann-Whitney U Testing (Gender vs Quantity and Total Spent)
7. Chi-Square Test of Independence (Product Line vs City)
8. Statistical Interpretation and Evaluation
9. Business Recommendations

### 5.1 Exploratory Data Analysis (EDA)

Visualisations were developed using Matplotlib and Seaborn to investigate the Normal Distribution of the data .

The analysis also visualize the distrubution of :

- Total product sales across the three cities.
- Average product prices across cities and product lines.

The EDA stage helped identify patterns worth investigating statistically. However, visual differences were not treated as evidence of statistical significance instead was questioned using statistical method.

### 5.2 Statistical Test Selection

The appropriate statistical tests were selected based on the types of variables, number of independent groups and Normality of the data.

Two statistical methods were applied:

**Mann-Whitney U Test(Non-Parametic)**

Used to compare the distributions of two independent groups when the data does not satisfy the assumptions required for a parametric comparison.

Applied to:

- Quantity purchased by Gender.
- Total amount spent by Gender.

**Chi-Square Test of Independence**

Used to investigate whether two categorical variables are statistically associated.

Applied to:

- Product line vs City.

**Significance level:** α = 0.05.

### 6. Hypothesis Formulation

For each business question, a null hypothesis (H0) and alternative hypothesis (H1) were established.

The hypotheses were formulated around whether statistically significant differences or associations existed within the dataset.

A significance level of 0.05 was applied consistently across all three tests.

## 6.1 Hypotheses and Statistical Findings

### Hypothesis 1: Quantity Purchased by Gender

**Business question:** Do Female and Male customers differ significantly in the quantity of products purchased per transaction?

- **H0 (Null Hypothesis):** There is no statistically significant difference in the distribution of Quantity purchased between Female and Male customers.
- **H1 (Alternative Hypothesis):** There is a statistically significant difference in the distribution of Quantity purchased between Female and Male customers.

**Statistical test:** Mann-Whitney U Test

**Results:**

- U Statistic: 114389.5
- P-value: 0.019524954627461472
- Male mean Quantity: 5.292585170340681
- Female mean Quantity: 5.726546906187624

**Decision:** Reject H0.

**Interpretation:**

The p-value (0.0195) is below the significance level of 0.05. Therefore, there is a statistically significant difference in the distribution of Quantity purchased between Male and Female customers.

Female customers have a higher observed mean purchase quantity (5.7265) compared with Male customers (5.2926).

This suggests that Female customers purchase more items per transaction on average.

### Hypothesis 2: Total Amount Spent by Gender

**Business question:** Do Female and Male customers differ significantly in the total amount spent per transaction?

- **H0 (Null Hypothesis):** There is no statistically significant difference in the distribution of Total amount spent between Female and Male customers.
- **H1 (Alternative Hypothesis):** There is a statistically significant difference in the distribution of Total amount spent between Female and Male customers.

**Statistical test:** Mann-Whitney U Test

**Results:**

- U Statistic: 117501.5
- P-value: 0.10063092249137545

**Decision:** Fail to reject H0.

**Interpretation:**

The p-value (0.1006) is greater than the significance level of 0.05. Therefore, there is insufficient statistical evidence to conclude that the distribution of Total amount spent differs between Female and Male customers.

Although Female customers purchase more items per transaction on average, this does not translate into a statistically significant difference in total transaction spending.

### Hypothesis 3: Product Line vs City

**Business question:** Are certain product lines significantly associated with particular cities?

- **H0 (Null Hypothesis):** There is no statistically significant association between Product line and City. Product line and City are independent.
- **H1 (Alternative Hypothesis):** There is a statistically significant association between Product line and City. Product line and City are dependent.

**Statistical test:** Chi-Square Test of Independence

**Results:**

- Chi-Square Statistic: 11.559439906625107
- P-value: 0.3156225432704824

**Decision:** Fail to reject H0.

**Interpretation:**

The p-value (0.3156) is greater than the significance level of 0.05. Therefore, there is insufficient statistical evidence to establish a significant association between Product line and City.

The apparent differences found in our EDA in total product sales across Mandalay, Naypyitaw, and Yangon do not provide sufficient statistical evidence that customer product preferences are associated with location.

## 7. Exploratory Data Analysis: What the Visualisations Show

**Chart 1: Total Products Sold per Region**

The visualisation suggested that Fashion accessories and Food and beverages stood out in Naypyitaw, while Home and lifestyle appeared to stand out in Yangon.

However, the Chi-Square Test of Independence did not identify a statistically significant association between Product line and City.

*This demonstrates why visual differences should not automatically be interpreted as statistically meaningful relationships.*

**Chart 2: Average Product Price per Region**

Average product prices were relatively evenly distributed across the three cities, with no notably high or low average price for a particular product line in a particular city.

The visualisation suggests that substantial regional pricing differences are not immediately apparent in the dataset.

## 8. Statistical Interpretation and Evaluation

The selected statistical tests were performed using SciPy.

For each test:

- The test statistic was extracted.
- The p-value was evaluated against the significance level of 0.05.
- The null hypothesis was either rejected or not rejected.
- The statistical findings were interpreted in the context of the original business questions.

The analysis distinguished between statistically significant findings and differences observed only through descriptive statistics.

### Summary of Statistical Results

| Business Hypothesis   | Statistical Test |          Statistic |              P-value | Decision          |
| --------------------- | ---------------- | -----------------: | -------------------: | ----------------- |
| Quantity by Gender    | Mann-Whitney U   |           114389.5 | 0.019524954627461472 | Reject H0         |
| Total Spent by Gender | Mann-Whitney U   |           117501.5 |  0.10063092249137545 | Fail to reject H0 |
| Product Line vs City  | Chi-Square       | 11.559439906625107 |   0.3156225432704824 | Fail to reject H0 |

## 9. Business Insights and Recommendations
<img width="1190" height="790" alt="image" src="https://github.com/user-attachments/assets/b3b4d4d8-9963-478c-ae4d-a50ce595efd9" />

### 1. Maintain a Consistent Product Assortment Across Cities

The Chi-Square test found no statistically significant association between Product line and City.

Although descriptive charts suggested regional product preferences, the statistical evidence does not currently justify localising product assortments based on city-level preferences.

Management should maintain a consistent product assortment across the three cities until stronger evidence supports a different strategy.

Other factors, such as promotions, stock availability, and seasonal demand, could also contribute to the observed sales patterns and would require further investigation.

### 2. Investigate Opportunities to Increase Transaction Value

Female customers recorded a higher observed mean purchase quantity than Male customers.

However, the Mann-Whitney U test found no statistically significant difference in the distribution of total transaction spending between the two groups.

This suggests an opportunity to investigate basket composition, product pricing, and purchasing combinations.

Potential strategies include product bundles, premium alternatives, and targeted cross-selling.

However, the analysis does not establish that Female customers purchase cheaper products. Further investigation into average item prices and basket composition would be necessary before making that conclusion.

### 3. Use Statistical Evidence to Support Business Decisions

The central finding of this project is that descriptive visualisations and statistical hypothesis testing serve different purposes.

Visualisations help identify patterns and generate business questions. Statistical tests help evaluate whether the observed differences provide sufficient evidence of underlying relationships.

Without hypothesis testing, management could have interpreted apparent regional sales differences as genuine customer preferences and made unnecessary changes to inventory strategy.

**Charts suggest patterns. Statistical tests evaluate the evidence. Business decisions should consider both.**


