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
- Employee assignment and transfer history
- Employee position management
- Work shift registration and scheduling
- Shift change requests and approvals
- Leave requests and approvals
- Trainer performance tracking
- Base salary history management
- Trainer commission calculations
- Monthly payroll calculations
- Employee compensation history

#### Dashboard and Reporting

- Branch-level operational dashboards
- Company-wide management dashboards
- Daily, monthly, quarterly and annual revenue statistics
- Payment collection reports
- Member attendance statistics
- Hourly check-in and occupancy reports
- Best-selling product and package reports
- Inventory reports
- Trainer performance reports
- Branch performance comparisons
- Membership expiration reports
- Inactive member reports
- Loyalty tier distribution reports
- Employee compensation reports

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
- Submit personal leave requests.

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
- Submit personal leave requests.
- Submit shift registration requests.

#### AC04 - Sales Staff

- Search products and check inventory.
- Create sales invoices.
- Record cash payments.
- Initiate electronic payments.
- View authorized sales transaction history.
- Generate branch inventory reports.
- View personal work schedules and salary.
- Submit shift change requests.
- Submit personal leave requests.
- Submit shift registration requests.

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
| Cancel unpaid retail orders | - | - | - | - | B | - | - |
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
| Record simulated card payments | - | - | - | B | B | - | - |
| Maintain the product catalog | - | - | - | - | - | G | - |
| Generate inventory reports | - | - | - | B | B | G | - |
| View current loyalty tier | O | - | B | - | B | G | - |
| View own loyalty transaction history | O | - | - | - | - | - | - |
| View tier distribution | - | - | - | - | - | G | - |
| Manage employee profiles | - | - | - | - | B | G | - |
| Submit shift registration | - | O | O | O | - | - | - |
| Decide shift registration requests | - | - | - | - | B | - | - |
| Request leave | - | O | O | O | - | - | - |
| Approve or reject leave | - | - | - | - | B | - | - |
| View branch assignment history | - | - | - | - | B | G | - |
| View trainer performance reports | - | - | - | - | B | G | - |
| View management dashboard | - | - | - | - | B | G | - |
| View hourly attendance and occupancy | - | - | - | - | B | G | - |
| View product and package rankings | - | - | - | - | B | G | - |
| View expiring memberships and inactive members | - | - | - | - | B | G | - |
| Maintain commission policies | - | - | - | - | - | G | - |
| Finalize monthly payroll | - | - | - | - | - | G | - |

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
| FR-M04-09 | AC01, AC02, AC03, AC05 | List PT appointments by date and status. Members see their own bookings, trainers see assigned bookings, and receptionists and branch managers see bookings at their branch. | HV002 sees their own booking with PT01. PT02 cannot see it. A CN01 receptionist cannot list CN02 bookings. |

### 5.5. M05 – Sales and Payment Management

An invoice records a sale. Each invoice detail records one package or product line at its selling price. Each payment records one attempt to collect money for that invoice. All amounts below are in VND.

#### 5.5.1. Invoices and item lines

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M05-01 | AC01, AC03, AC04, AC05 | Generate a membership invoice for a member purchase or receptionist-assisted enrollment. Sales staff and branch managers can issue retail invoices at their branch. Record the member, branch, creator, issue time and item lines. | At CN01, receptionist NV003 enrolls HV002 in Gym and Yoga. HD001 has one creator and two separate lines. Each pending membership links to its own line. |
| FR-M05-02 | System | Calculate each line from quantity and the unit price at sale time. Apply eligible discounts once and retain those prices and discounts on the invoice. | Gym at 1,500,000 plus Yoga at 1,200,000 less a 200,000 invoice discount gives a total of 2,500,000. Later price changes leave HD001 unchanged. |

#### 5.5.2. Payment attempts and confirmation

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M05-03 | AC04, AC05 | At the authorized branch, record each cash or simulated card attempt with its invoice, amount, method, operator, time and result. Keep unsuccessful attempts in the history. | NV004 receives 500,000 in cash for HD001. A simulated card attempt for 2,000,000 fails. The collected amount remains 500,000 and the invoice creator remains NV003. |
| FR-M05-04 | AC01, AC04, AC08 | Create a pending VNPAY Sandbox attempt with its own unique reference and expected amount. Redirect the customer to VNPAY. The return page displays the current result without changing payment records. | P03 requests the remaining 2,000,000 for HD001. If the browser returns before confirmation, the page shows that confirmation is pending. |
| FR-M05-05 | AC08, System | Verify the IPN signature, merchant, attempt reference, expected amount and gateway result. Record a verified outcome once. Ignore duplicate effects and flag invalid or conflicting notifications for review. | An amount mismatch leaves P03 pending. A verified success for 2,000,000 settles P03 even if the browser is closed. A repeated IPN creates no new payment. |

#### 5.5.3. Invoice balance and history

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M05-06 | System | Count only successful payments. Update the balance and invoice status together. When an invoice first becomes paid, notify M03 for purchased memberships, M06 for sold products and M07 for eligible rewards once. | After P03 succeeds, HD001 has a zero balance. Gym starts today and becomes Active. Yoga starts next month and remains Scheduled. Repeated confirmation grants no extra benefits. |
| FR-M05-07 | AC01, AC03, AC04, AC05, AC06 | Members can view their own invoices and payment history. Receptionists can view invoice summaries at their branch without access to payment attempts. Sales staff and branch managers can view both at their branch. Company management can view both across branches. | A CN01 receptionist can see the total, balance and status of HD001 but cannot list its payment attempts. HV003 and CN02 sales staff cannot view HD001. |

#### 5.5.4. Rules for the first release

- One invoice can have multiple payments. The invoice is Unpaid before any successful collection, PartiallyPaid after a partial collection and Paid when the total is covered.
- Reject a new payment request if its amount is zero, negative or greater than the remaining balance. Allow at most one unresolved payment attempt per invoice. If the browser times out, keep the attempt pending for verification with the provider before allowing another payment.
- A new attempt after a confirmed failure gets a new payment reference. A repeated notification for an existing attempt reuses that attempt. Concurrent confirmations must preserve the same balance as a single confirmation.
- For a membership invoice with several lines, all lines wait for full invoice payment. M03 applies the start date of each package separately.
- Preserve the original invoice and payment history. Staff cannot overwrite a paid invoice. Refer errors to the branch manager for review. Refunds and post-payment adjustments are outside this first release.

