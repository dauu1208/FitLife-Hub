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
| View branch directory | G | G | G | G | G | G | - |
| Update branch details and services | - | - | - | - | B | G | - |
| View membership | O | - | B | - | B | G | - |
| Register members | - | - | B | - | B | - | - |
| Search member profiles for service | - | - | B | - | B | - | - |
| View packages | G | G | G | - | B | G | - |
| Maintain the package catalog | - | - | - | - | - | G | - |
| Purchase membership | O | - | B | - | - | - | - |
| Renew membership | O | - | B | - | - | - | - |
| Request membership suspension | O | - | B | - | - | - | - |
| Review membership suspension | - | - | - | - | B | - | - |
| Verify eligibility at service branch | - | - | B | - | B | - | - |
| Process check-in | - | - | B | - | B | - | - |
| Process check-out | - | - | B | - | B | - | - |
| View attendance history | O | - | B | - | B | G | - |
| View bookable PT slots | G | - | B | - | - | - | - |
| Create PT booking | O | - | B | - | - | - | - |
| Cancel PT booking | O | - | B | - | B | - | - |
| View PT appointments | O | A | B | - | B | - | - |
| Complete training session | - | A | - | - | - | - | - |
| Submit trainer review | O | - | - | - | - | - | - |
| View trainer ratings | O | O | - | - | B | G | - |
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
| Manage permitted role assignments | - | - | - | - | - | - | G |
| View system health | - | - | - | - | - | - | G |
| Manage technical settings | - | - | - | - | - | - | G |
| View technical logs | - | - | - | - | - | - | G |

#### Access Control Rules

- All protected operations require authentication.
- A prospective member may register online. Only authorized staff use the desk enrollment function listed as "Register members".
- A member can see available PT slots across the chain. Staff schedules stay private.
- Members can read the reviews they submitted. Trainers can read the ratings they received.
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

### 4.3. Website Role Mapping

Each signed-in user sees the workspace for their active role.
The backend checks both the requested action and the data scope.

| Actor | Proposed route | Main screens |
|---|---|---|
| AC01 Member | /member | Branches, memberships, bookings, visits, payments, points and reviews |
| AC02 Personal Trainer | /trainer | Shifts, assigned sessions, attendance confirmation, ratings and personal earnings |
| AC03 Receptionist | /reception | Member lookup, enrollment, renewals, check-in, check-out and booking assistance |
| AC04 Sales Staff | /sales | Point of sale, products, inventory, invoices, payments and stock reports |
| AC05 Branch Manager | /branch | Branch details, staff, approvals, inventory and branch reports |
| AC06 Company Management | /management | Branch directory, catalogs, comparisons, transfers and compensation |
| AC07 System Administrator | /admin | Accounts, permitted role assignments, system health and technical logs |

Staff can access their own authorized work and pay information.
AC08 VNPay exchanges payment information with the backend.
It has no interactive dashboard in FitLife Hub.

## 5. Functional Requirements

This section describes the functional requirements
of each business module.

Each requirement identifies the responsible actors,
expected system behavior and acceptance criteria.
Actor IDs follow section 4.1. Permissions and data scopes follow section 4.2.
"Prospective member" identifies a visitor during enrollment. Automated actions identify the module that triggers them.

### 5.0. Shared Account and Access Functions

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-AUTH-01 | Prospective member | Register a member account using a unique login identifier. | A duplicate identifier creates no second account. Registration alone grants no gym access. |
| FR-AUTH-02 | AC01–AC07 | Sign in and open an authorized workspace. | An active receptionist reaches the reception workspace. A disabled account cannot sign in. |
| FR-AUTH-03 | AC01–AC07 | Sign out and end the current session. | Reopening a protected page requires a valid session. |
| FR-AUTH-04 | AC07 | Manage accounts and permitted role assignments and log administrative changes. | An administrator cannot grant themselves a business role. |
| FR-AUTH-05 | AC07 | View system health and permitted technical audit records. | A support user can inspect a recorded fault without viewing payroll or revenue. |

### 5.1. M01 – Branch Management

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M01-01 | AC01–AC06 | List the 12 configured branches and filter them by name or service. | A Yoga filter returns only branches offering Yoga. With no matches, the system shows an empty result. |
| FR-M01-02 | AC01–AC06 | Show the selected branch code, name, address, phone, business hours, services and amenities. | Selecting CN01 shows CN01 details and no internal payroll or revenue data. |
| FR-M01-03 | AC05, AC06 | Update branch contact details, capacity and daily opening hours within the authorized scope. | A CN01 manager can save 06:00–22:00 for CN01. Invalid hours or a change to CN02 are rejected without changing stored data. |
| FR-M01-04 | AC05, AC06 | Maintain the services and amenities offered by an authorized branch. | Adding Yoga twice to CN01 produces one entry and does not change CN02. |

### 5.2. M02 – Member Management

