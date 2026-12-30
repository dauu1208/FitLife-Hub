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
## 4. System Actors

### 4.1. Actor Identification

FitLife Hub interacts with seven user roles and
one external payment system.

Each actor has specific responsibilities,
permissions, and data access restrictions.

| Actor ID | Actor Name | Actor Type | Data Scope |
|---|---|---|---|
| AC01 | Member | Customer | Personal data |
| AC02 | Personal Trainer | Employee | Personal and assigned training data |
| AC03 | Receptionist | Employee | Branch service operations |
| AC04 | Sales Staff | Employee | Branch sales and inventory |
| AC05 | Branch Manager | Management | Assigned branch |
| AC06 | Company Management | Management | System-wide business data |
| AC07 | System Administrator | Administrator | Technical administration |
| AC08 | VNPay | External System | Related payment transactions |

#### AC01 - Member

- Register and manage a personal account.
- View and update personal information.
- Purchase and renew memberships.
- View membership expiration dates.
- Request membership suspension.
- Book and cancel personal training sessions.
- View available trainer schedules.
- Make payments.
- View personal payment and attendance history.
- View loyalty points and membership tier.
- Submit trainer reviews.

#### AC02 - Personal Trainer

- View personal work schedules.
- Submit shift registration requests.
- Request shift changes.
- View assigned member appointments.
- Confirm completed training sessions.
- View personal salary and commissions.
- View member feedback and ratings.

#### AC03 - Receptionist

- Register new members.
- Search and verify member information.
- Process member check-in and check-out.
- Verify membership eligibility.
- Assist with membership registration and renewal.
- Assist with personal trainer bookings.
- Process membership suspension requests.
- View personal work schedules and salary.
- Submit shift change requests.

#### AC04 - Sales Staff

- Search products and check inventory.
- Create sales invoices.
- Record cash payments.
- Initiate electronic payments.
- View authorized sales transaction history.
- Generate branch inventory reports.
- View personal work schedules and salary.
- Submit shift change requests.

#### AC05 - Branch Manager

- Manage branch employees.
- Approve or reject shift requests.
- Approve or reject leave requests.
- Monitor branch revenue.
- Monitor member attendance.
- Manage inventory and stock receipts.
- Review trainer performance.
- Generate branch-level reports.
- Review authorized employee compensation data.

#### AC06 - Company Management

- Monitor system-wide business performance.
- Compare revenue across all branches.
- Analyze membership and sales statistics.
- Manage employee transfers between branches.
- Approve salary adjustments.
- Review commission calculations.
- Monitor membership tier distribution.
- Generate company-level reports.

#### AC07 - System Administrator

- Manage system accounts.
- Manage authorized role assignments.
- Monitor system health.
- Review authorized system and audit logs.
- Manage technical configurations.
- Support account recovery.
- Investigate technical errors.

#### AC08 - VNPay

- Receive payment requests.
- Provide payment processing services.
- Process sandbox payment transactions.
- Notify the backend of payment results.
- Redirect customers to the application.
### 4.2. Role Permission Matrix

FitLife Hub uses Role-Based Access Control (RBAC)
combined with data scope restrictions.

Access permissions are defined according to the
responsibilities of each user role.

#### Permission Legend

| Code | Description |
|---|---|
| O | Own data |
| A | Assigned data |
| B | Branch-level data |
| G | System-wide data |
| - | Access denied |

#### Role Abbreviations

| Code | Role |
|---|---|
| MEM | Member |
| PT | Personal Trainer |
| REC | Receptionist |
| SAL | Sales Staff |
| BM | Branch Manager |
| CM | Company Management |
| ADM | System Administrator |

#### Permission Matrix

