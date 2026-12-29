
# Telco Customer Churn Analysis | Power BI

## Project Overview

This end-to-end customer churn analysis project was developed during my Power BI internship at SaiKet Systems. The project focuses on understanding customer behaviour, identifying high churn customer segments, and providing actionable business recommendations to improve customer retention.

The analysis covers 7,043 telecom customers using Power BI, Power Query and DAX.

## Project Objectives

- Clean and transform raw customer data.
- Develop interactive Power BI dashboards.
- Calculate customer churn and retention KPIs.
- Analyse customer demographics and tenure.
- Identify churn patterns across contracts, payment methods and internet services.
- Provide data-driven customer retention recommendations.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- Data Cleaning and Transformation
- Data Visualisation
- Business Intelligence

## Dataset Overview

| Metric | Value |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |

The dataset contains customer demographics, tenure, subscription services, contract types, payment methods, monthly charges, total charges and churn status.

## Project Tasks

### Task 1 - Data Connection

- Imported the Telco Customer Churn CSV dataset into Power BI.
- Established the data connection.
- Reviewed the dataset structure and available attributes.

![Data Connection](Task_01_Data_Connection_Output.png)

[View Power BI File](Task_01_Data_Connection.pbix)

### Task 2 - Data Transformation

- Cleaned and transformed data using Power Query.
- Corrected column data types.
- Handled 11 missing TotalCharges values.
- Validated data quality and checked for errors.

![Data Transformation](Task_02_Data_Transformation_Output.png)

[View Power BI File](Task_02_Data_Transformation.pbix)

### Task 3 - Churn Rate Overview

- Created DAX measures for customer churn and retention.
- Developed KPI cards to monitor customer metrics.
- Configured filters and slicers for interactive analysis.

![Churn Rate Overview](Task_03_Churn_Rate_Overview_Output.png)

[View Power BI File](Task_03_Churn_Rate_Overview.pbix)

### Task 4 - Customer Demographics

- Analysed customer distribution by gender.
- Created a donut chart for demographic distribution.
- Compared churn rates across male and female customers.
- Configured visual interactions.

![Customer Demographics](Task_04_Customer_Demographics_Output.png)

[View Power BI File](Task_04_Customer_Demographics.pbix)

### Task 5 - Customer Tenure Analysis

- Segmented customers into six tenure groups.
- Analysed customer distribution across tenure categories.
- Compared churn rates across different customer tenure groups.
- Identified newer customers as a high-churn segment.

![Customer Tenure Analysis](Task_05_Customer_Tenure_Analysis_Output.png)

[View Power BI File](Task_05_Customer_Tenure_Analysis.pbix)

### Task 6 - Detailed Churn Analysis

- Analysed churn rates by contract type.
- Evaluated churn patterns across payment methods.
- Compared churn rates across internet service categories.
- Developed business insights and customer retention recommendations.

![Detailed Churn Analysis](Task_06_Churn_Analysis_Output.png)

[View Final Power BI Project](Task_06_Churn_Analysis.pbix)

## Key Business Insights

| Customer Segment | Churn Rate |
|---|---:|
| Customers with 0-12 months of tenure | 47.44% |
| Electronic check users | 45.29% |
| Month-to-month contract customers | 42.71% |
| Fiber optic customers | 41.89% |
| Female customers | 26.92% |
| Male customers | 26.16% |
| Customers with 61-72 months of tenure | 6.61% |
| Two-year contract customers | 2.83% |

The analysis indicates that newer customers, month-to-month subscribers, electronic check users and fiber optic customers have comparatively high observed churn rates.

Gender shows a relatively small difference in churn rates.

## Business Recommendations

- Improve customer onboarding and early engagement.
- Encourage customers to consider longer-term contracts.
- Promote convenient automatic payment options.
- Investigate potential service and satisfaction issues among fiber optic customers.
- Develop targeted retention campaigns for high-churn customer segments.
- Monitor customer churn and retention KPIs regularly.

These recommendations are based on observed associations and require further investigation to establish causal relationships.

## Skills Demonstrated

- Data Cleaning and Transformation
- Exploratory Data Analysis
- DAX Measures and Calculated Columns
- Customer Segmentation
- KPI Development
- Interactive Dashboard Development
- Data Storytelling
- Business Intelligence and Reporting
- Business Insight Generation

## How to Use This Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open the required .pbix file.
4. Update the CSV data source path if required.
5. Explore the dashboards and available visual interactions.

## Project Outcome

This project demonstrates the application of Power BI to a real-world customer churn analysis use case, transforming raw customer data into meaningful business insights and actionable retention recommendations.

## Author

**S Vishrutha**

B.Tech - Artificial Intelligence and Data Science

GitHub: [SVishrutha23](https://github.com/SVishrutha23)

## Acknowledgements

This project was developed as part of the Power BI internship at SaiKet Systems.
