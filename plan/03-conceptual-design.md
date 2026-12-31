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