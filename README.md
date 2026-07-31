# Customer Segmentation & Cohort Retention Analysis

Segmented 5,878 e-commerce customers into behavioral groups and measured month-over-month 
retention decay, using PostgreSQL window functions, RFM scoring, and K-Means clustering 
on 800K+ transaction records.

## 📊 Dashboard

![Cohort Retention Heatmap](images/cohort_retention_heatmap.png)
![Segment Summary](images/segment_summary.png)

## 🔍 Key Findings

- **Value is concentrated**: Champions (431 customers, 7%) average $16,255/customer — 
  6x more than the largest segment, Loyal Customers.
- **57% of customers are at risk of churn** (At Risk + Lost/Churned = 3,366 customers), 
  representing the biggest re-engagement opportunity.
- **Retention collapses fast** — most cohorts drop from 100% to 20–35% retention within 
  one month of a customer's first purchase.
- **K-Means limitation**: high past-spend customers who've gone dormant can still be 
  misclassified as "Champions," since Monetary continues to influence clustering even 
  after log-transformation.

## 🛠️ Tech Stack

- **PostgreSQL** — window functions (`ROW_NUMBER`, `LAG`), custom cohort-index logic
- **Python** — pandas, scikit-learn (K-Means, StandardScaler), matplotlib/seaborn

## 📈 Methodology

1. Cleaned ~1.07M transactions → ~805K (removed cancellations, missing IDs, invalid rows)
2. Built cohort tables in PostgreSQL to track monthly retention per customer cohort
3. Calculated RFM (Recency, Frequency, Monetary) scores per customer
4. Applied K-Means (k=5, chosen via elbow method) on log-transformed, scaled RFM features
5. Labeled segments by profile: Champions, VIP/Wholesale, Loyal, At Risk, Lost/Churned

## 💡 Recommendation

Target the **At Risk** segment (1,616 customers, avg. 103 days since last purchase) 
with a win-back campaign — they're recent enough to realistically respond, unlike 
Lost/Churned customers inactive for over a year.

## 📁 Project Structure
customer-segmentation/
├── data/ # Raw dataset
├── notebooks/ # Cleaning, cohort analysis, RFM + clustering
├── sql/ # Cohort table queries
├── images/ # Saved charts
└── README.md

## 📌 Data Source

[Online Retail II Dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii) 
(UCI Machine Learning Repository, public domain)