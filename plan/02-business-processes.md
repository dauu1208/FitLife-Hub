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
| 14 | System | Apply membership benefits once when the invoice first becomes fully paid. |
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
4. The system creates a new membership period.
5. The system follows the purchase and settlement process.
6. The previous expired membership remains unchanged.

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