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
| BP-01 | Member Registration and Account Linking | Prospective Member, AC03, AC05 | M02, M07, Authentication |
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
    J -->|No| N{"Desk identity verified?"}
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
    N -->|No| X
    N -->|Yes| Y["Reuse existing profile"]
    Y --> W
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

## 4. BP-02 – Membership Purchase and Management

### 4.1. Process Information

| Attribute | Description |
|---|---|
| Process ID | BP-02 |
| Process Name | Membership Purchase and Management |
| Objective | Manage membership purchases, renewals, validity periods and suspension requests |
| Primary Actors | AC01 Member, AC03 Receptionist |
| Approval Actor | AC05 Branch Manager |
| Supporting Components | Member Management, Sales and Payment Management |
| Trigger | A member requests a new membership, renewal or suspension |
| Related Modules | M01, M02, M03, M05 |
| Related Processes | BP-01, BP-03, BP-04, BP-05 |

### 4.2. Preconditions

- The member profile must exist.
- Online purchases require an authenticated member account.
- Staff-assisted purchases require an authorized receptionist.
- The selected package must exist and be available for sale.
- The selected package must support the requested service.
- The requested branch must satisfy the package eligibility rules.
- A renewal must reference an existing membership period.
- A suspension request must reference a specific membership.
- Suspension approval requires an authorized branch manager.

A member may purchase multiple eligible packages
and hold multiple memberships at the same time.

### 4.3. Membership Status Definitions

| Status | Description | Membership Benefits |
|---|---|---|
| Pending | The associated invoice has not been fully paid. | Unavailable |
| Scheduled | The invoice is fully paid but the membership has not started. | Unavailable |
| Active | The membership is fully paid and currently valid without an applicable suspension. | Available subject to service and branch eligibility |
| Suspended | The membership is within an approved suspension period. | Temporarily unavailable |
| Expired | The fully paid membership has reached its expiry time. | Unavailable |

Membership status must be evaluated using the invoice
settlement state, membership validity period, approved
suspension periods and the selected evaluation time.

A member may hold memberships with different statuses
simultaneously.

### 4.4. Main Flow – New Membership Purchase

| Step | Responsible Party | Activity |
|---|---|---|
| 1 | Member or Receptionist | Identify the member profile. |
| 2 | System | Retrieve available service packages. |
| 3 | Member or Receptionist | Select one or more eligible packages. |
| 4 | Member or Receptionist | Select the requested membership start dates and applicable branch information. |
| 5 | System | Validate package availability, service eligibility and branch coverage. |
| 6 | System | Calculate the purchase amount using the applicable prices and discounts. |
| 7 | Member or Receptionist | Review and confirm the purchase. |
| 8 | System | Create an invoice for the purchase. |
| 9 | System | Create a separate invoice detail for each purchased package. |
| 10 | System | Create a Pending membership linked to each corresponding package invoice detail. |
| 11 | System | Commit the purchase creation transaction. |
| 12 | System | Transfer payment processing to BP-03. |
| 13 | System | Receive the verified invoice settlement outcome. |
| 14 | System via BP-03 | Apply the membership benefits defined by M03 exactly once within the successful invoice settlement transaction. |
| 15 | System | Determine the effective status of each membership. |
| 16 | System | Display the membership information and purchase result. |

The purchase creation transaction must preserve
consistency between invoices, invoice details and
pending memberships.

Payment settlement is handled by BP-03 in a separate
database transaction.

The system must not hold an open database transaction
while waiting for an external payment response.

Membership benefits must remain unavailable until
the associated invoice has been fully paid.

### 4.5. Alternative Flows

#### AF-02-01 – Staff-assisted Membership Purchase

1. An authorized receptionist identifies the member.
2. The system retrieves the member's existing memberships.
3. The receptionist selects the requested eligible packages.
4. The system calculates the purchase amount.
5. The receptionist confirms the purchase.
6. The system follows the purchase creation steps
   defined in section 4.4.
7. The system records the responsible receptionist
   and issuing branch.

A member without an online account may complete
a staff-assisted purchase.

#### AF-02-02 – Renewal of an Active Membership

1. The member or receptionist selects an existing membership.
2. The system retrieves the current membership period.
3. The system validates the requested renewal package.
4. The system sets the new period's start time to
   the existing membership's expiry time.
5. The system calculates the new expiry time.
6. The system creates a new invoice and invoice detail.
7. The system creates a new Pending membership period.
8. The system preserves the original membership record.
9. BP-03 processes the payment.
10. After full payment, the system determines the status
    of the new membership period.

A future renewal period remains Scheduled until
its start time is reached.

The existing membership remains available according
to its original validity and suspension rules.

#### AF-02-03 – Renewal of an Expired Membership

1. The member or receptionist selects an expired membership.
2. The system retrieves the previous membership information.
3. The member selects a new valid start date.
4. The system calculates the new membership period.
5. The system follows the purchase creation and settlement
   process defined in section 4.4.
6. The new membership references the previous membership.
7. The previous expired membership remains unchanged.

The new membership period is created exactly once
during the purchase creation transaction.

For the initial release, an expired membership renewal
may begin on a newly selected valid start date.

The new period must not be automatically backdated
to the previous expiry date.

#### AF-02-04 – Purchase of Multiple Packages

1. The member selects multiple eligible packages.
2. The system creates one invoice.
3. The system creates a separate invoice detail
   for each purchased package.
4. The system creates a separate Pending membership
   for each corresponding package line.
5. The system waits for full invoice settlement.
6. The system evaluates each membership independently
   according to its own validity period.

Purchasing an additional package must preserve
other existing memberships.

#### AF-02-05 – Partial Payment

1. BP-03 confirms a successful partial payment.
2. The invoice becomes PartiallyPaid.
3. The remaining balance is updated.
4. All newly purchased memberships associated with
   the invoice remain Pending.
5. Further payments are processed through BP-03.
6. Membership benefits are applied only after
   the invoice becomes fully paid.

#### AF-02-06 – Membership Suspension Request

1. The member or authorized receptionist selects
   a specific membership.
2. The requester provides the suspension start time,
   end time and reason.
3. The system validates the membership and requested period.
4. The system records a Pending suspension request.
5. The authorized branch manager reviews the request.
6. The manager approves or rejects the request.
7. The system records the decision, responsible manager
   and decision time.
8. An approved suspension blocks the selected membership
   during the approved period.

A rejected suspension request does not change
the membership's validity.

#### AF-02-07 – End of an Approved Suspension

1. The approved suspension period reaches its end time.
2. The system evaluates the membership validity period.
3. If the membership remains valid and no other approved
   suspension applies, it becomes Active.
4. If the membership has reached its expiry time,
   it remains Expired.

An approved suspension does not automatically extend
the original membership expiry time.

#### AF-02-08 – Membership Expiration

1. The membership reaches its expiry time.
2. The membership stops qualifying for service access.
3. The system preserves the membership history.
4. Other eligible memberships remain available.
5. The member may request a new purchase or renewal.

### 4.6. Exception Flows

| Exception ID | Condition | System Response |
|---|---|---|
| EX-02-01 | The member profile does not exist. | Reject the purchase and request valid member identification. |
| EX-02-02 | The selected package is unavailable. | Reject the selection and display available packages. |
| EX-02-03 | The package does not support the requested branch or service. | Reject the incompatible selection. |
| EX-02-04 | The requested membership period is invalid. | Reject the request and display a validation message. |
| EX-02-05 | Invoice or membership creation fails. | Roll back the purchase creation transaction. |
| EX-02-06 | A payment attempt fails. | Preserve previous successful payments and keep unsettled memberships Pending. |
| EX-02-07 | A payment confirmation is received repeatedly. | Preserve the existing settlement result without duplicating benefits. |
| EX-02-08 | A renewal references an invalid membership. | Reject the renewal request. |
| EX-02-09 | The suspension period is invalid. | Reject the suspension request. |
| EX-02-10 | A member attempts to manage another member's membership. | Reject unauthorized access. |
| EX-02-11 | A manager attempts to approve an unauthorized request. | Reject the operation without changing the request. |
| EX-02-12 | Concurrent requests attempt to process the same purchase twice. | Prevent duplicate memberships and invoice effects for the same purchase request. |
| EX-02-13 | Internal settlement fails after external payment confirmation. | Preserve the recoverable external outcome and follow the reconciliation procedure in BP-03. |

Failed operations must preserve existing valid memberships,
previously completed payments and historical records.

### 4.7. Business Rules

#### 4.7.1. Membership Purchase Rules

- BR-02-01: Each membership must belong to an existing member.
- BR-02-02: Each membership must reference an existing service package.
- BR-02-03: A member may hold multiple memberships simultaneously.
- BR-02-04: Each purchased membership must reference its corresponding invoice detail.
- BR-02-05: Each package invoice line represents one membership purchase in the initial release.
- BR-02-06: A pending membership must not grant service access.
- BR-02-07: Purchased prices and discounts must be preserved.
- BR-02-08: Additional purchases must preserve existing membership records.

#### 4.7.2. Membership Activation Rules

- BR-02-09: The associated invoice must be fully paid before membership benefits become available.
- BR-02-10: A fully paid future membership must remain Scheduled until its start time.
- BR-02-11: Membership start times are inclusive.
- BR-02-12: Membership expiry times are exclusive.
- BR-02-13: Membership expiry time must be later than the start time.
- BR-02-14: Repeated payment confirmations must not create duplicate membership benefits.
- BR-02-15: Included PT session allowances must be initialized at most once per purchased membership.

#### 4.7.3. Renewal Rules

- BR-02-16: Each renewal must create a new membership period.
- BR-02-17: Previous membership periods must be preserved.
- BR-02-18: An active membership renewal begins at the previous period's expiry time.
- BR-02-19: An expired membership renewal uses a newly selected valid start date.
- BR-02-20: A renewal must not overwrite the original purchase price or invoice reference.

#### 4.7.4. Suspension Rules

- BR-02-21: Each suspension request must reference one specific membership.
- BR-02-22: The suspension end time must be later than its start time.
- BR-02-23: The requested suspension period must fall within the membership validity period.
- BR-02-24: Only an authorized branch manager may approve or reject a suspension request.
- BR-02-25: Pending or rejected suspension requests must not block membership benefits.
- BR-02-26: An approved suspension blocks access during its effective period.
- BR-02-27: Suspension start times are inclusive and end times are exclusive.
- BR-02-28: Suspension must not automatically extend the original expiry time.
- BR-02-29: Suspending one membership must preserve other eligible memberships.

#### 4.7.5. Membership Eligibility

A membership qualifies for a requested service when
all applicable conditions are satisfied.

- The associated invoice is fully paid.
- The membership start time has been reached.
- The membership expiry time has not been reached.
- The requested service is supported.
- The requested branch is eligible.
- No approved suspension covers the requested time.

The membership validity condition is defined as follows.

`StartTime <= EvaluationTime AND EvaluationTime < ExpiryTime`

The approved suspension condition is defined as follows.

`SuspensionStart <= EvaluationTime AND EvaluationTime < SuspensionEnd`

Business dates and times use Vietnam local time.

### 4.8. Input and Output Data

#### Input Data

| Attribute | Description |
|---|---|
| MemberID | Unique member identifier |
| PackageID | Selected service package |
| BranchID | Issuing or service branch as applicable |
| RequestedStartTime | Requested membership start time |
| PreviousMembershipID | Original membership reference for a renewal |
| MembershipID | Existing membership reference for management operations |
| SuspensionStart | Requested suspension start time |
| SuspensionEnd | Requested suspension end time |
| SuspensionReason | Reason for requesting suspension |
| EmployeeID | Responsible employee for staff-assisted operations |
| PaymentSettlementResult | Verified settlement information supplied by BP-03 |

Package prices, durations, included PT sessions and
applicable discounts must be determined using
authorized system information.

#### Output Data

| Attribute | Description |
|---|---|
| MembershipID | Unique purchased membership identifier |
| InvoiceID | Associated invoice identifier |
| InvoiceDetailID | Associated package invoice line |
| StartTime | Effective membership start time |
| ExpiryTime | Effective membership expiry time |
| MembershipStatus | Current effective membership status |
| EligibleBranches | Branches covered by the membership |
| IncludedPTSessions | PT session allowance where applicable |
| AvailablePTSessions | Remaining sessions available for reservation |
| SuspensionRequestID | Suspension request identifier when applicable |
| SuspensionRequestStatus | Current suspension approval status |
| OperationResult | Success, pending or failure outcome |

### 4.9. Expected Data Operations

