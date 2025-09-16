# Bank Customer Churn Analysis

<img width="991" height="460" alt="Screenshot 2025-09-16 194727" src="https://github.com/user-attachments/assets/b16ec658-c50f-48fb-9cfb-6dae849e5661" />

## Project Overview
Customer churn is a critical challenge for financial institutions, as it directly impacts revenue, profitability, and long-term growth. This project focuses on analyzing customer churn in a bank using demographic, geographic, and transactional data. By leveraging data visualization and statistical analysis, we aim to uncover key drivers of churn and provide actionable insights for retention strategies.

---

## Data Source and Description
- **Dataset**: The dataset consists of **10,000 bank customers**.
- **Variables include**:
  - **Demographics**: Age, Gender
  - **Geography**: Country (France, Germany, Spain)
  - **Customer Tenure**: Number of years with the bank
  - **Account Information**: Credit Score, Average Balance, Number of Products, Card Type
  - **Behavioral Metrics**: Customer satisfaction score, Complaints
  - **Target Variable**: Churn (Yes/No)

---

## Objective
The main objective of this analysis is to:
1. Identify patterns and factors influencing customer churn.
2. Quantify churn rates across demographic and behavioral variables.
3. Provide strategic recommendations for customer retention.
4. Support data-driven decision-making for reducing churn and improving satisfaction.

---

## Tools Used
- **Azure Data Studio** → For querying and structuring the dataset.
- **Excel (Power Query & DAX)** → For data cleaning, transformations, and dashboard development.
- **Power Query** → Applied for data preprocessing, handling blanks, and creating relationships.
- **DAX (Data Analysis Expressions)** → Used for calculated measures such as churn rate, retention rate, and KPIs.

---
![james-yarema-DAur7MQDlCU-unsplash](https://github.com/user-attachments/assets/a0d9652f-543a-47eb-acd2-88bc51585d5a)

## Data Preparation and Cleaning
Steps taken during preparation:
1. **Data Import** into Azure Data Studio for initial exploration.
2. **Data Cleaning**:
   - Removed duplicates and irrelevant columns.
   - Handled missing/blank values in balance and credit score.
   - Encoded categorical variables (Gender, Geography).
3. **Feature Engineering**:
   - Created age groups (Young, Middle-aged, Old, Very Old).
   - Generated churn KPIs (churned, retained, churn rate).
   - Calculated average tenure and satisfaction scores.
4. **Integration in Excel** using Power Query and DAX for advanced calculations and visualizations.

---
![Churn Analysis_001-images-0](https://github.com/user-attachments/assets/2681330a-4e9e-4940-a45d-5aa5c10fbfe3)
![Churn Analysis_001-images-1](https://github.com/user-attachments/assets/e1edadf4-a650-479e-8044-1a90b6166a69)

## Key Findings and Market Insight
- **Overall Churn Rate**: 20.38% (2,038 out of 10,000 customers).
- **By Gender**: Females had slightly higher churn (25.07%).
- **By Geography**: 
  - Germany recorded the highest churn rate (32.44%).
  - France and Spain showed much lower churn rates (~16%).
- **By Age**: Positive correlation between age and churn (older customers churn more).
- **By Complaints**: 99.5% of customers who churned had registered complaints.
- **By Balance**: Customers with higher average balances (~$91,109) churned more compared to retained customers (~$72,743).
- **By Products**: Customers with only 2 products experienced the highest churn (~82.7%).
- **By Card Type**: Diamond cardholders had the highest churn (21.78%), while Gold cardholders were the least likely to churn (19.26%).
- **By Satisfaction**: Churn was fairly consistent across satisfaction scores, suggesting external factors drive churn.

---
![hyoshin-choi-eIgwkkVW53o-unsplash](https://github.com/user-attachments/assets/878f76f9-7a90-46c3-aea1-d7f3e95e1b7d)


## Recommendation
1. **Target Germany**: Introduce tailored retention strategies for the German customer base.
2. **Engage High-Balance Customers**: Offer personalized loyalty rewards or wealth management perks.
3. **Product Diversification**: Encourage customers with 1–2 products to explore more services through bundling and incentives.
4. **Complaint Resolution System**: Enhance responsiveness and customer support to minimize churn linked to complaints.
5. **Gender-Specific Strategies**: Develop engagement strategies focusing on female customers who show slightly higher churn.
6. **Age-Sensitive Retention**: Provide special offers for older customers, such as retirement-friendly savings or health insurance-linked products.

---

## Limitation
- **Dataset Size**: Limited to 10,000 customers, may not fully represent larger populations.
- **Time Constraint**: Cross-sectional dataset does not capture long-term churn trends.
- **Feature Limitation**: Missing deeper behavioral attributes (e.g., transaction history, digital banking adoption).
- **Tool Limitation**: Excel visualizations are limited compared to BI tools like Power BI or Tableau.

---

## Conclusion
This churn analysis reveals significant insights into customer behavior. Age, geography, balance, and complaints are the strongest churn predictors. Targeted retention strategies focusing on high-risk groups (Germany, high-balance customers, older segments, and those filing complaints) can significantly reduce churn rates. Future work should include deeper behavioral data and more advanced predictive modeling (e.g., machine learning) to proactively identify at-risk customers.

---

