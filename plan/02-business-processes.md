# FitLife Hub - Business Process Analysis

## 1. Introduction

### 1.1. Purpose

This document describes the main business processes
of the FitLife Hub gym management system.

It explains how users, business modules and system
operations interact to complete business activities
across 12 branches.

The business processes are derived from the
[Business Requirements](./01-business-requirements.md).

### 1.2. Objectives

The objectives of business process analysis are to:

- Understand end-to-end business workflows.
- Identify participating actors and responsibilities.
- Identify business rules and decision points.
- Define input and output data.
- Identify alternative and exception flows.
- Identify operations requiring transaction management.
- Support conceptual and logical database design.
- Support REST API and web interface design.
- Establish a foundation for transaction frequency analysis.
- Support functional and integration testing.

### 1.3. Scope

The analysis covers the main operational activities
of FitLife Hub across all 12 branches.

The documented processes include customer registration,
membership management, payments, attendance, personal
training, inventory, employee management and reporting.

The initial release uses synthetic data, simulated
card payments and VNPAY Sandbox integration.

### 1.4. Business Process Documentation Structure

Each business process contains the following components.

| Component | Description |
|---|---|
| Process ID | Unique business process identifier |
| Process Name | Name of the business activity |
| Objective | Expected business outcome |
| Primary Actors | Users responsible for initiating the process |
| Supporting Actors | Other participants involved in the process |
| Trigger | Event that starts the process |
| Preconditions | Conditions required before execution |
| Main Flow | Primary successful workflow |
| Alternative Flows | Other valid execution paths |
| Exception Flows | Error and failure handling |
| Business Rules | Applicable operational restrictions |
| Input Data | Information required by the process |
| Output Data | Information produced by the process |
| Data Operations | Expected read and write operations |
| Postconditions | Expected system state after completion |
| Related Requirements | References to functional and non-functional requirements |
| Process Diagram | Mermaid visualization of the workflow |
## 2. Business Process Overview

FitLife Hub consists of eight primary business processes
that interact with multiple business modules.

| Process ID | Business Process | Primary Actors | Related Modules |
|---|---|---|---|
| BP-01 | Member Registration and Account Linking | Prospective Member, AC03, AC05 | M02, Authentication |
| BP-02 | Membership Purchase and Management | AC01, AC03, AC05 | M01, M02, M03, M05 |
| BP-03 | Invoice, Payment and Loyalty Processing | AC01, AC03, AC04, AC05, AC08 | M03, M05, M06, M07 |
| BP-04 | Member Check-in and Check-out | AC03, AC05 | M01, M02, M03, M04 |
| BP-05 | Personal Trainer Booking | AC01, AC02, AC03, AC05 | M03, M04, M08 |
| BP-06 | Product Sales and Inventory Management | AC01, AC04, AC05, AC06 | M05, M06 |
| BP-07 | Employee Assignment and Payroll | AC02, AC03, AC04, AC05, AC06 | M04, M08 |
| BP-08 | Dashboard and Business Reporting | AC05, AC06 | M01-M08, Reporting |

### 2.1. Process Relationships

- A member profile is required before purchasing
  a membership.
- A member profile may exist without an online account.
- Membership purchases generate invoice records.
- Successful payment settlement activates eligible
  membership benefits.
- Eligible completed payments update loyalty information.
- Valid memberships determine check-in eligibility.
- Eligible PT packages allow trainer reservations.
- Completed PT sessions generate commission information.
- Retail sales affect branch inventory.
- Employee assignments determine historical
  commission attribution.
- Reporting processes use verified operational data.

### 2.2. Modeling Conventions

- Process diagrams use Mermaid flowcharts.
- Decision nodes represent business conditions.
- Alternative paths represent valid business scenarios.
- Exception paths represent business or technical failures.
- Business dates and times use Vietnam local time.
- All operations follow the authorization rules defined
  in the Business Requirements document.
- Proposed data entities will be finalized during
  conceptual and logical database design.

## 3. BP-01 – Member Registration and Account Linking

### 3.1. Process Information

| Attribute | Description |
|---|---|
| Process ID | BP-01 |
| Process Name | Member Registration and Account Linking |
| Objective | Create or identify a member profile and establish an authorized online account when requested |
| Primary Actors | Prospective Member, AC03 Receptionist, AC05 Branch Manager |
| Supporting Components | Authentication, Member Management, Loyalty Management |
| Trigger | A customer requests online registration or desk enrollment |
| Related Modules | M02, M07, Authentication |

