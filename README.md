# Exploratory-Data-Analysis-EDA---Restaurant-Dining-Tipping
An end-to-end Python data analysis project exploring restaurant transaction patterns, tipping behavior, and revenue drivers across dining party sizes and days of the week.

## 🎯 Objective
To uncover behavioral and financial patterns in restaurant transactions, specifically:
- How party size and dining time correlate with total spend and tip rates.
- The statistical relationship between total bill amounts and tip percentages.
- Identifying high-performing days for revenue optimization.

---

## 🛠️ Tech Stack & Libraries
- **Language:** Python 3.x
- **Data Manipulation:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook

---

## 📈 Key Findings & Insights
1. **Tip Consistency:** The overall average tip rate sits around **16%**, with slight increases observed during weekend dinner shifts.
2. **Bill vs. Tip Correlation:** While raw dollar tips scale linearly with the total bill amount, the **tip percentage** tends to remain flat or slightly decrease on exceptionally large bills.
3. **Party Size Dynamics:** Larger dining groups generate higher gross revenue, but average tip percentage is highest among groups of 2 to 4 guests.
4. **Peak Day:** Saturday and Sunday drive the highest total revenue volume.

---

## 📂 Project Structure
```text
├── data/
│   └── cleaned_tips_data.csv
├── notebooks/
│   └── restaurant_tips_eda.ipynb
├── visualizations/
│   └── eda_summary_charts.png
├── requirements.txt
└── README.md
