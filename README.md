# Telecom Customer Churn Analysis

An interactive Power BI dashboard that analyzes 7,043 telecom customers to understand **who is leaving, why they leave, and which segments generate the most revenue**.

## Dashboard Preview
![Dashboard](images/dashboard.png)

## Objectives
- Measure the overall churn rate and customer status (Stayed / Churned / Joined)
- Identify the main reasons and categories behind customer churn
- Compare revenue and charges across cities, offers, and internet types
- Map customer distribution and extra data charges geographically

## Dashboard Pages
1. **Home** – Revenue, charges, refunds and long-distance KPIs, revenue by city, churn reasons, and unlimited data usage, with a churn category slicer
2. **More Details** – Charges by offer, churn categories, internet type, streaming services, and tenure analysis
3. **Maps** – Geographic view of customers by city with total charges and extra data charges

## Dataset
- File: `telecom_customer_churn.csv`
- Size: 7,043 customers, 38 columns (demographics, services, contract, billing, churn status and reason)

## Tools & Skills
- **Power BI**: dashboard design, interactive visuals, maps
- **DAX**: custom measures (e.g. total customers)
- **Power Query**: data cleaning and transformation

## Key Insights
- **Overall:** 26.5% of customers churned (1,869 out of 7,043), 67% stayed, and 6.4% are new
- **Revenue:** total revenue is about $21.4M, from $16.1M in total charges and $5.3M in long-distance charges, while refunds are small (about $13.8K)
- **Why customers leave:** competitors are the biggest factor (45% of churn), mainly because of better devices and better offers. Dissatisfaction (17%), support attitude (17%) and price (11%) follow
- **Contract type:** month-to-month customers churn at 45.8%, compared with 10.7% for one-year and 2.5% for two-year contracts
- **Tenure:** customers in their first 12 months churn at 47.4%, versus 9.5% for those with 4+ years. Churned customers stayed 18 months on average, versus 41 months for those who stayed
- **Internet type:** fiber optic customers churn the most (40.7%), compared with cable (25.7%) and DSL (18.6%)
- **Offers:** Offer E has the highest churn (52.9%) while Offer A has the lowest (6.7%)
- **Top cities by revenue:** Los Angeles and San Diego lead, together about $1.6M

## Recommendations
- Encourage month-to-month customers to move to longer contracts with incentives
- Focus retention efforts on customers in their first year
- Review fiber optic pricing and service quality, and improve device and offer competitiveness
- Invest in customer support training to reduce churn caused by staff attitude

## Files
- `Telecome.pbix`: the Power BI report
- `telecom_customer_churn.csv`: the dataset
- `Theme.json`, `Metrix Theme.json`: custom dashboard themes
- `images/`: dashboard screenshots

## Author
**Mahmoud Mohamed Abdeltwab**
Data Analyst & Flutter Developer
[LinkedIn](www.linkedin.com/in/mahmoud-mohamed-abdeltawab-qutb-4826ab28b)
