### 📝 Data Check Notes
- ✅ The dataset was checked.
- ✅ No missing values were found.
- ✅ All columns have the correct data type.
- ❗ We need to check the outliers found in the continuous numeric columns.

### 📝 Employee Attrition Insights
- 📉 The number of employees who left is much lower than those who stayed.
- 👍 This can show a positive trend in the company’s employee-support policies.
- 🚀 It may also mean there was a rapid business expansion that required intensive hiring.
- ⚖️ However, it suggests an imbalance between the ratio of employees who left and those who stayed.

### 📝 Summary of Univariate Categorical Feature Distributions

#### 1. 🧳 Business Travel
- Most employees travel rarely, which is normal in many companies.
- Only a small percentage travel frequently or never travel.
- This likely reflects tasks like trainings or occasional conferences.

#### 2. 🏢 Department
- The largest department is Research & Development, followed by Sales.
- Human Resources is the smallest, which is expected.
- The department structure looks healthy and typical for a technical organization.

#### 3. 🎓 Education Field
- The education fields shown match the company's domain well.
- No field seems out of place.
- The distribution is balanced and relevant to the job types.

#### 4. ⚥ Gender
- There are more male employees than female ones, but not by a large margin.
- The difference is acceptable and could be due to job types or roles.
- Gender distribution looks reasonable.

#### 5. 🧑‍💼 Job Role
- The distribution appears normal, though it's hard to interpret in detail.
- To better understand the logic behind role distribution, domain knowledge or internal insight is needed.

#### 6. ⏱️ Overtime
- Around 75% of employees do not work overtime, which is a healthy sign.
- If too many employees worked overtime, it could indicate:
  - Understaffing
  - Or possible workforce exploitation
- The current distribution is positive.

#### 7. 💍 Marital Status
- The distribution is relatively balanced:
  - Married: 46%
  - Single: 32%
  - Divorced: 22%
- This is normal and doesn't raise concerns.

✅ These observations help understand the general structure of the workforce, and form a solid basis for comparing each category with Attrition in the next stage of analysis.

### 📝 Categorical Features vs Attrition – Key Insights

#### 1. 🧳 Business Travel
- Higher attrition among employees who travel frequently.
- Travel can increase stress due to:
  - Disrupted schedules
  - Long working hours
  - Being away from familiar environments
- May lead to burnout and instability.

#### 2. 🏢 Department
- Attrition rates are similar across most departments.
- Slightly higher in Sales and HR, which is understandable.
- However, attrition in R&D should be closely monitored:
  - It’s the core department of the company.
  - Losing experienced staff here may result in loss of critical knowledge.
  - Employee retention in R&D is essential.

#### 3. 🎓 Education Field
- Highest attrition appears in:
  - Human Resources
  - Marketing
  - Technical Degree holders
- These may need investigation to uncover:
  - Possible job mismatch
  - Limited growth opportunities
- Focus especially on technical graduates and sales roles.

#### 4. ⚥ Gender
- Attrition is nearly equal for both males and females.
- Suggests gender is not a strong factor in employee turnover in this dataset.

#### 5. 🧑‍💼 Job Role
- Sales-related roles show noticeably higher attrition.
- This is common in many industries due to:
  - Performance pressure
  - Frequent targets
  - Job dissatisfaction

#### 6. ⏱️ Overtime
- Attrition is around 35% among employees who work overtime.
- This is a significant number, indicating that overtime may be a major reason for employee turnover.
- Suggested actions:
  - Offer extra compensation or incentives
  - Review staffing levels and task distribution

#### 7. 💍 Marital Status
- Higher attrition among single employees.
- Likely reasons:
  - Lower financial responsibilities
  - Easier decision-making when switching jobs
- Single employees may be more mobile and flexible, hence more likely to leave.

✅ These insights help uncover potential areas of concern and offer guidance for HR interventions. Addressing issues in R&D, Overtime, and Sales roles can significantly reduce overall attrition.

## 📌 Correlation Analysis Results

### Step 1 – Strong Correlations Found
- **TotalWorkingYears ↔ YearsAtCompany = 0.63** → Moderate, not very strong.
- **YearsAtCompany ↔ YearsInCurrentRole = 0.76** → Close to the threshold.
- **YearsAtCompany ↔ YearsWithCurrManager = 0.77** → Also close to the threshold.
- **MonthlyIncome ↔ TotalWorkingYears = 0.77** → Strong.

