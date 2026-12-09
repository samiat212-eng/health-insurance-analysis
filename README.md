## Health Insurance Analysis | Excel & Power BI

## Project Overview

This project explores a healthcare insurance dataset to analyse patient characteristics and their relationship with insurance costs. The project involved data cleaning, transformation, exploratory data analysis and interactive dashboard development using Microsoft Excel and Power BI.

The objective was to identify patterns in healthcare expenditure and understand how demographic and health-related factors influence insurance costs.

### Dataset Overview

Description	Details
Dataset	Health Insurance Dataset
Total Patient Records	589
Raw Dataset	Raw Health Insurance Analysis.csv
Cleaned Dataset	Cleaned Health Insurance.csv
Visualisation Tool	Power BI
Dashboard	Health Insurance Dashboard

### Tools and Technologies

* Microsoft Excel: Data inspection, cleaning and preparation.
* Power Query: Data transformation, handling missing values, correcting data inconsistencies and preparing datasets for analysis.
* Power BI: Interactive dashboard development and data visualisation.
* DAX (Data Analysis Expressions): Creation of calculated measures and analytical calculations to support dashboard KPIs and visualisations.

### Data Cleaning and Preparation

The raw dataset was inspected and prepared for analysis using Excel and Power Query.

Key preparation activities included:

* Reviewing data quality and identifying inconsistencies.
* Handling missing and incomplete values.
* Correcting data formats and inconsistencies.
* Transforming columns and preparing variables for analysis.
* Creating a separate cleaned dataset for subsequent analysis.

Both the raw and cleaned datasets are included in this repository to demonstrate the data preparation process.

### Data Analysis and Visualisation

Power BI was used to develop an interactive dashboard exploring insurance expenditure across different patient characteristics.

To support more detailed analysis, four calculated columns were created using DAX (Data Analysis Expressions) in Power BI to group patients into meaningful categories.

Age Group Classification

* Teenagers (13–19)
* Young Adults (20–25)
* Adults (26–35)
* Matured Adults (36–45)
* Old Adults (>45)
* Not Given

Blood Pressure Classification

* Normal (90–120)
* Elevated (120–129)
* High Stage (130–139)
* Hypertensive (≥140)
* Not Given

BMI Classification

* Underweight (<18.5)
* Healthy Weight (18.5–24.9)
* Overweight (25–29.9)
* Obese (≥30)
* Not Given

Cholesterol Classification

* Normal (<200)
* Elevated (200–239)
* High (≥240)
* Not Given

Insights from the Categorised Data

* Old Adults represented the highest insurance expenditure among the age groups displayed.
* The hypertensive category recorded the highest insurance expenditure across blood pressure groups.
* Obese patients accounted for the largest share of insurance expenditure across BMI categories.
* The high cholesterol category represented the largest share of insurance expenditure across cholesterol groups.
* The categorised columns enabled comparisons of insurance expenditure across different demographic and health-related characteristics.

Also created DAX measures to calculate key performance indicators used in the dashboard, including total patients, total insurance costs and average insurance costs.

The analysis explored:

* Insurance costs by number of children.
* Insurance costs by blood pressure categories.
* Insurance costs by cholesterol levels.
* Insurance costs by BMI categories.
* Insurance costs across different age groups.
* Insurance costs by smoking status.
* Regional and gender-based filtering.

### Key Findings

* The dataset contains 589 patient records.
* Total insurance expenditure was approximately 8 million.
* Average insurance cost per patient was approximately 13.59K.
* Patients in the hypertensive blood pressure category accounted for the highest insurance expenditure among the displayed blood pressure categories.
* Obese patients represented the largest share of insurance expenditure among the displayed BMI categories.
* Smoking status showed a noticeable difference in insurance expenditure between smokers and non-smokers.

Dashboard Preview

### Project Files

* Raw Health Insurance Analysis.csv – Original dataset.
* Cleaned Health Insurance.csv – Prepared dataset.
* Health Insurance Dashboard.png – Dashboard preview.
* Health Insurance Analysis.pbix – Interactive Power BI report.

### Recommendations

1. Improve Data Collection and Entry Completeness: The dataset contains several missing values across important patient attributes, including blood pressure, number of children, and other demographic and health-related variables. Healthcare data collection processes should be strengthened to ensure that all relevant fields are completed when patient information is initially recorded. Mandatory field validation, automated checks and regular data quality audits should be introduced to minimise incomplete records and improve the reliability of future analysis.
2. Strengthen Data Quality Management: Implement routine data validation and monitoring procedures to identify missing, inconsistent or incorrectly entered information before analysis.
3. Promote Preventive Healthcare: The high insurance expenditure associated with certain health categories, particularly hypertension, obesity and high cholesterol, highlights the importance of early detection, routine health screening and preventive healthcare programmes.
4. Use Data-Driven Insurance Planning: Insurance providers should use patient demographic and health-related trends to support risk assessment, policy planning and more informed decisions about healthcare expenditure.

### Conclusion

This project demonstrates practical skills in data cleaning, transformation, exploratory data analysis, DAX calculations and interactive data visualisation. It highlights the application of Excel, Power Query and Power BI in analysing healthcare expenditure and generating meaningful business insights.

### Author

Samiat Yetunde Abdulhakeem

Role: Aspiring Data/Business Intelligence Analyst | MSc Applied AI and Data Analytics Student
