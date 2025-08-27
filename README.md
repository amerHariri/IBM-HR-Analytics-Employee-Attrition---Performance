# 📊 Employee Attrition Analysis

A comprehensive data analysis project investigating the factors contributing to employee attrition using an HR dataset. This analysis provides both statistical insights and actionable recommendations for HR teams to improve employee retention.

---

## 📁 Project Structure

- `data/` – Raw and processed datasets.
- `notebooks/` – Jupyter notebooks with EDA and modeling.
- `report/` – Final analytical reports (Markdown, PDF, etc.).
- `README.md` – Project summary and insights (this file).

---

## 🧠 Key Objectives

- Understand the structure of the workforce.
- Explore categorical and numerical features related to attrition.
- Identify key factors contributing to employee turnover.
- Provide actionable insights for HR decision-making.

---

## ✅ Data Quality Check

- No missing values found.
- All columns have the correct data types.
- Outliers were identified in continuous numerical features and flagged for inspection.

---

## 📌 Highlights & Insights

### 📉 General Attrition Observation
- Significantly fewer employees left the company compared to those who stayed.
- This may indicate healthy HR policies or recent business expansion.

---

### 🧾 Categorical Insights

| Feature           | Key Insight |
|------------------|-------------|
| **Business Travel** | Frequent travelers have higher attrition. Travel-related stress is a possible factor. |
| **Department**       | R&D has moderate attrition; Sales and HR are slightly higher. |
| **Education Field**  | Technical and Marketing degree holders show higher attrition. |
| **Gender**           | Attrition is nearly equal across genders. |
| **Job Role**         | Sales-related roles exhibit highest turnover. |
| **Overtime**         | Employees working overtime have ~35% attrition rate. |
| **Marital Status**   | Single employees are more likely to leave. |

---

### 🔢 Numerical Insights

| Feature             | Observation |
|---------------------|-------------|
| **Age**             | Younger employees tend to leave more. |
| **Distance From Home** | Greater distance correlates with higher attrition. |
| **Monthly Income**  | Higher salaries correlate with lower attrition. |
| **Percent Salary Hike** | Lower raises linked to higher attrition. |
| **Years Since Last Promotion** | Surprisingly, recently promoted employees also show attrition. |

---

## 📈 Correlation Summary

| Feature Pair | Correlation | Interpretation |
|--------------|-------------|----------------|
| `MonthlyIncome ↔ TotalWorkingYears` | 0.77 | Strong – more experience leads to higher salary. |
| `YearsAtCompany ↔ YearsInCurrentRole` | 0.76 | Moderate – employees stay in the same role. |
| `YearsAtCompany ↔ YearsWithCurrManager` | 0.77 | Moderate – employees often stay with the same manager. |
| `Age ↔ TotalWorkingYears` | 0.68 | Expected correlation – older employees are more experienced. |

No correlation exceeds 0.9, indicating no perfect redundancy.

---

## 🧩 Modeling Considerations

- No features require immediate removal due to high multicollinearity.
- Categorical variables like **OverTime**, **Job Role**, and **Department** may provide stronger predictive power than numerical variables alone.

---

## 💡 Recommendations

1. **Monitor R&D and Sales attrition** – Losing skilled employees can lead to knowledge loss.
2. **Review overtime policies** – Consider incentives or task redistribution.
3. **Support younger and single employees** – Tailor engagement programs for these demographics.
4. **Combine salary hikes with recognition and manageable workloads** – Promotion alone isn't enough.

---

## 📚 Tools Used

- Python (Pandas, Matplotlib, Seaborn)
- Jupyter Notebook
- Markdown (for reporting)
- GitHub (for version control)

---

## 🏁 Next Steps

- Build a predictive attrition model (Logistic Regression / Decision Tree).
- Design an interactive dashboard (e.g., Power BI or Tableau).
- Track improvements after HR interventions.

---

## 📝 Author

**SyrianTales** – Data Analyst & Backend Developer  
Feel free to fork, contribute, or suggest improvements.

---

## 📄 License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