A member profile identifies a person across all branches. A member may have a profile before creating an online account or buying a package.

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M02-01 | Prospective member, AC03, AC05 | Create a profile online or at an authorized desk. Assign a unique member code and record the name, phone, email, national ID, gender, date of birth, registration date and creator. Use synthetic data for the demo. | A receptionist enrolls HV002 at CN01. The profile records who created it and grants no gym access on its own. |
| FR-M02-02 | AC03, AC05 | Look up a member by code or phone for an authorized service request. Show only the information needed at the desk. | An exact code returns the matching profile. An unknown code returns no results. |
| FR-M02-03 | AC01 | Allow members to view their own profile and update permitted contact details. | HV002 can edit their own contact details. An attempt to edit HV003 is denied and leaves HV003 unchanged. |
| FR-M02-04 | AC01, AC03, AC05, AC06 | Show memberships and visit history within the scope defined in section 4.2. | HV002 sees their own visits across branches. A receptionist at CN01 cannot see the visit history at CN02. |
| FR-M02-05 | Prospective member | Link a new account to an existing unlinked profile only after successful verification through a contact method already on file. Never replace an existing link during registration. | After verification, HV002 sees both prior purchases under the same member code. An invalid or expired code leaves the profile unlinked and reveals no purchase history. |

### 5.3. M03 – Membership Management

A package describes an offer. A membership records one member's purchase of that offer for a specific period. A member may hold several memberships at the same time.

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M03-01 | AC06 | Maintain package codes, names, service types, durations, included PT sessions, prices and eligible branches. | Changing the catalog price of a six-month Gym package leaves earlier invoice prices unchanged. |
| FR-M03-02 | AC01, AC03 | Select an eligible package and create a pending membership linked to the member and the corresponding invoice line. | When HV002 orders Yoga, the existing Gym membership remains unchanged. The pending Yoga order grants no access. |
| FR-M03-03 | System via M05 | Grant access only after full payment is confirmed and the membership period has started. Process repeated confirmations for the same purchase only once. | Partial payment grants no access. A fully paid future membership stays scheduled. A repeated confirmation creates no extra membership or PT sessions. |
| FR-M03-04 | AC01, AC03 | Create a new period for each renewal and preserve the previous period. For an active membership, start the renewal when the current period ends. | A renewal paid on 20 June for a period ending at 00:00 on 1 July starts at 00:00 on 1 July. Both periods remain in the history. |
| FR-M03-05 | AC01, AC03, AC05 | Let a member or receptionist request suspension of a specific membership. The authorized branch manager approves or rejects the request. | An approved Gym suspension blocks that membership during the approved interval. Yoga remains available if eligible. A rejected request changes neither membership. |
| FR-M03-06 | AC01, AC03, AC05, AC06 | Show each membership's start, expiry, status, eligible branches and remaining PT sessions where applicable, within the actor's scope. | At the expiry time, the expired Gym membership stops qualifying for entry. Another active membership can still qualify if it covers the requested service and branch. |

For this version, the start time is inclusive and the expiry time is exclusive. A suspension blocks use only during the approved interval and does not automatically extend the expiry time.

### 5.4. M04 – Check-in and Booking Management

A visit records actual attendance at a branch. A PT booking reserves a trainer and one session from a member's package. Booking a session alone does not create a visit.

#### 5.4.1. Check-in and check-out

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M04-01 | AC03, AC05 | At the service branch, check whether any fully paid membership covers the requested service, branch and entry time. Exclude suspended periods. Return the decision and reason without disclosing another branch's sales history. | A Gym membership bought at CN01 that covers CN02 allows entry at CN02. At the exact expiry time, deny Gym access if the only other valid membership is Yoga-only. |
| FR-M04-02 | AC03, AC05 | For an eligible member with no open visit across the chain, create one visit with a unique ID, member, qualifying membership, branch, entry time and gate or device. Leave the exit time empty. | Two simultaneous scans for HV002 produce one open visit. A denied scan creates no successful visit. |
| FR-M04-03 | AC03, AC05 | Record the exit time on the open visit at the same branch. Reject an exit before entry or a second exit for the same visit. | Entry at 17:00 and exit at 18:15 produce one 75-minute visit. A second exit leaves the original time unchanged. A later entry creates a new visit. |

#### 5.4.2. Personal training bookings

For the first release, all branches use the same fixed 60-minute slots starting on the hour. Each confirmed booking reserves one PT session. Available sessions equal the total allowance minus completed sessions and current reservations.

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M04-04 | AC01, AC03 | Show available PT slots by branch, date and trainer. A slot must fall entirely within an approved shift at that branch and have no confirmed booking for that trainer. | For an approved 17:00–20:00 shift at CN02 with 18:00–19:00 taken, show only 17:00 and 19:00. An unapproved shift offers no slots. |
| FR-M04-05 | AC01, AC03 | At confirmation, recheck the approved slot, trainer and member availability across branches, package eligibility for the slot and available PT sessions. Confirm the booking and reserve one session together, or do neither. | If HV001 and HV002 compete for PT01 at 18:00 on the same date, exactly one succeeds. The other receives a conflict and keeps all available sessions. A retry of the same request cannot reserve a second session. |
| FR-M04-06 | AC01, AC03, AC05 | Allow authorized cancellation of a confirmed booking before its start. Keep the cancelled record and release the slot and reserved session once. | After a valid cancellation, another member can book that slot. Repeating the cancellation releases no extra session. |
| FR-M04-07 | AC02 | Allow only the assigned trainer to mark a delivered, confirmed session as completed. Convert the reservation into one used session and record one commission event with the trainer, branch and session time for M08. | With one reservation and two sessions available before completion, two remain available afterward. A repeated confirmation causes no extra deduction or commission. |
| FR-M04-08 | AC01, AC02, AC05, AC06 | Allow a member to review their own completed booking once. Restrict rating visibility to the member's own reviews, the trainer's own ratings and authorized management scopes. | HV002 can review their completed session. HV001 cannot review it. A cancelled booking cannot receive a review. |
