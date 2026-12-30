# FitLife Hub - Business Requirements

## 1. Project Overview

FitLife Hub is a web-based gym management system designed
to simulate the operations of a fitness chain consisting
of 12 branches across multiple cities.

Each branch provides a variety of fitness and wellness
services, including:

- Gym training
- Yoga
- GroupX classes
- Personal Training (PT)
- Spa and Sauna services

In addition to fitness services, each branch operates
a retail store that sells nutritional supplements
and fitness accessories.

The system is designed to centralize business operations
and data management across all branches.

### 1.1. Core Business Modules

The system consists of eight core business modules:

| ID | Module |
|---|---|
| M01 | Branch Management |
| M02 | Member Management |
| M03 | Membership Management |
| M04 | Check-in and Booking Management |
| M05 | Sales and Payment Management |
| M06 | Inventory Management |
| M07 | Loyalty Management |
| M08 | Human Resource Management |

The system will also provide authentication,
role-based access control, operational dashboards,
and business reporting capabilities.

### 1.2. Project Background

As the fitness chain grows, managing large volumes
of operational data becomes increasingly challenging.

FitLife Hub focuses on addressing five major
operational problems:

1. Peak-hour check-in congestion.
2. Concurrent personal trainer booking conflicts.
3. Increasing data volume and slow reporting queries.
4. Inefficient loyalty point and membership tier calculations.
5. Inaccurate employee transfer history and commission calculations.

The project will use relational database design,
transaction management, and query optimization
techniques to address these challenges.
## 2. Project Objectives

The primary objective of FitLife Hub is to develop
a centralized gym management system that improves
operational efficiency, data consistency, and
database performance across multiple branches.

### 2.1. Business Objectives

| ID | Objective |
|---|---|
| BO01 | Centralize the management of 12 gym branches. |
| BO02 | Reduce member waiting time during peak-hour check-ins. |
| BO03 | Prevent personal trainer booking conflicts. |
| BO04 | Improve the speed and accuracy of business reports. |
| BO05 | Ensure accurate loyalty point and membership tier calculations. |
| BO06 | Ensure accurate employee transfer history and commission calculations. |

### 2.2. Technical Objectives

| ID | Objective |
|---|---|
| TO01 | Design a normalized relational database with appropriate integrity constraints. |
| TO02 | Achieve membership access verification time below 50 milliseconds. |
| TO03 | Prevent duplicate trainer bookings under concurrent transactions. |
| TO04 | Support large-scale historical data storage and efficient reporting. |
| TO05 | Reduce the computational cost of loyalty calculations. |
| TO06 | Maintain accurate historical employee assignment records. |
| TO07 | Develop a web application integrated with REST APIs and SQL Server. |
| TO08 | Evaluate database performance before and after optimization. |

### 2.3. Performance and Validation Targets

The following targets will be evaluated during
the implementation and testing phases.

| Metric | Target |
|---|---|
| Number of branches | 12 |
| Membership access verification | Less than 50 ms |
| Peak-hour check-ins | More than 10,000 within 3 hours |
| Monthly check-in records | More than 300,000 |
| Duplicate active PT bookings | 0 |
| Minimum records in selected benchmark tables | 70,000 per table |
| Reporting accuracy | Matches verified source data |
| Loyalty calculation accuracy | Matches reference calculations |
| Employee assignment accuracy | Matches historical assignment periods |

All performance targets must be validated through
reproducible experiments and documented test results.
## 3. Project Scope

The FitLife Hub project focuses on developing
a centralized web-based management system
for a fitness chain consisting of 12 branches.

The project covers business operations,
database management, transaction processing,
and performance optimization.

### 3.1. In Scope

#### User Authentication and Authorization

- User registration, login, and logout
- Role-based access control
- Branch-level access restrictions

#### Branch and Member Management

- Branch information management
- Member profile management
- Membership registration and renewal
- Membership suspension and expiration tracking

#### Check-in and Booking Management

- Member check-in and check-out
- Membership eligibility verification
- Personal trainer appointment scheduling
- Booking cancellation
- Concurrent booking conflict prevention

#### Sales and Inventory Management

- Product management
- Branch-level inventory tracking
- Invoice creation and management
- Invoice detail management

#### Payment Management

- Cash payment recording
- VNPay Sandbox integration
- Simulated card payments
- Payment status tracking
- Payment result verification
- Duplicate payment processing prevention

#### Loyalty Management

- Loyalty point accumulation
- Membership tier management
- Silver, Gold, and Platinum classification
- Loyalty transaction history

#### Human Resource Management

- Employee information management
- Employee transfer history
- Trainer performance tracking
- Salary and commission calculations

#### Dashboard and Reporting

- Revenue statistics
- Member attendance statistics
- Inventory reports
- Trainer performance reports
- Branch performance comparison
- Membership expiration reports

#### Database Management and Optimization

- Relational database design
- Database normalization
- Data integrity constraints
- Stored procedures and triggers
- Indexing and partitioning
- Transaction management
- Concurrency control
- Performance benchmarking

### 3.2. Out of Scope

The following features are excluded from
the initial version of the project:

- Real financial transactions
- Physical access control hardware integration
- Facial recognition systems
- Native Android and iOS applications
- Biometric attendance devices
- Full enterprise accounting systems
- Wearable fitness device integration

### 3.3. Project Constraints

- The project is developed by an individual developer.
- The system uses synthetic data for testing.
- Payment integration uses the VNPay Sandbox environment.
- The primary database management system is SQL Server.
- The application is designed for web browsers.
- Performance results depend on the testing environment.