#### 5.5.5. Integration Reference
- [VNPAY Sandbox Documentation](https://sandbox.vnpayment.vn/apis/docs/thanh-toan-pay/pay.html)

### 5.6. M06 – Inventory Management

The inventory management module manages product information,
branch-level stock quantities, stock reservations and inventory
movements across all 12 branches.

Each product has one catalog entry. Each branch that carries
the product maintains its own stock record.

A product line on a retail invoice uses inventory from
the branch that issued the invoice.

#### 5.6.1. Product Catalog and Branch Stock

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M06-01 | AC06 | Maintain unique product codes, names, categories and current selling prices. Preserve the price recorded on each previous invoice line. | Creating a second product with code SP01 is rejected. Changing the current price of SP01 leaves past sales unchanged. |
| FR-M06-02 | AC01, AC04, AC05, AC06 | Show product names and prices. Show stock quantities only to authorized staff within their permitted scope. | A member sees the price of SP01. Sales staff at CN01 can see the quantity at CN01 but cannot see the quantity at CN02. |
| FR-M06-03 | AC05 | Receive stock or record a justified adjustment for the assigned branch. Keep the product, branch, quantity change, reason, time and operator. An adjustment cannot reduce stock below the reserved quantity. | Receiving 10 units at CN01 increases its stock from 5 to 15. CN02 stays unchanged. An adjustment to 1 unit while 2 are reserved is rejected. |

#### 5.6.2. Stock Reservations and Sales

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M06-04 | System via M05 | On retail order confirmation, check and reserve the available units for all product lines together. If any line lacks stock, reject the order without changing any reservation. Prevent concurrent orders from reserving the same unit. | With 5 bottles on hand and 2 reserved, a new request for 4 is rejected. If two orders compete for the last available bottle, exactly one succeeds. |
| FR-M06-05 | System via M05 | When the invoice becomes fully paid, deduct the held quantity from both on-hand and reserved stock exactly once per product line. Release an unpaid reservation on valid cancellation or expiry. Keep the invoice line reference for each change. | Selling 2 reserved bottles changes on-hand stock from 5 to 3 and reserved stock from 2 to 0. A duplicate payment notification leaves those values unchanged. Cancelling the unpaid order instead leaves 5 on hand and 0 reserved. |

#### 5.6.3. Inventory Reporting

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M06-06 | AC04, AC05, AC06 | Report on-hand, reserved and available quantities by product and branch. Match closing balances to the recorded movements. Restrict branch staff to their own branch and allow company management to compare branches. | With 5 bottles on hand and 2 reserved at CN01 and 8 on hand and none reserved at CN02, the company report shows 11 available. CN01 staff see only the 3 available at CN01. |

#### 5.6.4. Inventory Quantity Definitions

| Attribute | Description |
|---|---|
| QuantityOnHand | The physical quantity currently held at a branch. |
| ReservedQuantity | The quantity reserved for confirmed orders that have not yet been completed. |
| AvailableQuantity | The quantity that remains available for new orders. |

The available quantity is calculated using the following formula.

`AvailableQuantity = QuantityOnHand - ReservedQuantity`

#### 5.6.5. Business Rules

- Each product must have a unique product code.
- Each branch maintains independent stock records.
- Each branch and product combination must be unique.
- Inventory quantities cannot be negative.
- Reserved quantity cannot exceed the physical quantity.
- Stock reservations must prevent overselling.
- A reservation reduces the available quantity.
- Physical stock is deducted when the sale is completed.
- An unpaid order may release its reservation only when
  cancellation or expiry is confirmed and no payment
  remains unresolved.
- A failed payment attempt alone does not cancel the order.
- Reservations remain active while payment is pending
  or the invoice is partially paid.
- Unresolved payment cases must be referred to
  the branch manager.
- Duplicate payment notifications must not cause
  duplicate stock deductions.
- Every stock movement must be recorded for auditing.
- Inventory movements apply only to product lines.
- Selling a membership alone does not change inventory.

#### 5.6.6. Stock Movement Types

| Movement Type | Description |
|---|---|
| Receipt | Records incoming inventory at a branch. |
| Reservation | Reserves available inventory for an order. |
| Release | Releases a previously reserved quantity. |
| Sale | Deducts inventory after successful sale completion. |
| Adjustment | Corrects inventory discrepancies with an authorized reason. |

Each stock movement must record the product, branch,
movement type, quantity changes, transaction time,
responsible operator or system process and related
business reference when applicable.

### 5.7. M07 – Loyalty Management

The loyalty management module manages reward points,
membership tiers and eligible spending across all 12 branches.

Members earn points on fully paid invoices.
The current membership tier depends on eligible spending
over the last 12 months.

The points balance and membership tier are tracked separately.

#### 5.7.1. Loyalty Points and Transaction History

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M07-01 | System via M05 | Award one point per full 100,000 VND of eligible invoice value when the invoice first becomes Paid. Count each invoice once, even under concurrent retries. | HD001 earns 25 points on 2,500,000 VND. Partial payments earn no points. Repeated confirmation adds no points or spending. |
| FR-M07-02 | AC01, AC03, AC05, AC06 | Show the current points balance and membership tier within the scope defined in section 4.2. | HV002 can see their own balance and tier. HV003 cannot see the balance or tier of HV002. |
| FR-M07-03 | System, AC01 | Record the member, invoice, point change, transaction time and reason for each award. Members can view their own loyalty transaction history. | HV002 sees one entry for HD001 with a change of +25, even if the invoice was paid in two installments. |

#### 5.7.2. Membership Tier Management and Reporting

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M07-04 | System | Recalculate the membership tier after full payment and when spending leaves the rolling 12-month window, even without a new purchase. Record the previous tier, new tier and effective time of each change. | A spending decrease from 5,500,000 to 2,500,000 VND moves the member from Gold to Silver. The points balance stays unchanged. |
| FR-M07-05 | AC06 | Report the number and percentage of members in each current membership tier across all branches. Count each member once. | Among 100 members, 60 Silver, 30 Gold and 10 Platinum represent 60%, 30% and 10%. |

#### 5.7.3. Loyalty Point Calculation Rules

- Members earn one reward point for every full 100,000 VND
  of eligible spending.
- Eligible spending is calculated from the invoice total
  after discounts.
- Eligible purchases include membership packages and products.
- Points are rounded down separately for each invoice.
- Unused monetary remainders are not carried forward
  to another invoice.
- Points are awarded only when the invoice becomes fully paid.
- Failed and pending payment attempts do not generate points.
- Partially paid invoices do not generate points.
- Award points at most once per eligible invoice.
- Duplicate payment notifications must not generate
  duplicate loyalty points.
- All loyalty transactions must be traceable to their
  original business references.
- Point redemption and point expiration are outside
  the scope of the first release.

The reward point calculation is defined as follows.

`EarnedPoints = FLOOR(EligibleAmount / 100000)`

| Eligible Amount (VND) | Earned Points |
|---:|---:|
| 50,000 | 0 |
| 100,000 | 1 |
| 250,000 | 2 |
| 850,000 | 8 |
| 1,500,000 | 15 |
| 2,500,000 | 25 |

#### 5.7.4. Membership Tier Classification

Membership tiers are determined by eligible spending
within a rolling 12-month period.

The following thresholds are proposed for the first release
and can be configured according to business policies.

| Tier | Minimum Spending (VND) | Maximum Spending (Exclusive) |
|---|---:|---:|
| Silver | 0 | 5,000,000 |
| Gold | 5,000,000 | 10,000,000 |
| Platinum | 10,000,000 | No upper limit |

- New members start with the Silver tier and zero points.
- Membership tier classification uses eligible spending
  rather than the current reward point balance.
- The full eligible invoice amount contributes to tier spending,
  including amounts below 100,000 VND.
- Spending is aggregated across all branches.
- The payment date is the date on which the invoice
  first becomes fully paid.
- All business dates are evaluated in Vietnam local time.
- For a given evaluation date, eligible payment dates must
  be later than the date 12 calendar months earlier
  and no later than the evaluation date.
- Membership tiers must be updated after eligible purchases.
- Membership tiers must also be updated when historical
  spending leaves the rolling 12-month period.
- Every membership tier change must be recorded.
- A membership tier downgrade does not automatically
  reduce the reward point balance.

#### 5.7.5. Loyalty Data Consistency

The system must maintain consistency between invoices,
loyalty transactions, point balances and membership tiers.

- Each member must have one loyalty account.
- The loyalty point balance must match the recorded
  loyalty transactions.
- Eligible spending must match the corresponding
  fully paid invoice amounts within the evaluation period.
- Concurrent payment confirmations must not create
  duplicate loyalty transactions.
- A failed database operation must not leave partially
  updated loyalty records.
- Historical loyalty transactions must remain available
  for auditing and verification.

#### 5.7.6. Performance Considerations

The loyalty management module must support efficient
point accumulation and membership tier calculation
as transaction volume increases.

The proposed optimization approach includes:

- Maintaining the current loyalty point balance.
- Maintaining the current membership tier.
- Aggregating eligible spending by member and business date.
- Incrementally updating eligible spending after payment.
- Removing expired spending from the rolling calculation.
- Avoiding repeated aggregation of the entire invoice
  history during checkout.
- Comparing optimized results with reference calculations
  based on original invoice records.

Performance improvements will be evaluated through
reproducible benchmark tests during the physical
database design and implementation phases.

#### 5.7.7. Acceptance Scenario

Assume that member HV002 has the following two fully
paid invoices and no other loyalty transactions.

| Full Payment Date | Invoice ID | Eligible Amount (VND) | Points Earned |
|---|---|---:|---:|
| 2025-12-31 | HD000 | 3,000,000 | 30 |
| 2026-12-30 | HD001 | 2,500,000 | 25 |

The expected membership tier classification is shown below.

| Evaluation Date | Eligible Spending (VND) | Points Balance | Current Tier |
|---|---:|---:|---|
| 2026-12-30 | 5,500,000 | 55 | Gold |
| 2026-12-31 | 2,500,000 | 55 | Silver |

The first invoice leaves the rolling 12-month period
on December 31, 2026.

The membership tier changes from Gold to Silver,
while the accumulated reward points remain unchanged.

### 5.8. M08 – Human Resource Management

The Human Resource Management module manages employee
information, work schedules, leave requests, branch assignments,
salary history, trainer commissions and employee performance
across all 12 branches.

Historical reports use the employee assignment and compensation
policies that were effective when the work occurred.

#### 5.8.1. Employee Profiles, Work Shifts and Leave Management

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M08-01 | AC05, AC06 | Maintain employee codes, names, phone numbers, positions and employment status within the authorized scope. Derive the current branch from assignment history. | A CN01 manager can edit a CN01 employee's phone number but cannot transfer the employee or edit a CN02 profile. |
| FR-M08-02 | AC02, AC03, AC04 | View personal shifts, register for a shift, request a change or request leave. Staff can edit their own pending requests only. | PT01 requests a change to an approved shift. The original shift stays in effect while the request is pending. |
| FR-M08-03 | AC05 | Approve or reject requests for the assigned branch. Check assignments, overlapping shifts, approved leave and existing bookings. Record who decided and when. | A manager cannot approve leave that conflicts with a confirmed PT booking until the conflict is resolved. Rejecting the request preserves the original shift. |

#### 5.8.2. Employee Transfers, Salaries and Commissions

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M08-04 | AC06 | Transfer an employee by ending the old assignment and starting the new one at the same effective time. Save both changes together and reject overlapping assignments. | PT01 moves from CN01 to CN02 at 00:00 on 16 January. At that instant only CN02 is valid. A failed transfer leaves the original assignment unchanged. |
| FR-M08-05 | AC06, System | Record approved base salary changes with effective dates. Calculate monthly earnings using the applicable salary and eligible commissions. Preserve finalized payroll periods. | A raise effective on 1 February leaves the January salary unchanged. A January transfer does not create a second monthly base salary. |
| FR-M08-06 | System via M04 | Use the completed session's start time to identify the trainer's assignment and applicable commission rate. Record the booking, trainer, assignment, branch, rate and commission amount once. | A session taught on 15 January at CN01 still belongs to CN01 if confirmed on 17 January. Repeating the confirmation creates no second commission. |
| FR-M08-07 | AC02, AC03, AC04, AC05, AC06 | Let staff view their own salary and trainers view their own commissions. Restrict managers to authorized branch records. Company management can review all branches. | A CN01 manager sees only the CN01 portion of PT01's commissions. PT01 sees their own earnings across both branches. AC07 cannot view payroll. |

#### 5.8.3. Trainer Performance Management

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-M08-08 | AC05, AC06 | Report completed sessions, submitted ratings and average rating by trainer, branch and period. Exclude cancelled sessions and ignore missing ratings in the average. | Three completed sessions with ratings of 5, 3 and one missing rating produce a count of 3 sessions, 2 ratings and an average of 4.0. |

#### 5.8.4. Employee Assignment Rules

- Each employee must have a unique employee code.
- Each employee can have multiple historical branch assignments.
- An employee can have at most one active branch assignment
  at any given time in the first release.
- Employee assignment periods must not overlap.
- Each assignment must reference an existing employee
  and an existing branch.
- Assignment start times are inclusive.
- Assignment end times are exclusive.
- A missing assignment end time represents an ongoing assignment.
- Employee transfers must preserve previous assignment records.
- Only authorized company management can approve transfers.
- Conflicting future shifts and bookings must be resolved
  before completing a transfer.
- All business dates and times use Vietnam local time.

The assignment validity condition is defined as follows.

`ValidFrom <= SessionStartTime`

AND

(`ValidTo > SessionStartTime OR ValidTo IS NULL`)

Historical branch assignments must be determined using
the effective time of the training session.

#### 5.8.5. Work Shift and Leave Rules

- Employees can submit their own shift registration requests.
- Employees can submit their own shift change requests.
- Employees can submit their own leave requests.
- Employees can directly modify pending requests only.
- Approved shifts require a new change request for modification.
- Branch managers can approve or reject requests
  within their authorized branch.
- Employees cannot have overlapping approved work shifts.
- Approved leave periods must not conflict with active work shifts.
- A manager must resolve affected appointments before
  approving a conflicting leave or shift change request.
- Only approved trainer shifts can provide available
  booking slots in M04.
- Rejected requests must preserve the existing approved schedule.
- Approval decisions must record the responsible manager,
  decision time and optional reason.

The following request statuses are supported.

| Status | Description |
|---|---|
| Pending | Waiting for management approval. |
| Approved | The request has been accepted. |
| Rejected | The request has been rejected. |
| Cancelled | The request has been withdrawn or cancelled. |

#### 5.8.6. Salary and Commission Rules

- Each employee must have an applicable base salary.
- Salary adjustments must be approved by company management.
- Salary changes must preserve historical salary records.
- Base salary changes take effect on the first day
  of a month in the first release.
- Employee transfers must not duplicate monthly base salaries.
- Only completed personal training sessions generate commissions.
- Cancelled bookings do not generate commissions.
- Each completed booking can generate at most one commission.
- Commission calculations must use the branch assignment
  and commission policy effective at the session start time.
- The training branch must match the applicable assignment.
- Missing, overlapping or inconsistent assignments must be
  flagged for investigation.
- Duplicate completion requests must not generate
  duplicate commissions.
- Finalized payroll records must preserve the salary
  and commission amounts used during calculation.
- Employees can access only their own authorized earnings.
- System administrators cannot access payroll information.

The simplified monthly earnings calculation is defined as follows.

`MonthlyEarnings = BaseSalary + TotalEligibleCommission`

Tax calculations, insurance deductions, overtime calculations
and detailed leave deductions are outside the scope
of the first release.

#### 5.8.7. Trainer Performance Rules

Trainer performance is evaluated using the following metrics.

| Metric | Description |
|---|---|
| CompletedSessions | Number of successfully completed training sessions. |
| CancelledBookings | Number of cancelled training appointments. |
| TotalReviews | Number of submitted member reviews. |
| AverageRating | Average rating from submitted member reviews. |
| TotalCommission | Total eligible trainer commission. |

- Only completed training sessions contribute to the completed session count.
- Cancelled bookings are reported separately.
- Missing ratings are excluded from average rating calculations.
- Trainers without submitted reviews have no average rating.
- Performance reports must support filtering by trainer,
  branch and reporting period.
- Branch managers can access authorized reports for their branch.
- Company management can access system-wide performance reports.

#### 5.8.8. Performance Considerations

The employee assignment and commission management process
must support efficient historical data retrieval.

The proposed optimization approach includes:

- Maintaining historical employee assignments.
- Maintaining effective salary and commission policies.
- Indexing employee identifiers and assignment periods.
- Recording the applicable assignment for each commission.
- Preserving historical commission calculation results.
- Preventing duplicate commission records.
- Aggregating monthly commission amounts for payroll reporting.
- Comparing optimized historical assignment queries
  with reference calculations.

The implementation must evaluate both historical accuracy
and query performance through reproducible benchmark tests.

#### 5.8.9. Acceptance Scenario

Assume that employee PT01 works at CN01 from January 1, 2027
and transfers to CN02 at 00:00 on January 16, 2027.

The employee has the following assignment history.

| Assignment ID | Employee ID | Branch ID | Valid From | Valid To |
|---|---|---|---|---|
| AS01 | PT01 | CN01 | 2027-01-01 00:00 | 2027-01-16 00:00 |
| AS02 | PT01 | CN02 | 2027-01-16 00:00 | NULL |

The following commission rates are used for demonstration.

| Branch ID | Commission per Completed Session (VND) |
|---|---:|
| CN01 | 100,000 |
| CN02 | 150,000 |

The employee completes the following training activities.

| Booking ID | Session Start | Branch | Status | Commission (VND) |
|---|---|---|---|---:|
| BK01 | 2027-01-10 08:00 | CN01 | Completed | 100,000 |
| BK02 | 2027-01-15 18:00 | CN01 | Completed | 100,000 |
| BK03 | 2027-01-16 08:00 | CN02 | Completed | 150,000 |
| BK04 | 2027-01-20 09:00 | CN02 | Cancelled | 0 |

The expected commission calculation is shown below.

| Branch ID | Completed Sessions | Total Commission (VND) |
|---|---:|---:|
| CN01 | 2 | 200,000 |
| CN02 | 1 | 150,000 |
| Total | 3 | 350,000 |

Assuming a monthly base salary of 8,000,000 VND,
the expected monthly earnings are as follows.

| Component | Amount (VND) |
|---|---:|
| Base Salary | 8,000,000 |
| Total Commission | 350,000 |
| Monthly Earnings | 8,350,000 |

Confirming BK02 after the employee transfer must preserve
its original branch attribution to CN01.

Reprocessing BK02 must leave both branch commission totals
and monthly earnings unchanged.

### 5.9. Dashboard and Reporting

The Dashboard and Reporting functions provide operational
and management information across all 12 FitLife Hub branches.

These functions combine data from the eight core business
modules to support monitoring, performance analysis
and management decisions.

Each dashboard metric must link to a corresponding report
using the same filters and access permissions.

#### 5.9.1. Dashboard Access and Data Scope

| Actor | Proposed Route | Data Scope |
|---|---|---|
| AC05 - Branch Manager | /branch/dashboard | Assigned branch only |
| AC06 - Company Management | /management/dashboard | All 12 branches and branch comparisons |

- Dashboard access requires authentication and authorization.
- Branch managers can access authorized data within their branch.
- Company management can access system-wide business information.
- System administrators cannot access business revenue
  or employee compensation reports.
- Access restrictions must be enforced by the backend.
- Dashboard summaries and detailed reports must follow
  the same permission rules.
- The selected branch, reporting period and last refresh
  time must be displayed.
- All reporting dates and times use Vietnam local time.
- Reporting periods include the start time and exclude
  the end time.

#### 5.9.2. Functional Reporting Requirements

| ID | Actor | Required behavior | Acceptance example |
|---|---|---|---|
| FR-RPT-01 | AC05, AC06 | Show payment collections and net sales separately by day, month, quarter and year. Only AC06 can compare branches. | HD009 has two invoice lines and two successful payments of 300,000 and 600,000 VND. Total collections are 900,000 VND. |
| FR-RPT-02 | AC05, AC06 | Show hourly check-in counts, the underlying visit list and occupancy at each hour boundary by branch. Exclude denied scans. | With 10 people already inside, 30 entries and 20 exits leave 20 people. A capacity of 100 gives 20% occupancy. |
| FR-RPT-03 | AC05, AC06 | Rank products and packages separately by units sold. Allow AC06 to rank packages by net sales across all branches for the last six complete calendar months. | A package selling 5 units for 5,000,000 VND ranks above one selling 10 units for 4,000,000 VND by value, but below it by quantity. |
| FR-RPT-04 | AC05, AC06 | List expiring memberships and inactive members using configurable day thresholds and authorized branch scopes. | A membership expiring in 10 days is excluded from the 7-day list and included in the 14-day list. A visit at another branch yesterday prevents an inactivity alert. |

#### 5.9.3. Branch Dashboard

The branch dashboard provides operational information
for the assigned branch.

| Metric | Description | Proposed Visualization |
|---|---|---|
| DailyCollections | Total successful payments collected today. | KPI Card |
| DailyNetSales | Net value of invoices first fully paid today. | KPI Card |
| DailyCheckIns | Number of successful check-ins today. | KPI Card |
| ActiveVisits | Number of members currently inside the branch. | KPI Card |
| OccupancyRate | Current active visits divided by branch capacity. | Progress Bar |
| ExpiringMemberships | Number of memberships approaching expiration. | KPI Card |
| RevenueTrend | Net sales over the selected reporting period. | Line Chart |
| HourlyAttendance | Successful check-ins grouped by hour. | Bar Chart |
| TopProducts | Best-selling products by quantity. | Horizontal Bar Chart |
| TopPackages | Best-selling service packages by quantity. | Horizontal Bar Chart |
| TrainerPerformance | Completed sessions, reviews and commissions. | Data Table |
| InventoryStatus | Current stock quantities and availability. | Data Table |
| InactiveMembers | Members with no recent visits. | Data Table |

#### 5.9.4. Company Management Dashboard

The company management dashboard provides centralized
business information and comparisons across all branches.

| Metric | Description | Proposed Visualization |
|---|---|---|
| TotalCollections | Total successful payments across all branches. | KPI Card |
| TotalNetSales | Total net sales across all branches. | KPI Card |
| TotalBranches | Number of configured branches. | KPI Card |
| TotalMembers | Number of unique registered members. | KPI Card |
| TotalEmployees | Number of active employees. | KPI Card |
| BranchRevenueComparison | Net sales grouped by branch. | Bar Chart |
| RevenueTrend | Net sales over the selected period. | Line Chart |
| MembershipTierDistribution | Distribution of Silver, Gold and Platinum members. | Donut Chart |
| TopRevenuePackages | Service packages ranked by net sales. | Bar Chart |
| TrainerPerformance | Trainer performance across branches. | Data Table |
| PayrollSummary | Base salaries and eligible commissions. | Data Table |
| InventorySummary | Inventory quantities across branches. | Data Table |

#### 5.9.5. Revenue and Sales Calculation Rules

The system distinguishes payment collections from net sales.

Payment Collections:

- Include successful payment transactions only.
- Exclude failed and pending payment attempts.
- Count each successful payment exactly once.
- Use the payment success time for reporting.
- Attribute payments to the branch that issued the invoice.
- Include successful partial payments in collection reports.

Net Sales:

- Include invoices that have reached the Paid status.
- Use the final invoice amount after discounts.
- Count each fully paid invoice exactly once.
- Use the date the invoice first became fully paid.
- Attribute sales to the branch that issued the invoice.
- Exclude unpaid and partially paid invoices.

These definitions are business reporting conventions
for the first release of the simulation.

Product and Package Rankings:

- Rank products and service packages separately.
- Calculate sales quantity using fully paid invoice lines.
- Calculate net sales using line amounts after discounts.
- Allocate invoice-level discounts proportionally
  to the original line amounts.
- Assign any rounding difference to the last eligible line
  so the net line amounts match the invoice total.
- Support package revenue rankings for the last six
  complete calendar months.
- Prevent duplicate aggregation when combining invoice
  details and payment transactions.

#### 5.9.6. Attendance and Occupancy Rules

Attendance reports must use successful check-in records.

- Each valid check-in represents one visit.
- Rejected access attempts must not increase attendance counts.
- Duplicate scans must not create duplicate successful visits.
- Attendance reports must support branch and date filters.
- Hourly attendance must be grouped by entry time.
- Occupancy must be calculated using visits that are active
  at the selected reporting time.
- Historical occupancy must include visitors who entered
  before the reporting period and had not yet left.
- A visitor who checks out exactly at the reporting time
  is excluded from the active visit count.

The occupancy calculation is defined as follows.

`OccupancyRate = (ActiveVisits / BranchCapacity) * 100`

The active visit condition is defined as follows.

`CheckInTime <= ReportTime AND (CheckOutTime IS NULL OR CheckOutTime > ReportTime)`

If branch capacity is missing or zero, the system must
display the occupancy rate as unavailable.

- Historical occupancy reports must use the branch capacity
  that was effective at the selected reporting time.
- Changes to branch capacity must preserve historical
  capacity information.
- Updating the current branch capacity must not change
  previously calculated historical occupancy rates.

#### 5.9.7. Membership Monitoring Reports

The system provides reports for membership expiration
and member inactivity.

Expiring Memberships:

- Include active memberships approaching their expiration date.
- Support configurable expiration thresholds.
- Provide predefined thresholds of 7, 14 and 30 days.
- Use 7 days as the default threshold.
- Exclude memberships that have already expired.
- Display the member code, member name, package name,
  expiration date and remaining days.
- Display one record per qualifying membership.
- Branch managers can only view expiring memberships
  associated with invoices issued by their assigned branch.
- Company management can monitor expiring memberships
  across all branches.

Inactive Members:

- Use 30 days as the default inactivity threshold.
- Allow authorized users to change the threshold.
- Include members with an active membership that has
  been active for at least the selected threshold.
- Check attendance across all branches before determining
  whether a member is inactive.
- Include eligible members who have never checked in.
- Display each inactive member only once.
- Restrict branch-level results to qualifying memberships
  issued by the authorized branch.
- Do not expose detailed attendance records from
  unauthorized branches.

#### 5.9.8. Cross-module Report Integration

Reporting functions reuse existing business data
and calculation rules from the core modules.

| Source Module | Reporting Information |
|---|---|
| M01 - Branch Management | Branch details, business hours and capacity |
| M02 - Member Management | Member profiles and registration information |
| M03 - Membership Management | Package purchases and membership expiration |
| M04 - Check-in and Booking | Attendance, occupancy and training sessions |
| M05 - Sales and Payment | Invoices, payment collections and net sales |
| M06 - Inventory Management | Stock balances, reservations and movements |
| M07 - Loyalty Management | Loyalty balances and membership tier distribution |
| M08 - Human Resource Management | Employee assignments, salaries, commissions and trainer performance |

The following existing requirements must be reused.

- FR-M02-04 for authorized membership and attendance history.
- FR-M06-06 for inventory reporting.
- FR-M07-05 for membership tier distribution.
- FR-M08-07 for authorized compensation information.
- FR-M08-08 for trainer performance reporting.

#### 5.9.9. Reporting Performance Considerations

The reporting system must support increasing data volumes
across all 12 branches.

The proposed optimization techniques include:

- Indexing frequently filtered and joined attributes.
- Partitioning large check-in tables by month.
- Maintaining daily branch sales summaries.
- Maintaining hourly branch attendance summaries.
- Maintaining opening and closing occupancy counts.
- Incrementally updating reporting summaries.
- Using stored procedures for frequently executed reports.
- Using views to organize reusable reporting queries.
- Avoiding unnecessary joins and duplicate aggregation.
- Supporting date range and branch filters.

The proposed summary tables include:

| Table | Purpose |
|---|---|
| BRANCH_DAILY_SALES | Daily collections and net sales by branch. |
| BRANCH_HOURLY_ATTENDANCE | Hourly entries, exits and occupancy counts by branch. |
| PRODUCT_DAILY_SALES | Daily product sales quantities and net values by branch. |
| PACKAGE_DAILY_SALES | Daily package sales quantities and net values by branch. |

Summary tables must remain consistent with original
transaction records.

The proposed optimizations will be evaluated during
physical database design and implementation.

#### 5.9.10. Reporting Acceptance Scenarios

##### Scenario 1 - Payment Collections and Net Sales

Invoice HD009 contains the following service packages.

| Package | Original Amount (VND) | Allocated Discount (VND) | Net Amount (VND) |
|---|---:|---:|---:|
| Gym | 600,000 | 60,000 | 540,000 |
| Yoga | 400,000 | 40,000 | 360,000 |
| Total | 1,000,000 | 100,000 | 900,000 |

The invoice contains the following payment attempts.

| Payment Date | Payment ID | Status | Amount (VND) |
|---|---|---|---:|
| 2027-01-31 | HD009-P01 | Success | 300,000 |
| 2027-01-31 | HD009-P02 | Failed | 600,000 |
| 2027-02-01 | HD009-P03 | Success | 600,000 |

The expected reporting results are as follows.

| Reporting Period | Collections (VND) | Net Sales (VND) |
|---|---:|---:|
| January 2027 | 300,000 | 0 |
| February 2027 | 600,000 | 900,000 |
| Total | 900,000 | 900,000 |

The failed payment must not contribute to collected amounts.
Joining invoice details must not duplicate payment amounts.

##### Scenario 2 - Branch Occupancy

Assume that branch CN01 has a capacity of 100 members.

| Metric | Value |
|---|---:|
| Members inside before 17:00 | 10 |
| Successful entries from 17:00 to before 18:00 | 30 |
| Exits from 17:00 to before 18:00 | 20 |
| Active visits at 18:00 | 20 |
| Branch capacity | 100 |
| Expected occupancy rate | 20% |

No additional entry or exit occurs exactly at 18:00
in this example.

##### Scenario 3 - Branch Access Restrictions

- A CN01 manager can view authorized CN01 reports.
- A CN01 manager cannot access CN02 revenue reports.
- Company management can compare CN01 and CN02.
- A system administrator cannot access business revenue
  or employee compensation reports.
- Unauthorized access attempts must be rejected
  by the backend.

#### 5.9.11. Performance Validation

The following reporting queries will be evaluated
during database performance testing.

| Benchmark ID | Reporting Query |
|---|---|
| RPT-B01 | Monthly branch revenue |
| RPT-B02 | Hourly branch attendance |
| RPT-B03 | Historical branch occupancy |
| RPT-B04 | Best-selling products |
| RPT-B05 | Top-revenue service packages |
| RPT-B06 | Cross-branch revenue comparison |
| RPT-B07 | Expiring memberships |
| RPT-B08 | Inactive members |

Each benchmark must compare baseline and optimized queries
using the same dataset, parameters and reporting period.

The evaluation must include:

- Query execution time.
- CPU time.
- Logical reads.
- Query execution plans.
- Additional storage requirements.
- Data maintenance overhead.
- Result correctness.

Optimized reporting queries must produce results
consistent with verified baseline calculations.

## 6. Non-functional Requirements

This section defines the quality attributes and measurable
constraints that FitLife Hub must satisfy.

The requirements cover performance, scalability,
concurrency, data integrity, security, reliability,
usability, maintainability and testability.

Each requirement includes a unique identifier,
an expected quality target and a verification method.

The targets defined in this section will guide database
design, API development, web application development
and performance testing.

All performance targets represent expected outcomes
that must be validated during implementation.

Actual benchmark results will be documented separately.

### 6.1. Performance Requirements

FitLife Hub must provide responsive access to frequently
used business functions, particularly during peak hours.

| ID | Requirement | Verification Method |
|---|---|---|
| NFR-PERF-01 | Membership access verification must complete in less than 50 milliseconds under the defined peak-hour workload. | Measure every verification operation and report the maximum duration and number of violations. |
| NFR-PERF-02 | The check-in API should achieve a P95 response time of 500 milliseconds or less. | Execute concurrent check-in requests and measure API response times. |
| NFR-PERF-03 | Exact member searches by member code or phone number should achieve a P95 API response time of 300 milliseconds or less. | Execute repeated searches against the benchmark dataset. |
| NFR-PERF-04 | Reporting queries defined in section 5.9.11 should achieve a P95 execution time of 2 seconds or less for each defined benchmark case. | Execute each reporting query repeatedly using documented parameters and reporting periods. |
| NFR-PERF-05 | Management dashboards should display all required initial metrics within 3 seconds at P95. | Measure the time from dashboard navigation until the required metrics are displayed. |

#### 6.1.1. Performance Measurement Rules

- Membership access verification time is measured from
  the backend issuing the eligibility query until the
  eligibility decision is received.
- QR scanning, visit creation and browser rendering
  are measured separately from eligibility verification.
- API response time includes backend processing
  and database operations.
- Dashboard loading time includes API requests
  and client-side rendering.
- Reporting query execution time is measured separately
  from dashboard rendering time.
- Record average, P50, P95, P99 and maximum response times.
- Record failed requests, timeouts and threshold violations.
- Document workload, concurrency level, dataset size,
  hardware and software configuration.
- Execute at least 20 measured runs per reporting benchmark
  after documented warm-up runs.
- Compare baseline and optimized implementations
  under equivalent testing conditions.

The 50-millisecond membership verification target
comes from the original project requirements.

The remaining response-time targets are proposed
engineering targets for the initial project release.

### 6.2. Scalability Requirements

The system must support increasing transaction volumes,
historical records and operational activities across
multiple branches.

| ID | Requirement | Verification Method |
|---|---|---|
| NFR-SCAL-01 | The system must support 12 operational branches while allowing additional branches to be configured without database schema changes. | Add a simulated branch and verify that existing branch operations remain valid. |
| NFR-SCAL-02 | The system must support more than 10,000 check-in requests across all branches within a three-hour peak period. | Simulate the peak-hour workload and measure throughput, response times and processing errors. |
| NFR-SCAL-03 | The system must support more than 300,000 check-in records per month and increasing historical data volumes. | Generate monthly check-in datasets and compare query performance as data volume increases. |
| NFR-SCAL-04 | Selected benchmark tables must contain at least 70,000 valid records per table. | Validate record counts, foreign keys and business constraints after data generation. |

#### 6.2.1. Proposed Benchmark Dataset

| Table | Proposed Record Count |
|---|---:|
| BRANCH | 12 |
| MEMBER | 100,000 |
| MEMBERSHIP | 150,000 |
| CHECK_IN | 350,000 |
| INVOICE | 100,000 |
| INVOICE_DETAIL | 200,000 |
| PAYMENT | 120,000 |
| PT_BOOKING | 100,000 |
| LOYALTY_TRANSACTION | 80,000 |

The initial CHECK_IN dataset represents one simulated
month of branch operations.

Additional historical datasets will be generated
for multi-month performance testing.

#### 6.2.2. Workload Validation

The proposed peak-hour workload includes:

- 12 operational branches.
- 10,800 check-in requests over a three-hour period.
- A mixture of eligible and ineligible memberships.
- Concurrent requests from multiple branches.
- Additional burst tests with simultaneous requests.
- Duplicate scan attempts.
- Active, expired and suspended memberships.

The workload distribution and concurrency levels
must be documented for each experiment.

All benchmark data must be synthetic and satisfy
referential integrity and business constraints.

The proposed dataset sizes may be adjusted during
physical database design while preserving the minimum
benchmark requirements.

#### 6.2.3. Proposed Peak-hour Request Distribution

| Request Type | Request Count | Expected Outcome |
|---|---:|---|
| Eligible members without an open visit | 10,200 | Successful check-in |
| Expired or suspended memberships without another eligible package | 400 | Access denied |
| Duplicate scans during an existing open visit | 200 | No additional visit |
| Total | 10,800 | 10,200 successful visits |

The proposed workload is distributed across 12 branches
between 17:00 and 20:00.

The test must distinguish total requests, successful visits,
expected business rejections and unexpected system failures.

Additional burst tests must be executed separately
to evaluate simultaneous request handling.

### 6.3. Concurrency Requirements

The system must maintain correct business outcomes
when multiple users or external systems perform
related operations concurrently.

| ID | Requirement | Verification Method |
|---|---|---|
| NFR-CON-01 | The system must prevent duplicate confirmed bookings for the same trainer and time slot, and simultaneous bookings for the same member. | Submit competing valid booking requests for the same available slot. Verify that exactly one succeeds and only one session is reserved. |
| NFR-CON-02 | A member must have at most one open check-in record across all branches at any given time. | Submit simultaneous eligible check-in requests for the same member and verify that only one open visit exists. |
| NFR-CON-03 | Concurrent inventory reservations must never exceed available stock. | Submit two competing orders for the last available product unit and verify that exactly one reservation succeeds. |
| NFR-CON-04 | Concurrent or repeated confirmations of the same payment must produce exactly one set of business effects. | Submit duplicate payment notifications and verify payment records, invoice balances, memberships, inventory and loyalty balances. |

#### 6.3.1. Concurrency Acceptance Criteria

- Zero duplicate confirmed trainer bookings.
- Zero overlapping confirmed member bookings.
- Zero duplicate open check-in records.
- Zero negative available inventory quantities.
- Zero duplicate payment effects.
- Zero duplicate loyalty awards.
- Zero duplicate commission records.
- Failed competing requests must preserve existing
  valid business records.

Concurrency tests must use independent database
sessions or concurrent API clients.

Each test must verify the final committed database
state in addition to the application response.

### 6.4. Data Integrity and Consistency Requirements

The system must preserve valid and consistent business
data across all modules and branches.

| ID | Requirement | Verification Method |
|---|---|---|
| NFR-DATA-01 | All persistent business records must satisfy primary key, foreign key, uniqueness and applicable domain constraints. | Attempt invalid insertions and updates and verify that invalid records are rejected. |
| NFR-DATA-02 | Invoice balances, payment totals and reporting results must match verified source transactions. | Recalculate collections, net sales and outstanding balances from original invoice and payment records. |
| NFR-DATA-03 | Loyalty balances, rolling spending and membership tiers must match the corresponding reference calculations. | Compare stored loyalty information with independent calculations based on eligible invoices and loyalty transactions. |
| NFR-DATA-04 | Employee assignments, base salaries and trainer commissions must remain historically accurate. | Verify calculations before, at and after employee transfers and salary changes. |
| NFR-DATA-05 | Inventory balances must match recorded stock movements and active reservations. | Recalculate inventory quantities from stock movements and compare them with stored branch balances. |

#### 6.4.1. Data Validation Rules

- Every primary key must uniquely identify a record.
- Every required foreign key must reference
  an existing parent record.
- Mandatory business attributes must contain valid values.
- Available inventory must never be negative.
- Payment amounts must follow the invoice balance rules.
- Employee assignment periods must not overlap.
- Historical transaction prices must be preserved.
- Reporting summaries must match their source data
  at the same reporting cutoff.
- Financial values must reconcile exactly in VND.
- Derived percentages must follow documented rounding rules.

All validation tests must produce zero unexplained
data discrepancies.

### 6.5. Security Requirements

FitLife Hub must protect personal, operational
and financial information from unauthorized access
and modification.

| ID | Requirement | Verification Method |
|---|---|---|
| NFR-SEC-01 | Protected operations must require a valid authenticated session. | Verify that unauthenticated, expired and revoked sessions cannot access protected resources. |
| NFR-SEC-02 | Backend authorization must enforce role permissions and data scopes defined in section 4.2. | Execute permitted and prohibited API requests using accounts representing each user role. |
| NFR-SEC-03 | Sensitive information and application credentials must be protected from unauthorized disclosure. | Review API responses, database storage, application logs and repository contents for exposed sensitive values. |

#### 6.5.1. Security Controls

- Store passwords using an established password hashing
  library configured for password storage.
- Never store plaintext passwords.
- Use parameterized database queries.
- Validate incoming application data.
- Enforce authorization on protected backend operations.
- Restrict members to their own authorized private data.
- Restrict branch managers to their assigned branch.
- Restrict trainers to authorized training information
  and personal compensation records.
- Prevent system administrators from accessing
  business revenue and payroll information.
- Prevent unauthorized role escalation.
- Record sensitive administrative and business operations
  in audit logs.
- Exclude passwords, payment secrets and unnecessary
  personal information from application logs.
- Keep database credentials and payment integration
  secrets outside the source code repository.
- Use synthetic personal and financial data
  for demonstrations and performance testing.

#### 6.5.2. Authorization Acceptance Scenarios

| Scenario | Expected Result |
|---|---|
| HV001 requests the payment history of HV002. | Access denied. |
| A CN01 manager requests CN02 revenue. | Access denied. |
| A trainer requests another trainer's salary. | Access denied. |
| A system administrator requests payroll information. | Access denied. |
| Company management compares all branches. | Access granted. |
| An expired session requests a protected dashboard. | Authentication required. |

Unauthorized requests must not return protected
information or modify business records.

### 6.6. Reliability and Recovery Requirements

The system must handle operational failures without
leaving invalid or partially completed business records.

| ID | Requirement | Verification Method |
|---|---|---|
| NFR-REL-01 | Related database changes within a business transaction must succeed or fail together. | Introduce controlled failures during booking, payment settlement, stock reservation and employee transfer operations. Verify rollback behavior. |
| NFR-REL-02 | Repeated processing of an already confirmed business event must preserve the original business outcome. | Retry payment notifications, booking completions and inventory operations and compare the resulting records. |
| NFR-REL-03 | The project database must be recoverable from a verified backup. | Restore a test backup into a separate database and validate record counts, integrity constraints and selected business totals. |

#### 6.6.1. Failure Handling Rules

- Failed database transactions must not leave
  partially committed business changes.
- Failed booking attempts must preserve available
  training sessions.
- Failed inventory reservations must preserve
  existing stock balances.
- Failed employee transfers must preserve
  the original assignment.
- Repeated payment notifications must not generate
  duplicate business effects.
- A browser timeout must not automatically classify
  an unresolved payment as failed.
- A verified external payment must remain recoverable
  if internal settlement fails.
- External payment outcomes must be reconciled
  before retrying unresolved settlement operations.
- Technical failures must be recorded without exposing
  sensitive credentials or unnecessary personal data.

#### 6.6.2. Recovery Validation

Recovery testing must include:

- Controlled database transaction failures.
- Duplicate payment notifications.
- Interrupted payment settlement.
- Repeated booking completion requests.
- Database backup and restoration.
- Verification of restored business data.

Recovery results must be documented during
the implementation and testing phases.

### 6.7. Usability Requirements

The web application must provide clear and accessible
workflows for different user roles.

| ID | Requirement | Verification Method |
|---|---|---|
| NFR-USE-01 | The main website workflows must remain usable on desktop and mobile screen sizes. | Test key workflows at viewport widths of 375, 768 and 1440 pixels. |
| NFR-USE-02 | Users must receive clear feedback for successful, pending, failed and invalid operations. | Execute representative business scenarios and verify the displayed messages and available recovery actions. |

#### 6.7.1. User Interface Requirements

- Provide role-specific navigation.
- Display consistent layouts, labels and controls.
- Support responsive web layouts.
- Provide clear form validation messages.
- Display loading indicators during asynchronous operations.
- Display empty states when no matching data exists.
- Display meaningful error messages.
- Provide confirmation for sensitive operations.
- Support search, filtering and pagination
  for large data lists.
- Display monetary amounts consistently in VND.
- Display business dates and times in Vietnam local time.
- Clearly distinguish pending, successful,
  failed and cancelled operations.
- Display dashboard filters and the latest refresh time.

#### 6.7.2. Usability Validation

The following workflows must be tested on the
supported screen sizes:

- Member registration and login.
- Membership purchase.
- Trainer appointment booking.
- Member check-in and check-out.
- Invoice creation.
- Payment status review.
- Inventory lookup.
- Management dashboard navigation.

Required controls must remain visible or reachable,
and users must be able to complete the tested workflows
without losing entered information unexpectedly.

### 6.8. Maintainability and Testability Requirements

FitLife Hub must be organized to support future
maintenance, independent testing and reproducible
performance evaluation.

| ID | Requirement | Verification Method |
|---|---|---|
| NFR-MAINT-01 | The project must separate database scripts, backend logic, frontend code, documentation, tests and benchmark artifacts. | Review the repository structure and verify that each component has a documented responsibility. |
| NFR-MAINT-02 | Database setup, synthetic data generation and performance benchmarks must be reproducible. | Rebuild the test environment from documented instructions and repeat the validation procedures using the same dataset configuration. |

#### 6.8.1. Maintainability Guidelines

- Use consistent naming conventions.
- Separate business logic from presentation logic.
- Organize SQL scripts by responsibility.
- Maintain version-controlled database scripts.
- Document important business rules.
- Centralize configurable business policies.
- Avoid unnecessary duplication of business logic.
- Document application setup and configuration.
- Track development tasks using GitHub Issues
  and GitHub Projects.
- Link related changes to their corresponding issues.

#### 6.8.2. Testing Requirements

Testing must cover the following categories:

- Functional testing.
- Database constraint testing.
- Transaction testing.
- Concurrency testing.
- Authorization testing.
- Integration testing.
- Performance testing.
- Regression testing.
- Backup and recovery testing.

#### 6.8.3. Benchmark Documentation

Each performance experiment must document:

- Benchmark identifier.
- Related functional and non-functional requirements.
- Business scenario.
- Testing environment.
- SQL Server version.
- Dataset size and distribution.
- Data generation configuration.
- Query parameters.
- Concurrency level.
- Number of executions.
- Baseline implementation.
- Optimized implementation.
- Execution time.
- CPU time.
- Logical reads.
- Execution plans.
- Additional storage costs.
- Data modification overhead.
- Result correctness.
- Observed limitations.
- Final conclusions.

Performance improvements must be supported by
recorded experimental evidence.

The optimized implementation must preserve
the required business behavior and data accuracy.

## 7. Operational Problem Analysis

FitLife Hub addresses five major operational problems
related to database performance, concurrent transactions,
historical data management and business data accuracy.

Each problem is analyzed according to its potential root
causes, business impact, proposed technical solutions,
implementation trade-offs and validation strategy.

The proposed solutions will guide conceptual,
logical and physical database design.

Their effectiveness must be evaluated through
reproducible experiments during implementation.

### Operational Problem Overview

| ID | Operational Problem | Primary Modules | Main Technical Focus |
|---|---|---|---|
| OP-01 | Peak-hour check-in congestion | M02, M03, M04 | Indexing and query optimization |
| OP-02 | Concurrent trainer booking conflicts | M03, M04, M08 | Transaction management and concurrency control |
| OP-03 | Large historical datasets and slow reporting | M04, M05, Reporting | Partitioning and data aggregation |
| OP-04 | Expensive loyalty calculations | M05, M07 | Incremental updates and summary data |
| OP-05 | Inaccurate employee history and commission calculations | M04, M08 | Historical assignments and effective dates |

All proposed database structures, indexes and optimization
techniques are subject to validation during the physical
database design phase.

Performance improvements will be reported using
measured results.

### 7.1. OP-01 – Peak-hour Check-in Congestion

#### 7.1.1. Problem Description

FitLife Hub receives more than 10,000 check-in requests
across 12 branches during the peak period between
17:00 and 20:00.

Each request requires member identification,
membership eligibility verification and attendance recording.

Slow eligibility queries may cause entrance congestion
and increase customer waiting time.

The membership access verification operation must
complete in less than 50 milliseconds.

#### 7.1.2. Potential Root Causes

- Large membership and attendance tables.
- Missing or inefficient indexes.
- Queries that scan unnecessary historical records.
- Repeated joins across large business tables.
- Insufficient separation between eligibility verification
  and historical reporting workloads.
- Long-running transactions and lock contention.
- Duplicate check-in requests.

#### 7.1.3. Business Impact

- Increased customer waiting time.
- Congestion at branch entrances.
- Reduced operational efficiency.
- Increased receptionist workload.
- Potential duplicate attendance records.
- Lower customer satisfaction.

#### 7.1.4. Proposed Solutions

The following optimization techniques will be evaluated:

- Index member identifiers used during check-in.
- Create suitable composite indexes for membership
  eligibility queries.
- Index package and branch eligibility relationships.
- Evaluate filtered indexes for open attendance records.
- Evaluate covering indexes for frequently executed
  eligibility queries.
- Use a stored procedure to centralize check-in validation.
- Keep check-in transactions short.
- Avoid scanning historical attendance records
  during normal eligibility verification.
- Enforce one open visit per member across all branches.
- Evaluate monthly partitioning for historical
  attendance records separately from eligibility lookup.

Membership verification must consider:

- Payment completion.
- Membership validity periods.
- Approved suspension periods.
- Eligible branches.
- Supported services.

#### 7.1.5. Implementation Trade-offs

| Technique | Expected Benefit | Potential Cost |
|---|---|---|
| Composite Index | Faster eligibility lookup | Additional storage and write overhead |
| Filtered Index | Smaller index for open visits | Additional index maintenance |
| Covering Index | Fewer additional data lookups | Increased index size |
| Stored Procedure | Centralized validation logic | Database-side maintenance |
| Partitioning | Easier historical data management | Additional design and maintenance complexity |

#### 7.1.6. Validation Strategy

- Generate the dataset defined in section 6.2.
- Execute the same eligibility query before and after
  applying candidate indexes.
- Simulate the proposed 10,800 peak-hour requests.
- Execute separate concurrent burst tests.
- Measure verification latency, API latency,
  throughput, CPU time and logical reads.
- Compare actual query execution plans.
- Measure the additional storage and insertion overhead.
- Verify eligible, expired, suspended and duplicate scans.

Acceptance criteria:

- Every measured eligibility verification completes
  in less than 50 milliseconds.
- Check-in API P95 response time is at most 500 milliseconds.
- The proposed peak-hour workload produces exactly
  10,200 successful visits.
- Duplicate scans create zero additional open visits.
- Eligibility decisions match the reference business rules.

#### 7.1.7. Related Requirements

- FR-M04-01
- FR-M04-02
- NFR-PERF-01
- NFR-PERF-02
- NFR-SCAL-02
- NFR-CON-02

### 7.2. OP-02 – Concurrent Trainer Booking Conflicts

#### 7.2.1. Problem Description

Multiple members may attempt to book the same personal
trainer and time slot simultaneously.

If competing transactions independently observe an
available slot, multiple bookings may be confirmed
for the same trainer.

The first release uses fixed 60-minute training sessions
starting on the hour.

#### 7.2.2. Potential Root Causes

- Race conditions between concurrent requests.
- Separate availability checks and booking operations.
- Missing database-level uniqueness enforcement.
- Insufficient transaction protection.
- Concurrent requests consuming the same remaining
  training session.
- Duplicate booking submissions.
- Outdated availability information displayed
  by the web application.

#### 7.2.3. Business Impact

- Trainer overbooking.
- Conflicting member appointments.
- Incorrect remaining PT session balances.
- Customer complaints.
- Manual scheduling corrections.
- Reduced trust in the booking system.

#### 7.2.4. Proposed Solutions

- Use database transactions for booking confirmation.
- Revalidate trainer and member availability
  during confirmation.
- Enforce uniqueness for confirmed trainer bookings
  using TrainerID and SessionStartTime.
- Enforce uniqueness for confirmed member bookings
  using MemberID and SessionStartTime.
- Evaluate unique filtered indexes for confirmed bookings.
- Verify approved work shifts and branch assignments.
- Reject new bookings for past or completed sessions.
- Protect remaining PT session balances with
  concurrency-safe updates.
- Create the booking and reserve the PT session
  within the same transaction.
- Preserve cancelled bookings for historical analysis.
- Release cancelled reservations exactly once.
- Return a clear conflict response to unsuccessful requests.

The booking system must allow only one successful
confirmation for competing requests targeting
the same available trainer slot.

Strict request arrival ordering is outside the scope
of the initial release.

#### 7.2.5. Implementation Trade-offs

| Technique | Expected Benefit | Potential Cost |
|---|---|---|
| Unique Filtered Index | Prevent duplicate confirmed bookings | Additional index maintenance |
| Database Transaction | Atomic booking and session reservation | Longer lock duration |
| Pessimistic Locking | Protect competing resource updates | Increased waiting time and deadlock risk |
| Request Idempotency | Prevent duplicate effects from retries | Additional request tracking |

#### 7.2.6. Validation Strategy

The following concurrent booking scenario will be tested.

| Attribute | Request A | Request B |
|---|---|---|
| Member | HV001 | HV002 |
| Trainer | PT01 | PT01 |
| Branch | CN01 | CN01 |
| Date | 2027-01-10 | 2027-01-10 |
| Start Time | 18:00 | 18:00 |
| Available PT Sessions Before Booking | 5 | 5 |

Both members are eligible for the selected session.

Expected results:

- Exactly one booking is confirmed.
- Exactly one competing request receives a conflict.
- The successful member has four available sessions.
- The unsuccessful member retains five available sessions.
- The trainer has exactly one confirmed booking
  for the selected time slot.

Additional tests must cover:

- One member booking two trainers simultaneously.
- Concurrent bookings from different branches.
- Multiple bookings competing for the final PT session.
- Cancellation followed by a new booking.
- Repeated submission of the same booking request.
- A controlled failure during session reservation.

Tests must be repeated using independent database
sessions and concurrent API clients.

#### 7.2.7. Related Requirements

- FR-M04-04
- FR-M04-05
- FR-M04-06
- NFR-CON-01
- NFR-REL-01

### 7.3. OP-03 – Large Historical Datasets and Slow Reporting

#### 7.3.1. Problem Description

FitLife Hub generates more than 300,000 monthly check-in
records in addition to invoices, payments, training
bookings and inventory transactions.

As historical data increases, frequently executed
management reports may require expensive joins,
filtering and aggregation operations.

The original business scenario describes reporting
queries taking more than one minute.

#### 7.3.2. Potential Root Causes

- Large historical transaction tables.
- Repeated aggregation of original business records.
- Missing indexes on frequently filtered attributes.
- Inefficient joins between invoices, invoice details
  and payment transactions.
- Queries that read unnecessary historical periods.
- Reporting workloads competing with operational workloads.
- Missing pre-aggregated reporting data.

#### 7.3.3. Business Impact

- Slow management dashboards.
- Delayed business decisions.
- Increased database resource consumption.
- Reduced responsiveness of operational functions.
- Potential inconsistencies between reporting metrics.

#### 7.3.4. Proposed Solutions

The following techniques will be evaluated:

- Monthly partitioning of historical check-in records.
- Composite indexes for branch and date range queries.
- Composite indexes for member attendance history.
- Daily sales summary tables.
- Hourly attendance summary tables.
- Incremental reporting updates.
- Stored procedures for frequently executed reports.
- Views for reusable reporting logic.
- Independent aggregation of invoice details
  and payment transactions before combining results.
- Periodic reconciliation against original business data.

The proposed summary tables are listed below.

| Table | Aggregation Level | Purpose |
|---|---|---|
| BRANCH_DAILY_SALES | Branch and date | Collections and net sales |
| BRANCH_HOURLY_ATTENDANCE | Branch, date and hour | Entries, exits and occupancy |
| PRODUCT_DAILY_SALES | Product, branch and date | Product sales analysis |
| PACKAGE_DAILY_SALES | Package, branch and date | Package revenue and quantity analysis |

Historical occupancy calculations must include visits
that started before the selected reporting period
and remain active at the reporting time.

Historical occupancy must also use the branch capacity
effective at the selected reporting time.

#### 7.3.5. Implementation Trade-offs

| Technique | Expected Benefit | Potential Cost |
|---|---|---|
| Partitioning | Reduced access to unrelated historical periods | Partition maintenance and query complexity |
| Composite Index | Faster filtering and joining | Additional storage and write overhead |
| Summary Table | Reduced repeated aggregation | Additional storage and synchronization requirements |
| Incremental Update | Reduced recalculation cost | More complex update logic |
| View | Reusable reporting definitions | Underlying query costs may remain |

#### 7.3.6. Validation Strategy

Reporting performance will be evaluated using
the benchmarks defined in section 5.9.11.

The proposed dataset growth scenarios include:

| Scenario | Historical Period | Check-in Records |
|---|---|---:|
| Small | 1 month | 350,000 |
| Medium | 3 months | 1,050,000 |
| Large | 6 months | 2,100,000 |
| Extended | 12 months | 4,200,000 |

The following implementations will be compared
where applicable:

1. Baseline queries using original transaction data.
2. Queries with candidate secondary indexes.
3. Indexed queries using partitioned tables.
4. Queries using verified summary tables.

Each experiment must evaluate:

- Query execution time.
- CPU time.
- Logical reads.
- Actual execution plans.
- Partition elimination where applicable.
- Additional storage requirements.
- Transaction insertion and update overhead.
- Reporting accuracy.

Acceptance criteria:

- Each defined reporting benchmark should achieve
  a P95 execution time of 2 seconds or less.
- Optimized reports must match reference calculations.
- Payment collections and net sales must remain distinct.
- No payment or invoice amount may be counted twice.
- Historical attendance and occupancy results must
  remain accurate.

#### 7.3.7. Related Requirements

- FR-RPT-01
- FR-RPT-02
- FR-RPT-03
- FR-RPT-04
- NFR-PERF-04
- NFR-SCAL-03
- NFR-DATA-02

### 7.4. OP-04 – Expensive Loyalty and Membership Tier Calculations

#### 7.4.1. Problem Description

Membership tiers are determined by eligible spending
during a rolling 12-month period.

Reward points are awarded when an eligible invoice
first becomes fully paid.

Repeatedly aggregating historical invoices during
every payment may increase transaction processing time
as customer purchase history grows.

#### 7.4.2. Potential Root Causes

- Repeated aggregation of historical invoices.
- Recalculation of unchanged purchase information.
- Missing daily spending summaries.
- Missing stored loyalty balances.
- Duplicate payment confirmation processing.
- Membership tier calculations performed only
  when a new purchase occurs.

#### 7.4.3. Business Impact

- Increased payment processing time.
- Higher database CPU and read costs.
- Longer transaction durations.
- Incorrect loyalty balances.
- Incorrect membership classifications.
- Potential duplicate reward points.

#### 7.4.4. Proposed Solutions

- Maintain one loyalty account per member.
- Store the current reward point balance.
- Store the current eligible rolling spending amount.
- Store the current membership tier.
- Maintain an auditable loyalty transaction history.
- Aggregate eligible spending by member and business date.
- Incrementally add newly eligible spending.
- Remove spending that leaves the rolling 12-month window.
- Recalculate affected membership tiers after payment
  and during scheduled daily processing.
- Record the date through which each rolling balance
  has been calculated.
- Make daily processing safe to repeat after interruption.
- Prevent duplicate loyalty awards for the same invoice.
- Record every membership tier change.
- Periodically reconcile stored balances against
  original invoice records.

The proposed supporting tables are listed below.

| Table | Purpose |
|---|---|
| LOYALTY_ACCOUNT | Current point balance, eligible spending and tier |
| LOYALTY_TRANSACTION | Historical reward point transactions |
| MEMBER_DAILY_SPENDING | Daily eligible spending by member |
| TIER_RULE | Configurable membership tier thresholds |
| TIER_HISTORY | Historical membership tier changes |

The original invoice records remain the reference
for validating eligible spending.

#### 7.4.5. Implementation Trade-offs

| Technique | Expected Benefit | Potential Cost |
|---|---|---|
| Stored Loyalty Balance | Fast balance retrieval | Additional consistency requirements |
| Incremental Update | Reduced repeated aggregation | More complex transaction handling |
| Daily Spending Summary | Efficient rolling-window maintenance | Additional storage |
| Scheduled Processing | Tier updates without new purchases | Job monitoring and recovery requirements |
| Transaction History | Auditing and reconciliation | Historical data growth |

#### 7.4.6. Validation Strategy

Compare the following implementations:

1. Full aggregation of eligible invoice history.
2. Incremental loyalty updates using stored balances
   and daily spending summaries.

Test scenarios must include:

- First eligible purchase.
- Multiple fully paid invoices on the same day.
- Partial invoice payments.
- Duplicate payment confirmations.
- Concurrent payments for the same member.
- Membership tier upgrades.
- Membership tier downgrades without new purchases.
- Spending leaving the rolling 12-month window.
- Repeated execution of daily maintenance.
- Recovery after interrupted daily maintenance.

The evaluation must measure:

- Payment settlement execution time.
- Loyalty calculation execution time.
- CPU time.
- Logical reads.
- Additional storage.
- Point balance accuracy.
- Eligible spending accuracy.
- Membership tier accuracy.

Acceptance criteria:

- Count each eligible fully paid invoice once toward
  rolling spending.
- Award points once per invoice when the calculated
  amount is positive.
- A 50,000 VND invoice adds 50,000 VND to eligible
  spending and earns zero points.
- Stored balances match reference calculations.
- Expired spending is removed from rolling spending.
- Tier downgrades preserve accumulated reward points.
- Repeated maintenance runs produce no duplicate changes.
- Performance improvements are supported by
  comparative benchmark results.

#### 7.4.7. Related Requirements

- FR-M05-06
- FR-M07-01
- FR-M07-03
- FR-M07-04
- NFR-CON-04
- NFR-DATA-03
- NFR-REL-02

### 7.5. OP-05 – Inaccurate Employee Assignment History and Commission Calculations

#### 7.5.1. Problem Description

Employees may transfer between FitLife Hub branches
during a payroll period.

When historical assignment information is overwritten,
the system may incorrectly attribute completed training
sessions and commissions to the employee's current branch.

Salary and commission policy changes may also cause
historical payroll calculations to become inaccurate.

#### 7.5.2. Potential Root Causes

- Storing only the employee's current branch.
- Overwriting historical branch assignments.
- Missing assignment effective dates.
- Overlapping assignment periods.
- Using session confirmation time instead of
  session start time.
- Applying current commission rates to historical sessions.
- Duplicate session completion events.
- Recalculating finalized payroll using current policies.

#### 7.5.3. Business Impact

- Incorrect employee compensation.
- Incorrect branch commission expenses.
- Inaccurate trainer performance reports.
- Payroll disputes.
- Increased manual reconciliation effort.
- Loss of historical business information.

#### 7.5.4. Proposed Solutions

- Maintain employee assignment history using
  effective start and end times.
- Preserve previous assignments during employee transfers.
- Prevent overlapping assignment periods.
- Perform employee transfers within a database transaction.
- Maintain effective-dated base salary history.
- Maintain effective-dated commission policies.
- Identify the applicable assignment and commission rate
  using the training session start time.
- Generate commission records only for completed sessions.
- Prevent duplicate commissions for the same booking.
- Store the applied assignment, branch, commission rate
  and calculated commission amount.
- Preserve finalized payroll information.
- Flag missing or inconsistent assignments for investigation.
- Evaluate composite indexes on employee identifiers
  and assignment effective dates.

The assignment validity condition is defined as follows.

`ValidFrom <= SessionStartTime AND (ValidTo IS NULL OR SessionStartTime < ValidTo)`

The proposed supporting tables are listed below.

| Table | Purpose |
|---|---|
| EMPLOYEE | Employee master information |
| EMPLOYEE_ASSIGNMENT | Historical branch assignments |
| SALARY_HISTORY | Historical base salary information |
| COMMISSION_POLICY | Effective commission policies |
| PT_BOOKING | Training sessions and completion status |
| TRAINER_COMMISSION | Historical commission records |
| PAYROLL | Monthly payroll results |

#### 7.5.5. Implementation Trade-offs

| Technique | Expected Benefit | Potential Cost |
|---|---|---|
| Assignment History | Accurate historical branch identification | Additional historical records |
| Effective-dated Policies | Correct historical commission rates | More complex time-based queries |
| Composite Index | Faster historical lookups | Additional storage and maintenance |
| Stored Commission Records | Faster payroll reporting and auditing | Additional consistency requirements |
| Transactional Transfers | Consistent assignment changes | Lock management requirements |

#### 7.5.6. Validation Strategy

Compare the following approaches:

1. Commission calculation using only the current branch.
2. Historical assignment lookup using effective dates.
3. Historical assignment lookup with candidate indexes.
4. Payroll reporting using verified commission records.

The current-branch approach is included as a demonstration
of the historical attribution problem.

Test scenarios must include:

- Employee transfer during a payroll period.
- Sessions immediately before a transfer.
- Sessions beginning exactly at the transfer time.
- Sessions after a transfer.
- Delayed session completion confirmation.
- Cancelled sessions.
- Duplicate completion requests.
- Historical salary changes.
- Historical commission policy changes.
- Missing and overlapping assignment periods.
- Failed employee transfer transactions.

Use the acceptance scenario defined in section 5.8.9
as a reference validation case.

Expected results for the reference scenario:

| Metric | Expected Value |
|---|---:|
| Completed Sessions at CN01 | 2 |
| Completed Sessions at CN02 | 1 |
| CN01 Commission | 200,000 VND |
| CN02 Commission | 150,000 VND |
| Total Commission | 350,000 VND |
| Monthly Base Salary | 8,000,000 VND |
| Monthly Earnings | 8,350,000 VND |

Acceptance criteria:

- Every eligible completed session is attributed
  to exactly one valid historical assignment.
- Cancelled sessions generate zero commission.
- Repeated completion events generate no additional commission.
- Employee transfers do not duplicate monthly base salaries.
- Finalized payroll remains unchanged after subsequent
  salary or commission policy changes.
- Historical lookup performance is evaluated using
  execution time, CPU time and logical reads.

#### 7.5.7. Related Requirements

- FR-M04-07
- FR-M08-04
- FR-M08-05
- FR-M08-06
- FR-M08-07
- NFR-DATA-04
- NFR-REL-01
- NFR-REL-02

### 7.6. Operational Problem and Validation Summary

The following matrix summarizes the relationship between
operational problems, proposed solutions and validation
criteria.

| Problem ID | Baseline Approach | Proposed Improvement | Main Validation Criteria |
|---|---|---|---|
| OP-01 | Eligibility queries without targeted optimization | Composite indexes, filtered indexes and optimized validation queries | Verification below 50 ms and correct access decisions |
| OP-02 | Independent availability checks and booking operations | Transactions, uniqueness enforcement and concurrency-safe updates | Zero duplicate confirmed bookings |
| OP-03 | Repeated aggregation of original transaction data | Indexing, partitioning and summary tables | Accurate reports and P95 query time within the proposed target |
| OP-04 | Repeated aggregation of historical invoices | Incremental updates and daily spending summaries | Accurate balances, correct tiers and reduced calculation costs |
| OP-05 | Current-branch commission calculation | Historical assignments and effective-dated policies | Correct historical attribution and commission amounts |

#### 7.6.1. Common Evaluation Principles

- Use reproducible synthetic datasets.
- Validate primary keys and foreign keys before testing.
- Use equivalent workloads and query parameters
  when comparing performance.
- Record database and application configurations.
- Separate warm-up executions from measured executions.
- Record successful operations, expected rejections
  and unexpected failures separately.
- Validate business correctness before reporting
  performance improvements.
- Measure additional storage and write overhead.
- Document unsuccessful optimization attempts.
- Preserve benchmark scripts and experimental evidence.

#### 7.6.2. Expected Project Deliverables

| Deliverable | Purpose |
|---|---|
| Conceptual ERD | Identify business entities and relationships |
| Relational Schema | Define tables, keys and integrity constraints |
| Data Dictionary | Document attributes and data definitions |
| Transaction Frequency Analysis | Identify frequently executed operations |
| Database Creation Scripts | Reproduce the database structure |
| Synthetic Data Generator | Generate valid benchmark datasets |
| Index and Partition Scripts | Implement physical optimization proposals |
| Stored Procedures | Implement controlled business operations |
| Concurrency Test Scripts | Validate competing transactions |
| Benchmark Reports | Compare baseline and improved implementations |
| REST API | Connect business operations to the web application |
| Web Application | Demonstrate the business workflows |
| Technical Documentation | Explain design decisions and experimental results |

#### 7.6.3. Final Evaluation

Each operational problem must be evaluated using
documented business scenarios and measurable results.

Correctness, performance, storage requirements
and maintenance costs must be considered together
when selecting the final implementation.

Any target that is not achieved must be documented
with observed results, limitations and recommended
future improvements.