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