| Proposed Entity | Operation | Purpose |
|---|---|---|
| MEMBER | SELECT | Verify the member profile |
| PACKAGE | SELECT | Retrieve package terms and current selling information |
| PACKAGE_BRANCH | SELECT | Validate branch coverage |
| BRANCH | SELECT | Verify branch information |
| EMPLOYEE | SELECT | Verify responsible employees and approval authority |
| MEMBERSHIP | SELECT | Retrieve memberships and previous periods |
| MEMBERSHIP | INSERT | Create a new purchase or renewal period |
| MEMBERSHIP | UPDATE | Apply verified membership benefits when required |
| INVOICE | INSERT | Create the purchase invoice through M05 |
| INVOICE | SELECT | Retrieve the invoice settlement state |
| INVOICE_DETAIL | INSERT | Record individual package purchases through M05 |
| MEMBERSHIP_SUSPENSION | INSERT | Record suspension requests |
| MEMBERSHIP_SUSPENSION | SELECT | Check applicable suspension periods |
| MEMBERSHIP_SUSPENSION | UPDATE | Record approval or rejection decisions |
| AUDIT_LOG | INSERT | Record authorized membership operations |

Payment processing and loyalty updates are handled
by BP-03.

These entities and operations are preliminary design
candidates for the database design phase.

### 4.10. Postconditions

#### Successful Purchase

- An invoice exists with its corresponding invoice details.
- Each purchased package has a linked membership record.
- Membership benefits depend on full payment and validity.
- Existing memberships remain unchanged.
- Purchased prices and discounts are preserved.

#### Successful Renewal

- A new membership period exists.
- The previous membership period remains available.
- The renewal references the corresponding purchase.
- The effective start and expiry times are preserved.

#### Successful Suspension Approval

- The approved suspension interval is recorded.
- The responsible manager and decision time are recorded.
- The selected membership is blocked during the approved period.
- Other memberships remain unaffected.
- The original expiry time is preserved.

#### Failed Operation

- No incomplete purchase transaction remains committed.
- Existing valid memberships remain available.
- No duplicate membership benefits are created.
- Previously confirmed payments remain recoverable.
- An appropriate failure response is returned.

### 4.11. Process Diagrams

#### 4.11.1. Membership Purchase Workflow

```mermaid
flowchart TD
    A["Select member and packages"] --> B{"Order valid?"}
    B -->|No| C["Reject without changes"]
    B -->|Yes| D["Save invoice, lines and pending periods"]
    D --> E{"Saved together?"}
    E -->|No| F["Roll back order"]
    E -->|Yes| G["BP-03 processes payment"]
    G --> H{"Invoice paid in full?"}
    H -->|No| I["Keep new periods pending"]
    H -->|Yes| J["Apply benefits once per line"]
    J --> K["Evaluate each period at the requested time"]
```

Additional payment attempts follow BP-03 until
the invoice is fully settled or the purchase is
resolved according to the applicable business rules.

#### 4.11.2. Membership Status Evaluation

```mermaid
flowchart TD
    A{"Invoice paid in full?"} -->|No| P["Pending"]
    A -->|Yes| B{"Before start?"}
    B -->|Yes| S["Scheduled"]
    B -->|No| C{"At or after expiry?"}
    C -->|Yes| E["Expired"]
    C -->|No| D{"Inside an approved suspension?"}
    D -->|Yes| U["Suspended"]
    D -->|No| V["Active"]
```

An Active membership must also satisfy the requested
service and branch eligibility rules before access
is granted.

#### 4.11.3. Membership Suspension Workflow

```mermaid
flowchart TD
    A["Select membership and interval"] --> B{"Valid request?"}
    B -->|No| X["Reject request"]
    B -->|Yes| C["Save pending request"]
    C --> D{"Manager decision?"}
    D -->|Reject| E["Keep membership unchanged"]
    D -->|Approve| F["Record approved interval"]
    F --> G["Evaluate status at time of use"]
```

The membership is suspended only during the approved
effective interval.

A future approved suspension does not immediately
block an otherwise valid membership.

### 4.12. Acceptance Scenarios

#### Scenario 1 – Multiple Package Purchase

Member HV002 purchases two service packages.

| Package | Price (VND) |
|---|---:|
| Gym | 1,500,000 |
| Yoga | 1,200,000 |
| Subtotal | 2,700,000 |
| Discount | 200,000 |
| Invoice Total | 2,500,000 |

The expected purchase records are:

| Entity | Expected New Records |
|---|---:|
| INVOICE | 1 |
| INVOICE_DETAIL | 2 |
| MEMBERSHIP | 2 |

Both memberships remain Pending until full payment.

Assume payment is completed on December 30, 2026,
and the purchased membership periods are valid
for three months each.

| Membership | Start Date | Expiry Date | Expected Status on 2026-12-30 after payment |
|---|---|---|---|
| Gym | 2026-12-30 | 2027-03-30 | Active |
| Yoga | 2027-01-01 | 2027-04-01 | Scheduled |

#### Scenario 2 – Active Membership Renewal

| Attribute | Value |
|---|---|
| Original Start Date | 2027-01-01 |
| Original Expiry Date | 2027-04-01 |
| Renewal Payment Date | 2027-03-20 |
| Renewal Duration | 3 months |
| New Start Date | 2027-04-01 |
| New Expiry Date | 2027-07-01 |

The system must preserve both membership periods.

The original membership expires exactly when
the renewal period begins.

#### Scenario 3 – Approved Suspension

Assume a fully paid membership is valid from
January 1, 2027 until April 1, 2027.

The manager approves a suspension from February 10
until February 20, 2027.

| Evaluation Date | Expected Status |
|---|---|
| 2027-02-09 | Active |
| 2027-02-10 | Suspended |
| 2027-02-19 | Suspended |
| 2027-02-20 | Active |
| 2027-04-01 | Expired |

The original expiry date remains unchanged.

#### Scenario 4 – Duplicate Payment Confirmation

A member purchases a PT package containing
10 training sessions.

The same successful payment confirmation is processed
multiple times.

Expected results:

- Exactly one purchased membership exists.
- Exactly 10 PT sessions are initially granted.
- No duplicate invoice detail is created.
- No duplicate loyalty award is generated.

#### Scenario 5 – Independent Membership Eligibility

A member holds two fully paid memberships.

| Membership | Status |
|---|---|
| Gym | Suspended |
| Yoga | Active |

Expected results:

- The suspended Gym membership does not grant Gym access.
- The Yoga membership remains valid for eligible Yoga services.
- The Yoga membership does not automatically grant Gym access.

### 4.13. Related Requirements

#### Functional Requirements

- FR-M02-04
- FR-M03-01
- FR-M03-02
- FR-M03-03
- FR-M03-04
- FR-M03-05
- FR-M03-06
- FR-M04-01
- FR-M05-01
- FR-M05-02
- FR-M05-06
- FR-M05-07

#### Non-functional Requirements

- NFR-DATA-01
- NFR-DATA-02
- NFR-CON-04
- NFR-SEC-01
- NFR-SEC-02
- NFR-REL-01
- NFR-REL-02

## 5. BP-03 – Invoice, Payment and Loyalty Processing

### 5.1. Process Information

| Attribute | Description |
|---|---|
| Process ID | BP-03 |
| Process Name | Invoice, Payment and Loyalty Processing |
| Objective | Process payments, maintain accurate invoice balances and apply eligible business benefits exactly once |
| Primary Actors | AC01 Member, AC04 Sales Staff, AC05 Branch Manager |
| Supporting Actor | AC03 Receptionist |
| External Actor | AC08 VNPAY |
| Supporting Components | Membership Management, Inventory Management, Loyalty Management |
| Trigger | A customer requests payment, a payment result is received or scheduled loyalty maintenance becomes due |
| Related Modules | M03, M05, M06, M07 |
| Related Processes | BP-02, BP-06, BP-08 |

### 5.2. Preconditions

- The invoice must exist.
- The invoice must reference a valid member and issuing branch.
- The invoice must contain at least one valid invoice detail.
- The invoice total must reflect the original selling prices
  and applicable discounts.
- A new payment attempt requires a positive outstanding balance.
- The requested payment amount must be greater than zero
  and must not exceed the outstanding balance.
- Only one unresolved payment attempt may exist per invoice.
- The selected payment method must be supported.
- Staff-assisted payment operations require appropriate
  authorization.
- Product reservations must exist for confirmed retail orders
  when inventory is required.
- External payment confirmations must be verified before
  business records are updated.

Payment confirmation processing must also accept repeated
notifications for previously processed attempts without
creating duplicate business effects.

### 5.3. Payment Methods and Status Definitions

#### 5.3.1. Supported Payment Methods

| Method | Description | Authorized Initiator |
|---|---|---|
| Cash | Payment recorded by authorized staff | AC04, AC05 |
| Simulated Card | Simulated card payment result | AC04, AC05 |
| VNPAY Sandbox | Online payment through the external sandbox environment | AC01, AC04 |

Receptionists may assist with membership invoice creation
and view authorized invoice summaries.

Receptionists cannot independently record cash payments
or access detailed payment attempt history.

Real financial transactions are outside the scope
of the initial release.

#### 5.3.2. Invoice Status Definitions

| Status | Description |
|---|---|
| Unpaid | No successful payment has been collected. |
| PartiallyPaid | Successful payments cover part of the invoice total. |
| Paid | Successful payments cover the entire invoice total. |

#### 5.3.3. Payment Status Definitions

| Status | Description |
|---|---|
| Pending | The payment attempt has no verified final outcome. |
| Success | The payment attempt has been verified as successful. |
| Failed | The payment attempt has been conclusively identified as unsuccessful. |

An unresolved payment remains Pending until its outcome
can be verified.

Conflicting or uncertain payment results require
reconciliation and authorized review.

#### 5.3.4. Invoice Calculation Rules

The following formulas define the payment calculations.

`Subtotal = SUM(Quantity × UnitPrice)`

`InvoiceTotal = Subtotal - TotalDiscount`

`PaidAmount = SUM(Amount of successful payments)`

`RemainingBalance = InvoiceTotal - PaidAmount`

All monetary amounts are represented in VND.

Failed and pending payment attempts must not increase
the collected amount.

### 5.4. Main Flow – VNPAY Sandbox Payment

| Step | Responsible Party | Activity |
|---|---|---|
| 1 | Member or Sales Staff | Select an existing invoice for payment. |
| 2 | System | Verify authorization and retrieve the current invoice balance. |
| 3 | Member or Sales Staff | Select VNPAY Sandbox and enter the requested payment amount. |
| 4 | System | Validate the payment amount and check for unresolved attempts. |
| 5 | System | Generate a unique payment attempt reference. |
| 6 | System | Create and commit a Pending payment record. |
| 7 | Backend | Generate a signed VNPAY Sandbox payment URL. |
| 8 | Frontend | Redirect the customer to the payment gateway. |
| 9 | Customer | Complete the simulated payment process. |
| 10 | VNPAY | Send the payment result to the registered IPN endpoint. |
| 11 | Backend | Verify the notification integrity and transaction information. |
| 12 | Backend | Check whether the payment result has already been processed. |
| 13 | System | Begin the payment settlement transaction and revalidate the invoice and payment attempt. |
| 14 | System | Record the verified payment result. |
| 15 | System | Recalculate the successful payment total and remaining balance. |
| 16 | System | Update the invoice status. |
| 17 | System | Apply eligible membership, inventory and loyalty effects when the invoice first becomes Paid. |
| 18 | System | Commit the settlement transaction. |
| 19 | Backend | Return the appropriate processing response to VNPAY. |
| 20 | Frontend | Display the verified payment and invoice status to the customer. |

The browser return and server-to-server notification
may arrive in different orders.

The browser return must not independently modify
payment, invoice, membership, inventory or loyalty records.

The payment initiation transaction must complete
before redirecting the customer to the payment gateway.

The system must not hold a database transaction open
while waiting for the external payment result.

### 5.5. VNPAY Sandbox Integration

#### 5.5.1. Payment Initiation

The backend is responsible for creating the payment
request using verified invoice information.

Each payment attempt must have its own unique
transaction reference.

| Parameter | Purpose |
|---|---|
| vnp_TmnCode | Identify the configured merchant |
| vnp_TxnRef | Identify the payment attempt |
| vnp_Amount | Represent the expected payment amount in gateway units |
| vnp_ReturnUrl | Redirect the customer's browser after payment |
| vnp_OrderInfo | Describe the payment |
| vnp_CreateDate | Record the payment request creation time |
| vnp_SecureHash | Support payment request integrity verification |

Payment integration credentials must remain
in the backend configuration.

#### 5.5.2. Return URL

The Return URL is responsible for the customer-facing
payment result page.

The application must:

- Validate the relevant return information.
- Retrieve the authorized payment status from the backend.
- Display the verified business result.
- Display a pending message when settlement is unresolved.
- Avoid applying payment or loyalty effects directly.

Closing the browser must not prevent a verified
server-side payment result from being processed.

#### 5.5.3. IPN URL

The IPN endpoint receives server-to-server payment
notifications from VNPAY.

The backend must:

1. Verify the notification checksum.
2. Validate the configured merchant identifier.
3. Locate the corresponding payment attempt.
4. Normalize and validate the payment amount.
5. Validate the gateway response and transaction status.
6. Detect previously processed payment results.
7. Reject or flag conflicting transaction information.
8. Process verified final outcomes through the
   settlement transaction.