### 3.2. Preconditions

- The customer provides the required registration information.
- Staff members performing desk enrollment must be
  authenticated and authorized.
- Online registration requires an available login identifier.
- Linking an existing profile requires successful verification
  through a contact method already stored on that profile.

### 3.3. Main Flow – New Online Registration

| Step | Responsible Party | Activity |
|---|---|---|
| 1 | Customer | Open the registration page. |
| 2 | Customer | Enter personal information and account credentials. |
| 3 | System | Validate the required registration information. |
| 4 | System | Check the availability of the login identifier. |
| 5 | System | Search for an existing member profile. |
| 6 | System | Confirm that no existing profile matches the registration information. |
| 7 | System | Create a new member profile with a unique member code. |
| 8 | System | Create and link the online account. |
| 9 | System | Initialize a loyalty account with zero points and the Silver tier. |
| 10 | System | Record the registration time and creator. |
| 11 | System | Commit the registration transaction. |
| 12 | System | Display the successful registration result. |

The customer can sign in after successful registration.

Registration alone does not grant gym access or create
a purchased membership.

### 3.4. Alternative Flows

#### AF-01 – Staff-assisted Registration

1. An authorized receptionist or branch manager opens
   the member enrollment screen.
2. The staff member enters the customer's information.
3. The system validates the submitted information.
4. The system searches for an existing member profile.
5. If no existing profile is found, the system creates
   a new member profile.
6. The system initializes a loyalty account.
7. The system records the responsible employee,
   registration branch and registration time.
8. The system commits the registration transaction.
9. The system returns the generated member code.

The member profile may remain without an online account.

#### AF-02 – Existing Member Without an Online Account

1. A customer submits an online registration request.
2. The system identifies a potentially matching member profile.
3. The system checks whether the profile is already linked.
4. The system initiates verification using a contact method
   already stored on the profile.
5. The customer completes the verification.
6. The system rechecks the account link and login identifier.
7. The system creates and links the new account
   within a database transaction.
8. The system preserves the existing member code,
   memberships, payments and loyalty information.
9. The system confirms successful account linking.

#### AF-03 – Existing Member at the Reception Desk

1. The receptionist searches for the customer by member
   code or phone number.
2. The system identifies the existing member profile.
3. The receptionist verifies the customer's identity
   according to the enrollment procedure.
4. The receptionist continues the authorized service
   using the existing member code.

No additional member profile or loyalty account is created.

### 3.5. Exception Flows

| Exception ID | Condition | System Response |
|---|---|---|
| EX-01 | Required information is missing. | Display validation messages and request the missing information. |
| EX-02 | The login identifier is unavailable. | Reject the duplicate registration without creating another account. |
| EX-03 | The existing profile is already linked. | Preserve the existing link and provide an appropriate sign-in or recovery option. |
| EX-04 | Identity verification fails or expires. | Reject account linking and preserve the existing profile. |
| EX-05 | Multiple possible member profiles are found. | Stop automatic linking and refer the case for authorized verification. |
| EX-06 | The staff member lacks enrollment permission. | Reject the operation without modifying member data. |
| EX-07 | A database operation fails during registration. | Roll back the current registration transaction and record the technical failure. |
| EX-08 | Concurrent requests attempt to link the same member profile. | Allow at most one successful link and preserve the committed account association. |

Registration responses must not expose another member's
private information, existing purchases or loyalty history.

### 3.6. Business Rules

- BR-01-01: Each member must have a unique member code.
- BR-01-02: A member profile may exist without an online account.
- BR-01-03: A member profile can be linked to at most one online account.
- BR-01-04: A member account can be linked to at most one member profile.
- BR-01-05: A login identifier must be unique.
- BR-01-06: A matching phone number alone is insufficient to authorize account linking.
- BR-01-07: Existing account associations must not be overwritten during registration.
- BR-01-08: Each member must have exactly one loyalty account.
- BR-01-09: New members start with zero reward points and the Silver tier.
- BR-01-10: Registration alone must not activate a membership.
- BR-01-11: Existing purchases, payments and loyalty information must be preserved during account linking.
- BR-01-12: Registration and linking operations must preserve database consistency under concurrent requests.

