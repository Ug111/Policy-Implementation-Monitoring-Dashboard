Policy Implementation Monitoring Dashboard

A Monitoring, Evaluation and Data Analytics Portfolio Project

1. Project Overview
## Dashboard Preview

### Dashboard Overview 1
![Policy Implementation Dashboard Overview 1](06_Screenshots/Policy_Implementation_Dashboard_Overview_1.png)

### Dashboard Overview 2
![Policy Implementation Dashboard Overview 2](06_Screenshots/Policy_Implementation_Dashboard_Overview_2.png)

The Policy Implementation Monitoring Dashboard is a data analytics and monitoring project developed to demonstrate how policy recommendations, institutional responsibilities, implementation progress and supporting evidence can be tracked through a centralised reporting system.

The project uses a fictional dataset covering 20 policy recommendations assigned to five fictional institutions, alongside 16 supporting evidence records.

The dashboard was developed using Microsoft Excel, Power Query and Power BI Desktop to demonstrate practical data preparation, data modelling, indicator tracking, evidence verification and performance reporting.

2. Project Objectives

The project aims to:

- Monitor the implementation status of policy recommendations.
- Track institutional responsibilities and implementation progress.
- Monitor evidence submissions and verification outcomes.
- Identify recommendations without supporting evidence.
- Highlight completed recommendations awaiting evidence verification.
- Support monitoring follow-up through interactive reporting.

3. Tools and Technologies

Tool| Application
Microsoft Excel 2021| Data preparation and initial review
Power Query| Data cleaning and transformation
Power BI Desktop| Data modelling and dashboard development
DAX| Measures and monitoring calculations

4. Dashboard Preview

The dashboard provides an overview of policy implementation progress, institutional performance, evidence verification and outstanding actions.

Dashboard Overview 1

"Policy Implementation Dashboard Overview 1" (06_Screenshots/Policy_Implementation_Dashboard_Overview_1.png)

Dashboard Overview 2

"Policy Implementation Dashboard Overview 2" (06_Screenshots/Policy_Implementation_Dashboard_Overview_2.png)

5. Project Structure

Policy-Implementation-Monitoring-Dashboard/
│
├── README.md
│
├── 01_Project_Documentation/
│   ├── Project_Overview.docx
│   ├── Data_Dictionary.docx
│   ├── Data_Cleaning_and_Transformation_Log.docx
│   ├── Data_Model_and_DAX_Measures.docx
│   └── Dashboard_Findings_and_Recommendations.docx
│
├── 02_Raw_Data/
│   └── Policy_Implementation_Raw_Data.xlsx
│
├── 03_Cleaned_Data/
│   └── Policy_Implementation_Cleaned_Data.xlsx
│
├── 05_PowerBI_Dashboard/
│   └── Policy_Implementation_Monitoring_Dashboard.pbix
│
└── 06_Screenshots/
    ├── Policy_Implementation_Dashboard_Overview_1.png
    └── Policy_Implementation_Dashboard_Overview_2.png

6. Data Preparation and Transformation

The project involved the following data preparation activities:

1. Reviewed the raw policy, evidence and institution datasets.
2. Identified inconsistent implementation status values.
3. Standardised inconsistent status values using Power Query.
4. Identified and retained missing update dates for transparency.
5. Addressed inconsistent verification dates for pending evidence records.
6. Preserved original verification dates in a separate field to maintain traceability.
7. Loaded the cleaned datasets into Power BI for modelling and analysis.

7. Data Model

The Power BI data model uses two one-to-many relationships:

- Institution Directory → Policy Register: "Institution_ID"
- Policy Register → Evidence Register: "Recommendation_ID"

This relational structure supports institutional monitoring, recommendation tracking and evidence verification analysis.

8. Dashboard Components

The interactive dashboard includes:

- Total recommendations.
- Completed recommendations.
- Completed but unverified recommendations.
- Overdue recommendations.
- Recommendations without evidence.
- Implementation status distribution.
- Evidence verification status distribution.
- Policy recommendations by institution.
- Interactive filters for policy area, verification status, institution and implementation status.
- An outstanding actions table.

9. Key Findings

The analysis, using a reporting reference date of 20 December 2026, identified the following:

Monitoring Indicator| Result
Total Recommendations| 20
In Progress| 13
Delayed| 5
Completed| 2
Evidence Records| 16
Verified Evidence| 7
Pending Evidence| 6
Rejected Evidence| 3
Recommendations Without Evidence| 4
Completed but Unverified| 2
Overdue Recommendations| 0
Evidence Verification Rate| 43.75%

Key Analytical Observation

Although two recommendations were marked as completed, both were still awaiting evidence verification.

Additionally, four recommendations had no supporting evidence submissions.

The evidence verification rate was 43.75%, highlighting the importance of monitoring not only implementation progress but also the quality and verification of supporting evidence.

10. Monitoring Recommendations

Based on the dashboard findings, the following follow-up actions are recommended:

1. Review implementation constraints affecting delayed recommendations.
2. Follow up with responsible institutions on recommendations without evidence submissions.
3. Complete verification of pending evidence.
4. Review rejected evidence submissions and request appropriate corrections.
5. Resolve outstanding verification requirements for completed recommendations.

11. Limitations

This project uses a small, fictional dataset created exclusively for portfolio demonstration. It does not represent actual government institutions or real policy implementation performance.

The overdue recommendations measure uses a fixed reporting reference date of 20 December 2026.

The findings should therefore be interpreted within the context of the sample dataset and its defined reporting assumptions.

12. Skills Demonstrated

- Monitoring and Evaluation (M&E)
- Data cleaning and validation
- Power Query transformations
- Relational data modelling
- DAX calculations
- Power BI dashboard development
- Evidence tracking and verification
- Monitoring analysis and reporting
- Data-driven recommendations

13. Data Disclaimer

All institutions, policy recommendations and evidence records in this project are fictional. No confidential organisational, government or employer records were used.

14. Project Files

The repository contains the following resources:

- "Project Documentation" (01_Project_Documentation/)
- "Raw Dataset" (02_Raw_Data/)
- "Cleaned Dataset" (03_Cleaned_Data/)
- "Power BI Dashboard" (05_PowerBI_Dashboard/)
- "Dashboard Screenshots" (06_Screenshots/)

The Power BI report (".pbix") can be downloaded and opened using Power BI Desktop.

Author

Ugochukwu Iwuoha

- GitHub: "Ug111" (https://github.com/Ug111)
- LinkedIn: "Ugochukwu Iwuoha" (https://linkedin.com/in/ugochukwu-iwuoha)

