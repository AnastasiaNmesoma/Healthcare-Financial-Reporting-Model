# Healthcare-Financial-Reporting-Model
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-007ACC?style=flat&logo=databricks&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
[![Draw.io](https://img.shields.io/badge/Draw.io-F08705?style=flat&logo=diagramsdotnet&logoColor=white)](Draw.io)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-darkred.svg)](https://creativecommons.org/licenses/by-nc/4.0/)
![Focus](https://img.shields.io/badge/Focus-Data%20Architecture%20%26%20RLS-purple)
## Overview
This project is based on a real-world Power BI consulting engagement in the healthcare industry.

The goal was to review and redesign an existing data model that had grown complex and inefficient due to many-to-many relationships, duplicate dimensions, and multiple overlapping fact tables.

I proposed a clean star schema using shared dimensions and consolidated fact tables to **simplify relationships**, **improve aggregation logic**, and **prepare the model** for future data growth.

> ### ⚠️ Disclaimer:
> All data and visuals have been anonymized for confidentiality.
> This repository focuses on the modeling approach and documentation. No sensitive or client-specific data is included.

## Solution Approach
I started by reviewing the existing model and identifying structural bottlenecks — most of them caused by redundant tables representing the same concept across different time snapshots.

Instead of maintaining four separate Visit tables (TOTAL_VISIT, TOTAL_VISIT_PREVIOUS, NEW_VISIT, NEW_VISIT_PREVIOUS), I consolidated them into a single VISIT fact table with clearly defined attributes like VisitType and PeriodType.

A similar consolidation was done for Surgeries and Work RVU data, where related tables were merged into unified fact tables (SURGERIES, WORK_RVU).

To reduce duplication and improve consistency, I introduced shared dimensions:
- Dim_Provider, acting as a central bridge for all provider data
- Dim_Date, a unified calendar reference
- Dim_FinancialClass, to classify payment and billing categories

This structure replaced direct fact-to-fact relationships with clean one-to-many connections through common dimensions — removing circular relationships and improving aggregation accuracy.

## Why This Matters
The redesigned model made it easier to manage data lineage, apply RLS at the provider level, and ensure that new data sources could be integrated without restructuring the core model.

It also improved performance in Power BI by reducing filter ambiguity and creating a more intuitive semantic layer for report builders.

## Key Achievements
- Successfully redesigned a fragmented Power BI data model into a clean, scalable star schema.
- Eliminated many-to-many joins and duplicate dimensions, improving aggregation accuracy.
- Simplified RLS implementation, allowing providers to securely view only their data.
- Delivered a final documentation and model blueprint.

## Tools & Technologies
- Power BI Desktop
- Draw.io (for data model visualization)
- DAX
- Data Modeling / Star Schema Design
- Documentation & Architecture Planning

> The Draw.io model
<img width="653" height="395" alt="Screenshot 2025-10-11 180550" src="https://github.com/user-attachments/assets/60f07442-ee0f-4354-8238-3a83fa99f4d1" />

## License
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) - for personal and educational use only.

## Let’s Connect

- [🌐Portfolio Website](https://anastasia-nmesoma-data-a-63ujnfs.gamma.site/)
- [LinkedIn](www.linkedin.com/in/anastasia-nmesoma-947b20317)
- [Read My Blog on Substack](https://substack.com/@theanalysisangle)
- [Twitter](https://x.com/Anastasia_Nmeso)  
- [FaceBook](https://www.facebook.com/share/16JoCo9x4F/)  