| Function | MEM | PT | REC | SAL | BM | CM | ADM |
|---|---|---|---|---|---|---|---|
| View personal profile | O | O | O | O | O | O | O |
| Update personal profile | O | O | O | O | O | O | O |
| View membership | O | - | B | - | B | G | - |
| Register members | - | - | B | - | B | - | - |
| Purchase membership | O | - | B | - | - | - | - |
| Request membership suspension | O | - | B | - | - | - | - |
| Process check-in | - | - | B | - | B | - | - |
| Process check-out | - | - | B | - | B | - | - |
| View attendance history | O | - | B | - | B | G | - |
| Create PT booking | O | - | B | - | - | - | - |
| Cancel PT booking | O | - | B | - | B | - | - |
| View PT appointments | O | A | B | - | B | - | - |
| Complete training session | - | A | - | - | - | - | - |
| Submit trainer review | O | - | - | - | - | - | - |
| View trainer ratings | - | O | - | - | B | G | - |
| View products | G | - | - | B | B | G | - |
| View inventory | - | - | - | B | B | G | - |
| Receive stock | - | - | - | - | B | - | - |
| Adjust inventory | - | - | - | - | B | - | - |
| Create retail invoices | - | - | - | B | B | - | - |
| View invoices | O | - | B | B | B | G | - |
| Initiate online payment | O | - | - | B | - | - | - |
| Record cash payment | - | - | - | B | B | - | - |
| View payment history | O | - | - | B | B | G | - |
| View loyalty points | O | - | B | - | B | G | - |
| View work schedules | - | O | O | O | B | G | - |
| Request shift changes | - | O | O | O | - | - | - |
| Approve shift changes | - | - | - | - | B | - | - |
| View salary | - | O | O | O | B | G | - |
| Approve salary adjustments | - | - | - | - | - | G | - |
| View commissions | - | O | - | - | B | G | - |
| Transfer employees | - | - | - | - | - | G | - |
| View revenue reports | - | - | - | - | B | G | - |
| Compare branches | - | - | - | - | - | G | - |
| Manage user accounts | - | - | - | - | - | - | G |
| Manage technical settings | - | - | - | - | - | - | G |
| View technical logs | - | - | - | - | - | - | G |

#### Access Control Rules

- All protected operations require authentication.
- The backend must validate permissions for every request.
- Members can only access their own private records.
- Trainers can only access authorized training information.
- Branch employees are restricted to authorized operations.
- Branch managers can access authorized data within their branch.
- Company management can access authorized business data
  across all branches.
- System administrators cannot directly modify financial records.
- System administrators cannot grant themselves business privileges.
- Sensitive operations must be recorded in audit logs.
- Access is denied unless explicitly granted.

VNPay is an external service and is excluded from
the interactive user role matrix.
## 5. Functional Requirements

This section describes the functional requirements
of each business module.

Each requirement identifies the responsible actors,
expected system behavior and acceptance criteria.
### 5.1. M01 – Branch Management

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M01-01 | AC01–AC06 | List the 12 configured branches and filter them by name or service. | A Yoga filter returns only branches offering Yoga. With no matches, the system shows an empty result. |
| FR-M01-02 | AC01–AC06 | Show the selected branch code, name, address, phone, business hours, services and amenities. | Selecting CN01 shows CN01 details and no internal payroll or revenue data. |
| FR-M01-03 | AC05, AC06 | Update branch contact details, capacity and daily opening hours within the authorized scope. | A CN01 manager can save 06:00–22:00 for CN01. Invalid hours or a change to CN02 are rejected without changing stored data. |
| FR-M01-04 | AC05, AC06 | Maintain the services and amenities offered by an authorized branch. | Adding Yoga twice to CN01 produces one entry and does not change CN02. |
### 5.3. M03 – Membership Management
| Search member profiles for service | - | - | B | - | B | - | - |
| View packages | G | G | G | - | B | G | - |
| Maintain the package catalog | - | - | - | - | - | G | - |
| Renew membership | O | - | B | - | - | - | - |
| Review membership suspension | - | - | - | - | B | - | - |