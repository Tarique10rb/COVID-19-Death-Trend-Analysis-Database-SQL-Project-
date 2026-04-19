# COVID-19 Death Trend Analysis Database (SQL Project)

This project demonstrates database design, data modeling, and SQL-based analysis for tracking COVID-19 mortality trends across the United States. It also includes a front-end application built using Microsoft Access for performing CRUD operations.

---

## Overview

The COVID-19 Death Trend Analysis Database is a relational database system designed to store, manage, and analyze mortality data by jurisdiction, cause of death, and time. The system enables structured storage of large-scale public health data and supports analytical queries for trend identification and reporting.

In addition to the SQL database, a Microsoft Access interface was developed to interact with the data through user-friendly forms.

---

## Objectives

- Design a normalized relational database (3NF)
- Store and manage multi-jurisdictional death data
- Analyze mortality trends over time
- Compare COVID-19 deaths with other causes
- Build a front-end interface for database interaction

---

## Database Design

### Core Entities
- Jurisdiction  
- Death_Record  
- Cause_of_Death  
- Vaccine  
- Analyst  

### Associative Entities
- Death_Cause  
- Death_Record_Analysis  

The database handles complex relationships using primary and foreign keys to maintain data integrity.

---

## Microsoft Access Application

A front-end application was developed in **Microsoft Access** to interact with the database.

### Features:
- **Add Records** – Insert new data into tables  
- **Update Records** – Modify existing entries  
- **Delete Records** – Remove data safely  
- **User-Friendly Forms** – Simplified interface for data entry  

This enhances usability by allowing non-technical users to interact with the database without writing SQL queries.

---

## Relationships

- One-to-Many:
  - Jurisdiction → Death_Record  
  - Analyst → Death_Trend_Analysis  

- Many-to-Many:
  - Death_Record ↔ Cause_of_Death  
  - Death_Record ↔ Death_Trend_Analysis  

---

## Technologies Used

- **SQL Server** – Database design and querying  
- **T-SQL** – Schema creation and data manipulation  
- **Microsoft Access** – Front-end application (CRUD operations)  

---

## Project Files

- SQL schema and data scripts  
- Database documentation  
- Analysis reports  
- Microsoft Access front-end application  

---

## Data Loading Order

1. Jurisdiction  
2. Vaccine  
3. Death_Record  
4. Cause_of_Death  
5. Death_Cause  
6. Analyst  
7. Death_Trend_Analysis  
8. Death_Record_Analysis  

---

## Data Insights

The database supports analysis such as:
- COVID-19 vs other causes of death  
- Trends before and after vaccine rollout  
- Jurisdiction-based comparisons  

---

## Use Case

This system can be used by:
- Public health organizations  
- Researchers  
- Government agencies  

It enables structured data storage and supports decision-making based on mortality trends.

---

## Key Highlights

- Fully normalized relational database (3NF)  
- Complex relationship handling using associative tables  
- SQL-based analytical capabilities  
- Microsoft Access front-end for CRUD operations  

---


## Author

Tarique Bagalkot, Pirapar Patamasucon Sachs, Timothy Pitchford, Matt Bottegal
