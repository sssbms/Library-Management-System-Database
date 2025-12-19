# Library-Management-System-Database
This project involved the design and implementation of a comprehensive Library Management System database using SQL. The team developed the system to automate library operations, including book inventory, publisher management, and administrative tracking.By following a structured database lifecycle—from ERD design to advanced SQL reporting—the project demonstrated how a relational database can improve data integrity and operational efficiency in a library setting.

# Project Implementation Lifecycle

# 1. Database Relationship Design (ERD)

The team initiated the project by designing a Database Relationship Diagram (ERD). This served as the blueprint for the system, ensuring that all entities—such as Admins, Books, and Publishers—were linked with appropriate primary and foreign keys to maintain referential integrity.

# 2. Database & Table Implementation

A database named library_management_system was established. The team utilized Data Definition Language (DDL) to create several core tables, defining specific constraints and data types to ensure high data quality. Key tables implemented included:

Admin: Managed staff roles and contact info.

Book & Publisher: Tracked inventory and sourcing details.

Checkout: Managed the borrowing history and fine tracking.

# 3. Data Manipulation (DML)

To simulate a real-world environment, the team populated the tables with comprehensive datasets. INSERT queries were used to add records, while UPDATE and DELETE operations were performed to demonstrate the system's ability to handle changing information, such as updating book availability or refining publisher records.

# 4. Advanced Querying & Analysis

The team developed complex SQL queries to extract meaningful data. This included the use of JOIN operations to combine information from multiple tables, allowing for the retrieval of detailed checkout histories and publisher performance.

# 5. User Report Generation

The final phase of the project focused on generating management reports to provide insights into library activity. Notable reports included:

Inventory Analysis: Summarized the number of books published by each company.

Staff Productivity: Calculated the number of rooms managed per employee.

Financial Tracking: Aggregated total fine amounts categorized by book authors.

Language Trends: Monitored checkout frequency based on the book's language.

# Key Features
Relational Integrity: Successfully implemented foreign key constraints to prevent orphaned records.

Automated Reporting: Streamlined the process of generating administrative summaries through SQL views and aggregations.

Scalable Design: Designed a schema capable of handling increasing volumes of books and transactions.
