# HDFC Bank Financial Dashboard

An interactive Power BI dashboard that analyses HDFC Bank's deposits, loan portfolio and branch performance.

**Author:** Patel Dev

## 🎥 Demo Video

[Watch the dashboard video](https://drive.google.com/drive/folders/1Zi9tu5NMK7q9juDCkbT6pHYMvl0NSIba)

## 📊 Dashboard Pages

### 1. Deposits vs Targets
- KPI cards: total deposits, deposit target, total deposit count and achievement %
- Deposits by product (donut chart)
- Deposits by month (bar chart)
- Deposits by city (map)

### 2. Loan Portfolio
- KPI cards: total loan book, active loans, EMI collection and booked loan %
- EMI collection trend (line chart)
- Outstanding balance by product (treemap)
- Outstanding balance by city (map)

### 3. Branch Performance
- KPI cards: total branches, total transactions, average loan amount and best performing zone
- Transaction amount trend (line chart)
- Amount by transaction type (donut chart)
- Region and city summary (matrix)
- Transaction amount by city (map)

## 🔎 Filters

All pages have slicers for Year, Quarter, Month, Region, Zone, Branch Name and Product Name.

## 💡 Key Insights

- The deposit achievement rate is 88.87%, so the deposit target of 20bn was not met.
- Personal Loan contributes the highest share of total deposits (20.30%).
- The booked loan achievement rate is 93.92%.
- The loan amount increases sharply as the year progresses.
- The average loan amount is Rs. 2.50M.
- The transaction trend moves downward over the years.
- EMI is the major transaction type.

## 🗂️ Data Model

Tables used in the report visuals:

| Table | Used for |
|---|---|
| `FactTransactions` | Deposits and transactions |
| `FactLoanRepayments` | EMI and outstanding balance |
| `DimBranch` | Branch, city, region and zone |
| `DimProduct` | Product name |
| `DimDate` | Year, quarter and month |

## 🛠️ Tools Used

- Power BI Desktop
- DAX

## 🚀 How to Use

1. Download `hdfc_bank_financial_dashboard.pbix`.
2. Open it in Power BI Desktop.
3. Use the side navigation buttons to switch pages (Ctrl + click in Desktop).
4. Use the slicers to filter the data.
