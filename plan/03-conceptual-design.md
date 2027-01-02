# FitLife Hub - Conceptual Database Design

## 1. Introduction

### 1.1. Purpose

This document defines the conceptual database model
of the FitLife Hub gym management system.

The conceptual model identifies business entities,
attributes, identifiers, relationships, cardinalities
and business constraints required to support
operations across 12 branches.

The model provides the foundation for logical database
design, physical database design and application
development.

### 1.2. Objectives

The objectives of conceptual database design are to:

- Identify the information required by the system.
- Identify business entities and their attributes.
- Define entity identifiers.
- Establish relationships between business entities.
- Define relationship cardinalities.
- Identify mandatory and optional participation.
- Identify associative entities.
- Preserve historical business information.
- Support transaction processing and reporting.
- Reduce unnecessary data duplication.
- Support future logical database design.
- Validate the model against business requirements.

### 1.3. Reference Documents

The conceptual database model is derived from the
following documents.

- [Business Requirements](./01-business-requirements.md)
- [Business Process Analysis](./02-business-processes.md)

### 1.4. Design Scope

The conceptual design covers the following
business modules.

| Module ID | Module Name |
|---|---|
| M01 | Branch Management |
| M02 | Member and Account Management |
| M03 | Membership Management |
| M04 | Check-in and Booking Management |
| M05 | Sales and Payment Management |
| M06 | Product and Inventory Management |
| M07 | Loyalty Management |
| M08 | Human Resource Management |

The model also supports shared authentication,
authorization, historical data management,
audit requirements and business reporting.

Reporting requirements are evaluated against
the original business entities and relationships.

Physical optimization structures will be evaluated
during physical database design.

## 2. Conceptual Modeling Conventions

### 2.1. Modeling Approach

The conceptual database model uses the
Entity-Relationship model to represent business
information and relationships.

Crow's Foot notation is used to represent
relationship cardinalities and participation
constraints.

Each business module is modeled independently
before integration into the complete conceptual ERD.

### 2.2. Naming Conventions

| Component | Convention | Example |
|---|---|---|
| Entity | Uppercase singular noun | MEMBER |
| Multi-word entity | Uppercase with underscores | INVOICE_DETAIL |
| Attribute | PascalCase | FullName |
| Identifier | Entity name followed by ID | MemberID |
| Relationship | Descriptive verb | purchases |
| Historical entity | Descriptive historical name | SALARY_HISTORY |
| Associative entity | Related entity names or business term | BRANCH_AMENITY |

Entity names must represent business concepts
consistently across all modules.

### 2.3. Entity Classification

| Entity Type | Description | Example |
|---|---|---|
| Master Entity | Represents a core business object | MEMBER |
| Transaction Entity | Represents a business transaction or event | PAYMENT |
| Associative Entity | Represents an association between entities | BRANCH_AMENITY |
| Historical Entity | Preserves changes over time | EMPLOYEE_ASSIGNMENT |
| Reference Entity | Represents reusable business classifications or rules | TIER_RULE |
| Dependent Entity | Represents information whose identity depends on another entity | BRANCH_HOURS |

An entity may satisfy more than one classification
depending on its business responsibilities.

### 2.4. Relationship Cardinalities

| Cardinality | Meaning |
|---|---|
| 0..1 | Zero or one |
| 1..1 | Exactly one |
| 0..N | Zero or many |
| 1..N | One or many |

The minimum cardinality determines whether
participation is mandatory or optional.

The maximum cardinality determines whether
one or multiple related occurrences are permitted.

### 2.5. Attribute Classification

| Attribute Type | Description | Example |
|---|---|---|
| Identifier | Uniquely identifies an entity occurrence | MemberID |
| Simple Attribute | Represents an atomic business value | Phone |
| Composite Attribute | Contains meaningful components | Address |
| Derived Attribute | Can be calculated from other information | Age |
| Optional Attribute | May have no applicable value | CheckOutTime |
| Temporal Attribute | Defines a business time or validity period | ValidFrom |

Derived attributes must have documented
calculation rules.

Decisions to persist derived values will be
evaluated during logical and physical database design.

### 2.6. Historical Data Conventions

Historical information must be preserved whenever
business calculations depend on previous values.

Applicable historical information includes:

- Employee branch assignments.
- Employee base salaries.
- Trainer commission policies.
- Membership tier changes.
- Branch capacity changes.
- Historical selling prices.
- Historical payment transactions.
- Inventory movements.

Effective-dated records use the following convention.

`ValidFrom <= EvaluationTime AND (ValidTo IS NULL OR EvaluationTime < ValidTo)`

The start time is inclusive.

The end time is exclusive.

A missing end time represents an open-ended
validity period.

Overlapping validity periods are prohibited
when only one effective record is permitted.

### 2.7. Conceptual Design Principles

The conceptual model must follow these principles.

- Each entity must have a clear business purpose.
- Each entity occurrence must be uniquely identifiable.
- Attributes must describe the corresponding entity.
- Relationships must reflect documented business rules.
- Mandatory and optional participation must be explicit.
- Historical information must remain traceable.
- Many-to-many relationships must be identified.
- Reusable business classifications should be consistent.
- Derived information must have a defined source.
- Business transactions must remain distinguishable.
- Unnecessary data duplication should be avoided.
- Physical optimization decisions must be evaluated separately.

### 2.8. Module Documentation Structure

Each module contains the following components.

| Component | Description |
|---|---|
| Module Overview | Business purpose and scope |
| Related Requirements | Relevant requirements and business processes |
| Entity Identification | Required business entities |
| Entity Attributes | Identifiers and descriptive information |
| Relationship Analysis | Associations between entities |
| Cardinality Analysis | Minimum and maximum participation |
| Business Constraints | Applicable integrity rules |
| Conceptual ERD | Entity-Relationship diagram |
| Validation Scenarios | Examples used to verify the model |

## 3. M01 – Branch Management

### 3.1. Module Overview

The Branch Management module manages the information
and operational configuration of FitLife Hub branches.

The initial system consists of 12 branches located
across multiple cities.

Each branch maintains its own contact information,
weekly operating hours, available services, amenities
and capacity history.

The conceptual model must support the addition
of new branches without requiring changes to the
database structure.

Branch information is shared across membership
management, attendance, personal training, sales,
inventory, employee management and reporting.

### 3.2. Related Requirements

#### 3.2.1. Functional Requirements

| Requirement ID | Description |
|---|---|
| FR-M01-01 | Search and filter branches |
| FR-M01-02 | View branch details |
| FR-M01-03 | Maintain branch information, capacity and operating hours |
| FR-M01-04 | Maintain branch services and amenities |
| FR-M03-01 | Manage eligible branches for service packages |
| FR-M04-01 | Verify service and branch eligibility |
| FR-RPT-02 | Calculate attendance and historical branch occupancy |

#### 3.2.2. Non-functional Requirements

| Requirement ID | Description |
|---|---|
| NFR-SCAL-01 | Support additional branches without database schema changes |
| NFR-SEC-02 | Enforce role-based permissions and branch-level access restrictions |
| NFR-REL-01 | Preserve atomicity during related business updates |

#### 3.2.3. Related Business Processes

| Process ID | Relationship with Branch Management |
|---|---|
| BP-01 | Identify the registration branch for staff-assisted enrollment |
| BP-02 | Determine membership branch eligibility |
| BP-03 | Identify the invoice issuing branch |
| BP-04 | Verify branch services and record attendance |
| BP-05 | Identify personal training locations |
| BP-06 | Maintain independent branch inventory |
| BP-07 | Identify current and historical employee assignments |
| BP-08 | Generate authorized branch and company reports |

#### 3.2.4. Related Operational Problems

- OP-01 – Peak-hour membership access verification.
- OP-03 – Large historical datasets and slow reporting.
- OP-05 – Historical employee assignment and commission accuracy.

Branch information supports these operational problems
through service availability, historical capacity
and consistent branch identification.

### 3.3. Entity Identification

The Branch Management module contains seven
proposed conceptual entities.

| Entity | Classification | Business Purpose |
|---|---|---|
| BRANCH | Master Entity | Represent an individual gym branch |
| SERVICE | Reference Entity | Maintain the service catalog |
| AMENITY | Reference Entity | Maintain the amenity catalog |
| BRANCH_SERVICE | Associative Entity | Identify services offered by each branch |
| BRANCH_AMENITY | Associative Entity | Identify amenities available at each branch |
| BRANCH_HOURS | Dependent Entity | Define weekly branch operating hours |
| BRANCH_CAPACITY_HISTORY | Historical Entity | Preserve changes in branch capacity |

### 3.4. Entity Attributes

#### 3.4.1. BRANCH

BRANCH represents an individual FitLife Hub location.

**Identifier**

`BranchID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| BranchID | Identifier | Unique branch identifier | Yes |
| BranchName | Simple | Business name of the branch | Yes |
| Address | Descriptive | Street address of the branch | Yes |
| City | Simple | City where the branch operates | Yes |
| Phone | Simple | Branch contact phone number | Yes |

The branch identifier must remain stable when
the branch changes its name, address or contact
information.

Operating hours, service availability, amenities
and historical capacity are represented through
related entities.

#### 3.4.2. SERVICE

SERVICE represents a reusable type of fitness
or wellness service offered by FitLife Hub.

**Identifier**

`ServiceID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| ServiceID | Identifier | Unique service identifier | Yes |
| ServiceName | Simple | Name of the service | Yes |
| Description | Optional | Additional service information | No |

Examples include Gym, Yoga, Personal Training,
GroupX, Spa and Sauna.

A service describes a business offering.

Commercial packages, prices, durations and
membership benefits are managed by M03.

#### 3.4.3. AMENITY

AMENITY represents a facility or supporting
convenience available at a branch.

**Identifier**