### 3.7. Input and Output Data

#### Input Data

| Attribute | Description |
|---|---|
| FullName | Customer's full name |
| Phone | Customer's phone number |
| Email | Customer's email address |
| NationalID | Synthetic identification number |
| Gender | Customer's gender |
| DateOfBirth | Customer's date of birth |
| LoginIdentifier | Requested online login identifier |
| Password | Registration credential for online accounts |
| VerificationCode | Verification input when linking an existing profile |
| BranchID | Registration branch for desk enrollment |
| EmployeeID | Authorized employee performing desk enrollment |

#### Output Data

| Attribute | Description |
|---|---|
| MemberID | Unique member identifier |
| AccountID | Linked account identifier when applicable |
| RegistrationDate | Original member registration date |
| LoyaltyAccountID | Member's loyalty account identifier |
| PointBalance | Zero for new members or the preserved existing balance |
| CurrentTier | Silver for new members or the preserved existing tier |
| RegistrationResult | Registration or linking outcome |

### 3.8. Expected Data Operations

| Proposed Entity | Operation | Purpose |
|---|---|---|
| MEMBER | SELECT | Search for existing member profiles |
| MEMBER | INSERT | Create a new member profile |
| MEMBER | UPDATE | Link an existing profile to an authorized account |
| ACCOUNT | SELECT | Check login availability and existing account associations |
| ACCOUNT | INSERT | Create an online account |
| LOYALTY_ACCOUNT | SELECT | Retrieve the existing loyalty account |
| LOYALTY_ACCOUNT | INSERT | Initialize loyalty information for a new member |
| EMPLOYEE | SELECT | Verify the responsible employee during desk enrollment |
| BRANCH | SELECT | Verify the registration branch |
| AUDIT_LOG | INSERT | Record authorized registration and linking activities |

These entities and operations are preliminary design
candidates for the conceptual and logical database models.

### 3.9. Postconditions

After successful registration or account linking:

- A valid member profile exists.
- A unique member code identifies the customer.
- Exactly one loyalty account exists for the member.
- An online account is linked when requested
  and successfully authorized.
- Existing membership and payment records remain unchanged.
- No additional gym access is granted by registration alone.

After a failed registration or linking transaction:

- No partially created account association remains.
- Existing business records remain unchanged.
- No duplicate loyalty account is created.
- An appropriate failure response is returned.

### 3.10. Process Diagram

```mermaid
flowchart TD
    A(["Start"]) --> B{"Registration channel?"}
    B -->|Online| C["Validate registration"]
    B -->|Desk| D["Verify staff permissions"]
    D --> E{"Authorized?"}
    E -->|No| X["Reject request"]
    E -->|Yes| F["Search member profile"]
    C --> G{"Valid input and login?"}
    G -->|No| X
    G -->|Yes| F
    F --> H{"Matching profile?"}
    H -->|No| I["Create member and loyalty account"]
    H -->|Ambiguous| Z["Request manual verification"]
    H -->|Yes| J{"Online request?"}
    I --> K{"Online request?"}
    K -->|Yes| L["Create and link account"]
    K -->|No| M["Save desk enrollment"]
    J -->|No| N["Verify identity and reuse profile"]
    J -->|Yes| O{"Already linked?"}
    O -->|Yes| P["Offer sign-in or recovery"]
    O -->|No| Q["Verify existing contact"]
    Q --> R{"Verified?"}
    R -->|No| X
    R -->|Yes| S["Recheck and link account"]
    L --> T{"Transaction successful?"}
    M --> T
    S --> T
    T -->|No| U["Rollback changes"]
    T -->|Yes| V["Commit changes"]
    V --> W(["Completed"])
    N --> W
```

The diagram summarizes the primary registration and
account linking decisions.

Desk enrollment requires valid customer information.
An existing desk profile may be reused only after
successful identity verification.

Registration database failures follow EX-07 regardless
of the step at which the failure occurs.

### 3.11. Related Requirements

#### Functional Requirements

- FR-AUTH-01
- FR-M02-01
- FR-M02-02
- FR-M02-05
- FR-M07-02

#### Non-functional Requirements

- NFR-DATA-01
- NFR-DATA-03
- NFR-SEC-01
- NFR-SEC-02
- NFR-SEC-03
- NFR-REL-01
- NFR-REL-02