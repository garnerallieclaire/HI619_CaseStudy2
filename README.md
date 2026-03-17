# HI619 Case Study 2 – Database Normalization and Dependency Analysis

## Overview
This project focuses on analyzing and improving relational database structures for hospital supplier and shipment data. The case study involves identifying functional and multivalued dependencies, evaluating their validity, and transforming relations into higher normal forms (BCNF and 4NF). Additionally, the project includes designing database structures from real-world healthcare supply chain scenarios.

## Objectives
- Analyze functional and multivalued dependencies in relational data
- Evaluate dependencies using both sample data and real-world assumptions
- Develop a final set of reasonable dependencies
- Normalize relations into BCNF and 4NF
- Design relational tables with appropriate keys and constraints
- Identify and resolve common data issues in real-world datasets

## Tools Used
- SQL concepts (design and normalization)
- Database design and modeling principles

## Key Topics Covered
- Functional dependencies (FDs)
- Multivalued dependencies (MVDs)
- Candidate keys and primary keys
- Boyce-Codd Normal Form (BCNF)
- Fourth Normal Form (4NF)
- Database normalization process
- Data quality issues (null values, inconsistencies, multivalue fields)
- Relational database design

## Project Components

### Part 1: Supplier Data Analysis
- Evaluated dependencies within a SUPPLIER relation
- Determined which dependencies hold based on sample data and real-world logic
- Developed a final set of functional and multivalued dependencies
- Normalized the relation into BCNF and 4NF
- Defined primary keys, candidate keys, foreign keys, and referential integrity constraints

### Part 2: Shipment Data Normalization
- Analyzed dependencies in a SHIPMENT relation
- Identified reasonable functional and multivalued dependencies
- Transformed the relation into BCNF and 4NF
- Designed normalized tables for shipment tracking and logistics

### Part 3: Real-World Data Modeling (Chapter 4)
- Evaluated spreadsheet-based shipment and item data
- Identified data issues including:
  - Multivalue and multicolumn problems
  - Inconsistent data formatting
  - Null values
- Proposed solutions for improving data quality
- Designed both:
  - Updatable database structure
  - Read-only database structure
- Introduced surrogate keys to improve relational integrity

## Key Skills Demonstrated
- Database normalization (BCNF and 4NF)
- Dependency analysis and evaluation
- Data modeling and schema design
- Problem-solving using real-world healthcare data scenarios
- Identification and resolution of data quality issues
- Application of relational database theory to practical use cases

## Files Included
- HI619_CaseStudy2_Deliverable.pdf – Completed case study analysis and database design
- HI619_CaseStudy2_Instructions.docx – Assignment instructions (instructor-provided)