⚠️ No correlations above 0.9 (no perfect redundancy), but some are close to 0.8 and need monitoring.

---

### Step 2 – Important Pairs (with notes)

| Column 1           | Column 2            | Correlation | Note                                     |
|-------------------|---------------------|-------------|------------------------------------------|
| TotalWorkingYears | MonthlyIncome       | 0.77        | More years of work → higher income       |
| YearsAtCompany    | YearsInCurrentRole  | 0.76        | Longer stay → often in the same role     |
| YearsAtCompany    | YearsWithCurrManager| 0.77        | Employees stay long with the same manager|
| Age               | TotalWorkingYears   | 0.68        | Older employees usually have more experience |

---

### Step 3 – Insights
- **For Modeling**
  - No features need to be removed now (all correlations < 0.9).
  - Keep an eye on features with correlations close to 0.8.

- **For Business Insights**
  - Income grows with years of experience.
  - Employees often stay in the same role for many years.
  - Employees usually stay with the same manager for long periods.
  - Older employees logically have more total working years.

### 📝 Numeric Features vs Attrition – Insights Summary

#### 1. 🧓 Age
- Younger employees tend to leave the company more often.
- Suggests that early-career individuals may be more willing to change jobs.

#### 2. 💵 DailyRate
- No major difference between attrition groups.
- May not be a strong factor by itself.

#### 3. 🚗 DistanceFromHome
- Employees who live farther from work tend to leave more.
- Long daily commutes might contribute to job dissatisfaction.

#### 4. 💰 HourlyRate
- Almost identical distributions for both attrition groups.
- Might be excluded in later stages due to low predictive value.

#### 5. 📆 MonthlyIncome
- Employees with higher income are less likely to leave.
- Strong potential predictor of retention.
- Some outliers observed among leavers, which is expected in real-world cases.

#### 6. 📊 MonthlyRate
- No visible difference between groups.
- Possibly redundant and could be dropped later.

#### 7. 📈 PercentSalaryHike
- Lower raises are associated with higher attrition.
- Indicates that lack of financial recognition may push employees to quit.

#### 8. 👔 TotalWorkingYears
- Employees with fewer years of experience are more likely to leave.
- May be linked to age, marital status, and job commitment.

#### 9. 🏢 YearsAtCompany
- Newer employees show higher attrition.
- Long-time employees usually stay, but outliers exist (e.g., retirement or better offers).

#### 10. 🪜 YearsSinceLastPromotion
- Interestingly, employees who left had received a promotion more recently, on average.
- This might suggest that promotion alone is not a strong retention factor.
- Possible reasons include:
  - Promotions without meaningful salary increases or recognition.
  - Increased workload or stress post-promotion.
  - Other underlying dissatisfaction despite the promotion.
- Further analysis combining this feature with job satisfaction or overtime may clarify its role.

#### 11. 🤝 YearsWithCurrManager
- Employees who stay longer with the same manager are less likely to leave.
- Suggests that good leadership is key to retention.
- Consider launching internal surveys to identify problematic managers.

---

#### 🟩 Key Takeaway:
Several numeric features show clear separation between those who left and those who stayed. These variables may play a significant role in predicting attrition and guiding employee retention strategies.

### 📑 Summary Report: Numeric Features vs Attrition

- We calculated the correlation between **numeric continuous features** and **Attrition_Flag**.
- The correlation values are all **weak** (mostly between -0.17 and +0.08).
- This means that numeric features **alone are not strong predictors** of employee attrition.

#### 🔎 Key Observations
- **Negative correlations** (e.g., Age, MonthlyIncome, TotalWorkingYears, YearsAtCompany):
  - Older, more experienced, and higher-paid employees are **slightly less likely** to leave.

- **Positive correlation** (DistanceFromHome):
  - Employees living farther from work are **slightly more likely** to leave.

- **Near zero correlations** (e.g., HourlyRate, MonthlyRate, PercentSalaryHike):
  - These features show **almost no relationship** with attrition.

#### 💡 Conclusion
- Numeric features provide **some signals**, but they are **not sufficient** to explain attrition.
- To get better insights, we should also analyze **categorical features** such as JobRole, Department, OverTime, MaritalStatus, and JobSatisfaction.
- A combination of numeric + categorical features is required for **reliable prediction models**.