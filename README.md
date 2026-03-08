# Walmart Sales Analysis and Time Series Forecasting

## 📌 Project Overview
This project analyzes Walmart's weekly sales dataset to uncover **trends, seasonality, and insights** across stores and departments. The goal is to provide actionable insights for **stock planning, revenue optimization, and strategic decision-making**.  
The analysis also includes **time series visualization** and **simple forecasting** using moving averages and exponential smoothing.

---

## 🗂 Dataset
**Source:** [Walmart Recruiting – Store Sales Forecasting (Kaggle)](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting/overview/evaluation)  

**Files Used:**
- `train.csv` – weekly sales data with Store, Department, Date, IsHoliday, Weekly Sales  
- `features.csv` – includes Temperature, Fuel Price, CPI, Unemployment, Markdown 1-5, IsHoliday  
- `stores.csv` – store details: store number, type, and size  

**Key Columns:**
- `Store`, `Dept`, `Date`, `Weekly_Sales`, `IsHoliday`  

---

## 🛠 Tools & Libraries
- **Python:** Pandas, NumPy  
- **Visualization:** Matplotlib, Seaborn  
- **Techniques:** Time Series Analysis, Data Cleaning, Feature Engineering, Moving Averages, Forecasting  

---

## 🔍 Analysis Steps

1. **Data Cleaning and Preparation**
   - Convert `Date` to datetime format  
   - Handle missing values in Markdown and other columns  

2. **Monthly Sales Aggregation**
   - Aggregated weekly sales by month  
   - Calculated **moving averages** to observe trends  

3. **Trend & Seasonality**
   - Plotted monthly sales trend  
   - Visualized seasonal patterns by month  
   - Observed impact of holidays (`IsHoliday`) on sales  

4. **Top Departments Analysis**
   - Identified top 10 departments by total sales  
   - Visualized with bar charts  

5. **Top Stores Analysis**
   - Identified top 10 stores by total sales  
   - Horizontal bar charts for readability  

6. **Forecasting (Bonus)**
   - Applied **3-month rolling mean**  
   - Applied **exponential smoothing** for simple sales prediction  

---

## 📊 Key Visualizations

1. **Monthly Sales Trend** – shows overall trend of sales over months  
2. **Moving Average** – smooths fluctuations to highlight long-term trends  
3. **Seasonality by Month** – shows peak months for sales  
4. **Top Departments by Sales** – bar chart of top 10 performing departments  
5. **Top Stores by Sales** – horizontal bar chart for readability  
6. **Forecasting** – simple projection of sales using rolling mean & exponential smoothing  

---

## 💡 Insights

- **Seasonal Trends:** Peak sales occur during holiday months (Nov-Dec).  
- **Top Departments:** Certain departments consistently generate higher revenue.  
- **Top Stores:** Larger and type A stores generally show higher weekly sales.  
- **Impact of Holidays:** Weeks containing holidays show significant sales spikes.  
- **Forecasting:** Rolling mean and exponential smoothing provide reasonable short-term predictions.  

---

## 📈 Future Improvements

- Apply advanced forecasting models like **ARIMA**, **Prophet**, or **XGBoost**  
- Include **holiday effects and promotional markdowns** in predictive models  
- Build **interactive dashboards** using Power BI or Plotly  

---

## 🔧 How to Run

1. Clone the repository:
```bash
git clone <repository-url>
