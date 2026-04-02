# Airport Information System  - Database Design

## Project Overview
This project involves the logical database design for the ** XX Airport Information System **. The system acts as a central repository for airport operations, managing data flows between customers (aircraft owners), airport employees, and pilots. 

The primary goal was to create a structured environment to support high-level processes such as aircraft parking, fueling, cleaning, and maintenance services.

## Business Scope
The database architecture covers five critical areas of airport management:
* **Asset Tracking:** Managing aircraft types (jets, propellers, helicopters), registration details, and ownership history.
* **Operations:** Recording flight arrivals, departures, and specific parking or hangar allocations.
* **Customer Management:** Handling data for individual owners, corporations, and pilots, including loyalty programs and contact details.
* **Workforce Administration:** Organizing ground handling and maintenance teams, including shift schedules and management hierarchies.
* **Financial Services:** Tracking service fees (landing, parking, fueling), generating invoices, and managing payment records.

## Technical Implementation
To ensure a professional-grade schema, the following methodologies were applied:
* **3rd Normal Form (3NF):** The model was developed to 3NF standards to eliminate data redundancy and ensure logical consistency.
* **Crow’s Foot Notation:** Used Martin IE (Information Engineering) notation to define precise cardinalities and relationships between entities.
* **Relational Logic:** Resolved **Many-to-Many (M:N)** relationships—such as those between employees and flight schedules—using junction tables.
    * Implemented **Recursive Relationships** to model the organizational chain of command (Managers supervising Supervisors, who in turn supervise Employees).
    * Mapped **1:1 Identity Relationships**, specifically for cases where a Customer is also a licensed Pilot.

## Database Schema (ERD)
![SVAIS ERD Diagram](./ERD.png)
*(Note: The diagram illustrates the full relational structure including primary keys, foreign keys, and attribute definitions.)*

## Core Data Relationships
The system is built on a foundation of specific business rules, categorized into the following logic blocks:

| Logic Category | Description |
| :--- | :--- |
| **Ownership & Leasing** | Supports complex ownership where an aircraft can be owned or leased by individuals or corporations. |
| **Service Lifecycle** | Links service orders (fueling, cleaning, repairs) to specific aircraft, employees, and customer bookings. |
| **Certification & Safety** | Tracks pilot licenses and employee certifications to ensure they are qualified for specific aircraft types. |
| **Financial Audit** | Connects service orders to invoices and payment records to monitor outstanding balances and late fees. |


