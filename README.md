📊 Marketing Campaign Effectiveness Study
📌 Project Overview

This project analyzes marketing campaign performance to explore patterns in conversion rates and return on investment (ROI). The objective is to evaluate different campaign types and channels, test specific comparisons and identify questions for follow-up.

🎯 Objectives

Analyze campaign performance metrics

Identify trends and relationships in marketing data

Validate assumptions using hypothesis testing

Perform regression analysis

Provide actionable business recommendations

🛠 Tools & Technologies Used

Python

Pandas – Data manipulation

NumPy – Numerical operations

Matplotlib & Seaborn – Data visualization

SciPy – Hypothesis testing

Statsmodels – Regression analysis

📂 Project Workflow
1️⃣ Data Loading & Cleaning

Loaded marketing dataset

Handled missing values

Cleaned acquisition cost column

Verified data types

2️⃣ Exploratory Data Analysis (EDA)

Conversion Rate distribution

ROI distribution

Campaign Type vs ROI comparison

Channel performance analysis

Correlation heatmap

3️⃣ Statistical Validation

Conducted T-test to compare campaign performance

Evaluated statistical significance (p-value)

4️⃣ Regression Analysis

Examined the linear association between Engagement Score and Conversion Rate

Interpreted R-squared and coefficient values

📈 Key Insights

- The two-sample t-test did not find a statistically significant difference in mean ROI between Influencer and Email campaigns at the 5% level (p = 0.134).
- The engagement model did not find a statistically significant linear association with conversion rate (p = 0.746). Its coefficient was slightly negative, and R² rounds to 0.000.
- The campaign and channel charts are exploratory comparisons, not evidence that changing a campaign or channel would cause better results.

💡 Business Recommendation

Use the exploratory comparisons to select campaigns or channels for a controlled pilot. Set the ROI and conversion metrics up front, and validate any proposed budget shift before increasing spend.

📌 Conclusion

The study identifies questions for follow-up, but the saved results do not support a budget shift or a claim that higher engagement improves conversion.
