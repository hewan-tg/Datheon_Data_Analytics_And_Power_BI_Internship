# Superstore Sales Data Analysis (Python EDA)

An exploratory data analysis (EDA) of the Superstore Sales dataset (2015–2018) examining customer purchase volume, monthly seasonality, category and segment profitability, and discount sensitivity to identify revenue drivers, profit leaks, and actionable business recommendations.

## Project Structure

```text
.
├── Exploratory Data Analysis(EDA) on Superstore Retail Sales.ipynb   # Full EDA notebook with code, charts, observations & takeaways
├── superstore_sales.csv                                             # Raw dataset (10,800 rows: 9,994 transactions + 806 metadata rows)
└── README.md                                                        # Project overview, key insights & setup instructions
```

## Business Problem & Objectives

Management wants to understand how customers purchase products and what drives sales and profit across four core areas:

- **Purchase Volume & Customer Frequency** — order frequency, repeat rate, quantity purchased, top products, and top customers.
- **Monthly Seasonality** — month-over-month sales and profit velocity across 2015–2018.
- **Category & Segment Performance** — revenue, profit, and margin across Technology, Furniture, Office Supplies, and customer segments (Consumer, Corporate, Home Office).
- **Discount Sensitivity** — how discount tiers (0%–80%) impact sales volume and net profitability.

## Data Cleaning Highlights

- Separated 806 appended non-transaction rows (indices 9994–10799) from the raw CSV into two structured reference tables:
  - `people_df` — 4 regional managers (West, East, Central, South).
  - `returns_df` — 296 unique returned Order IDs (800 matching line items).
- Retained 9,994 valid order line items (5,009 unique orders, 793 unique customers) with 0 duplicate rows.
- Verified 11 missing Postal Code values (all in Burlington, Vermont) and retained those valid rows without distortion.
- Engineered `Shipping Days`, `Year`, `Month`, `Year_Month`, and `Is_Returned`.

## Key Executive Takeaways

- **Cap discretionary discounts at 20%:** Zero-discount orders (4,798 transactions) produced $320,987.60 in profit (29.51% margin) with 0 losses. Discounts up to 20% remain net profitable (11.82% margin at 20%), whereas every discount tier >= 30% is net loss-making (-10.05% at 30% down to -180.03% at 80%).
- **Fix Furniture margin leakage:** Technology leads in both sales ($836,154) and profit ($145,455, 17.40% margin), and Office Supplies achieves a 17.04% margin ($122,491 profit on $719,047 sales). Furniture earns only $18,451 (2.49% margin) on $742,000 in sales because heavy discounting turns Tables (-$17,725) and Bookcases (-$3,473) negative.
- **Plan around Q4 peaks and Q1 troughs:** Sales and profit dip in January–February, rebound in March, and surge in September and November–December, while total annual profit grew steadily from 2015 through 2018.
- **Reward profitable accounts, not just gross spend:** Retention is strong (98.49% repeat rate; 6.32 mean orders per customer), yet high revenue does not guarantee profit—the #1 customer by sales (Sean Miller, $25,043) generated -$1,981 in profit. Home Office (14.03% margin) and Corporate (13.03%) outperform Consumer (11.55%) on margin.
- **Audit Central region and top loss-making states:** Central earns less total profit ($39,706, 7.92% margin) than South ($46,749, 11.93% margin) despite higher sales, driven by a 24.04% average discount (more than double West's 10.93%). Texas, Ohio, Pennsylvania, and Illinois drive the steepest state-level losses.
- **Track returns separately in reporting:** 296 returned orders (800 line items) account for $180,504.28 in gross sales and $23,232.36 in booked profit.

## Tools & Libraries

- Python 3
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `jupyter`

## How to Run Locally

Clone the repository and open the project folder:

```bash
git clone [https://github.com/hewan-tg/Datheon_Data_Analytics_And_Power_BI_Internship.git](https://github.com/hewan-tg/Datheon_Data_Analytics_And_Power_BI_Internship.git)
cd "Datheon_Data_Analytics_And_Power_BI_Internship/Exploratory Data Analysis(EDA) on Superstore Retail Sales"
```

Install dependencies (if not already installed via Anaconda):

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Launch the notebook:

```bash
jupyter notebook "Exploratory Data Analysis(EDA) on Superstore Retail Sales.ipynb"
```