`AmenityID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| AmenityID | Identifier | Unique amenity identifier | Yes |
| AmenityName | Simple | Name of the amenity | Yes |
| Description | Optional | Additional amenity information | No |

Examples include showers, lockers, parking areas,
changing rooms and Wi-Fi.

Amenities are managed independently from
membership-controlled services in the initial release.

#### 3.4.4. BRANCH_SERVICE

BRANCH_SERVICE represents the availability of
a specific service at a specific branch.

**Composite Identifier**

`(BranchID, ServiceID)`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| BranchID | Identifying participant | Associated branch | Yes |
| ServiceID | Identifying participant | Associated service | Yes |

Each branch and service combination must be unique.

This entity supports service-based branch searches
and membership access verification.

The availability of a branch service does not
automatically grant a member access to that service.

Membership eligibility must also be verified.

#### 3.4.5. BRANCH_AMENITY

BRANCH_AMENITY represents the availability of
a specific amenity at a specific branch.

**Composite Identifier**

`(BranchID, AmenityID)`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| BranchID | Identifying participant | Associated branch | Yes |
| AmenityID | Identifying participant | Associated amenity | Yes |

Each branch and amenity combination must be unique.

Adding or removing an amenity at one branch
must not affect other branches.

#### 3.4.6. BRANCH_HOURS

BRANCH_HOURS represents the recurring weekly
operating schedule of a branch.

**Composite Identifier**

`(BranchID, DayOfWeek)`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| BranchID | Identifying participant | Associated branch | Yes |
| DayOfWeek | Identifier component | Day of the week | Yes |
| OpeningTime | Temporal | Daily opening time | Yes |
| ClosingTime | Temporal | Daily closing time | Yes |

The initial release adopts the following
operating schedule assumptions.

- Monday is represented by 1.
- Sunday is represented by 7.
- Each branch supports at most one operating interval per day.
- A missing daily schedule represents a closed day.
- Opening time must precede closing time.
- Overnight operating intervals are excluded.
- Special holiday schedules are excluded.

These assumptions may be extended in future releases.

#### 3.4.7. BRANCH_CAPACITY_HISTORY

BRANCH_CAPACITY_HISTORY represents the maximum
occupancy capacity of a branch during a specific
effective period.

**Composite Identifier**

`(BranchID, ValidFrom)`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| BranchID | Identifying participant | Associated branch | Yes |
| ValidFrom | Identifier component and temporal | Beginning of the effective period | Yes |
| ValidTo | Optional temporal | End of the effective period | No |
| Capacity | Simple | Maximum supported occupancy | Yes |

The applicable branch capacity is determined using:

`ValidFrom <= EvaluationTime AND (ValidTo IS NULL OR EvaluationTime < ValidTo)`

Capacity changes must preserve historical records.

Effective periods belonging to the same branch
must not overlap.

The current capacity is obtained from the record
effective at the current evaluation time.

A new capacity value must not overwrite historical
capacity information.

### 3.5. Relationship Analysis

#### 3.5.1. BRANCH and SERVICE

A branch may provide multiple services.

A service may be offered by multiple branches.

The relationship is many-to-many and is represented
through BRANCH_SERVICE.

Each BRANCH_SERVICE occurrence belongs to exactly
one branch and exactly one service.

#### 3.5.2. BRANCH and AMENITY

A branch may provide multiple amenities.

An amenity may be available at multiple branches.

The relationship is many-to-many and is represented
through BRANCH_AMENITY.

Each BRANCH_AMENITY occurrence belongs to exactly
one branch and exactly one amenity.

#### 3.5.3. BRANCH and BRANCH_HOURS

A branch may maintain operating schedules for
multiple days of the week.

Each operating schedule belongs to exactly one branch.

The initial release allows a maximum of seven
weekly operating schedule records per branch.

Each branch may have at most one operating interval
for each day of the week.

#### 3.5.4. BRANCH and BRANCH_CAPACITY_HISTORY

A branch may have multiple historical capacity records.

Each capacity record belongs to exactly one branch.

At any evaluation time, no more than one capacity
record may be effective for the same branch.

Historical records must remain available for
occupancy reporting.

### 3.6. Cardinality Analysis

| Relationship ID | Entity A | Entity B | B per A | A per B |
|---|---|---|---|---|
| REL-M01-01 | BRANCH | BRANCH_SERVICE | 0..N | 1..1 |
| REL-M01-02 | SERVICE | BRANCH_SERVICE | 0..N | 1..1 |
| REL-M01-03 | BRANCH | BRANCH_AMENITY | 0..N | 1..1 |
| REL-M01-04 | AMENITY | BRANCH_AMENITY | 0..N | 1..1 |
| REL-M01-05 | BRANCH | BRANCH_HOURS | 0..7 | 1..1 |
| REL-M01-06 | BRANCH | BRANCH_CAPACITY_HISTORY | 0..N | 1..1 |

#### 3.6.1. Participation Constraints

The conceptual model permits newly configured
branches to exist before all related information
has been completed.

Participation is optional for:

- Branches in service associations.
- Branches in amenity associations.
- Services in branch associations.
- Amenities in branch associations.
- Branches in weekly operating schedules.
- Branches in capacity history.

Participation is mandatory for:

- Each BRANCH_SERVICE occurrence in its BRANCH relationship.
- Each BRANCH_SERVICE occurrence in its SERVICE relationship.
- Each BRANCH_AMENITY occurrence in its BRANCH relationship.
- Each BRANCH_AMENITY occurrence in its AMENITY relationship.
- Each BRANCH_HOURS occurrence in its BRANCH relationship.
- Each BRANCH_CAPACITY_HISTORY occurrence in its BRANCH relationship.

An associative, schedule or historical record
cannot exist without its required participants.

An operational branch should have a configured
operating schedule and a valid effective capacity.

### 3.7. Business Constraints

#### 3.7.1. Branch Identification

- BC-M01-01: Each branch must have a unique identifier.
- BC-M01-02: A branch identifier must remain stable.
- BC-M01-03: A branch must contain the required identification and contact information.
- BC-M01-04: Additional branches must be supported without database schema changes.

#### 3.7.2. Service Management

- BC-M01-05: Each service must have a unique identifier.
- BC-M01-06: Each branch and service combination must be unique.
- BC-M01-07: A branch service association must reference an existing branch and service.
- BC-M01-08: Service availability must be maintained independently for each branch.
- BC-M01-09: Service availability alone must not grant membership access.

#### 3.7.3. Amenity Management

- BC-M01-10: Each amenity must have a unique identifier.
- BC-M01-11: Each branch and amenity combination must be unique.
- BC-M01-12: A branch amenity association must reference an existing branch and amenity.
- BC-M01-13: Updating branch amenities must not modify unrelated branches.

#### 3.7.4. Operating Hours

- BC-M01-14: Each operating schedule must belong to an existing branch.
- BC-M01-15: DayOfWeek must be between 1 and 7.
- BC-M01-16: Each branch may have at most one operating interval per weekday.
- BC-M01-17: OpeningTime must precede ClosingTime.
- BC-M01-18: A missing weekday schedule represents a closed day.

#### 3.7.5. Historical Capacity

- BC-M01-19: Each capacity record must belong to an existing branch.
- BC-M01-20: New capacity values must be positive integers.
- BC-M01-21: ValidFrom must be earlier than ValidTo when ValidTo is present.
- BC-M01-22: Effective capacity periods for the same branch must not overlap.
- BC-M01-23: Each branch may have at most one open-ended capacity period.
- BC-M01-24: Historical capacity changes must preserve previous effective values.
- BC-M01-25: Related changes to capacity periods must be committed atomically.
- BC-M01-26: Historical occupancy must use the capacity effective at the reporting time.
- BC-M01-27: Missing or invalid capacity must produce an unavailable occupancy result.
- BC-M01-28: An ambiguous historical capacity result must be flagged for investigation.

#### 3.7.6. Authorization

- BC-M01-29: Branch managers may update only their assigned branch.
- BC-M01-30: Company management may maintain authorized branches across the system.
- BC-M01-31: Branch directory access must follow the authorization matrix.
- BC-M01-32: Branch information updates must not expose restricted financial or employee information.

### 3.8. Conceptual Entity-Relationship Diagram

The following diagram represents the conceptual
relationships of the Branch Management module.

```mermaid
erDiagram
    BRANCH ||--o{ BRANCH_SERVICE : offers
    SERVICE ||--o{ BRANCH_SERVICE : appears_in
    BRANCH ||--o{ BRANCH_AMENITY : provides
    AMENITY ||--o{ BRANCH_AMENITY : appears_in
    BRANCH ||--o{ BRANCH_HOURS : follows
    BRANCH ||--o{ BRANCH_CAPACITY_HISTORY : records
```

The diagram represents seven conceptual entities
and six identifying relationships.

The many-to-many relationships between branches
and services, and between branches and amenities,
are represented through associative entities.

The maximum of seven weekly operating schedules
per branch is enforced by the business constraints
defined in section 3.7.

Historical capacity information is maintained
independently from branch identification and
contact information.

Entity attributes and identifiers are documented
in section 3.4.

Physical database implementation details will be
defined during the logical and physical design stages.

### 3.9. Validation Scenarios

The following scenarios validate the proposed
conceptual model against branch management
and reporting requirements.

#### Scenario 1 – Multiple Services per Branch

The following branch service associations exist.

| BranchID | ServiceID | ServiceName |
|---|---|---|
| CN01 | SV01 | Gym |
| CN01 | SV02 | Yoga |
| CN01 | SV03 | Personal Training |
| CN02 | SV01 | Gym |
| CN02 | SV02 | Yoga |
| CN03 | SV01 | Gym |

Expected results:

- CN01 provides three services.
- CN02 provides two services.
- CN03 provides one service.
- Searching for Yoga returns CN01 and CN02.
- CN03 is excluded from the Yoga search.

#### Scenario 2 – Duplicate Service Association

An existing association contains:

| BranchID | ServiceID |
|---|---|
| CN01 | SV01 |

An authorized manager attempts to add SV01
to CN01 again.

Expected results:

- The duplicate association is rejected or safely ignored.
- Only one association exists between CN01 and SV01.
- Other branches remain unchanged.

#### Scenario 3 – Independent Branch Amenities

The following amenity associations exist.

| BranchID | AmenityID | AmenityName |
|---|---|---|
| CN01 | AM01 | Shower |
| CN01 | AM02 | Locker |
| CN02 | AM01 | Shower |
| CN02 | AM02 | Locker |

The manager removes the locker amenity from CN01.

Expected results:

- CN01 retains its shower amenity.
- CN01 no longer provides lockers.
- CN02 retains both amenities.
- The original amenity catalog remains unchanged.

#### Scenario 4 – Weekly Operating Hours

CN01 has the following operating schedule.

| DayOfWeek | OpeningTime | ClosingTime |
|---|---|---|
| 1 | 06:00 | 22:00 |
| 2 | 06:00 | 22:00 |
| 3 | 06:00 | 22:00 |
| 4 | 06:00 | 22:00 |
| 5 | 06:00 | 22:00 |
| 6 | 08:00 | 20:00 |
| 7 | 08:00 | 20:00 |

Expected results:

- Monday operating hours are 06:00 to 22:00.
- Sunday operating hours are 08:00 to 20:00.
- Updating Sunday hours does not affect Monday hours.
- A second Sunday interval is rejected.
- An interval from 22:00 to 06:00 is rejected
  under the initial release assumptions.

#### Scenario 5 – Historical Capacity Changes

CN01 has the following capacity history.

| BranchID | Capacity | ValidFrom | ValidTo |
|---|---:|---|---|
| CN01 | 100 | 2027-01-01 | 2027-02-01 |
| CN01 | 200 | 2027-02-01 | NULL |

Assume 80 active visitors at each evaluation time.

| Evaluation Time | Effective Capacity | Occupancy Rate |
|---|---:|---:|
| 2027-01-15 18:00 | 100 | 80% |
| 2027-01-31 23:59 | 100 | 80% |
| 2027-02-01 00:00 | 200 | 40% |
| 2027-02-15 18:00 | 200 | 40% |

Expected results:

- Historical capacity is determined correctly.
- The February capacity change preserves January results.
- Exactly one capacity record is effective at the boundary.
- Historical occupancy follows BP-08.

#### Scenario 6 – Overlapping Capacity Periods

An existing capacity record contains:

| BranchID | Capacity | ValidFrom | ValidTo |
|---|---:|---|---|
| CN01 | 100 | 2027-01-01 | 2027-03-01 |

A new capacity record is proposed.

| BranchID | Capacity | ValidFrom | ValidTo |
|---|---:|---|---|
| CN01 | 150 | 2027-02-01 | 2027-04-01 |

Expected results:

- The overlapping capacity period is rejected.
- The original capacity record remains unchanged.
- No ambiguous historical capacity is introduced.

#### Scenario 7 – Branch Expansion

FitLife Hub currently operates 12 branches.

Company management configures a new branch, CN13.

Expected results:

- A new BRANCH occurrence can be created.
- Existing branch information remains unchanged.
- Services and amenities can be assigned independently.
- Operating hours and capacity can be configured.
- The database structure does not require modification.

#### Scenario 8 – Unauthorized Branch Modification

A branch manager assigned to CN01 attempts
to modify operating hours at CN02.

Expected results:

- The operation is rejected.
- CN02 operating hours remain unchanged.
- No unauthorized modification is committed.

#### Scenario 9 – Missing Historical Capacity

A historical occupancy report is requested
for a period without an effective capacity record.

Expected results:

- The occupancy rate is displayed as unavailable.
- The system must not substitute the current capacity.
- The system must not display a misleading zero percentage.

#### Scenario 10 – Service Availability and Membership Eligibility

Member HV001 owns an active Yoga membership
that covers CN01, CN02 and CN03.

CN03 currently provides Gym only.

The member requests Yoga access at CN03.

Expected results:

- The system identifies the requested service.
- The membership branch coverage check succeeds.
- The branch service availability check fails.
- Yoga access is denied.
- No successful Yoga visit is created.

The scenario validates BR-04-06 and BR-04-07
from the Member Check-in and Check-out process.

## 4. M02 – Member and Account Management

### 4.1. Module Overview

The Member and Account Management module manages
member profiles, online accounts, account linking
and role-based access to the FitLife Hub system.

A member profile represents a customer across
all FitLife Hub branches.

An online account represents an identity that
can authenticate and access authorized application
functions.

Member profiles and online accounts have independent
identifiers and lifecycles.

The conceptual model supports:

- Online member registration.
- Staff-assisted member enrollment.
- Member profile management.
- Member lookup by code or phone number.
- Existing member account linking.
- Authentication and account status management.
- Role-based access control.
- Branch-level and personal data restrictions.
- Loyalty account initialization.
- Registration ownership and traceability.

A member may exist before creating an online account
or purchasing a membership.

Registration alone does not grant access to
fitness services.

### 4.2. Related Requirements

#### 4.2.1. Functional Requirements

| Requirement ID | Description |
|---|---|
| FR-AUTH-01 | Register an online member account |
| FR-AUTH-02 | Authenticate users and open authorized workspaces |
| FR-AUTH-03 | Sign out and terminate the current session |
| FR-AUTH-04 | Manage accounts and permitted role assignments |
| FR-AUTH-05 | Access authorized technical information |
| FR-M02-01 | Create member profiles |
| FR-M02-02 | Search for members by code or phone number |
| FR-M02-03 | View and update permitted personal information |
| FR-M02-04 | Access authorized memberships and visit history |
| FR-M02-05 | Link an existing member profile after verification |
| FR-M07-02 | Retrieve authorized loyalty information |
| FR-M08-01 | Maintain employee profile information |

#### 4.2.2. Non-functional Requirements

| Requirement ID | Description |
|---|---|
| NFR-PERF-03 | Achieve member lookup API response time of 300 ms or less at P95 |
| NFR-DATA-01 | Preserve entity integrity and uniqueness |
| NFR-DATA-03 | Maintain accurate loyalty information |
| NFR-SEC-01 | Require valid authenticated sessions |
| NFR-SEC-02 | Enforce permissions and data scopes |
| NFR-SEC-03 | Protect credentials and sensitive information |
| NFR-REL-01 | Preserve transaction atomicity |
| NFR-REL-02 | Prevent duplicate business effects |

#### 4.2.3. Related Business Processes

| Process ID | Relationship with Member and Account Management |
|---|---|
| BP-01 | Register members and link online accounts |
| BP-02 | Identify members purchasing service packages |
| BP-03 | Identify invoice owners and loyalty accounts |
| BP-04 | Identify members requesting gym access |
| BP-05 | Identify members and assigned trainers |
| BP-06 | Identify purchasing members and sales employees |
| BP-07 | Associate employees with authorized accounts |
| BP-08 | Provide authorized member statistics and reports |

#### 4.2.4. Related Operational Problems

- OP-01 – Peak-hour member identification and access verification.
- OP-04 – Efficient loyalty account and membership tier management.
- OP-05 – Employee identity and historical branch authorization.

Member identification, authentication and membership
eligibility must remain separate business responsibilities.

### 4.3. Entity Identification

The module defines four primary conceptual entities
and references three entities from related modules.

#### 4.3.1. Primary Entities

| Entity | Classification | Business Purpose |
|---|---|---|
| MEMBER | Master Entity | Represent a customer across all branches |
| ACCOUNT | Master Entity | Represent an authenticated application identity |
| ROLE | Reference Entity | Define an authorized application role |
| ACCOUNT_ROLE | Associative Entity | Associate accounts with permitted roles |

#### 4.3.2. Referenced Entities

| Entity | Responsible Module | Business Purpose |
|---|---|---|
| BRANCH | M01 | Identify the original staff-assisted enrollment branch |
| EMPLOYEE | M08 | Identify responsible employees and staff accounts |
| LOYALTY_ACCOUNT | M07 | Maintain member loyalty information |

Referenced entities are shared with their responsible
modules and must not be duplicated.

### 4.4. Entity Attributes

#### 4.4.1. MEMBER

MEMBER represents an individual customer within
the FitLife Hub system.

A member is identified consistently across all branches.

**Identifier**

`MemberID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| MemberID | Identifier | Unique member code | Yes |
| FullName | Simple | Member's full name | Yes |
| Phone | Simple | Contact phone number | Yes |
| Email | Simple | Contact email address | Yes |
| NationalID | Simple | Synthetic national identification number | Yes |
| Gender | Simple | Member gender | Yes |
| DateOfBirth | Temporal | Member date of birth | Yes |
| RegistrationDate | Temporal | Original registration timestamp | Yes |
| RegistrationChannel | Simple | Original registration channel | Yes |

Supported registration channels include:

- Online
- Desk

The member identifier must remain stable when
contact information changes.

Age is derived from DateOfBirth and the applicable
evaluation date.

Member phone numbers support lookup and duplicate
profile detection.

Phone number matching alone does not authorize
account linking.

The responsible employee and registration branch
are represented through relationships with EMPLOYEE
and BRANCH.

The online account association is represented
through the relationship with ACCOUNT.

The original registration creator must remain
traceable through the enrollment information
and audit records.

All demonstration and benchmark data must use
synthetic personal information.

#### 4.4.2. ACCOUNT

ACCOUNT represents an application identity used
for authentication and authorized system access.

**Identifier**

`AccountID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| AccountID | Identifier | Unique account identifier | Yes |
| LoginIdentifier | Simple | Unique application login identifier | Yes |
| PasswordHash | Protected attribute | Password verification hash | Yes |
| AccountStatus | Simple | Current account availability | Yes |
| CreatedAt | Temporal | Account creation timestamp | Yes |
| LastLoginAt | Optional temporal | Most recent successful login | No |

The initial release supports the following account states.

| Status | Description |
|---|---|
| Active | The account may authenticate with valid credentials |
| Disabled | Authentication and protected access are denied |

Account identifiers must remain independent from
member identifiers and employee identifiers.

Plaintext passwords must never be stored.

Password verification must use an established
password hashing library.

Disabling an account must preserve related member,
employee, payment and historical information.

An account may exist without a member profile
when used for employee or administrative access.

An active account alone does not establish
membership eligibility.

#### 4.4.3. ROLE

ROLE represents a reusable application role
with defined business responsibilities.

**Identifier**

`RoleID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| RoleID | Identifier | Unique role identifier | Yes |
| RoleCode | Simple | Unique role abbreviation | Yes |
| RoleName | Simple | Descriptive role name | Yes |
| Description | Optional | Additional role information | No |

The initial role catalog contains:

| RoleID | RoleCode | RoleName |
|---|---|---|
| R01 | MEM | Member |
| R02 | PT | Personal Trainer |
| R03 | REC | Receptionist |
| R04 | SAL | Sales Staff |
| R05 | BM | Branch Manager |
| R06 | CM | Company Management |
| R07 | ADM | System Administrator |

Role permissions must follow the authorization
matrix defined in the Business Requirements document.

VNPAY is an external payment system and is excluded
from the interactive user role catalog.

#### 4.4.4. ACCOUNT_ROLE

ACCOUNT_ROLE represents a current authorized
role assignment.

**Composite Identifier**

`(AccountID, RoleID)`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| AccountID | Identifying participant | Associated account | Yes |
| RoleID | Identifying participant | Assigned role | Yes |
| AssignedAt | Temporal | Time of role assignment | Yes |

An account may hold multiple permitted roles
under the proposed initial design.

Each account and role combination must be unique.

A user may operate only within a currently
assigned and authorized active role.

Role assignment and revocation activities must
be recorded in the shared audit history.

Permission enforcement must follow the active role,
requested operation and authorized data scope.

### 4.5. Relationship Analysis

#### 4.5.1. MEMBER and ACCOUNT

A member may exist without an online account.

A member may be linked to at most one online account.

An account may be associated with at most one
member profile.

The relationship is optional one-to-one.

Linking an account to an existing member must
preserve the original member identifier,
memberships, payment history and loyalty information.

A linked account holding the Member role must
resolve to exactly one corresponding member profile.

#### 4.5.2. MEMBER and LOYALTY_ACCOUNT

Each member must own exactly one loyalty account.

Each loyalty account must belong to exactly one member.

The relationship is mandatory one-to-one.

A loyalty account is initialized when the member
profile is created.

Initial loyalty information includes:

- Zero reward points.
- Silver membership tier.
- Zero initial eligible spending.

Detailed loyalty attributes and calculations
are defined in M07.

#### 4.5.3. BRANCH and MEMBER

A branch may register multiple members through
staff-assisted enrollment.

A member may have at most one original
registration branch.

Desk registration requires an authorized
registration branch.

Online registration does not require a
registration branch under the proposed design.

The registration branch must remain independent
from future membership branch eligibility.

#### 4.5.4. EMPLOYEE and MEMBER

An authorized employee may register multiple members.

A staff-assisted member registration must identify
exactly one responsible employee.

A self-service online registration does not require
an employee registration relationship.

The original responsible employee must remain
traceable after subsequent employee transfers.

#### 4.5.5. EMPLOYEE and ACCOUNT

An employee may have at most one application account
under the proposed initial design.

An account may be associated with at most one
employee profile.

Employee profiles may be created before application
accounts are provisioned.

An employee operating in a branch-restricted role
must have a valid employee association and
applicable branch assignment.

Employee branch authorization must be determined
using the relevant employee assignment information
defined in M08.

#### 4.5.6. ACCOUNT and ROLE

An account may hold multiple permitted roles.

A role may be assigned to multiple accounts.

The many-to-many relationship is represented
through ACCOUNT_ROLE.

Each ACCOUNT_ROLE occurrence must reference
exactly one account and exactly one role.

An authenticated user must have a valid assigned
role before accessing a protected workspace.

### 4.6. Cardinality Analysis

| Relationship ID | Entity A | Entity B | B per A | A per B |
|---|---|---|---|---|
| REL-M02-01 | MEMBER | ACCOUNT | 0..1 | 0..1 |
| REL-M02-02 | MEMBER | LOYALTY_ACCOUNT | 1..1 | 1..1 |
| REL-M02-03 | BRANCH | MEMBER | 0..N | 0..1 |
| REL-M02-04 | EMPLOYEE | MEMBER | 0..N | 0..1 |
| REL-M02-05 | EMPLOYEE | ACCOUNT | 0..1 | 0..1 |
| REL-M02-06 | ACCOUNT | ACCOUNT_ROLE | 0..N | 1..1 |
| REL-M02-07 | ROLE | ACCOUNT_ROLE | 0..N | 1..1 |

#### 4.6.1. Participation Constraints

Mandatory participation applies to:

- Each member in its loyalty account relationship.
- Each loyalty account in its member relationship.
- Each account role assignment in its account relationship.
- Each account role assignment in its role relationship.

Optional participation applies to:

- Members without online accounts.
- Accounts without member profiles.
- Employees without application accounts.
- Accounts without employee profiles.
- Accounts awaiting role assignment.
- Roles without assigned accounts.

Conditional participation applies to:

- Desk registrations requiring a responsible employee.
- Desk registrations requiring a registration branch.
- Member role assignments requiring a member profile.
- Staff operations requiring an appropriate employee profile.
- Branch-restricted operations requiring a valid branch assignment.

Conditional constraints must be validated in addition
to the cardinalities represented in the conceptual ERD.

### 4.7. Business Constraints

#### 4.7.1. Member Identification

- BC-M02-01: Each member must have a unique member identifier.
- BC-M02-02: Member identifiers must remain stable across branches.
- BC-M02-03: Updating contact information must preserve the original member identifier.
- BC-M02-04: Registration must record the original registration timestamp.
- BC-M02-05: Registration must identify the original registration channel.
- BC-M02-06: Registration must preserve the identity of the responsible creator.
- BC-M02-07: Member registration alone must not grant gym access.
- BC-M02-08: Demonstration and benchmark records must use synthetic personal data.

#### 4.7.2. Account Management

- BC-M02-09: Each account must have a unique account identifier.
- BC-M02-10: Each login identifier must be unique.
- BC-M02-11: Plaintext passwords must never be stored.
- BC-M02-12: Disabled accounts must not access protected functions.
- BC-M02-13: Successful authentication must establish a valid session.
- BC-M02-14: Signing out must invalidate the current session.
- BC-M02-15: Expired and revoked sessions must be rejected.
- BC-M02-16: Account status must remain independent from membership validity.

#### 4.7.3. Account Linking

- BC-M02-17: A member may be linked to at most one online account.
- BC-M02-18: An account may be linked to at most one member profile.
- BC-M02-19: A matching phone number alone must not authorize account linking.
- BC-M02-20: Linking an existing profile requires successful verification through an existing contact method.
- BC-M02-21: Existing account associations must not be overwritten during registration.
- BC-M02-22: Invalid or expired verification attempts must preserve existing information.
- BC-M02-23: Ambiguous member matches require authorized manual verification.
- BC-M02-24: Concurrent linking requests must allow at most one successful association.
- BC-M02-25: Account linking must preserve existing purchases, payments and loyalty information.

#### 4.7.4. Enrollment Ownership

- BC-M02-26: Staff-assisted registration must identify the responsible employee.
- BC-M02-27: Staff-assisted registration must identify the original registration branch.
- BC-M02-28: The employee must be authorized to register members at the selected branch.
- BC-M02-29: Online registration must preserve the original self-registration information.
- BC-M02-30: Subsequent employee transfers must not change historical registration ownership.

#### 4.7.5. Loyalty Initialization

- BC-M02-31: Each member must own exactly one loyalty account.
- BC-M02-32: Each loyalty account must belong to exactly one member.
- BC-M02-33: New members must receive zero reward points.
- BC-M02-34: New members must receive the Silver tier.
- BC-M02-35: Linking an account must not create another loyalty account.
- BC-M02-36: Member creation and loyalty initialization must be atomic.

#### 4.7.6. Role Management

- BC-M02-37: Each role must have a unique role identifier and role code.
- BC-M02-38: Each account and role assignment must be unique.
- BC-M02-39: An account may use only currently assigned and authorized roles.
- BC-M02-40: Public registration must not grant employee or administrative roles.
- BC-M02-41: Role assignments must be managed by authorized operations.
- BC-M02-42: Administrative role changes must be recorded in audit logs.
- BC-M02-43: System administrators must not grant themselves business privileges.
- BC-M02-44: Technical administrator accounts must remain separate from business roles in the initial release.

#### 4.7.7. Authorization and Data Protection

- BC-M02-45: Protected requests must require valid authentication.
- BC-M02-46: Backend authorization must validate every protected request.
- BC-M02-47: Members may access only their own private information.
- BC-M02-48: Employee operations must follow the applicable authorization scope.
- BC-M02-49: Branch managers must remain restricted to their authorized branch.
- BC-M02-50: System administrators must not access payroll or business revenue.
- BC-M02-51: Sensitive credentials must not appear in application responses or logs.
- BC-M02-52: Access must be denied unless explicitly authorized.

#### 4.7.8. Transaction Consistency

- BC-M02-53: New online registration must create the required member, account, member role and loyalty information atomically.
- BC-M02-54: Failed registration must not leave partially created records.
- BC-M02-55: Account linking must revalidate the current profile association before committing.
- BC-M02-56: Repeated registration or linking requests must not create duplicate committed associations.

#### 4.7.9. Shared Authentication and Audit Services

Authentication sessions, verification challenges
and audit records support the business operations
of this module.

Their storage, expiration, invalidation and
retention mechanisms will be evaluated during
the shared logical and physical design stages.

Sensitive verification values must not be exposed
through business reports or application logs.

Authorization rules follow the permission matrix
defined in section 4.2 of the Business Requirements
document.

### 4.8. Conceptual Entity-Relationship Diagram

The following conceptual ERD represents member
profiles, online accounts, role assignments,
registration ownership and loyalty account
initialization.

```mermaid
erDiagram
    MEMBER |o..o| ACCOUNT : links_to
    MEMBER ||..|| LOYALTY_ACCOUNT : owns
    BRANCH |o..o{ MEMBER : enrolls_at_desk
    EMPLOYEE |o..o{ MEMBER : registers_at_desk
    EMPLOYEE |o..o| ACCOUNT : signs_in_with
    ACCOUNT ||--o{ ACCOUNT_ROLE : has
    ROLE ||--o{ ACCOUNT_ROLE : grants
```

The diagram contains four primary entities,
three referenced entities and seven relationships.

ACCOUNT_ROLE resolves the many-to-many relationship
between ACCOUNT and ROLE.

MEMBER and ACCOUNT maintain independent identifiers
and optional participation.

MEMBER and LOYALTY_ACCOUNT maintain mandatory
one-to-one participation.

Solid relationship lines represent identifying
relationships.

Dashed relationship lines represent non-identifying
relationships.

Registration channel restrictions and role-dependent
participation constraints are documented separately
in sections 4.6 and 4.7.

The detailed definitions of EMPLOYEE and
LOYALTY_ACCOUNT are provided by M08 and M07.

### 4.9. Validation Scenarios

Each validation scenario uses an independent
initial dataset unless explicitly stated otherwise.

#### Scenario 1 – New Online Registration

A new customer successfully registers an
online member account.

Expected record changes:

| Entity | New Records |
|---|---:|
| MEMBER | 1 |
| ACCOUNT | 1 |
| ACCOUNT_ROLE | 1 |
| LOYALTY_ACCOUNT | 1 |
| MEMBERSHIP | 0 |

Expected results:

- A unique member identifier is generated.
- A unique online account is created.
- The Member role is assigned.
- The loyalty balance is initialized to zero.
- The initial membership tier is Silver.
- No purchased membership is created.
- Gym access is not automatically granted.

#### Scenario 2 – Staff-assisted Registration

Receptionist NV001 registers a new member
at branch CN01.

Expected record changes:

| Entity | New Records |
|---|---:|
| MEMBER | 1 |
| ACCOUNT | 0 |
| ACCOUNT_ROLE | 0 |
| LOYALTY_ACCOUNT | 1 |

Expected results:

- The registration channel is Desk.
- The responsible employee is NV001.
- The registration branch is CN01.
- The member receives a unique member identifier.
- The member may purchase eligible service packages
  through the authorized desk workflow.

#### Scenario 3 – Existing Member Account Linking

Member HV001 has the following existing information.

| Attribute | Value |
|---|---|
| MemberID | HV001 |
| Online Account | None |
| Purchased Memberships | 2 |
| Loyalty Points | 61 |
| Current Tier | Gold |

The member successfully completes account
verification and linking.

Expected results:

- One new ACCOUNT is created.
- One Member role assignment is created.
- The existing MEMBER is preserved.
- The existing LOYALTY_ACCOUNT is preserved.
- Both purchased memberships remain available.
- The loyalty balance remains 61 points.
- The member tier remains Gold.
- The original registration date remains unchanged.

#### Scenario 4 – Duplicate Login Identifier

An existing account uses the login identifier
member001.

A new customer attempts to register using
the same identifier.

Expected results:

- The duplicate login identifier is rejected.
- No additional account is created.
- No partially created member or loyalty information remains.
- Existing account information remains protected.

#### Scenario 5 – Unauthorized Account Linking

A customer provides a phone number matching
an existing member profile.

The customer fails the required verification.

Expected results:

- No account association is created.
- Existing profile information remains unchanged.
- Existing memberships and payment records remain protected.
- No private purchase or loyalty information is disclosed.

#### Scenario 6 – Concurrent Account Linking

Two requests attempt to link different new accounts
to the same unlinked member profile.

Both requests reach the final linking operation
concurrently after completing the required verification.

Expected results:

- Exactly one valid linking request succeeds.
- The conflicting request is rejected.
- Only one account is linked to the member.
- No additional loyalty account is created.
- No incomplete account registration remains.

#### Scenario 7 – Multiple Authorized Roles

Account TK002 is associated with employee PT001
and member HV002.

The account has the following permitted roles.

| AccountID | RoleCode |
|---|---|
| TK002 | PT |
| TK002 | MEM |

Expected results:

- The account may enter the authorized trainer workspace.
- The account may enter the authorized member workspace.
- Member operations use the applicable member scope.
- Trainer operations use the applicable trainer scope.
- Selecting an unassigned role is rejected.

#### Scenario 8 – Disabled Account

Member HV003 owns an account with Disabled status.

The member also owns an active, fully paid membership.

Expected results:

- Online authentication is rejected.
- Existing protected sessions must no longer grant access.
- The member profile remains available to authorized staff.
- Payment and loyalty history remains unchanged.
- The purchased membership is not automatically cancelled.

#### Scenario 9 – Unauthorized Member Access

Member HV001 requests payment information
belonging to member HV002.

Expected results:

- The backend rejects the request.
- No protected payment information is returned.
- Existing records remain unchanged.

#### Scenario 10 – Branch Authorization

A manager assigned to CN01 attempts to retrieve
restricted business information belonging to CN02.

Expected results:

- The backend verifies the manager's effective assignment.
- The requested branch is outside the authorized scope.
- The request is rejected.
- No restricted CN02 information is disclosed.

#### Scenario 11 – Registration Transaction Failure

A database failure occurs after member creation
but before loyalty account initialization.

Expected results:

- The registration transaction is rolled back.
- No partially created member profile remains.
- No incomplete account association remains.
- No duplicate loyalty information is created.
- A subsequent registration attempt can be processed safely.

#### Scenario 12 – Employee Transfer and Registration History

Employee NV001 registers member HV001 at CN01
on January 10, 2027.

NV001 transfers to CN02 on February 1, 2027.

Expected results:

- The original member registration branch remains CN01.
- The original responsible employee remains NV001.
- The employee's current assignment is CN02.
- Historical registration ownership remains accurate.

#### Scenario 13 – Administrative Access Restrictions

An administrator attempts to access restricted
financial or employee compensation information.

| Requested Operation | Expected Result |
|---|---|
| View authorized technical logs | Allowed |
| Manage permitted accounts | Allowed |
| View branch revenue | Denied |
| View employee payroll | Denied |
| Grant a business role to the administrator's own account | Denied |

Administrative operations must preserve the
authorization restrictions defined in the
Business Requirements document.

#### Scenario 14 – Member Contact Update

Member HV001 updates their contact phone number
through an authorized profile update operation.

Expected results:

- The member identifier remains HV001.
- Existing memberships remain associated with HV001.
- Historical invoices remain unchanged.
- Loyalty information remains unchanged.
- The account association remains unchanged.
- Updated contact information follows the applicable
  verification and duplicate detection policies.

## 5. M03 – Membership Management

### 5.1. Module Overview

The Membership Management module manages service
packages, membership purchases, branch eligibility,
renewals, suspensions and personal training benefits.

A service package represents a commercial offering
available for purchase.

A membership represents an individual purchase
of a service package by a specific member for
a defined validity period.

The conceptual model supports:

- Service package catalog management.
- Package pricing and duration management.
- Package eligibility across multiple branches.
- Multiple simultaneous memberships per member.
- Pending membership creation.
- Membership activation after full payment.
- Future membership scheduling.
- Membership renewal history.
- Membership suspension requests and approval.
- Membership expiration.
- Personal training session allowances.
- Membership access verification.
- Historical purchase information.

The model must preserve membership history
and prevent duplicate benefit allocation.

Membership eligibility is evaluated using payment
settlement, validity periods, service coverage,
branch coverage and approved suspension intervals.

### 5.2. Related Requirements

#### 5.2.1. Functional Requirements

| Requirement ID | Description |
|---|---|
| FR-M01-04 | Maintain branch services and amenities |
| FR-M02-04 | Retrieve authorized membership information |
| FR-M03-01 | Maintain service packages |
| FR-M03-02 | Purchase service packages |
| FR-M03-03 | Apply membership benefits after full payment |
| FR-M03-04 | Renew existing memberships |
| FR-M03-05 | Request and approve membership suspensions |
| FR-M03-06 | Retrieve membership validity and PT session information |
| FR-M04-01 | Verify membership eligibility |
| FR-M04-02 | Record visits using qualifying memberships |
| FR-M04-05 | Reserve eligible PT sessions |
| FR-M04-06 | Release reserved sessions after cancellation |
| FR-M04-07 | Consume completed PT sessions |
| FR-M05-01 | Generate membership invoices |
| FR-M05-02 | Preserve transaction prices and discounts |
| FR-M05-06 | Apply full payment settlement effects |
| FR-RPT-03 | Generate package sales rankings |
| FR-RPT-04 | Identify expiring memberships and inactive members |

#### 5.2.2. Non-functional Requirements

| Requirement ID | Description |
|---|---|
| NFR-PERF-01 | Complete membership access verification in less than 50 milliseconds under the defined workload |
| NFR-SCAL-02 | Support peak-hour access verification workloads |
| NFR-SCAL-04 | Support large benchmark datasets |
| NFR-CON-01 | Preserve booking consistency under concurrency |
| NFR-CON-04 | Prevent duplicate payment settlement effects |
| NFR-DATA-01 | Preserve entity and relationship integrity |
| NFR-DATA-02 | Maintain accurate financial information |
| NFR-SEC-01 | Require valid authentication |
| NFR-SEC-02 | Enforce authorized data scopes |
| NFR-REL-01 | Preserve transaction atomicity |
| NFR-REL-02 | Prevent duplicate business effects |

#### 5.2.3. Related Business Processes

| Process ID | Relationship with Membership Management |
|---|---|
| BP-01 | Identify the member purchasing a package |
| BP-02 | Manage purchases, renewals and suspensions |
| BP-03 | Apply verified payment settlement |
| BP-04 | Verify membership access eligibility |
| BP-05 | Reserve and consume personal training sessions |
| BP-08 | Generate membership and package reports |

#### 5.2.4. Related Operational Problems

- OP-01 – Peak-hour check-in congestion.
- OP-02 – Concurrent personal trainer booking conflicts.
- OP-03 – Large historical datasets and slow reporting.
- OP-04 – Efficient loyalty and membership tier calculations.

The membership model provides the business information
required for eligibility verification, session
management and accurate historical reporting.

### 5.3. Entity Identification

The Membership Management module defines four
primary conceptual entities.

#### 5.3.1. Primary Entities

| Entity | Classification | Business Purpose |
|---|---|---|
| PACKAGE | Master Entity | Define a commercial service package |
| PACKAGE_BRANCH | Associative Entity | Identify eligible package branches |
| MEMBERSHIP | Transaction Entity | Represent an individual purchased membership period |
| MEMBERSHIP_SUSPENSION | Transaction Entity | Preserve membership suspension requests and decisions |

#### 5.3.2. Referenced Entities

| Entity | Responsible Module | Business Purpose |
|---|---|---|
| SERVICE | M01 | Identify the service provided by a package |
| BRANCH | M01 | Identify eligible service branches |
| MEMBER | M02 | Identify the membership owner |
| ACCOUNT | M02 | Identify the suspension requester |
| EMPLOYEE | M08 | Identify the authorized decision maker |
| INVOICE | M05 | Determine invoice settlement information |
| INVOICE_DETAIL | M05 | Identify the original purchase line |
| CHECK_IN | M04 | Identify visits authorized by a membership |
| PT_BOOKING | M04 | Identify reserved and consumed training sessions |

#### 5.3.3. Initial Design Assumptions

The initial conceptual design adopts the following
business assumptions.

- Each package represents one service type.
- A member may purchase multiple service packages.
- A package may cover multiple branches.
- Each package invoice line represents one membership.
- A membership may have at most one direct renewal.
- Existing purchased benefits are preserved when
  commercial package terms change.
- Combined multi-service packages may be supported
  through an additional association in future releases.

### 5.4. Entity Attributes

#### 5.4.1. PACKAGE

PACKAGE represents a commercial service offering
available for purchase.

**Identifier**

`PackageID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| PackageID | Identifier | Unique package identifier | Yes |
| PackageName | Simple | Commercial package name | Yes |
| DurationMonths | Simple | Package duration in calendar months | Yes |
| IncludedPTSessions | Simple | Number of included PT sessions | Yes |
| CurrentPrice | Simple | Current catalog selling price | Yes |
| Description | Optional | Additional package information | No |
| PackageStatus | Simple | Current commercial availability | Yes |

Each package belongs to one SERVICE under the
initial design.

The initial package status definitions include:

| Status | Description |
|---|---|
| Active | Available for new purchases |
| Inactive | Unavailable for new purchases |

An inactive package must preserve previously
purchased membership information.

Historical selling prices and discounts are
maintained through INVOICE_DETAIL.

Changing the current catalog price must not modify
previous invoice amounts.

Changes to service coverage, duration, included
session benefits or branch coverage of an already
sold package must preserve existing entitlements.

The initial design creates a new package identifier
for revised contractual terms and retires the previous
offering from new sales.

#### 5.4.2. PACKAGE_BRANCH

PACKAGE_BRANCH represents the association between
a service package and an eligible branch.

**Composite Identifier**

`(PackageID, BranchID)`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| PackageID | Identifying participant | Associated service package | Yes |
| BranchID | Identifying participant | Eligible service branch | Yes |

Each package and branch combination must be unique.

A package may be configured for one or multiple
eligible branches.

A package must have at least one eligible branch
before becoming available for purchase.

Branch service availability and package branch
coverage must be evaluated independently.

Existing purchased branch coverage must remain
traceable when the commercial catalog changes.

#### 5.4.3. MEMBERSHIP

MEMBERSHIP represents an individual purchased
membership period belonging to a specific member.

**Identifier**

`MembershipID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| MembershipID | Identifier | Unique membership identifier | Yes |
| StartTime | Temporal | Inclusive membership start time | Yes |
| ExpiryTime | Temporal | Exclusive membership expiry time | Yes |
| CreatedAt | Temporal | Purchase registration timestamp | Yes |
| TotalSessions | Simple | Total PT sessions granted through settlement | Yes |
| ReservedSessions | Derived | PT sessions assigned to confirmed bookings | Yes |
| CompletedSessions | Derived | PT sessions already delivered | Yes |
| AvailableSessions | Derived | Remaining sessions available for reservation | Yes |
| MembershipStatus | Derived | Effective membership status at evaluation time | Yes |

Each membership must be associated with:

- Exactly one MEMBER.
- Exactly one PACKAGE.
- Exactly one package INVOICE_DETAIL.

A renewal must reference its previous membership
through a recursive relationship.

The initial purchase has no previous membership.

Membership start and expiry timestamps must preserve
the original purchased validity period.

The membership owner and package must agree with
the associated invoice and invoice detail.

The membership identifier remains independent from
the member and package identifiers.

A member may purchase the same package multiple times.

Membership status must be determined using:

- Verified invoice settlement information.
- Membership start time.
- Membership expiry time.
- Approved suspension intervals.
- Applicable evaluation time.

The initial membership status definitions include:

| Status | Description |
|---|---|
| Pending | The associated invoice has not been fully paid |
| Scheduled | Full payment is confirmed but the start time has not been reached |
| Active | The paid membership is within its validity period without an applicable suspension |
| Suspended | The membership is temporarily blocked by an approved suspension |
| Expired | The paid membership has reached its expiry time |

The PT session balance is calculated using:

`AvailableSessions = TotalSessions - ReservedSessions - CompletedSessions`

Pending memberships have no granted PT sessions.

Memberships without personal training benefits
have zero PT session allowances.

Physical storage decisions for derived attributes
will be evaluated during logical and physical design.

#### 5.4.4. MEMBERSHIP_SUSPENSION

MEMBERSHIP_SUSPENSION represents a request to
temporarily suspend a specific membership.

**Identifier**

`SuspensionRequestID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| SuspensionRequestID | Identifier | Unique suspension request identifier | Yes |
| SuspensionStart | Temporal | Inclusive suspension start time | Yes |
| SuspensionEnd | Temporal | Exclusive suspension end time | Yes |
| SuspensionReason | Simple | Business reason for the request | Yes |
| RequestedAt | Temporal | Request submission timestamp | Yes |
| SuspensionRequestStatus | Simple | Current approval status | Yes |
| DecisionTime | Optional temporal | Approval or rejection timestamp | Conditional |
| DecisionNote | Optional | Additional decision information | No |

Each suspension request must reference exactly
one membership and one requesting account.

A decided request must identify the authorized
branch manager responsible for the decision.

The supported request states include:

| Status | Description |
|---|---|
| Pending | Awaiting a management decision |
| Approved | Authorized suspension |
| Rejected | Declined suspension request |

An approved suspension affects membership access
only during its effective interval.

A pending or rejected request must not block access.

A suspension does not automatically extend
the original membership expiry time.

Historical suspension requests must remain
available for authorized review.

### 5.5. Relationship Analysis

#### 5.5.1. SERVICE and PACKAGE

A service may be offered through multiple
commercial packages.

Each package represents exactly one service type
under the initial design.

Packages associated with the same service may
have different prices, durations, session allowances
and branch coverage.

#### 5.5.2. PACKAGE and BRANCH

A package may cover multiple branches.

A branch may accept multiple service packages.

The many-to-many relationship is represented
through PACKAGE_BRANCH.

Each PACKAGE_BRANCH occurrence must identify
exactly one package and exactly one branch.

#### 5.5.3. MEMBER and MEMBERSHIP

A member may exist without purchasing a package.

A member may own multiple current and historical
membership periods.

Each membership belongs to exactly one member.

Purchasing an additional membership must preserve
all existing membership records.

#### 5.5.4. PACKAGE and MEMBERSHIP

A package may be purchased by multiple members.

Each membership must reference exactly one package.

A member may purchase the same package repeatedly.

Previously purchased memberships must preserve
their contractual benefits when the commercial
catalog changes.

#### 5.5.5. INVOICE_DETAIL and MEMBERSHIP

Each purchased membership must reference exactly
one package invoice detail.

Each invoice detail may generate at most
one membership.

A package invoice detail must generate exactly
one corresponding membership.

A retail product invoice detail must not
generate a membership.

The associated invoice determines the verified
payment settlement state.

#### 5.5.6. Recursive Membership Renewal

A membership may reference a previous membership
when created through a renewal operation.

An initial purchase has no previous membership.

The proposed initial design permits at most one
direct successor for each membership period.

Each renewal creates a new membership identifier,
invoice reference and validity period.

Renewal relationships must preserve the same
membership owner and prevent recursive cycles.

#### 5.5.7. MEMBERSHIP and MEMBERSHIP_SUSPENSION

A membership may have multiple suspension requests
throughout its lifetime.

Each suspension request must belong to exactly
one membership.

Suspending one membership must not block
independently eligible memberships.

#### 5.5.8. Suspension Request and Approval

A requesting account may submit multiple
authorized suspension requests.

Each suspension request identifies one requester.

An authorized branch manager may decide multiple
suspension requests.

A pending request has no decision maker.

An approved or rejected request must identify
exactly one responsible manager.

#### 5.5.9. MEMBERSHIP and PT_BOOKING

A membership with personal training benefits
may support multiple training appointments.

Each successfully created PT booking must identify
exactly one qualifying membership.

Appointment confirmation reserves one session.

Valid cancellation releases one reserved session.

Completion converts one reserved session into
one completed session.

#### 5.5.10. MEMBERSHIP and CHECK_IN

A membership may authorize multiple successful visits.

Each successful visit must identify exactly
one qualifying membership.

A check-in alone must not consume a personal
training session.

### 5.6. Cardinality Analysis

| Relationship ID | Entity A | Entity B | B per A | A per B |
|---|---|---|---|---|
| REL-M03-01 | SERVICE | PACKAGE | 0..N | 1..1 |
| REL-M03-02 | PACKAGE | PACKAGE_BRANCH | 0..N | 1..1 |
| REL-M03-03 | BRANCH | PACKAGE_BRANCH | 0..N | 1..1 |
| REL-M03-04 | PACKAGE | MEMBERSHIP | 0..N | 1..1 |
| REL-M03-05 | MEMBER | MEMBERSHIP | 0..N | 1..1 |
| REL-M03-06 | INVOICE | INVOICE_DETAIL | 1..N | 1..1 |
| REL-M03-07 | INVOICE_DETAIL | MEMBERSHIP | 0..1 | 1..1 |
| REL-M03-08 | Previous MEMBERSHIP | Renewal MEMBERSHIP | 0..1 | 0..1 |
| REL-M03-09 | MEMBERSHIP | MEMBERSHIP_SUSPENSION | 0..N | 1..1 |
| REL-M03-10 | ACCOUNT | MEMBERSHIP_SUSPENSION | 0..N | 1..1 |
| REL-M03-11 | EMPLOYEE | MEMBERSHIP_SUSPENSION | 0..N | 0..1 |
| REL-M03-12 | MEMBERSHIP | PT_BOOKING | 0..N | 1..1 |
| REL-M03-13 | MEMBERSHIP | CHECK_IN | 0..N | 1..1 |

#### 5.6.1. Participation Constraints

Mandatory participation applies to:

- Memberships in their member relationships.
- Memberships in their package relationships.
- Purchased memberships in their invoice detail relationships.
- Package branch associations in both identifying relationships.
- Suspension requests in their membership relationships.
- Suspension requests in their requester relationships.
- Successful visits in their qualifying membership relationships.
- PT bookings in their qualifying membership relationships.

Optional participation applies to:

- Members without purchased memberships.
- Packages without previous purchases.
- Memberships without suspension requests.
- Memberships without PT appointments.
- Memberships without recorded visits.
- Initial purchases without previous memberships.

Conditional participation applies to:

- Available packages requiring eligible branches.
- Package invoice lines requiring corresponding memberships.
- Approved or rejected suspension requests requiring a decision maker.
- Renewal memberships requiring a previous membership.
- PT bookings requiring applicable training benefits.

### 5.7. Business Constraints

#### 5.7.1. Package Management

- BC-M03-01: Each package must have a unique identifier.
- BC-M03-02: Each package must reference an existing service.
- BC-M03-03: Package duration must be a positive number of calendar months.
- BC-M03-04: Included PT sessions must be a non-negative integer.
- BC-M03-05: Package selling prices must be positive.
- BC-M03-06: Only active commercial packages may be selected for new purchases.
- BC-M03-07: Package price changes must preserve historical selling prices.
- BC-M03-08: Package deactivation must preserve existing membership benefits.
- BC-M03-09: Revised contractual terms must preserve previously purchased entitlements.

#### 5.7.2. Package Branch Coverage

- BC-M03-10: Each package and branch combination must be unique.
- BC-M03-11: Each package branch association must reference existing entities.
- BC-M03-12: An available package must cover at least one branch.
- BC-M03-13: Package configuration must validate the applicable branch service.
- BC-M03-14: Membership access requires the requested branch to be covered.
- BC-M03-15: Branch service availability must be verified independently from package coverage.

#### 5.7.3. Membership Purchase

- BC-M03-16: Each membership must have a unique identifier.
- BC-M03-17: Each membership must belong to exactly one member.
- BC-M03-18: Each membership must reference exactly one package.
- BC-M03-19: Each purchased membership must reference exactly one package invoice detail.
- BC-M03-20: Each package invoice detail must generate exactly one membership.
- BC-M03-21: Product invoice details must not generate memberships.
- BC-M03-22: A member may hold multiple memberships simultaneously.
- BC-M03-23: Purchasing an additional package must preserve existing memberships.
- BC-M03-24: The membership owner must match the corresponding invoice owner.
- BC-M03-25: The purchased package must match the corresponding invoice detail.
- BC-M03-26: Membership expiry must occur after its start time.

#### 5.7.4. Membership Activation

- BC-M03-27: The associated invoice must be fully paid before benefits become available.
- BC-M03-28: Partial payments must not activate any membership associated with the unsettled invoice.
- BC-M03-29: Fully paid future memberships must remain Scheduled until their start time.
- BC-M03-30: Membership start times are inclusive.
- BC-M03-31: Membership expiry times are exclusive.
- BC-M03-32: Expired memberships must not grant access.
- BC-M03-33: Repeated payment confirmations must not duplicate membership benefits.
- BC-M03-34: Each eligible PT allowance must be initialized at most once per purchased membership.

#### 5.7.5. Membership Renewal

- BC-M03-35: Each renewal must create a new membership period.
- BC-M03-36: Renewal operations must preserve the previous membership record.
- BC-M03-37: Each renewal must reference the previous membership.
- BC-M03-38: Renewing an active membership must use its expiry time as the new start time.
- BC-M03-39: Renewing an expired membership must use a newly selected valid start time.
- BC-M03-40: Renewal must preserve historical invoice and pricing information.
- BC-M03-41: A membership must not reference itself as its previous period.
- BC-M03-42: Renewal relationships must not form cycles.
- BC-M03-43: Renewal periods must belong to the same member.
- BC-M03-44: Each membership period may have at most one direct renewal under the initial design.

#### 5.7.6. Membership Suspension

- BC-M03-45: Each suspension request must reference exactly one membership.
- BC-M03-46: Suspension end time must be later than suspension start time.
- BC-M03-47: The requested interval must fall within the membership validity period.
- BC-M03-48: Each request must identify its authorized requester.
- BC-M03-49: Only an authorized branch manager may approve or reject a suspension request.
- BC-M03-50: A management decision must record the responsible manager and decision time.
- BC-M03-51: Pending requests must not block membership access.
- BC-M03-52: Rejected requests must not block membership access.
- BC-M03-53: Approved suspensions must block access during the effective interval.
- BC-M03-54: Suspension start times are inclusive and end times are exclusive.
- BC-M03-55: Approved suspension periods for the same membership must not overlap.
- BC-M03-56: Suspension must not automatically extend the membership expiry time.
- BC-M03-57: Suspending one membership must preserve other eligible memberships.
- BC-M03-58: Conflicting confirmed PT bookings must be resolved before approving an affected suspension.

#### 5.7.7. Personal Training Benefits

- BC-M03-59: TotalSessions must never be negative.
- BC-M03-60: ReservedSessions must never be negative.
- BC-M03-61: CompletedSessions must never be negative.
- BC-M03-62: AvailableSessions must never be negative.
- BC-M03-63: ReservedSessions plus CompletedSessions must not exceed TotalSessions.
- BC-M03-64: Each confirmed PT booking must reserve exactly one session.
- BC-M03-65: An authorized booking cancellation must release its reservation exactly once.
- BC-M03-66: Completion must consume the corresponding reservation exactly once.
- BC-M03-67: A membership must cover the entire requested PT session.
- BC-M03-68: An approved suspension must not overlap the requested PT session.
- BC-M03-69: Attendance recording alone must not consume PT sessions.

#### 5.7.8. Eligibility and Transaction Consistency

- BC-M03-70: All access eligibility conditions must be satisfied by the same membership.
- BC-M03-71: An ineligible membership must not invalidate another eligible membership.
- BC-M03-72: Invoice creation, invoice detail creation and pending membership creation must be atomic.
- BC-M03-73: Membership benefit allocation must participate in the verified payment settlement transaction.
- BC-M03-74: Duplicate purchase requests must not create duplicate committed purchase effects.
- BC-M03-75: Competing operations must not consume the same final available PT session.
- BC-M03-76: Failed membership operations must preserve previously committed valid information.
- BC-M03-77: Related suspension approvals and PT bookings must remain consistent under concurrency.
- BC-M03-78: Membership access verification must use the applicable evaluation time.

#### 5.7.9. Membership Status Evaluation

Membership status is evaluated using the following
priority order.

| Priority | Condition | Result |
|---|---|---|
| 1 | Invoice has not reached verified full settlement | Pending |
| 2 | EvaluationTime is earlier than StartTime | Scheduled |
| 3 | EvaluationTime is greater than or equal to ExpiryTime | Expired |
| 4 | An approved suspension covers EvaluationTime | Suspended |
| 5 | All preceding conditions are false | Active |

For historical evaluation, payment settlement and
suspension decisions must be evaluated using the
information effective at the requested time.

Business dates and times follow Vietnam local time.

#### 5.7.10. Membership Validity

The validity period is defined using:

`StartTime <= EvaluationTime AND EvaluationTime < ExpiryTime`

An approved suspension applies when:

`SuspensionStart <= EvaluationTime AND EvaluationTime < SuspensionEnd`

A membership qualifies for a requested service
when all applicable conditions are satisfied.

- The membership belongs to the requesting member.
- The associated invoice is fully paid.
- The membership has started.
- The membership has not expired.
- No approved suspension covers the requested time.
- The package supports the requested service.
- The package covers the requested branch.
- The branch provides the requested service.

All membership-specific conditions must be
satisfied by one qualifying membership.

#### 5.7.11. Personal Training Eligibility

A personal training booking requires a membership
that covers the entire training interval.

`MEMBERSHIP.StartTime <= PT_BOOKING.SessionStartTime AND PT_BOOKING.SessionEndTime <= MEMBERSHIP.ExpiryTime`

An approved suspension overlaps a training session
when both conditions are true.

`MEMBERSHIP_SUSPENSION.SuspensionStart < PT_BOOKING.SessionEndTime AND PT_BOOKING.SessionStartTime < MEMBERSHIP_SUSPENSION.SuspensionEnd`

Only suspension requests with an Approved status
participate in this evaluation.

A booking must also satisfy the applicable trainer,
branch, availability and scheduling rules defined
in BP-05.

#### 5.7.12. PT Session Balance

The available session balance is defined as:

`AvailableSessions = TotalSessions - ReservedSessions - CompletedSessions`

The following constraints must always hold:

- TotalSessions >= 0.
- ReservedSessions >= 0.
- CompletedSessions >= 0.
- AvailableSessions >= 0.
- ReservedSessions + CompletedSessions <= TotalSessions.

The implementation must preserve consistency between
membership balances and original booking records.

#### 5.7.13. Transaction Boundaries

Membership purchase processing contains two
separate transaction boundaries.

**Purchase Creation Transaction**

1. Validate the member and selected packages.
2. Validate purchase terms and branch eligibility.
3. Create the invoice.
4. Create the corresponding invoice details.
5. Create one pending membership per package line.
6. Commit all related purchase records together.

**Payment Settlement Transaction**

1. Verify the payment outcome through BP-03.
2. Update the applicable payment and invoice information.
3. Determine whether the invoice first became fully paid.
4. Apply eligible membership benefits exactly once.
5. Initialize eligible PT session allowances.
6. Apply other required settlement effects.
7. Commit the related changes together.

The system must not keep a database transaction
open while waiting for an external payment response.

A failed internal settlement after external payment
confirmation must follow the payment reconciliation
process defined in BP-03.

### 5.8. Conceptual Entity-Relationship Diagrams

#### 5.8.1. Package Catalog and Membership Purchase

```mermaid
erDiagram
    SERVICE ||..o{ PACKAGE : classifies
    PACKAGE ||--o{ PACKAGE_BRANCH : covers
    BRANCH ||--o{ PACKAGE_BRANCH : accepts
    PACKAGE ||..o{ MEMBERSHIP : defines
    MEMBER ||..o{ MEMBERSHIP : owns
    INVOICE ||..|{ INVOICE_DETAIL : contains
    INVOICE_DETAIL ||..o| MEMBERSHIP : originates
```

The diagram represents service package classification,
branch coverage, membership ownership and purchase
traceability.

PACKAGE_BRANCH resolves the many-to-many relationship
between PACKAGE and BRANCH.

Each purchased membership references an individual
package invoice detail.

Product invoice details do not create memberships.

#### 5.8.2. Membership Lifecycle and Service Usage

```mermaid
erDiagram
    MEMBERSHIP |o..o| MEMBERSHIP : precedes
    MEMBERSHIP ||..o{ MEMBERSHIP_SUSPENSION : receives
    ACCOUNT ||..o{ MEMBERSHIP_SUSPENSION : requests
    EMPLOYEE |o..o{ MEMBERSHIP_SUSPENSION : decides
    MEMBERSHIP ||..o{ PT_BOOKING : funds
    MEMBERSHIP ||..o{ CHECK_IN : authorizes
```

The recursive membership relationship preserves
the original purchase and subsequent renewal periods.

Suspension requests retain their original requester,
decision information and effective intervals.

Personal training appointments and successful
visits reference their qualifying memberships.

The complete module model contains four primary
entities, nine referenced entities and thirteen
documented relationships.

Detailed attendance and PT booking behavior
is defined in M04.

Detailed invoice and settlement behavior
is defined in M05.

### 5.9. Validation Scenarios

Each scenario uses an independent initial dataset
unless explicitly stated otherwise.

All monetary amounts are expressed in VND.

#### Scenario 1 – Multiple Package Purchase

Member HV002 purchases the following packages.

| Package | Price |
|---|---:|
| Gym 3 Months | 1,500,000 |
| Yoga 3 Months | 1,200,000 |
| Subtotal | 2,700,000 |
| Discount | 200,000 |
| Invoice Total | 2,500,000 |

Expected new records:

| Entity | New Records |
|---|---:|
| INVOICE | 1 |
| INVOICE_DETAIL | 2 |
| MEMBERSHIP | 2 |

Both memberships remain Pending until the
associated invoice is fully paid.

#### Scenario 2 – Partial Payment and Failed Payment

Invoice HD001 has a total value of 2,500,000.

| PaymentID | Amount | Status |
|---|---:|---|
| P01 | 500,000 | Success |
| P02 | 2,000,000 | Failed |

Expected results:

- Successful collections equal 500,000.
- The remaining balance equals 2,000,000.
- The invoice remains PartiallyPaid.
- Both associated memberships remain Pending.
- No membership benefits are granted.

#### Scenario 3 – Full Payment with Different Start Dates

Invoice HD001 becomes fully paid on December 30, 2026.

| Membership | Start Date | Expiry Date | Expected Status |
|---|---|---|---|
| Gym | 2026-12-30 | 2027-03-30 | Active |
| Yoga | 2027-01-01 | 2027-04-01 | Scheduled |

Expected results:

- The Gym membership becomes eligible for access.
- The Yoga membership remains Scheduled.
- Yoga becomes Active when its start time is reached.
- Both original purchase records remain available.

#### Scenario 4 – Repeated Purchase of the Same Package

Member HV001 purchases package PK001 three times.

| MembershipID | MemberID | PackageID |
|---|---|---|
| MS001 | HV001 | PK001 |
| MS002 | HV001 | PK001 |
| MS003 | HV001 | PK001 |

Expected results:

- Three independent membership periods exist.
- Each membership has a unique identifier.
- Each period references its corresponding invoice detail.
- Historical purchases remain available.

#### Scenario 5 – Active Membership Renewal

An existing membership is valid from January 1,
2027 until April 1, 2027.

The member purchases a three-month renewal
on March 20, 2027.

| Attribute | Expected Value |
|---|---|
| PreviousMembershipID | MS001 |
| NewMembershipID | MS002 |
| NewStartTime | 2027-04-01 00:00 |
| NewExpiryTime | 2027-07-01 00:00 |

Expected results:

- The previous membership remains unchanged.
- The fully paid renewal is initially Scheduled.
- The original period expires when the renewal begins.
- No original purchase information is overwritten.

#### Scenario 6 – Expired Membership Renewal

A membership expired on April 1, 2027.

The member purchases a new three-month renewal
on May 15, 2027 and selects the same day
as the new start date.

Expected results:

- The previous membership remains Expired.
- The renewal starts on May 15, 2027.
- The renewal expires on August 15, 2027.
- No membership benefits are backdated.
- The original membership remains traceable.

#### Scenario 7 – Approved Membership Suspension

A fully paid membership is valid from January 1,
2027 until April 1, 2027.

An approved suspension covers February 10, 2027
until February 20, 2027.

| Evaluation Date | Expected Status |
|---|---|
| 2027-02-09 | Active |
| 2027-02-10 | Suspended |
| 2027-02-19 | Suspended |
| 2027-02-20 | Active |
| 2027-04-01 | Expired |

Expected results:

- The membership is blocked only during the approved interval.
- The original expiry time remains unchanged.
- Historical suspension information remains available.

#### Scenario 8 – Pending and Rejected Suspension

A member submits a suspension request for
an otherwise valid membership.

Expected results:

- A Pending request does not block access.
- A Rejected request does not block access.
- A rejected request preserves the responsible decision maker.
- The original membership remains unchanged.

#### Scenario 9 – Independent Membership Eligibility

A member owns two fully paid memberships.

| Membership | Status |
|---|---|
| Gym | Suspended |
| Yoga | Active |

Both packages cover the requested branch.

Expected results:

- Gym access is denied.
- Yoga access is allowed when the branch provides Yoga.
- The Yoga membership does not grant Gym access.
- The Gym suspension does not affect Yoga eligibility.

#### Scenario 10 – Branch Coverage Restrictions

Package PK001 covers CN01 only.

Both CN01 and CN02 provide Gym services.

The member owns an active PK001 membership.

Expected results:

- Gym access at CN01 is eligible.
- Gym access at CN02 is rejected.
- Branch service availability alone does not grant access.
- No unauthorized successful visit is created.

#### Scenario 11 – Historical Package Price

An existing member purchases a package for 1,500,000.

Company management subsequently changes the
catalog price to 1,800,000.

Expected results:

- The new catalog price equals 1,800,000.
- The original invoice detail remains 1,500,000.
- The previous membership remains unchanged.
- Historical sales reports preserve the original price.

#### Scenario 12 – Package Coverage Revision

Package PK002 originally covers CN01, CN02 and CN03.

Company management creates a revised offering PK006
covering CN01 and CN02.

PK002 becomes unavailable for new purchases.

Expected results:

- Existing PK002 memberships retain their original coverage.
- New PK006 purchases cover CN01 and CN02 only.
- Historical package associations remain traceable.
- Previously purchased entitlements are preserved.

#### Scenario 13 – PT Session Lifecycle

A fully paid membership grants ten PT sessions.

| Event | Total | Reserved | Completed | Available |
|---|---:|---:|---:|---:|
| Initial allowance | 10 | 0 | 0 | 10 |
| First booking | 10 | 1 | 0 | 9 |
| Second booking | 10 | 2 | 0 | 8 |
| Complete first booking | 10 | 1 | 1 | 8 |
| Cancel second booking | 10 | 0 | 1 | 9 |

Expected results:

- Session balances remain non-negative.
- Completion does not deduct an additional available session.
- Valid cancellation releases one reservation.
- Historical bookings remain available.

#### Scenario 14 – Duplicate Payment Confirmation

A purchased PT package contains ten sessions.

The same successful payment confirmation is received
multiple times.

Expected results:

- Exactly one purchased membership exists.
- Exactly ten PT sessions are initially granted.
- No duplicate invoice detail exists.
- No duplicate loyalty award is generated.

#### Scenario 15 – Concurrent Final PT Session Reservation

A membership contains the following session balance.

| Attribute | Value |
|---|---:|
| TotalSessions | 10 |
| ReservedSessions | 0 |
| CompletedSessions | 9 |
| AvailableSessions | 1 |

Two valid requests attempt to reserve different
training slots using the same membership concurrently.

Expected results:

- Exactly one reservation succeeds.
- The competing request is rejected.
- ReservedSessions equals one.
- AvailableSessions equals zero.
- The membership balance never becomes negative.

#### Scenario 16 – Suspension and Booking Conflict

A member has a confirmed PT booking on
February 15, 2027 from 18:00 to 19:00.

A suspension request is submitted for February 10
until February 20, 2027.

Expected results:

- The affected confirmed appointment is identified.
- Suspension approval is blocked until the conflict
  is resolved under the applicable booking rules.
- No PT session is lost.
- No conflicting committed state is created.

#### Scenario 17 – Membership Expiry Boundary

A membership expires at April 1, 2027 00:00.

| Evaluation Time | Expected Eligibility |
|---|---|
| 2027-03-31 23:59 | Eligible |
| 2027-04-01 00:00 | Ineligible |
| 2027-04-01 00:01 | Ineligible |

All other eligibility conditions are satisfied.

The result must follow the exclusive expiry boundary.

#### Scenario 18 – Purchase Transaction Failure

A database failure occurs after invoice creation
but before all pending memberships are created.

Expected results:

- The incomplete purchase transaction is rolled back.
- No partially created invoice remains.
- No orphan invoice detail remains.
- No incomplete membership remains.
- Existing membership periods remain unchanged.

#### Scenario 19 – Overlapping Approved Suspensions

An existing approved suspension covers February 10
until February 20, 2027.

A second suspension request covers February 15
until February 25, 2027.

Expected results:

- The overlapping approval is rejected.
- The original approved suspension remains unchanged.
- No overlapping approved intervals are committed.

#### Scenario 20 – Consistent Membership Selection

Member HV001 owns two active memberships.

| Membership | Service | Eligible Branch |
|---|---|---|
| MS001 | Gym | CN01 |
| MS002 | Yoga | CN02 |

The member requests Gym access at CN02.

CN02 provides Gym services.

Expected results:

- MS001 fails branch eligibility.
- MS002 fails service eligibility.
- The system must not combine benefits from different memberships.
- Gym access is rejected.
- No successful visit is created.

The scenario validates BR-04-08 from BP-04.

## 6. M04 – Check-in and Booking Management

### 6.1. Module Overview

The Check-in and Booking Management module manages
member attendance, service access verification and
personal training appointments across FitLife Hub
branches.

The module records actual member visits and maintains
the relationship between service usage and purchased
membership entitlements.

It also manages personal training availability,
appointment reservations, cancellations, session
completion and trainer reviews.

The main responsibilities include:

- Member identification for attendance processing.
- Membership access verification.
- Check-in and check-out recording.
- Open visit management.
- Attendance history retrieval.
- Personal trainer availability retrieval.
- Personal training appointment booking.
- Appointment cancellation.
- Training session completion.
- PT session reservation and consumption.
- Trainer review management.
- Trainer commission event generation.
- Duplicate request prevention.
- Concurrent attendance and booking consistency.
- Attendance and trainer performance reporting support.

A successful visit represents actual attendance
at a service branch.

A personal training booking represents a scheduled
training appointment and its associated membership
reservation.

Attendance and appointment processing maintain
independent business lifecycles.

### 6.2. Related Requirements

#### 6.2.1. Functional Requirements

| Requirement ID | Description |
|---|---|
| FR-M01-02 | Retrieve branch information |
| FR-M01-04 | Maintain branch service availability |
| FR-M02-02 | Identify existing members |
| FR-M02-04 | Retrieve authorized membership information |
| FR-M03-03 | Apply fully paid membership benefits |
| FR-M03-05 | Manage membership suspensions |
| FR-M03-06 | Retrieve membership validity and PT session balances |
| FR-M04-01 | Verify service access eligibility |
| FR-M04-02 | Record successful member visits |
| FR-M04-03 | Process member check-out |
| FR-M04-04 | Retrieve available personal training slots |
| FR-M04-05 | Confirm personal training appointments |
| FR-M04-06 | Cancel personal training appointments |
| FR-M04-07 | Complete personal training sessions |
| FR-M04-08 | Submit and retrieve trainer reviews |
| FR-M04-09 | Retrieve authorized PT appointments |
| FR-M08-02 | Manage employee shift and leave requests |
| FR-M08-03 | Approve employee scheduling requests |
| FR-M08-04 | Maintain historical employee assignments |
| FR-M08-06 | Record trainer commissions |
| FR-M08-08 | Generate trainer performance reports |
| FR-RPT-02 | Generate attendance and occupancy reports |

#### 6.2.2. Non-functional Requirements

| Requirement ID | Description |
|---|---|
| NFR-PERF-01 | Complete membership access verification in less than 50 milliseconds |
| NFR-PERF-02 | Achieve a check-in API P95 response time of at most 500 milliseconds |
| NFR-SCAL-02 | Support peak-hour check-in workloads |
| NFR-SCAL-03 | Support increasing historical attendance volumes |
| NFR-SCAL-04 | Support large synthetic benchmark datasets |
| NFR-CON-01 | Prevent conflicting confirmed appointments |
| NFR-CON-02 | Prevent multiple open visits for the same member |
| NFR-DATA-01 | Preserve entity and relationship integrity |
| NFR-DATA-04 | Preserve historical assignment and commission accuracy |
| NFR-SEC-01 | Require authenticated access |
| NFR-SEC-02 | Enforce role and branch authorization |
| NFR-REL-01 | Preserve transaction atomicity |
| NFR-REL-02 | Prevent duplicate business effects |
| NFR-USE-02 | Provide clear operation results and error messages |

#### 6.2.3. Related Business Processes

| Process ID | Relationship with Check-in and Booking Management |
|---|---|
| BP-01 | Identify members and authenticated accounts |
| BP-02 | Determine membership eligibility and available benefits |
| BP-03 | Verify membership payment settlement |
| BP-04 | Process member check-in and check-out |
| BP-05 | Manage personal training appointments |
| BP-07 | Determine trainer assignments and commissions |
| BP-08 | Generate attendance and trainer performance reports |

#### 6.2.4. Related Operational Problems

- OP-01 – Peak-hour check-in congestion.
- OP-02 – Concurrent personal trainer booking conflicts.
- OP-03 – Large historical datasets and slow reporting.
- OP-05 – Inaccurate employee assignment history and commission calculations.

### 6.3. Entity Identification

#### 6.3.1. Primary Entities

| Entity | Classification | Business Purpose |
|---|---|---|
| CHECK_IN | Transaction Entity | Record an actual member visit |
| PT_BOOKING | Transaction Entity | Represent a personal training appointment |
| TRAINER_REVIEW | Dependent Entity | Preserve feedback for a completed training appointment |

#### 6.3.2. Supporting Entities

| Entity | Classification | Business Purpose |
|---|---|---|
| ATTENDANCE_REQUEST | Transaction Entity | Preserve attendance request identities and outcomes |
| BOOKING_REQUEST | Transaction Entity | Preserve booking operation identities and outcomes |

Supporting entities provide request traceability
and prevent duplicate business effects during retries.

#### 6.3.3. Referenced Entities

| Entity | Responsible Module | Business Purpose |
|---|---|---|
| BRANCH | M01 | Identify the actual service branch |
| SERVICE | M01 | Identify the requested service |
| BRANCH_SERVICE | M01 | Verify service availability |
| MEMBER | M02 | Identify the attending or booking member |
| ACCOUNT | M02 | Identify authenticated actors |
| PACKAGE | M03 | Determine purchased service benefits |
| PACKAGE_BRANCH | M03 | Verify branch coverage |
| MEMBERSHIP | M03 | Determine access eligibility and PT allowances |
| MEMBERSHIP_SUSPENSION | M03 | Identify approved suspension intervals |
| EMPLOYEE | M08 | Identify trainers and responsible employees |
| EMPLOYEE_ASSIGNMENT | M08 | Determine historical trainer assignments |
| WORK_SHIFT | M08 | Determine approved working intervals |
| LEAVE_REQUEST | M08 | Identify approved leave |
| COMMISSION_POLICY | M08 | Determine applicable commission rates |
| TRAINER_COMMISSION | M08 | Record completed training commissions |

#### 6.3.4. Initial Design Assumptions

- Each successful visit represents one actual entry.
- Each visit references one qualifying membership.
- Each member may complete multiple visits per day.
- A member may have at most one open visit across all branches.
- Each PT appointment belongs to one member and one trainer.
- All PT appointments start on the hour.
- Each PT appointment lasts exactly 60 minutes.
- Adjacent training appointments are allowed.
- Each confirmed appointment reserves one PT session.
- Appointment slot availability is derived from approved schedules and existing bookings.
- Personal trainers are employees with an authorized trainer role.
- Business dates and times follow Vietnam local time.

### 6.4. Entity Attributes

#### 6.4.1. CHECK_IN

CHECK_IN represents a successful member visit
at a FitLife Hub branch.

**Identifier**

`CheckInID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| CheckInID | Identifier | Unique attendance identifier | Yes |
| CheckInTime | Temporal | Actual entry timestamp | Yes |
| CheckOutTime | Optional temporal | Actual departure timestamp | Conditional |
| DeviceID | Simple | Entry gate or reception terminal identifier | Yes |
| VisitStatus | Derived | Current visit status | Yes |
| VisitDuration | Derived | Duration of a completed visit | Conditional |

Each successful visit must be associated with:

- Exactly one MEMBER.
- Exactly one qualifying MEMBERSHIP.
- Exactly one BRANCH.
- Exactly one requested SERVICE.
- At least one ATTENDANCE_REQUEST.

The responsible entry employee is identified
through the successful check-in request.

The original entry information must remain
available after check-out.

**Visit Status**

| Condition | Status |
|---|---|
| CheckOutTime is NULL | Open |
| CheckOutTime is not NULL | Closed |

The duration of a completed visit is calculated using:

`VisitDuration = CheckOutTime - CheckInTime`

An open visit has no final visit duration.

#### 6.4.2. PT_BOOKING

PT_BOOKING represents a scheduled personal training
appointment between a member and an assigned trainer.

**Identifier**

`BookingID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| BookingID | Identifier | Unique appointment identifier | Yes |
| SessionStartTime | Temporal | Scheduled training start date and time | Yes |
| SessionEndTime | Derived temporal | Scheduled training end date and time | Yes |
| BookingStatus | Simple | Current appointment status | Yes |
| CreatedAt | Temporal | Appointment creation timestamp | Yes |
| CancelledAt | Optional temporal | Appointment cancellation timestamp | Conditional |
| CancellationReason | Optional | Reason for cancellation | No |
| CompletedAt | Optional temporal | Training completion confirmation timestamp | Conditional |

Each appointment must be associated with:

- Exactly one MEMBER.
- Exactly one qualifying MEMBERSHIP.
- Exactly one EMPLOYEE acting as a personal trainer.
- Exactly one BRANCH.
- At least one BOOKING_REQUEST.

The appointment creator and subsequent responsible
actors are identified through their authenticated
booking requests.

The scheduled session end time is calculated using:

`SessionEndTime = SessionStartTime + 60 minutes`

**Booking Status**

| Status | Description |
|---|---|
| Confirmed | A training appointment has been reserved |
| Cancelled | The appointment has been cancelled and its reservation released |
| Completed | The training session has been delivered and its reservation consumed |

Permitted status transitions include:

- Confirmed to Cancelled.
- Confirmed to Completed.

Cancelled and Completed are terminal states
under the initial design.

Cancelled appointments must remain available
for historical retrieval.

A subsequent booking of the released slot
must receive a new BookingID.

#### 6.4.3. TRAINER_REVIEW

TRAINER_REVIEW represents member feedback
associated with a completed PT appointment.

**Identifier**

`BookingID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| BookingID | Identifier | Identifier inherited from the reviewed appointment | Yes |
| Rating | Simple | Member-submitted trainer rating | Yes |
| ReviewComment | Optional | Additional member feedback | No |
| SubmittedAt | Temporal | Review submission timestamp | Yes |

Each review must reference exactly one completed
PT_BOOKING.

The reviewed trainer, reviewing member and service
branch are determined through the original booking.

The initial proposed rating scale uses integer
values from 1 to 5.

Each completed appointment may receive at most
one review.

Missing reviews must be excluded from average
rating calculations.

#### 6.4.4. ATTENDANCE_REQUEST

ATTENDANCE_REQUEST represents an authenticated
attendance operation and its committed outcome.

**Identifier**

`RequestID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| RequestID | Identifier | Unique attendance request identity | Yes |
| RequestType | Simple | CheckIn, CheckOut or authorized correction | Yes |
| RequestedAt | Temporal | Request submission timestamp | Yes |
| DeviceID | Simple | Requesting terminal identifier | Yes |
| RequestFingerprint | Simple | Stable representation of the original operation and input scope | Yes |
| RequestResult | Simple | Committed operation outcome | Yes |
| ResultReason | Optional | Rejection or correction explanation | Conditional |
| ProcessedAt | Temporal | Request processing timestamp | Yes |

Each attendance request identifies exactly one
authenticated responsible employee.

An attendance request may reference at most
one CHECK_IN record.

An unsuccessful entry request may exist without
a successful visit.

A successful entry request must identify the
visit it created.

The original request context and committed outcome
must support safe retry processing.

#### 6.4.5. BOOKING_REQUEST

BOOKING_REQUEST represents an authenticated
operation affecting a personal training appointment.

**Identifier**

`RequestID`

| Attribute | Classification | Description | Required |
|---|---|---|---|
| RequestID | Identifier | Unique booking request identity | Yes |
| RequestType | Simple | Confirm, Cancel, Complete or Review | Yes |
| RequestedAt | Temporal | Request submission timestamp | Yes |
| RequestFingerprint | Simple | Stable representation of the requested operation and input scope | Yes |
| RequestResult | Simple | Committed operation outcome | Yes |
| ResultReason | Optional | Business rejection or conflict reason | Conditional |
| ProcessedAt | Temporal | Request processing timestamp | Yes |

Each request identifies exactly one authenticated
ACCOUNT and its authorized acting role.

A booking request may reference at most one
PT_BOOKING.

A successful booking creation request must identify
the resulting appointment.

A rejected creation request must not create
a confirmed appointment.

The request identity must remain associated with
its original actor, operation and submitted business
information.

Repeated requests must preserve previously
committed business effects.

### 6.5. Relationship Analysis

#### 6.5.1. MEMBER and CHECK_IN

A member may have zero or multiple recorded visits.

Each successful visit belongs to exactly one member.

The relationship preserves individual attendance
history across all branches.

#### 6.5.2. MEMBERSHIP and CHECK_IN

A membership may authorize multiple successful visits
during its effective validity period.

Each successful visit must reference exactly one
qualifying membership.

The membership owner must match the attending member.

#### 6.5.3. BRANCH and CHECK_IN

A branch may receive multiple member visits.

Each visit must identify exactly one actual service
branch.

The service branch may differ from the original
membership purchase branch.

#### 6.5.4. SERVICE and CHECK_IN

A service may be associated with multiple visits.

Each successful visit identifies the requested service
used for access verification.

The requested service must be available at the
selected branch.

#### 6.5.5. CHECK_IN and ATTENDANCE_REQUEST

A successful visit must originate from one successful
check-in request.

Additional check-out and authorized correction
requests may reference the same visit.

An attendance request may reference zero or one
visit depending on its operation and outcome.

#### 6.5.6. EMPLOYEE and ATTENDANCE_REQUEST

An authorized employee may process multiple
attendance requests.

Each attendance request must identify exactly one
responsible employee.

The employee must have the required permission
at the applicable service branch.

#### 6.5.7. MEMBER and PT_BOOKING

A member may create multiple personal training
appointments over time.

Each appointment belongs to exactly one member.

A member must not have conflicting confirmed
appointments across branches.

#### 6.5.8. MEMBERSHIP and PT_BOOKING

A membership with PT benefits may support multiple
personal training appointments.

Each appointment references exactly one qualifying
membership.

A confirmed booking reserves one session from
its associated membership.

Cancellation and completion must affect the same
original membership.

#### 6.5.9. EMPLOYEE and PT_BOOKING

An employee acting as a personal trainer may deliver
multiple personal training appointments.

Each appointment identifies exactly one assigned
trainer.

The trainer must have a valid assignment and
approved working interval at the selected branch.

The relationship between members and trainers is
resolved through PT_BOOKING.

#### 6.5.10. BRANCH and PT_BOOKING

A branch may host multiple personal training
appointments.

Each appointment takes place at exactly one branch.

Historical booking information must preserve
the original training branch.

#### 6.5.11. PT_BOOKING and BOOKING_REQUEST

A confirmed appointment must originate from one
successful booking creation request.

Subsequent cancellation, completion and review
requests may reference the same appointment.

A booking request may reference zero or one
appointment depending on its outcome.

#### 6.5.12. ACCOUNT and BOOKING_REQUEST

An authenticated account may submit multiple
booking operations.

Each booking request identifies exactly one
authenticated account.

The acting role and applicable authorization scope
must be validated for every operation.

#### 6.5.13. PT_BOOKING and TRAINER_REVIEW

A completed appointment may receive zero or one
trainer review.

Each trainer review belongs to exactly one
completed appointment.

The BookingID identifies the dependent review.

#### 6.5.14. PT_BOOKING and TRAINER_COMMISSION

A successfully completed appointment must generate
exactly one applicable trainer commission.

Confirmed and cancelled appointments must not
generate trainer commissions.

Each commission references the original completed
appointment.

Detailed commission calculation and historical
assignment management are defined in M08.

### 6.6. Cardinality Analysis

| Relationship ID | Entity A | Entity B | B per A | A per B |
|---|---|---|---|---|
| REL-M04-01 | MEMBER | CHECK_IN | 0..N | 1..1 |
| REL-M04-02 | MEMBERSHIP | CHECK_IN | 0..N | 1..1 |
| REL-M04-03 | BRANCH | CHECK_IN | 0..N | 1..1 |
| REL-M04-04 | SERVICE | CHECK_IN | 0..N | 1..1 |
| REL-M04-05 | CHECK_IN | ATTENDANCE_REQUEST | 1..N | 0..1 |
| REL-M04-06 | EMPLOYEE | ATTENDANCE_REQUEST | 0..N | 1..1 |
| REL-M04-07 | MEMBER | PT_BOOKING | 0..N | 1..1 |
| REL-M04-08 | MEMBERSHIP | PT_BOOKING | 0..N | 1..1 |
| REL-M04-09 | EMPLOYEE | PT_BOOKING | 0..N | 1..1 |
| REL-M04-10 | BRANCH | PT_BOOKING | 0..N | 1..1 |
| REL-M04-11 | PT_BOOKING | BOOKING_REQUEST | 1..N | 0..1 |
| REL-M04-12 | ACCOUNT | BOOKING_REQUEST | 0..N | 1..1 |
| REL-M04-13 | PT_BOOKING | TRAINER_REVIEW | 0..1 | 1..1 |
| REL-M04-14 | PT_BOOKING | TRAINER_COMMISSION | 0..1 | 1..1 |

#### 6.6.1. Participation Constraints

**Mandatory Participation**

- Each visit must identify its member.
- Each visit must identify its qualifying membership.
- Each visit must identify its service branch and requested service.
- Each visit must have a successful originating request.
- Each attendance request must identify its responsible employee.
- Each appointment must identify its member and trainer.
- Each appointment must identify its qualifying membership.
- Each appointment must identify its training branch.
- Each appointment must have a successful originating request.
- Each booking request must identify its authenticated account.
- Each trainer review must identify its original appointment.
- Each trainer commission must identify its completed appointment.

**Optional Participation**

- Members may exist without previous visits.
- Members may exist without PT appointments.
- Trainers may exist without assigned appointments.
- Memberships may exist without recorded service usage.
- Completed appointments may exist without reviews.
- Rejected creation requests may exist without resulting business records.

**Conditional Participation**

- Open visits must have no recorded departure time.
- Closed visits must have a valid departure time.
- Cancelled appointments must record cancellation information.
- Completed appointments must record completion information.
- Completed appointments must generate exactly one commission.
- Only completed appointments may receive trainer reviews.

### 6.7. Business Constraints

#### 6.7.1. Attendance Eligibility

- BC-M04-01: Every successful visit must have a unique CheckInID.
- BC-M04-02: Every successful visit must identify an existing member.
- BC-M04-03: The qualifying membership must belong to the attending member.
- BC-M04-04: The associated membership invoice must be fully paid.
- BC-M04-05: The membership must have reached its start time.
- BC-M04-06: The membership must remain unexpired at entry time.
- BC-M04-07: An approved suspension must block access during its effective interval.
- BC-M04-08: The membership must cover the requested service.
- BC-M04-09: The membership must cover the actual service branch.
- BC-M04-10: The selected branch must provide the requested service.
- BC-M04-11: All membership eligibility conditions must be satisfied by the same membership.
- BC-M04-12: An ineligible membership must not invalidate another eligible membership.

When multiple memberships qualify, the proposed
selection policy prioritizes the earliest expiry time,
followed by MembershipID.

Eligibility must be evaluated using the rules
defined in M03.

#### 6.7.2. Check-in Processing

- BC-M04-13: A successful visit must record its actual entry timestamp.
- BC-M04-14: A successful visit must identify its entry device.
- BC-M04-15: A new visit must have a NULL CheckOutTime.
- BC-M04-16: A member may have at most one open visit across all branches.
- BC-M04-17: Concurrent entry requests must preserve the single-open-visit constraint.
- BC-M04-18: A denied entry request must not create a successful visit.
- BC-M04-19: A duplicate entry scan must not automatically perform check-out.
- BC-M04-20: A member may complete multiple visits on the same day.
- BC-M04-21: A PT appointment alone must not create an attendance record.
- BC-M04-22: Attendance recording must not consume PT sessions.
- BC-M04-23: Attendance recording must not generate trainer commissions.

#### 6.7.3. Check-out Processing

- BC-M04-24: Check-out requires an existing open visit.
- BC-M04-25: Check-out must identify the original attendance record.
- BC-M04-26: Check-out must occur at the original service branch.
- BC-M04-27: CheckOutTime must be greater than or equal to CheckInTime.
- BC-M04-28: Check-out must preserve the original entry information.
- BC-M04-29: A closed visit must not be closed again.
- BC-M04-30: Concurrent check-out requests must close the visit at most once.
- BC-M04-31: Re-entry requires a new CheckInID.
- BC-M04-32: Membership expiry during an open visit must not prevent departure recording.
- BC-M04-33: A delayed check-out request must not close a subsequent visit.

#### 6.7.4. Attendance Correction

- BC-M04-34: An unresolved open visit must prevent additional check-in.
- BC-M04-35: Manual correction requires explicitly authorized management permission.
- BC-M04-36: The responsible manager must belong to the original service branch.
- BC-M04-37: Corrected departure information must be verified.
- BC-M04-38: Every correction must preserve the reason, responsible employee and correction timestamp.
- BC-M04-39: Attendance corrections must preserve an audit history.
- BC-M04-40: Unverified departure times must not be fabricated.
- BC-M04-41: Affected attendance reports must be recalculated when necessary.

#### 6.7.5. Trainer Availability

- BC-M04-42: Each appointment must reference an authorized personal trainer.
- BC-M04-43: The selected branch must provide personal training services.
- BC-M04-44: Each new appointment must target a future training session.
- BC-M04-45: Each training session must start on the hour.
- BC-M04-46: Each training session must last exactly 60 minutes.
- BC-M04-47: The trainer must have a valid branch assignment covering the training interval.
- BC-M04-48: The requested session must fall entirely within an approved work shift.
- BC-M04-49: Approved leave must not overlap the requested session.
- BC-M04-50: Adjacent personal training appointments are permitted.
- BC-M04-51: Searching available appointments must not reserve training benefits.
- BC-M04-52: Displayed availability must be revalidated during booking confirmation.

#### 6.7.6. Booking Confirmation

- BC-M04-53: Each appointment must have a unique BookingID.
- BC-M04-54: Each appointment must identify exactly one member.
- BC-M04-55: Each appointment must identify exactly one assigned trainer.
- BC-M04-56: Each appointment must identify exactly one training branch.
- BC-M04-57: Each appointment must reference one qualifying membership.
- BC-M04-58: The membership must belong to the booking member.
- BC-M04-59: The membership must be fully paid.
- BC-M04-60: The membership must cover the personal training service and branch.
- BC-M04-61: The membership must remain valid throughout the training interval.
- BC-M04-62: Approved membership suspensions must not overlap the requested session.
- BC-M04-63: At least one available PT session is required.
- BC-M04-64: A confirmed appointment must reserve exactly one PT session.
- BC-M04-65: A trainer may have at most one confirmed appointment per time slot across all branches.
- BC-M04-66: A member may have at most one confirmed appointment per time slot across all branches.
- BC-M04-67: Available PT session balances must never become negative.
- BC-M04-68: Rejected booking requests must not consume or reserve PT sessions.

#### 6.7.7. Booking Cancellation

- BC-M04-69: Only authorized actors may cancel appointments.
- BC-M04-70: Ordinary cancellation is permitted only before the scheduled start time.
- BC-M04-71: Only Confirmed appointments may transition to Cancelled.
- BC-M04-72: Cancellation must release exactly one original reservation.
- BC-M04-73: Cancellation must record the responsible actor and cancellation time.
- BC-M04-74: Cancelled appointments must remain available for historical retrieval.
- BC-M04-75: Cancelled appointments must not generate commissions.
- BC-M04-76: A released future slot may be booked again.
- BC-M04-77: Rebooking must generate a new BookingID.

#### 6.7.8. Training Completion

- BC-M04-78: Only the assigned trainer may confirm a delivered training session.
- BC-M04-79: Only Confirmed appointments may transition to Completed.
- BC-M04-80: Completion must release one reserved session.
- BC-M04-81: Completion must increase completed sessions by one.
- BC-M04-82: Completion must not deduct an entitlement twice.
- BC-M04-83: Completion must record its confirmation timestamp.
- BC-M04-84: Each completed appointment must generate exactly one trainer commission.
- BC-M04-85: Commission calculation must use the assignment effective at SessionStartTime.
- BC-M04-86: Commission calculation must use the applicable rate at SessionStartTime.
- BC-M04-87: The historical assignment branch must match the training branch.
- BC-M04-88: Repeated completion must not generate additional commissions.
- BC-M04-89: Missing or inconsistent historical commission information must prevent partial completion.

#### 6.7.9. Trainer Reviews

- BC-M04-90: Only the member associated with the appointment may submit its review.
- BC-M04-91: Only Completed appointments may receive reviews.
- BC-M04-92: Each appointment may receive at most one review.
- BC-M04-93: Every review must identify its original booking.
- BC-M04-94: Ratings must satisfy the configured rating scale.
- BC-M04-95: Missing reviews must not be treated as zero ratings.
- BC-M04-96: Review visibility must follow authorized data scopes.

#### 6.7.10. Transaction and Concurrency Consistency

- BC-M04-97: Booking creation and session reservation must be atomic.
- BC-M04-98: Cancellation and reservation release must be atomic.
- BC-M04-99: Completion, session consumption and commission recording must be atomic.
- BC-M04-100: Concurrent operations must not consume the same final available PT session.
- BC-M04-101: Competing booking requests must not create conflicting confirmed appointments.
- BC-M04-102: Concurrent cancellation and completion must preserve one valid terminal state.
- BC-M04-103: Repeated requests must preserve their original committed business effects.
- BC-M04-104: Reusing a request identity with conflicting input must be rejected.
- BC-M04-105: Failed transactions must preserve previously committed valid records.
- BC-M04-106: Successful operations must be confirmed only after commit.
- BC-M04-107: Conflicting future appointments must be resolved before approving affected scheduling changes.
- BC-M04-108: Membership suspension approvals and appointment confirmations must remain consistent under concurrency.

#### 6.7.11. Authorization and Data Visibility

- BC-M04-109: Members may retrieve only their own attendance and appointment information.
- BC-M04-110: Trainers may retrieve only their assigned appointments.
- BC-M04-111: Receptionists and branch managers must operate within their authorized branch scope.
- BC-M04-112: Members may create and cancel only their own appointments.
- BC-M04-113: Authorized receptionists may perform assisted booking operations.
- BC-M04-114: Trainers may retrieve only their own received ratings.
- BC-M04-115: Management rating visibility must follow authorized organizational scopes.
- BC-M04-116: Authentication and authorization must be enforced by the backend.
- BC-M04-117: Public slot availability must not disclose private employee scheduling information.

#### 6.7.12. Attendance and Occupancy Calculation

An attendance record represents an active visit
at a selected reporting time when the following
condition is satisfied.

`CheckInTime <= ReportTime AND (CheckOutTime IS NULL OR CheckOutTime > ReportTime)`

Hourly attendance counts use successful entry
timestamps within the selected reporting interval.

Occupancy includes members who entered before
the selected reporting interval and remained inside
at the reporting time.

Denied attendance requests must not contribute
to attendance or occupancy calculations.

#### 6.7.13. Appointment Interval Rules

Training intervals follow an inclusive start time
and an exclusive end time.

Two training intervals overlap when:

`FirstStartTime < SecondEndTime AND SecondStartTime < FirstEndTime`

Adjacent intervals do not overlap.

Under the initial fixed-duration appointment model,
confirmed trainer and member availability must
be unique for each scheduled start date and time.

#### 6.7.14. PT Session Balance Consistency

The PT session balance follows the entitlement
rules defined in M03.

`AvailableSessions = TotalSessions - ReservedSessions - CompletedSessions`

| Operation | ReservedSessions | CompletedSessions | AvailableSessions |
|---|---:|---:|---:|
| Confirm booking | +1 | 0 | -1 |
| Cancel booking | -1 | 0 | +1 |
| Complete booking | -1 | +1 | 0 |
| Reject booking | 0 | 0 | 0 |
| Attendance check-in | 0 | 0 | 0 |
| Submit review | 0 | 0 | 0 |

All balance changes must remain consistent
with their original appointment records.

#### 6.7.15. Transaction Boundaries

**Check-in Transaction**

1. Validate authentication and branch authorization.
2. Verify request identity.
3. Identify the member.
4. Verify membership eligibility.
5. Protect the single-open-visit constraint.
6. Create the successful attendance record.
7. Record the request outcome.
8. Commit related changes together.

**Booking Confirmation Transaction**

1. Validate authentication and authorization.
2. Verify request identity.
3. Revalidate the trainer assignment and approved shift.
4. Verify approved leave and appointment availability.
5. Verify membership eligibility for the entire session.
6. Protect trainer and member availability.
7. Atomically reserve one available PT session.
8. Create the confirmed appointment.
9. Record the request outcome.
10. Commit related changes together.

**Booking Cancellation Transaction**

1. Validate the responsible actor.
2. Verify request identity.
3. Protect the original appointment.
4. Verify cancellation eligibility.
5. Change the booking status to Cancelled.
6. Release the original membership reservation.
7. Record cancellation information and request outcome.
8. Commit related changes together.

**Training Completion Transaction**

1. Verify the assigned trainer.
2. Verify request identity.
3. Protect the appointment and associated membership.
4. Validate the historical employee assignment.
5. Determine the applicable commission policy.
6. Change the booking status to Completed.
7. Convert the reserved session into a completed session.
8. Record exactly one trainer commission.
9. Record completion information and request outcome.
10. Commit related changes together.

A failure during any transaction must roll back
all uncommitted related business changes.

### 6.8. Conceptual Entity-Relationship Diagrams

#### 6.8.1. Attendance Management

```mermaid
erDiagram
    MEMBER ||..o{ CHECK_IN : makes
    MEMBERSHIP ||..o{ CHECK_IN : authorizes
    BRANCH ||..o{ CHECK_IN : hosts
    SERVICE ||..o{ CHECK_IN : accessed_during
    CHECK_IN |o..|{ ATTENDANCE_REQUEST : linked_to
    EMPLOYEE ||..o{ ATTENDANCE_REQUEST : processes
```

The attendance model preserves successful visits,
membership authorization, service usage and
responsible employee information.

Each visit identifies the actual service branch
and one qualifying membership.

Attendance requests preserve operation outcomes
and support duplicate request prevention.

The single-open-visit constraint applies across
all branches.

#### 6.8.2. Personal Training Booking

```mermaid
erDiagram
    MEMBER ||..o{ PT_BOOKING : attends
    MEMBERSHIP ||..o{ PT_BOOKING : funds
    EMPLOYEE ||..o{ PT_BOOKING : trains
    BRANCH ||..o{ PT_BOOKING : hosts
    PT_BOOKING |o..|{ BOOKING_REQUEST : linked_to
    ACCOUNT ||..o{ BOOKING_REQUEST : submits
    PT_BOOKING ||--o| TRAINER_REVIEW : receives
    PT_BOOKING ||..o| TRAINER_COMMISSION : generates
```

PT_BOOKING resolves the business relationship
between members and personal trainers.

Each appointment preserves its training branch,
qualifying membership and assigned trainer.

TRAINER_REVIEW depends on its original appointment
for identification.

A successfully completed appointment generates
one trainer commission under the applicable
historical assignment and commission policy.

Booking requests preserve authenticated operations
and committed outcomes.

The module contains three primary entities,
two supporting entities and fourteen documented
direct relationships.

Additional eligibility and scheduling dependencies
are defined through M01, M02, M03 and M08.

Physical storage, indexing and concurrency control
strategies will be evaluated during subsequent
database design phases.

### 6.9. Validation Scenarios

The following scenarios validate the proposed
conceptual model against attendance, booking,
membership and commission requirements.

The scenarios describe expected behavior.
Implementation and performance results will be
recorded during subsequent testing phases.

#### Scenario 1 – Successful Member Check-in

HV002 owns a fully paid membership MS001 purchased
at CN01.

The membership permits Gym access at CN03.

HV002 enters CN03 on 2027-01-10 at 17:00.

| Attribute | Expected Value |
|---|---|
| CheckInID | CI001 |
| MemberID | HV002 |
| MembershipID | MS001 |
| BranchID | CN03 |
| CheckInTime | 2027-01-10 17:00 |
| CheckOutTime | NULL |
| VisitStatus | Open |

Exactly one successful attendance record is created.

#### Scenario 2 – Successful Check-out

HV002 leaves CN03 at 18:15.

| Attribute | Expected Value |
|---|---|
| CheckInID | CI001 |
| CheckInTime | 17:00 |
| CheckOutTime | 18:15 |
| VisitDuration | 75 minutes |
| VisitStatus | Closed |

The original visit is updated.

No additional attendance record is created.

#### Scenario 3 – Multiple Visits on the Same Day

| Visit | Entry | Departure |
|---|---|---|
| CI001 | 07:00 | 08:30 |
| CI002 | 17:00 | 18:15 |

Expected results:

- Both visits are permitted.
- Both visits have different identifiers.
- The original visit history remains available.
- The member has two completed visits.

#### Scenario 4 – Duplicate Check-in

HV001 has an open visit at CN01.

A second independent check-in request is submitted.

Expected results:

- The second entry is rejected.
- The original visit remains open.
- No additional successful visit is created.
- No automatic check-out occurs.

#### Scenario 5 – Concurrent Cross-branch Check-in

| Attribute | Request A | Request B |
|---|---|---|
| Member | HV001 | HV001 |
| Branch | CN01 | CN02 |
| Requested service | Gym | Gym |
| Membership eligibility | Eligible | Eligible |

The requests are submitted simultaneously.

Expected results:

- Exactly one check-in succeeds.
- The competing request is rejected.
- Exactly one open visit exists across all branches.

#### Scenario 6 – Membership Expiry During a Visit

The membership expires at 18:00.

The member enters at 17:30 and leaves at 18:15.

Expected results:

- Entry is permitted at 17:30.
- Departure is recorded at 18:15.
- Visit duration is 45 minutes.
- Subsequent entry requires another eligible membership.

#### Scenario 7 – Invalid Membership Combination

| Membership | Service | Eligible Branch |
|---|---|---|
| MS001 | Gym | CN01 |
| MS002 | Yoga | CN02 |

The member requests Gym access at CN02.

Expected results:

- Neither membership independently qualifies.
- Gym access is rejected.
- No successful visit is created.

#### Scenario 8 – Repeated Attendance Request

The original check-in request REQ001 creates CI001.

The same authenticated request is submitted again
with identical business information.

Expected results:

- The original committed result is returned.
- CI001 remains unchanged.
- No additional successful visit is created.

Reusing REQ001 with different business information
must be rejected.

#### Scenario 9 – Trainer Availability

PT01 has an approved shift from 17:00 to 20:00.

An existing appointment occupies 18:00 to 19:00.

| Time Slot | Expected Availability |
|---|---|
| 17:00–18:00 | Available |
| 18:00–19:00 | Unavailable |
| 19:00–20:00 | Available |

Searching available slots must not reserve
membership sessions.

#### Scenario 10 – Concurrent Trainer Booking

Two eligible members submit independent booking
requests simultaneously.

| Attribute | Request A | Request B |
|---|---|---|
| Member | HV001 | HV002 |
| Trainer | PT01 | PT01 |
| Branch | CN01 | CN01 |
| Date | 2027-01-10 | 2027-01-10 |
| Start Time | 18:00 | 18:00 |
| Available Sessions | 5 | 5 |

Expected results:

- Exactly one appointment is confirmed.
- The competing request receives a conflict.
- The successful member retains four available sessions.
- The unsuccessful member retains five available sessions.
- PT01 has exactly one confirmed appointment for the slot.

#### Scenario 11 – Concurrent Member Booking

| Attribute | Request A | Request B |
|---|---|---|
| Member | HV001 | HV001 |
| Trainer | PT01 | PT02 |
| Branch | CN01 | CN02 |
| Date | 2027-01-10 | 2027-01-10 |
| Start Time | 18:00 | 18:00 |

Expected results:

- Exactly one appointment is confirmed.
- The member cannot attend both training sessions.
- Exactly one PT session is reserved.

#### Scenario 12 – Final Available PT Session

A membership has the following balance.

| Attribute | Value |
|---|---:|
| TotalSessions | 10 |
| ReservedSessions | 0 |
| CompletedSessions | 9 |
| AvailableSessions | 1 |

Two booking requests target different trainers
and different training intervals using the same
membership.

Expected results:

- Exactly one appointment is confirmed.
- Exactly one PT session is reserved.
- AvailableSessions becomes zero.
- No negative session balance exists.

#### Scenario 13 – Booking Cancellation and Rebooking

HV001 successfully books PT01 at 18:00.

The appointment receives BookingID BK001.

HV001 cancels the appointment before its start.

HV002 subsequently books the released slot.

| BookingID | MemberID | Status |
|---|---|---|
| BK001 | HV001 | Cancelled |
| BK002 | HV002 | Confirmed |

Expected results:

- BK001 remains available for historical retrieval.
- HV001 receives the original reservation back.
- BK002 receives a new booking identifier.
- Exactly one confirmed appointment exists for the slot.

#### Scenario 14 – PT Session Lifecycle

A membership provides ten PT sessions.

| Event | Total | Reserved | Completed | Available |
|---|---:|---:|---:|---:|
| Initial allowance | 10 | 0 | 0 | 10 |
| Confirm BK001 | 10 | 1 | 0 | 9 |
| Confirm BK002 | 10 | 2 | 0 | 8 |
| Complete BK001 | 10 | 1 | 1 | 8 |
| Cancel BK002 | 10 | 0 | 1 | 9 |

Expected results:

- Appointment completion does not deduct the same session twice.
- Cancellation restores the original reservation.
- All balances remain non-negative.
- Exactly one commission is generated.

#### Scenario 15 – Appointment Validity Boundary

A membership expires at 19:00.

| Requested Session | Expected Eligibility |
|---|---|
| 17:00–18:00 | Eligible |
| 18:00–19:00 | Eligible |
| 19:00–20:00 | Ineligible |

All other eligibility conditions are satisfied.

A session ending exactly at the membership expiry
time remains eligible.

#### Scenario 16 – Membership Suspension Conflict

A member has an existing confirmed appointment
during a requested suspension interval.

Expected results:

- The conflicting appointment is identified.
- Suspension approval is blocked until the conflict is resolved.
- Existing reservations remain consistent.
- No confirmed appointment becomes invalid silently.

#### Scenario 17 – Historical Trainer Commission

PT01 transfers from CN01 to CN02 on 2027-01-16
at 00:00.

A training session is delivered at CN01 on
2027-01-15 at 18:00.

The trainer confirms completion on 2027-01-17.

Expected results:

- The applicable assignment belongs to CN01.
- The historical commission rate is applied.
- The commission belongs to CN01.
- Repeated completion generates no additional commission.

#### Scenario 18 – Trainer Review

HV001 completes appointment BK001.

| Operation | Expected Result |
|---|---|
| HV001 submits a valid review | Accepted |
| HV001 submits another review | Rejected |
| HV002 reviews BK001 | Rejected |
| A member reviews a cancelled appointment | Rejected |

Exactly one review is retained for BK001.

#### Scenario 19 – Trainer Performance Calculation

| BookingID | Status | Rating |
|---|---|---:|
| BK001 | Completed | 5 |
| BK002 | Completed | 3 |
| BK003 | Completed | NULL |
| BK004 | Cancelled | NULL |

| Metric | Expected Value |
|---|---:|
| Completed sessions | 3 |
| Submitted reviews | 2 |
| Average rating | 4.0 |
| Commission events | 3 |

Cancelled appointments do not contribute to
completed session counts.

Missing ratings are excluded from the average.

#### Scenario 20 – Transaction Failure

The system reserves one PT session but encounters
a database failure before appointment creation
is committed.

Expected results:

- The transaction is rolled back.
- The membership balance remains unchanged.
- No confirmed appointment exists.
- No successful booking outcome is returned.
- A subsequent retry may safely continue processing.

#### Scenario 21 – Concurrent Cancellation and Completion

Two competing operations target the same
confirmed appointment.

Expected results:

- At most one valid terminal transition succeeds.
- Applicable time and authorization constraints are enforced.
- The appointment cannot become both Cancelled and Completed.
- The original reservation is processed exactly once.
- A commission exists only for a completed appointment.

#### Scenario 22 – Attendance and Occupancy Reporting

A visit starts at 17:00 and ends at 18:15.

| Reporting Time | Member Inside |
|---|---|
| 16:59 | No |
| 17:00 | Yes |
| 18:00 | Yes |
| 18:15 | No |
| 19:00 | No |

The visit contributes one successful entry
to the 17:00–18:00 attendance interval.

The visit also contributes to occupancy at 18:00.

#### Scenario 23 – Forgotten Check-out

A member has an unresolved open visit
from a previous day.

Expected results:

- Additional check-in is blocked.
- The case is referred to authorized management.
- The actual departure time must be verified.
- The correction must preserve an audit history.
- Unverified departure information remains pending.
- Re-entry is permitted after a valid closure.

#### Scenario 24 – Proposed Performance Validation

The proposed benchmark dataset contains:

| Entity | Initial Record Count |
|---|---:|
| BRANCH | 12 |
| MEMBER | 100,000 |
| MEMBERSHIP | 150,000 |
| CHECK_IN | 350,000 |
| PT_BOOKING | 100,000 |

The proposed peak-hour workload includes:

| Parameter | Target |
|---|---:|
| Peak-hour interval | 17:00–20:00 |
| Total check-in requests | 10,800 |
| Eligible entry requests | 10,200 |
| Expired or suspended requests without alternatives | 400 |
| Duplicate entry scans | 200 |
| Expected successful visits | 10,200 |

The proposed acceptance criteria include:

| Metric | Target |
|---|---|
| Membership eligibility verification | Every verification below 50 ms |
| Check-in API response time | P95 at most 500 ms |
| Duplicate open visits | 0 |
| Conflicting confirmed appointments | 0 |
| Negative PT session balances | 0 |
| Duplicate session reservations | 0 |
| Duplicate trainer commissions | 0 |
| Duplicate trainer reviews | 0 |

Membership verification must be measured from
the backend issuing the eligibility query until
the eligibility decision is received.

QR scanning, attendance insertion and browser
rendering must be measured separately.

Additional concurrent burst tests must be executed
using independent database sessions and API clients.

The standard three-hour workload must not be used
as the sole evidence of concurrency performance.

Baseline and optimized implementations must be
evaluated under equivalent conditions.

Actual performance results will be documented
during physical database design and implementation.