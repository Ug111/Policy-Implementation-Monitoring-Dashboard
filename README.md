Policy Implementation Monitoring Dashboard

Project Overview

The Policy Implementation Monitoring Dashboard is a data analytics and monitoring project developed to demonstrate how policy recommendations, institutional responsibilities, implementation progress and supporting evidence can be tracked through a centralized reporting system.

The project uses fictional sample data covering 20 policy recommendations assigned to five fictional institutions, with 16 supporting evidence records.

The dashboard was developed using Microsoft Excel, Power Query and Power BI Desktop.

Project Objectives

- Monitor the implementation status of policy recommendations.
- Track institutional responsibilities and implementation progress.
- Monitor evidence submissions and verification outcomes.
- Identify recommendations without supporting evidence.
- Highlight completed recommendations awaiting evidence verification.
- Support monitoring follow-up through interactive reporting.

Tools and Technologies

- Microsoft Excel 2021
- Power Query
- Power BI Desktop
- DAX (Data Analysis Expressions)

Project Structure

Policy-Implementation-Monitoring-Dashboard/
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
├── 04_Excel_Analysis/
│
├── 05_PowerBI_Dashboard/
│   └── Policy_Implementation_Monitoring_Dashboard.pbix
│
├── 06_Screenshots/
│   ├── Policy_Implementation_Dashboard_Overview_1.png
│   └── Policy_Implementation_Dashboard_Overview_2.png
│
├── 07_Reports/
│
└── 08_Reference_Materials/

Data Preparation and Transformation

The project involved:

1. Reviewing the raw policy, evidence and institution datasets.
2. Identifying inconsistent implementation status values.
3. Standardizing the inconsistent status value in Power Query.
4. Identifying and retaining missing update dates.
5. Correcting inconsistent verification dates for pending evidence records.
6. Preserving original verification dates in a separate field for traceability.
7. Loading the cleaned datasets into Power BI.

Data Model

The Power BI model uses two one-to-many relationships:

- Institution Directory → Policy Register through "Institution_ID".
- Policy Register → Evidence Register through "Recommendation_ID".

This structure supports institutional monitoring and evidence verification analysis.

Dashboard Components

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

Key Findings

The analysis, using a reporting reference date of 20 December 2026, identified:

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
Completed But Unverified| 2
Overdue Recommendations| 0

The evidence verification rate was 43.75%.

Monitoring Recommendations

The dashboard highlights several areas requiring follow-up:

- Review implementation constraints affecting delayed recommendations.
- Follow up recommendations without evidence submissions.
- Complete verification of pending evidence.
- Address rejected evidence submissions.
- Resolve outstanding verification requirements for completed recommendations.

Limitations

The project uses a small, fictional dataset created for portfolio demonstration. It does not represent actual government institutions or policy implementation performance.

The overdue recommendations measure uses a fixed reporting reference date of 20 December 2026.

Skills Demonstrated

- Monitoring and Evaluation (M&E)
- Data cleaning and validation
- Power Query transformations
- Relational data modelling
- DAX calculations
- Power BI dashboard development
- Evidence tracking and verification
- Monitoring analysis and reporting
- Data-driven recommendations

Data Disclaimer

All institutions, policy recommendations and evidence records in this project are fictional. No confidential organizational or government records were used.

Author

Ugochukwu Iwuoha

GitHub: https://github.com/Ug111

LinkedIn: https://linkedin.com/in/ugochukwu-iwuoha
