**Mutual-Fund-Analysis-Using-Python:**
A Python-based data analysis project that evaluates historical NIFTY 50 stock performance to build a diversified investment plan based on **high returns** and **low risk**. The project uses data analysis techniques to identify suitable investment opportunities and recommends portfolio allocation using inverse volatility weighting.

**Project Objective:** The primary objective of this project is to help investors make informed investment decisions by:
- Analyzing historical stock prices.
- Measuring return and risk of individual stocks.
- Identifying companies with high ROI and lower volatility.
- Creating a diversified investment portfolio.
- Recommending fund allocation based on risk-adjusted weighting.

**Dataset:**

**Dataset:** NIFTY 50 Closing Prices
The dataset contains historical daily closing prices of NIFTY 50 companies used for:
- Stock performance analysis
- Return calculation
- Risk analysis
- Portfolio construction

**Technologies Used:**
- Python
- Pandas
- NumPy
- Plotly
- Jupyter Notebook

**Project Workflow:**

**1. Data Collection:**
- Imported historical NIFTY 50 closing price dataset.
- Loaded the dataset using Pandas.

**2. Data Preparation:**
- Converted the Date column into datetime format.
- Checked for missing values.
- Cleaned and prepared the data for analysis.

**3. Exploratory Data Analysis (EDA):**
- Visualized stock price trends over time.
- Compared the performance of multiple companies.

**4. Risk Analysis:**
- Calculated stock volatility using Standard Deviation.
- Identified high-risk and low-risk companies.

**5. Return Analysis:**
- Calculated daily percentage returns.
- Computed average growth rates.
- Calculated overall Return on Investment (ROI).

**6. Portfolio Construction:**
- Selected companies with:
  - Higher-than-median ROI
  - Lower-than-median volatility
- Built a diversified investment portfolio.

**7. Portfolio Allocation:**
- Used **Inverse Volatility Weighting** to allocate investments.
- Assigned higher investment weights to lower-risk companies.

**Key Analysis Performed:**
- Historical Stock Price Analysis
- Daily Return Calculation
- Average Growth Rate Analysis
- Volatility (Risk) Measurement
- Return on Investment (ROI)
- High Return vs Low Risk Stock Selection
- Portfolio Weight Calculation

**Visualizations:** The project includes interactive visualizations such as:
- Historical Stock Price Trends
- Company Performance Comparison
- Volatility Analysis
- Return Analysis
- Portfolio Allocation

**Investment Strategy:** The investment strategy follows two important principles:
- Select companies offering **higher returns** than the median ROI.
- Select companies with **lower volatility** than the median risk.
The selected stocks are then allocated investment weights using **Inverse Volatility Weighting**, which assigns a larger allocation to relatively stable stocks.

**Business Value:** This project helps investors:
- Understand stock performance using historical data.
- Compare investment opportunities objectively.
- Reduce portfolio risk through diversification.
- Allocate investments using a data-driven approach.
- Make more informed financial decisions.

**Repository Structure:**

Mutual-Fund-Analysis-Using-Python/
│
├── mutual_fund_plan.ipynb          # Jupyter Notebook
├── nifty50_closing_prices.csv      # Dataset
├── README.md                       # Project Documentation


**Conclusion:** This project demonstrates how Python can be used for financial data analysis and portfolio construction by combining return analysis with risk measurement. It provides a simple yet effective framework for selecting investment opportunities and creating a diversified investment portfolio based on historical market data.
