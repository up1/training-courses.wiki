# Advance Microsoft SQL Server and Power BI
* 5 days


## Outline

###  Part 1 :: Advanced Microsoft SQL Server
Goal :: Transform raw relational databases into fast, clean, analytical views and staging tables ready for BI consumption

**Day 1**
* Data modeling
  * Normalization vs Denormalization
  * Design for read vs Design for write
  * Pre-aggreation and Pre-processing
* Analytical T-SQL & Complex Query Patterns
  * Common Table Expressions (CTEs)
  * Window Functions
  * Advanced Aggregations & Pivoting
* Hands-On Lab: Writing cohort retention queries and rolling 12-month financial summaries without self-joins

**Day 2**
* Programmability, Transactions & Automated ETL
  * Views & Indexed Views
  * Stored Procedures & User-Defined Functions (UDFs)
  * Transaction Management & Error Handling
  * SQL Server Agent & Incremental Loads
    * Scheduling jobs, MERGE statements, and Change Data Capture (CDC) concepts for daily warehouse refreshes
**Day 3**
* Indexing Architecture & Query Performance Tuning
  * Internal Storage & Indexing
  * Reading Execution Plans
  * Query Store & Diagnostics
* Hands-On Lab: Taking a slow, multi-join reporting query from 30+ seconds down to sub-second execution

###  Part 2 :: Microsoft Power BI
Goal: Connect directly to the optimized SQL Server layer to build scalable, fast, and secure enterprise semantic models

**Day 4**
* Working with Microsoft Power BI (Business Intelligence)
* Enterprise Data Modeling & Advanced Power Query (M)
  * Dimensional Modeling
  * Storage Modes & SQL Integration
  * Query Folding & M Language
* Hands-On Lab: Configuring Incremental Refresh on a multi-million-row SQL Server fact table with verified query folding
* Advanced DAX & Evaluation Context Mastery
  * Evaluation Context Deep Dive
  * Table Manipulation & Iterators
  * Complex Time Intelligence & Patterns
  * Calculation Groups & Field Parameters
**Day 5**
* Performance Tuning, Security
  * DAX Studio & Performance Analyzer
  * Row-Level Security (RLS) & Object-Level Security (OLS)
  * Power BI Service & Deployment Pipelines
* Capstone Lab: 
  * End-to-end build—creating a SQL Server indexed analytical layer, modeling it in Power BI