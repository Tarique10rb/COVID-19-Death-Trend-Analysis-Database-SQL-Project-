# COVID-19 Death Trend Analysis Database (SQL Project)

This project demonstrates database design, data modeling, and SQL-based analysis for tracking COVID-19 mortality trends across the United States.

---

## Overview

The COVID-19 Death Trend Analysis Database is a relational database system designed to store, manage, and analyze mortality data by jurisdiction, cause of death, and time. The system enables structured storage of large-scale public health data and supports analytical queries for trend identification and reporting.

This project focuses on comparing COVID-19 deaths with other causes and evaluating trends before and after vaccine rollout.

---

## Objectives

- Design a normalized relational database (3NF)
- Store and manage multi-jurisdictional death data
- Analyze mortality trends over time
- Compare COVID-19 deaths with other causes
- Support public health insights and reporting

---

##  Database Design

The database is built using a structured schema with multiple related entities.

### Core Entities
- **Jurisdiction** – Stores state/region information  
- **Death_Record** – Stores weekly death data  
- **Cause_of_Death** – Stores different causes of death  
- **Vaccine** – Tracks vaccine rollout by jurisdiction  
- **Analyst** – Stores analyst information  

### Associative Entities
- **Death_Cause** – Resolves many-to-many relationship between death records and causes  
- **Death_Record_Analysis** – Links death records with analysis reports  

---

## Relationships

- One-to-Many:  
  - Jurisdiction → Death_Record  
  - Analyst → Death_Trend_Analysis  

- Many-to-Many:  
  - Death_Record ↔ Cause_of_Death (via Death_Cause)  
  - Death_Record ↔ Death_Trend_Analysis (via Death_Record_Analysis)  

---

## Technologies Used

- **SQL Server** – Database design and querying  
- **T-SQL** – Table creation, constraints, and data manipulation  

---

## Database Schema

The project includes:
- Table creation scripts  
- Primary and foreign key constraints  
- Sample data insertion  

Example tables:
- ANALYST  
- JURISDICTION  
- DEATH_RECORD  
- CAUSE_OF_DEATH  
- VACCINE  

---

## Data Insights

The database enables analysis such as:

- COVID-19 vs other causes of death  
- Trends before and after vaccine rollout  
- Jurisdiction-based mortality comparisons  
- Cause-wise death distribution  

Example analysis shows significant variation in deaths across causes and vaccine rollout periods.

---

## Data Loading Order

To maintain referential integrity, tables should be populated in the following order:

1. Jurisdiction  
2. Vaccine  
3. Death_Record  
4. Cause_of_Death  
5. Death_Cause  
6. Analyst  
7. Death_Trend_Analysis  
8. Death_Record_Analysis 

---

## Use Case

This database can be used by:

- Public health organizations  
- Researchers analyzing mortality trends  
- Government agencies for policy planning  

The system supports structured analysis and helps in understanding the impact of COVID-19 compared to other diseases.

---

## Key Highlights

- Fully normalized database (3NF)  
- Handles complex relationships using associative entities  
- Supports large-scale healthcare data  
- Enables trend-based analytical queries  

---

## Author

Tarique Bagalkot, Pirapar Patamasucon Sachs, Timothy Pitchford, Matt Bottegal
