# Data Dictionary & Entity Definitions

This document provides a detailed breakdown of the entities, attributes, and data types used in the SVAIS Database Design. All entities are normalized to **3rd Normal Form (3NF)** to ensure data integrity.

## 1. Aircraft Management
| Entity | Attribute | Type | Description |
| :--- | :--- | :--- | :--- |
| **Aircraft** | Registration_No (PK) | VARCHAR(10) | Unique identifier for each aircraft. |
| | Aircraft_Type_ID (FK) | INT | Links to specific aircraft performance data. |
| | Owner_ID (FK) | INT | Current owner or corporation. |
| | Operational_Status | VARCHAR(20) | Active, grounded, or under maintenance. |
| **Aircraft_Type** | Type_ID (PK) | INT | Unique ID for the aircraft category. |
| | Model_No | VARCHAR(50) | Manufacturer model number. |
| | Capacity | INT | Total passenger/cargo capacity. |
| | Category | VARCHAR(20) | Jet, Propeller, or Helicopter. |

## 2. User & Personnel Logic
| Entity | Attribute | Type | Description |
| :--- | :--- | :--- | :--- |
| **Users** | User_ID (PK) | INT | Base ID for all persons (Customers, Pilots, Employees). |
| | Name | VARCHAR(100) | Full legal name. |
| | Email | VARCHAR(100) | Primary contact and login identifier. |
| **Pilot** | Pilot_ID (PK/FK) | INT | Links to Users table. |
| | License_No | VARCHAR(20) | Aviation authority license number. |
| | Flight_Hours | INT | Cumulative hours flown. |
| **Employee** | Employee_ID (PK/FK) | INT | Links to Users table. |
| | Salary | DECIMAL(10,2) | Annual compensation. |
| | Supervisor_ID (FK) | INT | Recursive link for management hierarchy. |

## 3. Operations & Services
| Entity | Attribute | Type | Description |
| :--- | :--- | :--- | :--- |
| **Flight** | Flight_No (PK) | VARCHAR(10) | Unique identifier for a scheduled flight. |
| | Arrival_Time | DATETIME | Actual or scheduled landing time. |
| | Departure_Time | DATETIME | Actual or scheduled take-off time. |
| **Service_Order** | Order_ID (PK) | INT | Unique tracking number for services. |
| | Aircraft_ID (FK) | VARCHAR(10) | The aircraft receiving the service. |
| | Service_Type | VARCHAR(50) | Fueling, Cleaning, or Maintenance. |

## 4. Financial Tracking
| Entity | Attribute | Type | Description |
| :--- | :--- | :--- | :--- |
| **Invoice** | Invoice_No (PK) | INT | Unique financial document number. |
| | Order_ID (FK) | INT | The specific service being billed. |
| | Total_Amount | DECIMAL(10,2) | Final cost including fees and taxes. |
| **Payment** | Payment_ID (PK) | INT | Unique transaction record. |
| | Method | VARCHAR(20) | Credit Card, Bank Transfer, etc. |
| | Status | VARCHAR(20) | Pending, Paid, or Overdue. |

---
*Note: Data types and lengths were selected to balance storage efficiency and query performance.*