9. Return the appropriate gateway response.

A successful payment outcome requires the applicable
successful response and transaction status codes.

Unverified notifications must not grant business benefits.

#### 5.5.4. Integration References

- [VNPAY Sandbox Payment Documentation](https://sandbox.vnpayment.vn/apis/docs/thanh-toan-pay/pay.html)
- [VNPAY Transaction Query Documentation](https://sandbox.vnpayment.vn/apis/docs/truy-van-hoan-tien/querydr%26refund.html)

### 5.6. Alternative Flows

#### AF-03-01 – Cash Payment

1. Authorized sales staff or a branch manager selects an invoice.
2. The system retrieves the outstanding balance.
3. The employee enters the received payment amount.
4. The system validates the amount and authorization.
5. The employee confirms receipt of the simulated cash payment.
6. The system records the payment method, amount,
   operator and payment time.
7. The system performs the settlement transaction.
8. The system displays the updated invoice balance.

#### AF-03-02 – Simulated Card Payment

1. Authorized staff selects the simulated card method.
2. The system creates a payment attempt.
3. The simulation returns a successful or failed result.
4. The system records the attempt outcome.
5. A successful payment updates the invoice balance.
6. A failed payment preserves previously collected amounts.

The system must not collect or store real card credentials.

#### AF-03-03 – Partial Payment

1. The customer selects a payment amount below
   the outstanding invoice balance.
2. The system validates the payment request.
3. The payment is successfully confirmed.
4. The collected amount is updated.
5. The invoice becomes PartiallyPaid.
6. The remaining balance is displayed.
7. The customer may complete another payment after
   the current attempt reaches a final state.

New membership benefits and loyalty awards remain
unavailable until full payment.

Existing inventory reservations remain active.

#### AF-03-04 – Payment Retry After Failure

1. A previous attempt is conclusively marked Failed.
2. The customer requests another payment.
3. The system retrieves the current outstanding balance.
4. The system verifies that no unresolved attempt exists.
5. The system creates a new payment reference.
6. The selected payment workflow is executed.

The original failed attempt remains available
in the payment history.

#### AF-03-05 – Duplicate Payment Notification

1. The backend receives a repeated payment notification.
2. The system verifies the notification and payment reference.
3. The system identifies a previously processed result.
4. The system compares the incoming result with
   the stored payment information.
5. A matching result receives the appropriate
   acknowledgment without repeating business effects.

Conflicting notifications must be flagged for review.

#### AF-03-06 – Browser Closed Before Payment Return

1. The customer completes payment at the external gateway.
2. The customer closes the browser before returning
   to FitLife Hub.
3. The backend receives and verifies the IPN.
4. The system processes the payment settlement.
5. The customer can retrieve the updated invoice status
   during a later authenticated session.

#### AF-03-07 – Payment Reconciliation

1. The system identifies an unresolved payment attempt.
2. The system retrieves the original payment reference
   and request information.
3. The backend queries the payment gateway for the result.
4. The system verifies the returned information.
5. A verified successful outcome is processed through
   the same idempotent settlement procedure.
6. A conclusively failed outcome is recorded as Failed.
7. An uncertain or conflicting outcome remains unresolved
   and is referred for authorized review.
8. The reconciliation result is recorded.

The system must not automatically request another
customer payment while the previous attempt remains unresolved.

#### AF-03-08 – Return URL Arrives Before IPN

1. The customer returns to the application.
2. The frontend requests the current payment status.
3. The backend identifies a Pending payment.
4. The application displays a pending confirmation message.
5. The frontend refreshes the status through an
   authorized read-only operation.
6. The verified settlement result is displayed
   when available.

### 5.7. Exception Flows

| Exception ID | Condition | System Response |
|---|---|---|
| EX-03-01 | The invoice does not exist. | Reject the payment request. |
| EX-03-02 | The invoice is already fully paid. | Reject a new payment attempt. |
| EX-03-03 | The requested amount is zero or negative. | Reject the invalid amount. |
| EX-03-04 | The requested amount exceeds the remaining balance. | Reject the payment request. |
| EX-03-05 | Another payment attempt remains unresolved. | Prevent a new attempt and display the current payment status. |
| EX-03-06 | The payment notification checksum is invalid. | Reject the notification without changing business records. |
| EX-03-07 | The payment reference is unknown. | Reject the notification and record the integration error. |
| EX-03-08 | The payment amount does not match the expected amount. | Preserve the existing payment state and flag the discrepancy. |
| EX-03-09 | The merchant identifier is invalid. | Reject the notification. |
| EX-03-10 | The payment gateway reports a definitive failure. | Record the failed attempt and preserve earlier successful payments. |
| EX-03-11 | The payment gateway result is uncertain. | Keep the attempt unresolved and initiate reconciliation. |
| EX-03-12 | A database error occurs during settlement. | Roll back uncommitted changes and recover the unresolved outcome. |
| EX-03-13 | The user lacks payment authorization. | Reject the operation without modifying the invoice. |
| EX-03-14 | A duplicate request contains conflicting information. | Preserve the accepted result and flag the conflict for review. |
| EX-03-15 | Required inventory or membership records are inconsistent. | Abort internal settlement and refer the transaction for reconciliation. |

Failed and unresolved operations must not generate
unauthorized membership benefits, duplicate inventory
deductions or duplicate loyalty awards.

### 5.8. Business Rules

#### 5.8.1. Invoice Rules

- BR-03-01: Every invoice must reference a valid member and issuing branch.
- BR-03-02: Every confirmed invoice must contain at least one invoice detail.
- BR-03-03: Original selling prices and discounts must be preserved.
- BR-03-04: One invoice may have zero or multiple payment attempts.
- BR-03-05: Only successful payments contribute to the collected amount.
- BR-03-06: Total accepted payments must not exceed the invoice total.
- BR-03-07: The invoice creator must remain distinguishable from payment operators.
- BR-03-08: The first full payment time must be preserved.
- BR-03-09: Paid invoices must not be overwritten by staff.

#### 5.8.2. Payment Rules

- BR-03-10: Each payment attempt must have a unique identifier.
- BR-03-11: Each external payment attempt must have a unique transaction reference.
- BR-03-12: Payment amounts must be positive.
- BR-03-13: New payment attempts must not exceed the remaining balance.
- BR-03-14: An invoice may have at most one unresolved payment attempt.
- BR-03-15: A confirmed failed attempt must remain in payment history.
- BR-03-16: A retry after a confirmed failure must use a new payment reference.
- BR-03-17: Browser redirects must not independently settle invoices.
- BR-03-18: External payment results must be verified before processing.
- BR-03-19: Repeated payment confirmations must not duplicate collected amounts.
- BR-03-20: Browser timeouts must not automatically mark payments as Failed.
- BR-03-21: Conflicting gateway results require reconciliation.
- BR-03-22: Repeated initiation requests with the same request identity must not create duplicate payment attempts.

#### 5.8.3. Membership and Inventory Rules

- BR-03-23: Membership benefits require full invoice settlement.
- BR-03-24: Each purchased package must receive its benefits at most once.
- BR-03-25: Future memberships must respect their original start times.
- BR-03-26: Included PT sessions must not be granted repeatedly.
- BR-03-27: Inventory deductions apply only to product invoice lines.
- BR-03-28: A fully paid retail sale must deduct the corresponding reserved quantities exactly once.
- BR-03-29: Failed payment attempts must not independently release inventory reservations.
- BR-03-30: Partially paid and unresolved orders must retain applicable inventory reservations.

#### 5.8.4. Loyalty Rules

- BR-03-31: Loyalty processing begins when an eligible invoice first becomes Paid.
- BR-03-32: Members earn one point for each full 100,000 VND of eligible invoice value.
- BR-03-33: Eligible spending uses the final invoice amount after discounts.
- BR-03-34: Reward points must be rounded down separately for each invoice.
- BR-03-35: Monetary remainders must not be carried between invoices.
- BR-03-36: Each invoice may generate at most one positive loyalty award.
- BR-03-37: Eligible spending must be recorded even when earned points equal zero.
- BR-03-38: Membership tiers depend on eligible spending over the rolling 12-month period.
- BR-03-39: Loyalty balances and transaction history must remain consistent.
- BR-03-40: Every actual membership tier change must be recorded.
- BR-03-41: Repeated payment confirmations must not increase eligible spending.
- BR-03-42: Expiring historical spending must not automatically remove accumulated points.

#### 5.8.5. Loyalty Calculation

The following formulas define loyalty processing.

`EarnedPoints = FLOOR(EligibleInvoiceAmount / 100000)`

`NewPointBalance = CurrentPointBalance + EarnedPoints`

Eligible rolling spending is calculated across all branches
using the first full payment date of eligible invoices.

For an evaluation date, eligible spending includes
payment dates later than the date 12 calendar months
earlier and no later than the evaluation date.

| Tier | Minimum Spending (VND) | Maximum Spending (Exclusive) |
|---|---:|---:|
| Silver | 0 | 5,000,000 |
| Gold | 5,000,000 | 10,000,000 |
| Platinum | 10,000,000 | No upper limit |

The thresholds follow the initial business policies
defined in section 5.7 of the Business Requirements.

### 5.9. Transaction Boundaries and Idempotency

#### 5.9.1. Transaction A – Payment Initiation

The payment initiation transaction must:

1. Check whether the same initiation request
   has already been accepted.
2. Validate the invoice and outstanding balance.
3. Prevent competing unresolved payment attempts.
4. Generate a unique payment reference.
5. Save the Pending payment record.
6. Commit the transaction.

The external gateway interaction occurs after
the initiation transaction has been committed.

#### 5.9.2. Transaction B – Payment Settlement

The settlement transaction must:

1. Protect the invoice and payment attempt against
   competing updates.
2. Recheck the current payment and invoice states.
3. Detect duplicate or conflicting outcomes.
4. Record the verified final payment result.
5. Recalculate the successful payment total.
6. Update the remaining balance and invoice status.
7. Detect the first transition to Paid.
8. Apply the applicable business effects exactly once.
9. Commit all related database changes together.

When the invoice first becomes Paid, the applicable
business effects include:

- Recording the first full payment time.
- Applying membership benefits.
- Initializing eligible PT session allowances.
- Deducting reserved product quantities.
- Recording inventory movements.
- Recording eligible loyalty awards.
- Updating the loyalty account.
- Updating daily eligible spending.
- Recalculating the membership tier.
- Recording an actual tier change.

A failed database operation must roll back
all uncommitted changes in the settlement transaction.

#### 5.9.3. Idempotency Controls

| Business Operation | Proposed Duplicate Prevention Key |
|---|---|
| Payment initiation | Request identity within the authorized caller and operation scope |
| External payment confirmation | Unique payment reference |
| Successful gateway transaction | Merchant and gateway transaction identifier |
| Invoice settlement | InvoiceID and first transition to Paid |
| Membership benefit allocation | InvoiceDetailID |
| Inventory sale deduction | InvoiceDetailID and movement type |
| Loyalty award | InvoiceID and award type |
| Eligible spending contribution | InvoiceID |

Repeated requests must preserve the original
committed business outcome.

A conflicting request must not overwrite a previously
verified payment result.

#### 5.9.4. Recovery and Reconciliation

A successful external payment cannot be reversed
by rolling back a local database transaction.

The system must preserve sufficient payment information
to recover unresolved transactions.

Recovery processing must:

- Identify unresolved payment attempts.
- Query the external gateway when necessary.
- Verify the returned transaction information.
- Reuse the idempotent settlement procedure.
- Record reconciliation outcomes.
- Escalate unresolved discrepancies for authorized review.
- Prevent duplicate customer charges during recovery.

Refunds and post-payment adjustments remain outside
the scope of the initial release.

### 5.10. Input and Output Data

#### Input Data

| Attribute | Description |
|---|---|
| InvoiceID | Existing invoice identifier |
| MemberID | Member associated with the invoice |
| BranchID | Issuing branch |
| PaymentMethod | Cash, simulated card or VNPAY Sandbox |
| RequestedAmount | Requested payment amount |
| OperatorID | Authorized employee when applicable |
| IdempotencyKey | Identity of the payment initiation request |
| PaymentReference | Unique external payment attempt reference |
| GatewayTransactionID | Transaction identifier supplied by the gateway |
| GatewayResult | External transaction result |
| VerificationData | Information required to verify the external notification |

Invoice prices, discounts, remaining balances and
eligible loyalty amounts must be determined using
trusted backend records.

#### Output Data

| Attribute | Description |
|---|---|
| PaymentID | Payment attempt identifier |
| PaymentStatus | Pending, Success or Failed |
| InvoiceStatus | Unpaid, PartiallyPaid or Paid |
| InvoiceTotal | Final invoice amount after discounts |
| PaidAmount | Total successful collections |
| RemainingBalance | Outstanding payment amount |
| PaymentTime | Verified successful payment time when applicable |
| FullyPaidAt | First full invoice settlement time when applicable |
| EarnedPoints | Reward points generated by the invoice |
| PointBalance | Updated member loyalty balance |
| CurrentTier | Current membership classification |
| MembershipResult | Applicable membership benefit outcome |
| InventoryResult | Applicable inventory settlement outcome |
| ReconciliationResult | Recovery outcome when required |

Output information must follow the applicable role
permissions and data access restrictions.

### 5.11. Expected Data Operations

| Proposed Entity | Operation | Purpose |
|---|---|---|
| MEMBER | SELECT | Verify the invoice owner |
| EMPLOYEE | SELECT | Verify payment operator authorization |
| INVOICE | SELECT | Retrieve invoice totals and current balance |
| INVOICE | UPDATE | Update settlement status and first full payment time |
| INVOICE_DETAIL | SELECT | Identify purchased packages and products |
| PAYMENT | INSERT | Record payment attempts |
| PAYMENT | SELECT | Retrieve and verify payment information |
| PAYMENT | UPDATE | Record verified payment outcomes |
| MEMBERSHIP | SELECT | Identify purchased membership periods |
| MEMBERSHIP | UPDATE | Apply eligible membership benefits |
| STOCK | SELECT | Verify reserved product quantities |
| STOCK | UPDATE | Deduct sold and reserved quantities |
| STOCK_LEDGER | INSERT | Record inventory sale movements |
| LOYALTY_ACCOUNT | SELECT | Retrieve existing loyalty information |
| LOYALTY_ACCOUNT | UPDATE | Update points, spending and current tier |
| LOYALTY_TRANSACTION | INSERT | Record eligible reward awards |
| MEMBER_DAILY_SPENDING | INSERT, UPDATE | Maintain daily eligible spending |
| TIER_RULE | SELECT | Retrieve applicable membership thresholds |
| TIER_HISTORY | INSERT | Record membership tier changes |
| PAYMENT_RECONCILIATION | INSERT, UPDATE | Track payment discrepancies and recovery |
| AUDIT_LOG | INSERT | Record relevant payment operations |

These proposed entities and operations will be validated
during conceptual and logical database design.

### 5.12. Postconditions

#### Successful Partial Payment

- A successful payment record exists.
- The invoice is PartiallyPaid.
- The remaining balance is accurate.
- New membership benefits remain unavailable.
- Applicable inventory reservations remain active.
- No loyalty award has been generated.

#### Successful Full Payment

- The invoice is Paid.
- The remaining balance is zero.
- The first full payment time is preserved.
- Applicable memberships receive their benefits once.
- Applicable inventory reductions are recorded once.
- Eligible spending is recorded once.
- Reward points are granted according to the loyalty rules.
- Membership tier information is updated when required.

#### Failed Payment

- The failed attempt remains available in payment history.
- Previously successful payments remain unchanged.
- No additional business benefits are granted.
- The existing invoice balance remains accurate.

#### Unresolved Payment

- The payment remains available for reconciliation.
- No duplicate payment attempt is initiated.
- Unverified payment outcomes do not grant business benefits.
- The customer receives an appropriate pending status.

### 5.13. Process Diagrams

#### 5.13.1. Payment Processing Workflow

```mermaid
flowchart TD
    A["Load invoice and balance"] --> B{"New request allowed?"}
    B -->|No| C["Return existing result or reject"]
    B -->|Yes| D["Save pending attempt"]
    D --> E{"Payment method?"}
    E -->|Cash or simulated card| F["Authorized staff records result"]
    E -->|VNPAY| G["Redirect to Sandbox"]
    G --> H["Return URL reads current status"]
    G --> I["IPN or query verifies outcome"]
    F --> J["Process confirmed outcome"]
    I -->|Verified and final| J
    I -->|Unresolved| K["Keep pending and reconcile"]
```

The Return URL and the server-to-server notification
are independent communication paths.

Only an authorized internal result or verified external
outcome may proceed to settlement.

#### 5.13.2. Payment Settlement Workflow

```mermaid
flowchart TD
    A["Lock invoice and check attempt"] --> B{"Attempt check?"}
    B -->|Same result| C["Return saved result"]
    B -->|Conflict| X["Flag for review"]
    B -->|Pending and valid| D{"Payment successful?"}
    D -->|No| E["Record failure only"]
    D -->|Yes| F["Record success and update balance"]
    F --> G{"First transition to Paid?"}
    G -->|No| H["Keep partial balance"]
    G -->|Yes| I["Settle eligible lines and loyalty once"]
    E --> J["Commit together"]
    H --> J
    I --> J
```

All database failures during settlement must follow
the rollback and recovery rules defined in section 5.9.

Duplicate and conflicting outcomes must not repeat
previously committed business effects.

### 5.14. Acceptance Scenarios

#### Scenario 1 – Multiple Payment Attempts

Invoice HD001 belongs to member HV002 and contains
two service packages.

| Item | Amount (VND) |
|---|---:|
| Gym | 1,500,000 |
| Yoga | 1,200,000 |
| Subtotal | 2,700,000 |
| Discount | 200,000 |
| Invoice Total | 2,500,000 |

The following payment attempts are recorded.

| Payment ID | Method | Amount (VND) | Status |
|---|---|---:|---|
| P01 | Cash | 500,000 | Success |
| P02 | Simulated Card | 2,000,000 | Failed |
| P03 | VNPAY Sandbox | 2,000,000 | Success |

Expected invoice outcomes:

| Event | Collected Amount | Remaining Balance | Invoice Status |
|---|---:|---:|---|
| Invoice created | 0 | 2,500,000 | Unpaid |
| P01 succeeds | 500,000 | 2,000,000 | PartiallyPaid |
| P02 fails | 500,000 | 2,000,000 | PartiallyPaid |
| P03 pending | 500,000 | 2,000,000 | PartiallyPaid |
| P03 succeeds | 2,500,000 | 0 | Paid |
| P03 confirmation repeated | 2,500,000 | 0 | Paid |

Expected database results:

- One invoice.
- Two invoice details.
- Three payment attempts.
- Two successful payments.
- One failed payment.
- Two purchased memberships.
- One loyalty award of 25 points.
- No inventory deduction for the membership-only invoice.

#### Scenario 2 – Loyalty Tier Upgrade

Assume that HV002 has 30 existing reward points
and 3,000,000 VND of eligible rolling spending.

HD001 becomes fully paid on December 30, 2026.

| Metric | Before Payment | After Payment |
|---|---:|---:|
| Reward Points | 30 | 55 |
| Eligible Spending | 3,000,000 | 5,500,000 |
| Membership Tier | Silver | Gold |

Expected results:

- Exactly 25 points are awarded.
- Eligible spending increases by 2,500,000 VND.
- One tier upgrade is recorded.
- Repeated confirmations do not change these results.

#### Scenario 3 – Duplicate Concurrent Notifications

Two independent requests submit the same successful
VNPAY payment notification simultaneously.

Expected results:

- The payment is credited once.
- The invoice becomes Paid once.
- No duplicate membership benefits are generated.
- No duplicate PT sessions are granted.
- No duplicate loyalty awards are created.
- No duplicate inventory deductions occur.

#### Scenario 4 – External Success and Internal Failure

VNPAY confirms a successful payment.

A controlled database failure occurs before
the settlement transaction is committed.

Expected results:

- Uncommitted settlement changes are rolled back.
- The original payment reference remains available.
- The transaction is identified for reconciliation.
- The customer is not automatically charged again.
- Verified recovery settles the invoice exactly once.

#### Scenario 5 – Low-value Invoice

A member fully pays an eligible invoice worth 50,000 VND.

Expected results:

- The invoice becomes Paid.
- Eligible spending increases by 50,000 VND.
- Zero reward points are earned.
- No positive loyalty award is created.

#### Scenario 6 – Split Payment and Point Calculation

A customer settles a 250,000 VND invoice
using two successful payments.

| Payment | Amount (VND) |
|---|---:|
| First payment | 80,000 |
| Second payment | 170,000 |
| Total | 250,000 |

Expected results:

- The first payment produces no loyalty award.
- The second payment completes the invoice.
- The invoice generates exactly two reward points.

#### Scenario 7 – Retail Inventory Settlement

A branch has five product units on hand
and two units reserved for an order.

The customer fully pays the corresponding invoice.

| Quantity | Before Settlement | After Settlement |
|---|---:|---:|
| On-hand Quantity | 5 | 3 |
| Reserved Quantity | 2 | 0 |
| Available Quantity | 3 | 3 |

Repeated payment confirmations must preserve
these inventory balances.

#### Scenario 8 – Payment Reporting Across Months

Invoice HD009 has a final value of 900,000 VND.

The customer successfully pays 300,000 VND in January
and 600,000 VND in February.

| Period | Collections (VND) | Net Sales (VND) |
|---|---:|---:|
| January | 300,000 | 0 |
| February | 600,000 | 900,000 |

The reporting results must follow the business
definitions established in the Business Requirements.

#### Scenario 9 – Membership Tier Downgrade Without Purchase

Member HV002 has two fully paid invoices.

| Invoice | Full Payment Date | Eligible Amount (VND) | Points |
|---|---|---:|---:|
| HD000 | 2025-12-31 | 3,000,000 | 30 |
| HD001 | 2026-12-30 | 2,500,000 | 25 |

No additional purchases are made.

| Evaluation Date | Eligible Spending (VND) | Points | Tier |
|---|---:|---:|---|
| 2026-12-30 | 5,500,000 | 55 | Gold |
| 2026-12-31 | 2,500,000 | 55 | Silver |

Expected results:

- HD000 leaves the rolling 12-month period.
- Eligible spending decreases to 2,500,000 VND.
- The membership tier changes from Gold to Silver.
- The reward point balance remains 55.
- Exactly one tier change is recorded.
- Repeated maintenance produces no duplicate changes.

### 5.15. Related Requirements

#### Functional Requirements

- FR-M03-03
- FR-M05-01
- FR-M05-02
- FR-M05-03
- FR-M05-04
- FR-M05-05
- FR-M05-06
- FR-M05-07
- FR-M06-04
- FR-M06-05
- FR-M07-01
- FR-M07-02
- FR-M07-03
- FR-M07-04
- FR-RPT-01

#### Non-functional Requirements

- NFR-CON-04
- NFR-DATA-02
- NFR-DATA-03
- NFR-DATA-05
- NFR-SEC-01
- NFR-SEC-02
- NFR-SEC-03
- NFR-REL-01
- NFR-REL-02

#### 5.9.5. Scheduled Loyalty Tier Recalculation

The system must perform scheduled daily maintenance
to update membership tiers even when members do not
make additional purchases.

The scheduled process must:

1. Determine the current business date.
2. Identify members whose eligible spending has changed
   due to the rolling 12-month window.
3. Identify historical spending that is no longer eligible.
4. Update the eligible rolling spending balance.
5. Recalculate the applicable membership tier.
6. Compare the previous tier with the newly calculated tier.
7. Record a tier history entry when an actual change occurs.
8. Preserve the accumulated reward point balance.
9. Record the last successfully processed business date.

The maintenance process must coordinate with concurrent
payment settlement transactions.

Each member's spending balance, tier and processing
progress must be updated atomically.

Repeated execution for the same business date must not
remove the same spending amount multiple times.

Interrupted processing must support safe recovery
and continuation.

Scheduled maintenance must not generate new reward
points or modify original invoice records.

## 6. BP-04 – Member Check-in and Check-out

### 6.1. Process Information

| Attribute | Description |
|---|---|
| Process ID | BP-04 |
| Process Name | Member Check-in and Check-out |
| Objective | Verify membership eligibility and maintain accurate attendance records across all branches |
| Primary Actors | AC03 Receptionist, AC05 Branch Manager |
| Supporting Actor | AC01 Member |
| Supporting Components | Membership Management, Branch Management, Attendance Management |
| Trigger | A member arrives at or leaves a branch |
| Related Modules | M01, M02, M03, M04 |
| Related Processes | BP-01, BP-02, BP-03, BP-05, BP-08 |
| Related Operational Problems | OP-01, OP-03 |

### 6.2. Preconditions

- The service branch must exist.
- The responsible employee must be authenticated.
- The employee must have permission to perform attendance
  operations at the selected branch.
- The check-in device or simulated reception terminal
  must be identifiable.
- The member must provide sufficient identification
  information.
- The requested operation must be explicitly identified
  as check-in or check-out.

Member identification may use:

- A member code.
- A simulated QR code.
- A registered phone number through authorized desk lookup.

A member profile may exist without a linked online account.

Membership eligibility must be evaluated during check-in.

An existing open visit at the same branch is required
for successful check-out.

The initial release simulates attendance devices through
the web application.

### 6.3. Main Flow – Member Check-in

| Step | Responsible Party | Activity |
|---|---|---|
| 1 | Member | Arrive at a branch and provide identification. |
| 2 | Receptionist or Branch Manager | Select the check-in operation. |
| 3 | System | Verify employee authorization and service branch. |
| 4 | System | Identify the member using the submitted information. |
| 5 | Receptionist or Branch Manager | Confirm the requested service. |
| 6 | System | Verify that the branch provides the requested service. |
| 7 | System | Begin a short check-in transaction and determine the entry time. |
| 8 | System | Retrieve candidate memberships belonging to the member. |
| 9 | System | Verify payment completion, membership validity, service coverage, branch eligibility and approved suspensions. |
| 10 | System | Select a qualifying membership. |
| 11 | System | Enforce the absence of another open visit across all branches. |
| 12 | System | Generate a unique check-in identifier. |
| 13 | System | Insert the attendance record with an empty check-out time. |
| 14 | System | Commit the check-in transaction. |
| 15 | System | Display the successful check-in confirmation. |

The system must confirm successful entry only after
the attendance transaction has been committed.

Membership eligibility decisions must follow the rules
defined in section 4.7.5.

### 6.4. Main Flow – Member Check-out

| Step | Responsible Party | Activity |
|---|---|---|
| 1 | Member | Request check-out at the current branch. |
| 2 | Receptionist or Branch Manager | Select the check-out operation. |
| 3 | System | Verify employee authorization and branch scope. |
| 4 | System | Identify the member and retrieve the matching open visit. |
| 5 | System | Begin the check-out transaction. |
| 6 | System | Verify the visit identifier, member and branch. |
| 7 | System | Confirm that the visit remains open. |
| 8 | System | Determine the current check-out time. |
| 9 | System | Verify that the check-out time is not earlier than the check-in time. |
| 10 | System | Update the existing open visit and verify that exactly one row was updated. |
| 11 | System | Commit the transaction. |
| 12 | System | Display the successful check-out confirmation. |

Check-out must preserve the original check-in identifier,
membership, branch and entry time.

Membership expiration or suspension after a successful
entry must not prevent the member from checking out.

### 6.5. Alternative Flows

#### AF-04-01 – Cross-branch Check-in

1. A member purchases a membership at CN01.
2. The member requests check-in at CN03.
3. The system verifies that CN03 provides the requested service.
4. The system verifies that the membership covers CN03.
5. The system validates all remaining eligibility conditions.
6. The system records the successful visit at CN03.

The original purchase branch remains unchanged.

The receptionist must not receive unauthorized sales
or attendance history from another branch.

#### AF-04-02 – Multiple Eligible Memberships

1. The system identifies multiple memberships belonging
   to the same member.
2. Each membership is evaluated independently.
3. Ineligible memberships are excluded.
4. The system selects one qualifying membership.
5. The selected membership is associated with the visit.

The proposed selection policy prioritizes the earliest
expiry time, followed by MembershipID when expiry
times are equal.

Only one visit is created.

#### AF-04-03 – Manual Member Identification

1. The member cannot provide a QR code.
2. An authorized employee searches by member code
   or registered phone number.
3. The employee confirms the member's identity.
4. The system continues the standard eligibility process.

Manual identification must follow the same access
and authorization rules.

#### AF-04-04 – Re-entry After Check-out

1. The member completes a previous visit.
2. The member returns to the branch.
3. The system performs a new eligibility verification.
4. A new check-in record is created when eligible.

The previous attendance record remains unchanged.

#### AF-04-05 – Repeated Request

1. The system receives a previously submitted request.
2. The system verifies the request identity and scope.
3. The system retrieves the original committed outcome.
4. The system returns the existing result.

The repeated request must not create an additional
visit or overwrite an existing check-out time.

#### AF-04-06 – Forgotten Check-out

A previous visit remains open because the member
did not complete check-out.

The proposed recovery process is:

1. Detect the existing open visit.
2. Prevent an additional check-in.
3. Refer the case to the authorized manager
   of the original service branch.
4. Verify the actual departure time.
5. Record the verified departure time and correction reason.
6. Record the responsible employee and correction time.
7. Recalculate affected attendance reports when necessary.
8. Allow a new check-in after the original visit is closed.

If the departure time cannot be verified, the case
must remain pending for authorized review.

The system must not automatically fabricate an exit time.

Manual attendance correction requires an explicitly
approved management permission.

### 6.6. Exception Flows

| Exception ID | Condition | System Response |
|---|---|---|
| EX-04-01 | Member does not exist. | Reject the request. |
| EX-04-02 | Identification is invalid or ambiguous. | Request additional identification. |
| EX-04-03 | No fully paid membership qualifies. | Deny entry. |
| EX-04-04 | All applicable memberships have expired. | Deny entry and display the reason. |
| EX-04-05 | Applicable memberships have not started. | Deny early access. |
| EX-04-06 | All applicable memberships are suspended. | Deny entry during the approved suspension period. |
| EX-04-07 | The branch does not provide the requested service. | Reject the incompatible request. |
| EX-04-08 | The membership does not cover the branch. | Deny entry if no alternative membership qualifies. |
| EX-04-09 | An open visit already exists. | Prevent duplicate check-in. |
| EX-04-10 | Concurrent requests attempt to open multiple visits. | Allow only one successful visit. |
| EX-04-11 | No matching open visit exists. | Reject check-out. |
| EX-04-12 | Check-out is requested at another branch. | Reject the operation. |
| EX-04-13 | Check-out time precedes check-in time. | Reject the invalid timestamp. |
| EX-04-14 | The visit has already been closed. | Preserve the original check-out time. |
| EX-04-15 | Employee authorization is insufficient. | Deny the operation. |
| EX-04-16 | A database operation fails. | Roll back uncommitted changes. |
| EX-04-17 | Eligibility verification cannot be completed. | Prevent unverified entry and report the technical error. |
| EX-04-18 | A repeated request contains conflicting information. | Reject the conflicting request. |

Rejected requests must not create successful attendance
records or increase occupancy counts.

### 6.7. Business Rules

#### 6.7.1. Membership Eligibility Rules

- BR-04-01: Every successful visit must reference an existing member.
- BR-04-02: A membership must be fully paid before granting access.
- BR-04-03: A membership must have reached its start time.
- BR-04-04: An expired membership must not grant access.
- BR-04-05: An approved suspension blocks the affected membership during its effective period.
- BR-04-06: The requested service must be provided by the branch.
- BR-04-07: The selected membership must cover the requested service and branch.
- BR-04-08: All eligibility conditions must be satisfied by the same membership.
- BR-04-09: An ineligible membership must not invalidate another independently eligible membership.

The membership validity condition is:

`StartTime <= CheckInTime AND CheckInTime < ExpiryTime`

An approved suspension is effective when:

`SuspensionStart <= CheckInTime AND CheckInTime < SuspensionEnd`

#### 6.7.2. Attendance Rules

- BR-04-10: Every successful visit must have a unique CheckInID.
- BR-04-11: Every successful visit must reference one qualifying membership.
- BR-04-12: Every visit must identify the actual service branch.
- BR-04-13: Every visit must record the entry time and device.
- BR-04-14: A newly created visit must have a NULL check-out time.
- BR-04-15: A member may have at most one open visit across all branches.
- BR-04-16: A member may complete multiple visits on the same day.
- BR-04-17: A denied check-in must not create a successful visit.
- BR-04-18: A repeated scan must not automatically perform check-out.
- BR-04-19: A PT booking alone must not create a visit.
- BR-04-20: Check-in must not consume PT sessions or generate trainer commissions.

#### 6.7.3. Check-out Rules

- BR-04-21: Check-out requires an existing open visit.
- BR-04-22: Check-out must occur at the original service branch.
- BR-04-23: Check-out time must be greater than or equal to check-in time.
- BR-04-24: Check-out must update the corresponding attendance record.
- BR-04-25: A closed visit must not be closed again.
- BR-04-26: Re-entry requires a new check-in identifier.
- BR-04-27: Ordinary check-out must preserve the original entry information.

#### 6.7.4. Concurrency and Consistency Rules

- BR-04-28: Concurrent check-in requests for the same member must produce at most one open visit.
- BR-04-29: Concurrent check-out requests must close the same visit at most once.
- BR-04-30: Repeated requests must preserve their original committed outcomes.
- BR-04-31: Successful operations must be confirmed only after commit.
- BR-04-32: Database failures must not leave partially completed attendance operations.
- BR-04-33: Attendance corrections must preserve an audit history.
- BR-04-34: Authorization and branch restrictions must be enforced by the backend.

### 6.8. Transaction Management and Concurrency Control

#### 6.8.1. Check-in Transaction

The check-in transaction must:

1. Identify the member and service branch.
2. Validate membership eligibility at the entry time.
3. Protect the open-visit condition against
   competing requests.
4. Ensure that no conflicting open visit exists.
5. Insert exactly one attendance record.
6. Preserve the request identity.
7. Commit the transaction.

The eligibility decision and visit creation must remain
consistent under concurrent membership and attendance updates.

If another transaction successfully creates an open visit
for the same member, the competing request must not
create an additional visit.

#### 6.8.2. Check-out Transaction

The check-out transaction must:

1. Identify the intended visit using CheckInID.
2. Verify the member and service branch.
3. Verify that the visit remains open.
4. Validate the check-out time.
5. Update the visit only when its check-out time is NULL.
6. Verify that exactly one record has been updated.
7. Commit the transaction.

A delayed request targeting a previous visit must not
close a newer visit.

#### 6.8.3. Proposed Concurrency Controls

| Technique | Purpose |
|---|---|
| Unique Filtered Index | Enforce one open visit per member |
| Transaction | Maintain atomic attendance operations |
| Conditional Update | Prevent duplicate check-out |
| Request Idempotency | Prevent repeated request effects |
| Stored Procedure | Centralize eligibility and attendance validation |
| Appropriate Locking | Coordinate competing updates |

The final implementation will be evaluated during
physical database design.

Any partitioning strategy must preserve chain-wide
open-visit uniqueness.

Transactions should remain short to reduce contention
during peak operating hours.

### 6.9. Input and Output Data

#### Input Data

| Attribute | Description |
|---|---|
| RequestID | Unique request identity for retry handling |
| OperationType | Check-in or check-out |
| MemberCode | Member identification code |
| PhoneNumber | Alternative member lookup information |
| QRData | Simulated QR identification information |
| ServiceID | Requested service |
| BranchID | Authorized service branch |
| DeviceID | Attendance device or reception terminal |
| OperatorID | Authenticated employee |
| CheckInID | Target visit identifier for check-out |

The backend must determine trusted branch information,
operator identity and business timestamps.

#### Output Data

| Attribute | Description |
|---|---|
| CheckInID | Unique visit identifier |
| MemberID | Identified member |
| MembershipID | Qualifying membership |
| BranchID | Actual service branch |
| CheckInTime | Recorded entry time |
| CheckOutTime | Recorded departure time when available |
| VisitStatus | Open or Closed |
| VisitDuration | Calculated duration of a completed visit |
| AccessDecision | Granted or Denied for check-in |
| ReasonCode | Business or technical result code |
| OperationResult | Successful, rejected or unresolved operation |

Output data must respect employee permissions
and branch-level access restrictions.

### 6.10. Expected Data Operations

| Proposed Entity | Operation | Purpose |
|---|---|---|
| MEMBER | SELECT | Identify the member |
| EMPLOYEE | SELECT | Verify the responsible employee |
| BRANCH | SELECT | Verify the service branch |
| BRANCH_SERVICE | SELECT | Verify service availability |
| PACKAGE | SELECT | Verify package service coverage |
| PACKAGE_BRANCH | SELECT | Verify eligible branches |
| MEMBERSHIP | SELECT | Retrieve membership validity and benefits |
| MEMBERSHIP_SUSPENSION | SELECT | Check approved suspension periods |
| INVOICE_DETAIL | SELECT | Resolve the original membership purchase when required |
| INVOICE | SELECT | Verify payment completion when required |
| CHECK_IN | SELECT | Identify open visits and retrieve attendance information |
| CHECK_IN | INSERT | Create a successful visit |
| CHECK_IN | UPDATE | Record check-out information |
| ATTENDANCE_REQUEST | SELECT, INSERT | Preserve request identities and committed outcomes |
| AUDIT_LOG | INSERT | Record relevant attendance operations and corrections |

The listed entities represent proposed logical data
requirements.

The final physical implementation may optimize payment
verification through trusted membership benefit information.

Normal eligibility verification should avoid unnecessary
scans of historical payment and attendance records.

### 6.11. Postconditions

#### Successful Check-in

- Exactly one new visit exists.
- The visit references a valid member and membership.
- The actual service branch is recorded.
- The check-out time is NULL.
- No additional open visit exists for the same member.

#### Successful Check-out

- The original visit contains a valid check-out time.
- The original check-in information is preserved.
- The visit duration can be calculated.
- The member may request a new eligible check-in.

#### Rejected Operation

- No unauthorized attendance record is created.
- Existing valid attendance records remain unchanged.
- Attendance and occupancy counts remain accurate.
- An appropriate result is returned to the employee.

### 6.12. Process Diagrams

#### 6.12.1. Member Check-in Workflow

```mermaid
flowchart TD
    A["Identify member at authorized desk"] --> B{"One membership qualifies?"}
    B -->|No| X["Deny entry without a visit"]
    B -->|Yes| C["Try to open one visit atomically"]
    C -->|Already open| D["Keep the existing visit"]
    C -->|Committed| E["Confirm entry"]
    C -->|Write failed| F["Roll back changes"]
```

The eligibility verification includes payment completion,
membership validity, approved suspensions, service coverage
and branch eligibility.

Concurrent requests must follow the transaction rules
defined in section 6.8.

#### 6.12.2. Member Check-out Workflow

```mermaid
flowchart TD
    A["Select visit at authorized desk"] --> B{"Matching open visit here?"}
    B -->|No| X["Reject without changes"]
    B -->|Yes| C{"Exit at or after entry?"}
    C -->|No| X
    C -->|Yes| D["Close the visit only if still open"]
    D -->|No row updated| X
    D -->|Committed| E["Confirm exit"]
    D -->|Write failed| F["Roll back changes"]
```

A repeated request with the same identity must return
the original committed result without repeating
the attendance operation.

### 6.13. Acceptance Scenarios

#### Scenario 1 – Successful Cross-branch Check-in

Member HV002 purchases a fully paid Gym membership
at CN01.

The membership is valid from 2026-12-30 until
2027-03-30 and covers CN03.

The member visits CN03 on 2027-01-10.

| Attribute | Expected Value |
|---|---|
| CheckInID | CI001 |
| MemberID | HV002 |
| MembershipID | MS001 |
| BranchID | CN03 |
| CheckInTime | 2027-01-10 17:00 |
| CheckOutTime | NULL |
| VisitStatus | Open |

Expected results:

- Access is granted.
- Exactly one attendance record is created.
- The purchase branch remains CN01.
- Attendance is recorded at CN03.

#### Scenario 2 – Membership Eligibility

Assume each test starts without an existing open visit.

| Membership Condition | Requested Service | Expected Result |
|---|---|---|
| Fully paid and active Gym | Gym | Granted |
| Partially paid Gym | Gym | Denied |
| Expired Gym | Gym | Denied |
| Scheduled Gym | Gym | Denied |
| Suspended Gym | Gym | Denied |
| Active Yoga only | Gym | Denied |
| Suspended Gym and active Yoga | Yoga | Granted |
| Active Gym covering another branch only | Gym | Denied |
| One expired Gym and one eligible Gym | Gym | Granted |

#### Scenario 3 – Membership Time Boundaries

Assume an otherwise eligible membership starts at
2027-01-01 00:00 and expires at 2027-04-01 00:00.

| Evaluation Time | Expected Result |
|---|---|
| 2026-12-31 23:59 | Denied |
| 2027-01-01 00:00 | Granted |
| 2027-03-31 23:59 | Granted |
| 2027-04-01 00:00 | Denied |

Each test is evaluated independently.

#### Scenario 4 – Concurrent Check-in

Two independent devices submit simultaneous eligible
check-in requests for HV002 at CN01 and CN03.

The member has no existing open visit.

Expected results:

- Exactly one request creates a new visit.
- The competing request cannot create another visit.
- Exactly one open visit exists across all branches.
- Attendance increases by one.

#### Scenario 5 – Successful Check-out

| Attribute | Value |
|---|---|
| CheckInID | CI001 |
| CheckInTime | 2027-01-10 17:00 |
| CheckOutTime | 2027-01-10 18:15 |
| Visit Duration | 75 minutes |
| Visit Status | Closed |

Expected results:

- The original attendance record is updated.
- No additional visit is created.
- A second check-out cannot overwrite the recorded time.
- A later eligible check-in creates a new visit.

#### Scenario 6 – Membership Expiration During a Visit

A member successfully checks in at 17:00.

The membership expires at 18:00.

The member requests check-out at 18:15.

Expected results:

- Check-out succeeds.
- The completed visit lasts 75 minutes.
- A new check-in using only the expired membership
  is rejected.

#### Scenario 7 – Database Failure

A controlled database failure occurs after inserting
a check-in record but before commit.

Expected results:

- The uncommitted attendance record is rolled back.
- No additional open visit remains.
- No successful entry confirmation is returned.
- A subsequent valid retry can complete safely.

#### Scenario 8 – Attendance and Occupancy

A member enters CN03 at 17:00 and leaves at 18:15.

| Reporting Time | Included in Active Visits |
|---|---|
| 16:59 | No |
| 17:00 | Yes |
| 18:00 | Yes |
| 18:15 | No |
| 19:00 | No |

The active visit condition is:

`CheckInTime <= ReportTime AND (CheckOutTime IS NULL OR CheckOutTime > ReportTime)`

Hourly attendance counts must use successful entry times.

Occupancy must include visitors who entered before
the selected reporting period and remain inside.

Denied scans must not increase attendance or occupancy.

### 6.14. Performance and Scalability Considerations

#### 6.14.1. Proposed Peak-hour Workload

| Parameter | Target |
|---|---:|
| Operational branches | 12 |
| Peak-hour period | 17:00 to 20:00 |
| Total check-in requests | 10,800 |
| Eligible requests without an open visit | 10,200 |
| Expired or suspended memberships without alternatives | 400 |
| Duplicate scans during open visits | 200 |
| Expected successful visits | 10,200 |
| Initial historical attendance records | 350,000 |
| Membership verification time | Less than 50 ms |
| Check-in API P95 response time | At most 500 ms |

All benchmark data must be synthetic and satisfy
referential integrity and applicable business rules.

Additional concurrent burst tests must be executed
separately from the standard peak-hour workload.

#### 6.14.2. Proposed Optimization Techniques

| Technique | Expected Benefit |
|---|---|
| Member identifier indexes | Faster member identification |
| Composite membership indexes | Faster eligibility verification |
| Filtered indexes | Efficient open-visit lookup |
| Covering indexes | Reduced additional data access |
| Stored procedures | Centralized attendance validation |
| Short transactions | Reduced lock contention |
| Monthly partitioning | Improved historical data management |
| Hourly attendance summaries | Faster reporting |

These techniques are candidates for evaluation
during physical database design.

#### 6.14.3. Performance Validation

The implementation must be evaluated using:

- Baseline and optimized query implementations.
- Equivalent synthetic datasets.
- Actual execution plans.
- Logical reads and CPU time.
- Average, P50, P95, P99 and maximum latency.
- Concurrent transaction tests.
- Throughput and timeout measurements.
- Index storage and write overhead.
- Attendance consistency checks.

Membership verification time must be measured from
the backend issuing the eligibility query until the
eligibility decision is received.

QR scanning, attendance insertion and browser rendering
must be measured separately.

Every measured membership eligibility verification
must complete in less than 50 milliseconds.

The benchmark must report threshold violations,
timeouts and unexpected system errors separately
from expected business rejections.

Performance improvements must be supported by
measured experimental results.

### 6.15. Related Requirements

#### Functional Requirements

- FR-M01-02
- FR-M02-02
- FR-M02-04
- FR-M03-03
- FR-M03-05
- FR-M03-06
- FR-M04-01
- FR-M04-02
- FR-M04-03
- FR-RPT-02

#### Non-functional Requirements

- NFR-PERF-01
- NFR-PERF-02
- NFR-SCAL-02
- NFR-SCAL-03
- NFR-SCAL-04
- NFR-CON-02
- NFR-DATA-01
- NFR-SEC-01
- NFR-SEC-02
- NFR-REL-01
- NFR-REL-02
- NFR-USE-02

#### Related Operational Problems

- OP-01 – Peak-hour Check-in Congestion
- OP-03 – Large Historical Datasets and Slow Reporting

## 7. BP-05 – Personal Trainer Booking

### 7.1. Process Information

| Attribute | Description |
|---|---|
| Process ID | BP-05 |
| Process Name | Personal Trainer Booking |
| Objective | Manage personal training appointments, prevent scheduling conflicts and maintain accurate PT session balances |
| Primary Actors | AC01 Member, AC02 Personal Trainer, AC03 Receptionist, AC05 Branch Manager |
| Supporting Actor | AC06 Company Management for authorized rating visibility |
| Supporting Components | Membership Management, Employee Scheduling, Commission Management |
| Trigger | A member requests a personal training appointment or an authorized actor performs a booking-related operation |
| Related Modules | M03, M04, M08 |
| Related Processes | BP-02, BP-03, BP-04, BP-07, BP-08 |
| Related Operational Problems | OP-02, OP-05 |

### 7.2. Preconditions

- The requesting user must be authenticated.
- The requesting user must have permission to perform
  the selected operation.
- The selected member must exist.
- The selected trainer must exist and be authorized
  to provide personal training services.
- The selected branch must provide personal training services.
- Membership and employee scheduling information
  must be available for verification.

Successful booking confirmation additionally requires:

- A fully paid membership covering the requested session.
- At least one available PT session.
- A valid trainer assignment at the selected branch.
- An approved work shift covering the entire session.
- No conflicting approved leave.
- No conflicting confirmed trainer booking.
- No conflicting confirmed member booking.

### 7.3. Booking Status and Session Definitions

#### 7.3.1. Booking Status

| Status | Description |
|---|---|
| Confirmed | The appointment is successfully booked and one PT session is reserved. |
| Cancelled | The appointment has been cancelled and its reservation released. |
| Completed | The training session has been delivered and the reserved session has been consumed. |

A rejected booking request must not create a confirmed
appointment or reserve a PT session.

A cancelled or completed booking must preserve its
historical information.

#### 7.3.2. PT Session Balance Definitions

| Attribute | Description |
|---|---|
| TotalSessions | Total PT sessions granted by the purchased membership |
| ReservedSessions | Sessions allocated to confirmed appointments |
| CompletedSessions | Sessions already delivered |
| AvailableSessions | Sessions remaining for new appointments |

The available PT session balance is calculated using:

`AvailableSessions = TotalSessions - ReservedSessions - CompletedSessions`

The following conditions must always hold:

- TotalSessions >= 0.
- ReservedSessions >= 0.
- CompletedSessions >= 0.
- AvailableSessions >= 0.
- ReservedSessions + CompletedSessions <= TotalSessions.

#### 7.3.3. Training Slot Definitions

The initial release uses fixed 60-minute training slots.

- Every session starts on the hour.
- Every session lasts exactly 60 minutes.
- Every session must fall entirely within an approved shift.
- Adjacent training sessions are allowed.
- All branches use the same slot duration.
- Business dates and times follow Vietnam local time.

The session end time is calculated using:

`SessionEndTime = SessionStartTime + 60 minutes`

### 7.4. Main Flow – Search Available Training Slots

| Step | Responsible Party | Activity |
|---|---|---|
| 1 | Member or Receptionist | Open the personal training booking interface. |
| 2 | System | Verify authentication and data access permissions. |
| 3 | Member or Receptionist | Select a branch and training date. |
| 4 | System | Retrieve eligible trainers assigned to the selected branch. |
| 5 | Member or Receptionist | Select a personal trainer. |
| 6 | System | Retrieve the trainer's approved work shifts. |
| 7 | System | Generate fixed 60-minute training slots. |
| 8 | System | Exclude past slots and slots outside approved shifts. |
| 9 | System | Exclude slots affected by approved leave. |
| 10 | System | Exclude existing confirmed trainer appointments. |
| 11 | System | Display available training slots. |

Searching for available slots must not create a booking
or reserve a PT session.

Displayed availability may change before confirmation.

Members must only receive bookable slots and permitted
trainer information.

Private employee scheduling information must remain
protected.

### 7.5. Main Flow – Confirm Personal Training Booking

| Step | Responsible Party | Activity |
|---|---|---|
| 1 | Member or Receptionist | Select an available training slot. |
| 2 | Member or Receptionist | Select an eligible membership. |
| 3 | System | Display the booking summary and available PT session balance. |
| 4 | Member or Receptionist | Submit the booking confirmation request. |
| 5 | Backend | Verify authentication, authorization and request identity. |
| 6 | System | Begin the booking transaction. |
| 7 | System | Recheck whether the request has already been processed. |
| 8 | System | Validate the requested session date and duration. |
| 9 | System | Revalidate the trainer's effective branch assignment and approved shift. |
| 10 | System | Verify that no approved leave conflicts with the session. |
| 11 | System | Revalidate membership eligibility for the requested session. |
| 12 | System | Verify trainer availability across all branches. |
| 13 | System | Verify member availability across all branches. |
| 14 | System | Atomically reserve one available PT session. |
| 15 | System | Create a unique booking with Confirmed status. |
| 16 | System | Record the request identity and booking information. |
| 17 | System | Commit the booking transaction. |
| 18 | System | Display the confirmed appointment and updated session balance. |

The booking and session reservation must succeed
or fail together.

Availability displayed during the search process
does not guarantee successful confirmation.

The system must revalidate all critical conditions
during the confirmation transaction.

### 7.6. Alternative Flows

#### AF-05-01 – Receptionist-Assisted Booking

1. The member requests booking assistance at a branch.
2. The receptionist identifies the member.
3. The system verifies the receptionist's branch scope.
4. The receptionist selects an eligible membership.
5. The receptionist selects a trainer and available slot.
6. The system follows the standard booking confirmation process.
7. The responsible employee is recorded.

The appointment must belong to the identified member.

#### AF-05-02 – Booking Cancellation

1. An authorized member, receptionist or branch manager
   selects a confirmed appointment.
2. The system verifies ownership or branch authorization.
3. The system begins a cancellation transaction.
4. The system verifies that the appointment remains Confirmed.
5. The system verifies that the session has not started.
6. The booking status changes to Cancelled.
7. The system releases exactly one reserved PT session.
8. Cancellation information and the responsible actor
   are recorded.
9. The transaction is committed.
10. The released training slot becomes available for
    eligible future bookings.

Repeated cancellation must not release additional sessions.

The original booking record must remain available
for historical reporting.

#### AF-05-03 – Booking a Previously Cancelled Slot

1. A confirmed booking is successfully cancelled.
2. The released slot becomes available.
3. Another eligible member selects the slot.
4. The system performs the standard confirmation process.
5. A new booking identifier is generated.

The previous cancelled booking remains unchanged.

#### AF-05-04 – Training Session Completion

1. The assigned trainer selects a delivered appointment.
2. The system verifies trainer identity and authorization.
3. The system verifies that the appointment remains Confirmed.
4. The system begins the completion transaction.
5. The system retrieves the trainer's effective assignment
   and commission policy at the session start time.
6. The system validates the historical training branch.
7. The booking status changes to Completed.
8. ReservedSessions decreases by one.
9. CompletedSessions increases by one.
10. The system records exactly one trainer commission.
11. The system records completion information.
12. The transaction is committed.

The available session balance must remain unchanged
during the conversion of a reservation into a completed session.

Repeated completion requests must not create additional
session deductions or commissions.

#### AF-05-05 – Trainer Review

1. The member selects their own completed appointment.
2. The system verifies booking ownership.
3. The system verifies the Completed status.
4. The system checks whether a review already exists.
5. The member submits a valid rating and optional feedback.
6. The system records the review.

Each completed booking may receive at most one review.

Review visibility must follow the role permissions
defined in the Business Requirements.

#### AF-05-06 – Repeated Booking Request

1. The backend receives a previously processed request.
2. The system verifies the request identity, actor and payload.
3. The system retrieves the original committed result.
4. The original result is returned.

The repeated request must not create another booking
or reserve another PT session.

#### AF-05-07 – Trainer Transfer Before Completion Confirmation

1. A trainer delivers a session at the original branch.
2. The trainer is subsequently transferred to another branch.
3. The trainer confirms the previously delivered session.
4. The system retrieves the assignment and commission
   policy effective at the original session start time.
5. The commission is attributed to the original branch.

The trainer's current assignment must not overwrite
historical commission information.

#### AF-05-08 – View Personal Training Appointments

1. An authorized user opens the appointment list.
2. The system determines the permitted data scope.
3. The user selects a date or status filter.
4. The system retrieves authorized appointments.
5. The system displays the matching results.

Appointment visibility follows these rules:

- Members can view their own appointments.
- Trainers can view appointments assigned to them.
- Receptionists can view appointments at their branch.
- Branch managers can view appointments at their branch.

### 7.7. Exception Flows

| Exception ID | Condition | System Response |
|---|---|---|
| EX-05-01 | Member does not exist. | Reject the booking request. |
| EX-05-02 | Trainer does not exist or is unavailable. | Reject the selected trainer. |
| EX-05-03 | Membership is unpaid or partially paid. | Reject the booking. |
| EX-05-04 | Membership expires before the requested session ends. | Reject the incompatible membership. |
| EX-05-05 | Membership has not started at the requested session time. | Reject the booking. |
| EX-05-06 | An approved membership suspension overlaps the session. | Reject the affected membership. |
| EX-05-07 | Membership does not include personal training benefits. | Reject the selection. |
| EX-05-08 | No available PT sessions remain. | Reject the booking without changing balances. |
| EX-05-09 | The requested slot is in the past or has started. | Reject the invalid slot. |
| EX-05-10 | The requested slot violates the fixed session duration. | Reject the invalid time range. |
| EX-05-11 | The trainer has no approved shift covering the session. | Reject the booking. |
| EX-05-12 | The trainer has approved leave. | Reject the conflicting slot. |
| EX-05-13 | The trainer already has a confirmed appointment. | Return a booking conflict. |
| EX-05-14 | The member already has a conflicting appointment. | Return a member scheduling conflict. |
| EX-05-15 | Concurrent requests compete for the same slot. | Allow only one successful confirmation. |
| EX-05-16 | Concurrent requests compete for the final PT session. | Allow only one successful reservation. |
| EX-05-17 | Cancellation is requested after the session starts. | Reject ordinary cancellation. |
| EX-05-18 | An appointment has already been cancelled. | Preserve the cancellation and session balance. |
| EX-05-19 | An appointment has already been completed. | Prevent duplicate completion effects. |
| EX-05-20 | An unauthorized trainer attempts completion. | Deny the operation. |
| EX-05-21 | A member attempts to review an unrelated or incomplete booking. | Reject the review. |
| EX-05-22 | A review already exists for the booking. | Prevent duplicate reviews. |
| EX-05-23 | Historical assignment or commission information is inconsistent. | Roll back completion and flag the discrepancy for investigation. |
| EX-05-24 | The user lacks the required permission. | Deny the operation. |
| EX-05-25 | A database error occurs during processing. | Roll back all uncommitted changes. |
| EX-05-26 | A repeated request contains conflicting information. | Reject the conflicting request. |
| EX-05-27 | The membership does not cover the selected branch. | Reject the booking. |

Rejected or failed operations must preserve existing
valid appointments, PT session balances and commission records.

### 7.8. Business Rules

#### 7.8.1. Scheduling Rules

- BR-05-01: Every booking must reference an existing member.
- BR-05-02: Every booking must reference an existing trainer.
- BR-05-03: Every booking must reference a valid service branch.
- BR-05-04: Every booking must reference one qualifying membership.
- BR-05-05: Each training session must last exactly 60 minutes.
- BR-05-06: Each session must start on the hour.
- BR-05-07: A new booking must target a future session.
- BR-05-08: A session must fall entirely within an approved trainer shift.
- BR-05-09: The trainer must have a valid assignment at the training branch.
- BR-05-10: Approved leave must not overlap the requested session.
- BR-05-11: A trainer may have at most one confirmed booking per time slot across all branches.
- BR-05-12: A member may have at most one confirmed booking per time slot across all branches.

#### 7.8.2. Membership and Session Rules

- BR-05-13: Booking requires a fully paid membership.
- BR-05-14: The membership must cover the requested personal training service and branch.
- BR-05-15: The membership must remain valid throughout the requested session.
- BR-05-16: An approved suspension must not overlap the requested session.
- BR-05-17: At least one available PT session is required.
- BR-05-18: Every confirmed booking reserves exactly one PT session.
- BR-05-19: Available PT sessions must never become negative.
- BR-05-20: Reservations must belong to the selected membership.
- BR-05-21: Searching available slots must not reserve PT sessions.

#### 7.8.3. Cancellation Rules

- BR-05-22: Only authorized actors may cancel appointments.
- BR-05-23: Ordinary cancellation is allowed only before the scheduled start time.
- BR-05-24: Only Confirmed appointments may transition to Cancelled.
- BR-05-25: Cancellation must release exactly one reserved session.
- BR-05-26: Cancelled bookings must remain in historical records.
- BR-05-27: Cancelled appointments must not generate commissions.
- BR-05-28: A released future slot may be booked again.

#### 7.8.4. Completion and Commission Rules

- BR-05-29: Only the assigned trainer may confirm a delivered session.
- BR-05-30: Only Confirmed appointments may transition to Completed.
- BR-05-31: Completion must convert one reserved session into one completed session.
- BR-05-32: Completion must not deduct the same entitlement twice.
- BR-05-33: Every successfully completed booking must generate one applicable commission record.
- BR-05-34: Each booking may generate at most one commission.
- BR-05-35: Commission calculations must use the assignment effective at the session start time.
- BR-05-36: Commission calculations must use the rate effective at the session start time.
- BR-05-37: The training branch must match the applicable historical assignment.
- BR-05-38: Attendance check-in alone must not complete a PT session.

#### 7.8.5. Review Rules

- BR-05-39: Only the member associated with the booking may submit its review.
- BR-05-40: Only Completed bookings may receive reviews.
- BR-05-41: Each booking may receive at most one review.
- BR-05-42: Reviews must reference the original booking.
- BR-05-43: Review and rating visibility must follow authorized data scopes.

#### 7.8.6. Concurrency and Consistency Rules

- BR-05-44: Booking creation and session reservation must be atomic.
- BR-05-45: Cancellation and reservation release must be atomic.
- BR-05-46: Completion, session consumption and commission recording must be atomic.
- BR-05-47: Concurrent requests must not create duplicate confirmed appointments.
- BR-05-48: Concurrent requests must not consume more sessions than available.
- BR-05-49: Repeated requests must preserve their original committed effects.
- BR-05-50: Failed transactions must preserve previously committed business records.
- BR-05-51: Successful operations must be confirmed only after commit.
- BR-05-52: Conflicting future bookings must be resolved before approving affected shift changes, leave or employee transfers.

### 7.9. Transaction Management and Concurrency Control

#### 7.9.1. Transaction A – Booking Confirmation

The booking confirmation transaction must:

1. Verify the request identity and authorization.
2. Revalidate the requested training slot.
3. Revalidate trainer assignment, approved shifts and leave.
4. Revalidate membership eligibility.
5. Protect trainer and member availability against
   competing transactions.
6. Atomically reserve one available PT session.
7. Insert one confirmed booking.
8. Preserve the request identity and booking result.
9. Commit all related changes together.

If a competing transaction confirms the same slot,
the unsuccessful transaction must roll back all
uncommitted changes, including its session reservation.

#### 7.9.2. Transaction B – Booking Cancellation

The cancellation transaction must:

1. Retrieve and protect the target booking.
2. Verify the actor's cancellation permission.
3. Verify that the booking remains Confirmed.
4. Verify that the scheduled start time has not been reached.
5. Change the status to Cancelled.
6. Release exactly one reservation from the original membership.
7. Record cancellation information.
8. Commit all related changes together.

A conditional status update must prevent multiple
cancellations from releasing the same reservation.

#### 7.9.3. Transaction C – Session Completion

The completion transaction must:

1. Retrieve and protect the target booking.
2. Verify the assigned trainer.
3. Verify that the session has been delivered.
4. Verify the current booking status.
5. Retrieve the effective historical employee assignment.
6. Retrieve the applicable commission policy.
7. Change the booking status to Completed.
8. Decrease reserved sessions by one.
9. Increase completed sessions by one.
10. Create the corresponding commission record.
11. Record completion information.
12. Commit all related changes together.

Any failure must roll back uncommitted completion,
session balance and commission changes.

#### 7.9.4. Proposed Concurrency Controls

| Business Operation | Proposed Control |
|---|---|
| Trainer scheduling | Unique filtered index on TrainerID and SessionStartTime for Confirmed bookings |
| Member scheduling | Unique filtered index on MemberID and SessionStartTime for Confirmed bookings |
| Session reservation | Atomic conditional update |
| Booking cancellation | Conditional status update |
| Session completion | Conditional status update |
| Commission generation | Unique BookingID in trainer commission records |
| Trainer review | Unique BookingID in review records |
| Repeated requests | Request identity and payload validation |
| Shift and leave changes | Coordinated scheduling transactions |
| Transaction consistency | Commit and rollback management |

The uniqueness constraints must apply across all branches.

Strict request arrival ordering is outside the scope
of the initial release.

#### 7.9.5. Booking Status Transitions

| Current Status | Requested Status | Allowed |
|---|---|---|
| Confirmed | Cancelled | Yes, before the session starts |
| Confirmed | Completed | Yes, after delivery verification |
| Cancelled | Confirmed | No |
| Cancelled | Completed | No |
| Completed | Cancelled | No |
| Completed | Confirmed | No |

A new appointment following cancellation must use
a new booking identifier.

Repeated requests for an already committed outcome
must not duplicate business effects.

### 7.10. Input and Output Data

#### Input Data

| Attribute | Description |
|---|---|
| RequestID | Unique request identity |
| BookingID | Existing appointment identifier when applicable |
| MemberID | Member requesting the training session |
| MembershipID | Membership providing the PT entitlement |
| TrainerID | Selected personal trainer |
| BranchID | Selected training branch |
| SessionStartTime | Requested session start date and time |
| SessionEndTime | Calculated session end date and time |
| OperatorID | Authenticated responsible employee when applicable |
| CancellationReason | Reason for cancellation when applicable |
| Rating | Submitted trainer rating |
| ReviewComment | Optional member feedback |

The backend must determine the authenticated actor,
authorization scope, applicable membership benefits
and trusted business timestamps.

#### Output Data

| Attribute | Description |
|---|---|
| BookingID | Unique appointment identifier |
| BookingStatus | Confirmed, Cancelled or Completed |
| TrainerID | Assigned personal trainer |
| BranchID | Training branch |
| SessionStartTime | Scheduled start time |
| SessionEndTime | Scheduled end time |
| TotalSessions | Original PT session allowance |
| ReservedSessions | Current reserved session count |
| CompletedSessions | Current completed session count |
| AvailableSessions | Remaining bookable sessions |
| CommissionResult | Authorized commission processing outcome |
| ReviewResult | Review submission outcome |
| OperationResult | Successful, rejected or failed operation |
| ReasonCode | Business or technical result code |

Financial information and private employee data must
only be returned to authorized users.

### 7.11. Expected Data Operations

| Proposed Entity | Operation | Purpose |
|---|---|---|
| MEMBER | SELECT | Identify the member |
| EMPLOYEE | SELECT | Verify the trainer and responsible employee |
| BRANCH | SELECT | Verify the training branch |
| PACKAGE | SELECT | Verify personal training benefits |
| PACKAGE_BRANCH | SELECT | Verify branch eligibility |
| MEMBERSHIP | SELECT | Retrieve membership validity and session balances |
| MEMBERSHIP | UPDATE | Reserve, release or consume PT sessions |
| MEMBERSHIP_SUSPENSION | SELECT | Verify suspension periods |
| EMPLOYEE_ASSIGNMENT | SELECT | Determine the effective trainer assignment |
| WORK_SHIFT | SELECT | Retrieve approved work shifts |
| LEAVE_REQUEST | SELECT | Identify approved leave |
| PT_BOOKING | SELECT | Retrieve appointments and detect conflicts |
| PT_BOOKING | INSERT | Create a confirmed appointment |
| PT_BOOKING | UPDATE | Record cancellation or completion |
| BOOKING_REQUEST | SELECT, INSERT | Preserve request identities and outcomes |
| COMMISSION_POLICY | SELECT | Retrieve the applicable commission rate |
| TRAINER_COMMISSION | INSERT | Record the completed session commission |
| TRAINER_REVIEW | SELECT | Check existing feedback |
| TRAINER_REVIEW | INSERT | Record member feedback |
| AUDIT_LOG | INSERT | Preserve relevant booking operations |

The final data structure will be validated during
conceptual, logical and physical database design.

### 7.12. Postconditions

#### Successful Booking

- Exactly one confirmed booking exists.
- Exactly one PT session has been reserved.
- The member's available session balance decreases by one.
- No conflicting trainer or member booking exists.

#### Successful Cancellation

- The original booking remains available as Cancelled.
- Exactly one reservation has been released.
- The available session balance increases by one.
- No commission is generated.

#### Successful Completion

- The booking is marked Completed.
- One reserved session becomes one completed session.
- The available session balance remains unchanged.
- Exactly one applicable commission is recorded.
- The member becomes eligible to submit a review.

#### Failed Operation

- Previously committed booking records remain consistent.
- No unauthorized reservation or deduction occurs.
- No duplicate commission or review is created.
- The requesting user receives an appropriate response.

### 7.13. Process Diagrams

#### 7.13.1. Booking Confirmation Workflow

```mermaid
flowchart TD
    A["Show available slots"] --> B["Member or receptionist submits"]
    B --> C{"Same request already committed?"}
    C -->|Yes| D["Return saved result"]
    C -->|No| E["Recheck shift, eligibility and availability"]
    E --> F{"All checks pass?"}
    F -->|No| X["Roll back and explain"]
    F -->|Yes| G["Reserve one session and insert booking"]
    G --> H{"Commit successful?"}
    H -->|Yes| I["Return BookingID"]
    H -->|Conflict or failure| X
```

Booking confirmation must follow the transaction and
concurrency rules defined in section 7.9.

#### 7.13.2. Booking Lifecycle Workflow

```mermaid
flowchart TD
    A["Confirmed"] --> B{"Requested action?"}
    B -->|Cancel| C{"Authorized and before start?"}
    C -->|Yes| D["Cancelled: release reservation"]
    C -->|No| X["Reject without changes"]
    B -->|Complete| E{"Assigned trainer and delivered?"}
    E -->|No| X
    E -->|Yes| F["Validate historical assignment and rate"]
    F -->|Invalid| G["Flag for review"]
    F -->|Valid| H["Completed: consume reservation and record commission"]
    H --> I["Allow one member review"]
```

All cancellation and completion operations must
preserve the original booking history.

Database failures must follow the rollback rules
defined in section 7.9.

### 7.14. Acceptance Scenarios

#### Scenario 1 – Available Training Slots

Trainer PT01 has an approved work shift at CN01.

| Attribute | Value |
|---|---|
| Training Date | 2027-01-10 |
| Shift Start | 17:00 |
| Shift End | 20:00 |
| Session Duration | 60 minutes |
| Existing Booking | 18:00 to 19:00 |

Expected available slots:

| Time Slot | Availability |
|---|---|
| 17:00 to 18:00 | Available |
| 18:00 to 19:00 | Unavailable |
| 19:00 to 20:00 | Available |

Searching for slots must not reserve a session.

#### Scenario 2 – Concurrent Trainer Booking

Two eligible members submit independent booking requests
simultaneously.

| Attribute | Request A | Request B |
|---|---|---|
| Member | HV001 | HV002 |
| Trainer | PT01 | PT01 |
| Branch | CN01 | CN01 |
| Date | 2027-01-10 | 2027-01-10 |
| Start Time | 18:00 | 18:00 |
| Available Sessions Before Booking | 5 | 5 |

Expected results:

- Exactly one booking is confirmed.
- Exactly one competing request receives a conflict.
- The successful member has four available sessions.
- The unsuccessful member retains five available sessions.
- The trainer has exactly one confirmed appointment
  for the requested slot.

The test must not assume which member succeeds.

#### Scenario 3 – Concurrent Member Booking

Member HV001 attempts to book two different trainers
for the same time slot at different branches.

| Attribute | Request A | Request B |
|---|---|---|
| Member | HV001 | HV001 |
| Trainer | PT01 | PT02 |
| Branch | CN01 | CN02 |
| Date | 2027-01-10 | 2027-01-10 |
| Start Time | 18:00 | 18:00 |

Both appointments are otherwise eligible.

Expected results:

- Exactly one booking is confirmed.
- Exactly one PT session is reserved.
- The member has no conflicting confirmed appointment.

#### Scenario 4 – Final Available PT Session

A membership has only one available PT session.

Two independent requests attempt to book different
eligible time slots simultaneously.

Expected results:

- Exactly one reservation succeeds.
- Exactly one appointment is confirmed.
- AvailableSessions becomes zero.
- No negative session balance occurs.
- The unsuccessful request creates no appointment.

#### Scenario 5 – Booking Cancellation and Rebooking

A membership initially provides five PT sessions.

| Event | Total | Reserved | Completed | Available |
|---|---:|---:|---:|---:|
| Initial balance | 5 | 0 | 0 | 5 |
| Booking confirmed | 5 | 1 | 0 | 4 |
| Booking cancelled | 5 | 0 | 0 | 5 |
| Cancellation repeated | 5 | 0 | 0 | 5 |
| New booking confirmed | 5 | 1 | 0 | 4 |

Expected results:

- The original cancelled booking remains available.
- Repeated cancellation releases no additional session.
- The new appointment receives a different BookingID.

#### Scenario 6 – Training Completion

A member completes a confirmed personal training session.

| Event | Total | Reserved | Completed | Available |
|---|---:|---:|---:|---:|
| Before booking | 5 | 0 | 0 | 5 |
| Booking confirmed | 5 | 1 | 0 | 4 |
| Training completed | 5 | 0 | 1 | 4 |
| Completion repeated | 5 | 0 | 1 | 4 |

Expected results:

- Exactly one completed session is recorded.
- Exactly one commission is generated.
- The available balance remains four.
- Repeated confirmation does not change the results.

#### Scenario 7 – Trainer Transfer and Commission Accuracy

Trainer PT01 transfers from CN01 to CN02 at
2027-01-16 00:00.

| Branch | Commission per Completed Session (VND) |
|---|---:|
| CN01 | 100,000 |
| CN02 | 150,000 |

The following appointments are recorded.

| Booking | Session Start | Branch | Status | Commission (VND) |
|---|---|---|---|---:|
| BK01 | 2027-01-10 08:00 | CN01 | Completed | 100,000 |
| BK02 | 2027-01-15 18:00 | CN01 | Completed | 100,000 |
| BK03 | 2027-01-16 08:00 | CN02 | Completed | 150,000 |
| BK04 | 2027-01-20 09:00 | CN02 | Cancelled | 0 |

Expected results:

- CN01 commission equals 200,000 VND.
- CN02 commission equals 150,000 VND.
- Total commission equals 350,000 VND.
- Confirming BK02 after the transfer preserves its
  historical CN01 assignment.
- Cancelled appointments generate no commission.

#### Scenario 8 – Duplicate Booking Request

The same authorized booking request is submitted twice
with the same RequestID and payload.

Expected results:

- Exactly one booking exists.
- Exactly one PT session is reserved.
- Both responses identify the same committed booking.

#### Scenario 9 – Database Failure During Booking

A controlled database failure occurs after reserving
a PT session but before committing the booking.

Expected results:

- The reservation is rolled back.
- No confirmed appointment remains.
- The available session balance is restored.
- A valid retry can be processed safely.

#### Scenario 10 – Trainer Review

Member HV002 completes a training session with PT01
and submits a valid rating.

Expected results:

- Exactly one review is recorded.
- A duplicate review is rejected.
- Another member cannot review the booking.
- A cancelled booking cannot receive a review.
- The review is available to authorized users only.

#### Scenario 11 – Schedule Change Conflict

Trainer PT01 has a confirmed appointment from
18:00 to 19:00.

The trainer requests leave covering the same period.

Expected results:

- The existing confirmed appointment is detected.
- Conflicting leave cannot be approved until the
  affected appointment is resolved.
- A pending or rejected request does not invalidate
  the existing approved work shift.

#### Scenario 12 – Concurrent Cancellation and Completion

A cancellation request and a completion request
target the same confirmed booking.

The system must revalidate the appointment status,
authorization and timing rules inside each transaction.

Expected results:

- At most one valid final state transition occurs.
- The reservation cannot be both released and consumed.
- A cancelled booking generates no commission.
- A completed booking generates exactly one commission.

### 7.15. Concurrency Validation Strategy

The booking implementation must be evaluated using
independent database sessions and concurrent API clients.

The proposed benchmark dataset contains 100,000
synthetic PT_BOOKING records.

The validation process must include:

- Concurrent requests for the same trainer and time slot.
- Concurrent requests for the same member and time slot.
- Concurrent requests targeting the final available PT session.
- Booking cancellation followed by rebooking.
- Duplicate request submission.
- Concurrent cancellation and completion.
- Controlled database failures.
- Historical trainer assignment verification.
- Repeated commission generation attempts.

The following acceptance criteria must be satisfied.

| Metric | Expected Result |
|---|---|
| Duplicate confirmed trainer bookings | 0 |
| Conflicting confirmed member bookings | 0 |
| Negative available PT session balances | 0 |
| Duplicate session reservations | 0 |
| Duplicate reservation releases | 0 |
| Duplicate commission records | 0 |
| Duplicate trainer reviews | 0 |
| Historical commission discrepancies | 0 |

Each experiment must verify the final committed database
state and the application response.

The implementation should compare baseline and optimized
booking operations under equivalent conditions.

Measured results should include:

- Average response time.
- P95 and P99 response times.
- Transaction throughput.
- Lock waiting time.
- Deadlock occurrences.
- Logical reads.
- Expected booking conflicts.
- Unexpected system failures.

Expected business conflicts must be reported separately
from technical failures.

### 7.16. Related Requirements

#### Functional Requirements

- FR-M03-03
- FR-M03-05
- FR-M03-06
- FR-M04-04
- FR-M04-05
- FR-M04-06
- FR-M04-07
- FR-M04-08
- FR-M04-09
- FR-M08-02
- FR-M08-03
- FR-M08-04
- FR-M08-06
- FR-M08-08

#### Non-functional Requirements

- NFR-CON-01
- NFR-DATA-01
- NFR-DATA-04
- NFR-SEC-01
- NFR-SEC-02
- NFR-REL-01
- NFR-REL-02
- NFR-USE-02

#### Related Operational Problems

- OP-02 – Concurrent Trainer Booking Conflicts
- OP-05 – Inaccurate Employee Assignment History and Commission Calculations