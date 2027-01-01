# FinLedger — Use Case Specification

**Document:** `docs/02-use-cases.md`  
**Version:** 1.0  
**Status:** Draft — Ready for Review

## 1. Purpose

This document describes how users and external systems interact with FinLedger to perform business operations.

It complements the Business Requirements Document by translating business requirements into actor-driven workflows, including preconditions, main flows, alternative flows, and postconditions.

## 2. Actors

| Actor | Description |
|---|---|
| Visitor | An unauthenticated person registering for FinLedger. |
| Business Owner | The person who registers and owns a business account. |
| Business Administrator | Manages business settings, users and permissions. |
| Accountant | Handles invoicing, payments, reconciliation, accounting and reports. |
| Cashier / Sales Officer | Performs permitted operational tasks, including draft invoice creation and payment recording. |
| Platform Administrator | Manages the FinLedger SaaS platform, subscriptions and platform-level operations. |
| M-Pesa Simulator | External system simulating Daraja-style payment callbacks in R1. |
| Customer | A business's customer who receives invoices and makes payments. |

A user may hold different roles in different businesses. Permissions are evaluated against the active business membership.

## 3. Use Case Catalogue

| ID | Use case | Primary actor |
|---|---|---|
| UC-001 | Register user account | Visitor |
| UC-002 | Register business | Business Owner |
| UC-003 | Invite business member | Business Administrator |
| UC-004 | Switch active business | Business Member |
| UC-005 | Manage customers | Accountant |
| UC-006 | Create and issue invoice | Accountant |
| UC-007 | Record manual payment | Cashier |
| UC-008 | Receive M-Pesa callback | M-Pesa Simulator |
| UC-009 | Verify and reconcile payment | Accountant |
| UC-010 | Allocate payment across invoices | Accountant |
| UC-011 | Create credit note | Accountant |
| UC-012 | Reverse invoice | Accountant |
| UC-013 | Create manual journal | Accountant |
| UC-014 | Approve or reject journal | Authorised Approver |
| UC-015 | View financial reports | Business Owner |
| UC-016 | Manage business permissions | Business Administrator |
| UC-017 | Manage payment accounts | Business Administrator |
| UC-018 | Record and approve expense | Accountant |
| UC-019 | Close accounting period | Accountant / Authorised Approver |
| UC-020 | Request and process refund | Accountant / Authorised Approver |
| UC-021 | Manage opening balances | Accountant / Authorised Approver |
| UC-022 | Export business data | Authorised Business Member |
| UC-023 | Manage subscription | Business Administrator |
| UC-024 | Authorise platform support access | Business Administrator |

## 4. Detailed Use Cases

### UC-001 — Register User Account

**Primary actor:** Visitor

**Preconditions:**
- The visitor does not already have an account using the submitted email address.

**Main flow:**
1. Visitor opens the registration page.
2. Enters name, email address and password.
3. System validates the submitted information.
4. System creates the user account.
5. System sends an email verification message.
6. User verifies their email address.
7. System activates the account.

**Alternative flows:**
- Invalid information: system displays validation errors.
- Existing email: system asks the visitor to sign in or recover the account.
- Verification link expired: user requests a new link.

**Postconditions:**
- A user account exists and is associated with the verified email address.

### UC-002 — Register Business

**Primary actor:** Business Owner

**Preconditions:**
- User is authenticated.
- User has completed any required account verification.

**Main flow:**
1. User selects the option to register a business.
2. Enters business details.
3. System validates the details.
4. System creates the business tenant.
5. System creates the user's business membership as the first Business Administrator.
6. System initialises the business configuration, including its chart-of-accounts template and financial settings.
7. System starts the applicable free trial.
8. User is taken to the new business dashboard.

**Alternative flows:**
- Invalid or incomplete details: system requests correction.
- Duplicate or conflicting registration: system applies the relevant business-registration validation rules.

**Postconditions:**
- A new business tenant exists.
- The registering user is its first administrator.
- The business has its own financial and operational records.

### UC-003 — Invite Business Member

**Primary actor:** Business Administrator

**Preconditions:**
- User is authenticated and has permission to manage business membership.

**Main flow:**
1. Administrator opens business user management.
2. Enters the invitee's email address.
3. Selects the intended business role and permissions.
4. System creates an invitation.
5. System sends an invitation email.
6. Invitee accepts the invitation.
7. System associates the user's account with the business membership.

**Alternative flows:**
- Existing member: system reports that the user already belongs to the business.
- Expired invitation: administrator sends a new invitation.
- Invitee has no FinLedger account: invitee completes registration before accepting.

**Postconditions:**
- The invited user has a business membership with the assigned permissions.

### UC-004 — Switch Active Business

**Primary actor:** Business Member

**Preconditions:**
- User belongs to at least two businesses.

**Main flow:**
1. User opens the business switcher.
2. Selects another business.
3. System validates the user's membership and status.
4. System changes the active business context.
5. System loads the selected business's dashboard and data.

**Alternative flows:**
- Membership inactive or revoked: access is denied.
- Business unavailable: system displays an appropriate message.

**Postconditions:**
- The user's active business context is updated.
- Subsequent operations are scoped to the selected business.

### UC-005 — Manage Customers

**Primary actor:** Accountant

**Preconditions:**
- User has permission to manage customers in the active business.

**Main flow:**
1. User opens customer management.
2. Creates a customer or selects an existing customer.
3. Enters or updates customer details.
4. System validates the information.
5. System saves the customer record.

**Alternative flows:**
- Duplicate customer information: system warns the user and provides a way to review the existing record.
- Customer has financial history: system restricts destructive changes that would compromise historical records.

**Postconditions:**
- Customer information is stored within the active business.

### UC-006 — Create and Issue Invoice

**Primary actor:** Accountant

**Secondary actor:** Cashier / Sales Officer

**Preconditions:**
- User is authenticated.
- User belongs to the active business.
- User has the required invoice permissions.
- Customer exists and is active.
- Business has an available accounting period.

**Main flow:**
1. User opens invoice management.
2. Selects a customer.
3. Enters invoice details and line items.
4. System calculates line totals, taxes and grand total.
5. User reviews the invoice.
6. User saves the invoice as a draft or issues it.
7. System validates permissions, customer status, tax configuration and accounting-period rules.
8. System allocates the next available business-scoped invoice number.
9. System records the issued invoice and its historical tax details.
10. System creates and posts the corresponding accounting journal.
11. Invoice and journal posting commit atomically.
12. System confirms successful issuance.

**Alternative flows:**
- Cashier saves draft: invoice remains a draft and does not consume a permanent invoice number.
- Invalid details: system displays validation errors.
- Inactive customer: issuance is prevented.
- Insufficient permissions: operation is denied.
- Accounting posting failure: invoice issuance is rolled back.
- Concurrent issuance: invoice numbering remains unique and sequential according to the configured allocation policy.

**Postconditions:**
- An issued invoice exists with a permanent business-scoped number.
- The corresponding accounting journal is posted.
- The invoice appears in the customer's account history.
- Issued invoice details cannot be directly edited or deleted.

### UC-007 — Record Manual Payment

**Primary actor:** Cashier

**Preconditions:**
- User has permission to record payments.
- Receiving payment account exists and is active.

**Main flow:**
1. Cashier opens payment recording.
2. Selects the customer, where known.
3. Selects payment method and receiving account.
4. Enters amount, date, reference and notes.
5. System validates the information.
6. System records the payment as received and unallocated.
7. System records the audit event.
8. System confirms successful recording.

**Alternative flows:**
- Customer unknown: payment may be recorded for investigation where permitted.
- Invalid amount or account: system rejects the entry.
- Correction required: original record cannot be edited or deleted; an authorised reversal workflow is required.

**Postconditions:**
- Payment is recorded as received.
- It is not automatically treated as verified or allocated.
- An audit trail exists.

### UC-008 — Receive M-Pesa Callback

**Primary actor:** M-Pesa Simulator

**Preconditions:**
- Business has an active M-Pesa integration configuration.
- Callback endpoint is available.

**Main flow:**
1. Simulator sends a payment callback.
2. System validates required fields and callback structure.
3. System identifies the business integration.
4. System checks the external transaction reference for duplicates.
5. System records the original callback payload.
6. System creates a received payment.
7. System acknowledges successful processing.

**Alternative flows:**
- Malformed callback: reject or quarantine.
- Duplicate callback: acknowledge appropriately without creating another payment.
- Same reference with conflicting details: flag for investigation.
- Unmatched customer: record payment in the unmatched-payment queue.

**Postconditions:**
- A valid callback is recorded once.
- No invoice allocation occurs automatically.
- The callback and processing outcome are auditable.

### UC-009 — Verify and Reconcile Payment

**Primary actor:** Accountant

**Preconditions:**
- Payment exists and has not been reversed.
- User has payment-verification permissions.

**Main flow:**
1. Accountant opens the payment queue.
2. Selects a received payment.
3. Reviews source details and supporting evidence.
4. Verifies the payment against the relevant external evidence.
5. Records verification details.
6. System updates the payment's verification state.
7. Accountant proceeds to allocation or leaves the payment unallocated.

**Alternative flows:**
- Evidence insufficient: payment remains unverified.
- Suspicious details: payment is flagged for investigation.
- Invalid payment: authorised reversal process is initiated.

**Postconditions:**
- Verification outcome and actor are recorded.
- Only verified payments become eligible for allocation.

### UC-010 — Allocate Payment Across Invoices

**Primary actor:** Accountant

**Preconditions:**
- Payment is verified.
- Payment is associated with a customer.
- Selected invoices belong to that customer.
- User has allocation permissions.

**Main flow:**
1. Accountant opens the payment.
2. System displays eligible outstanding invoices for the customer.
3. Accountant selects one or more invoices.
4. Accountant enters allocation amounts.
5. System validates the allocations.
6. System ensures total allocations do not exceed the available payment value.
7. System posts the corresponding accounting entries.
8. System updates invoice balances and payment allocation status.

**Alternative flows:**
- Partial allocation: remaining amount stays as unallocated customer payment.
- Overpayment: excess remains available as customer credit.
- Invoice already settled: system prevents additional allocation beyond the outstanding balance.
- Accounting period closed: posting follows the closed-period rules.

**Postconditions:**
- Allocation records are stored.
- Invoice balances are updated.
- Unallocated payment value remains separately identifiable.

### UC-011 — Create Credit Note

**Primary actor:** Accountant

**Preconditions:**
- Original invoice exists and is issued.
- User has credit-note permissions.

**Main flow:**
1. Accountant opens the original invoice.
2. Selects the credit-note operation.
3. Enters reason and credit amount or eligible line adjustments.
4. System validates the remaining creditable amount.
5. System calculates the tax impact.
6. Accountant reviews and issues the credit note.
7. System posts the appropriate accounting journal.
8. System updates the customer's outstanding balance or credit position.

**Alternative flows:**
- Credit exceeds eligible amount: system rejects issuance.
- Partially paid invoice: credit note may still be issued.
- Credit creates a customer credit balance: amount remains identifiable and may later be allocated or refunded.

**Postconditions:**
- Credit note is issued and linked to the original invoice.
- Original invoice history remains intact.
- Accounting impact is posted and auditable.

### UC-012 — Reverse Invoice

**Primary actor:** Accountant

**Secondary actor:** Authorised Approver

**Preconditions:**
- Invoice is issued.
- User has reversal-request permissions.
- Any existing payment allocations have been resolved.

**Main flow:**
1. Accountant selects the invoice for reversal.
2. Enters a mandatory reason.
3. System creates a reversal request.
4. A separate authorised user reviews the request.
5. Approver approves or rejects it.
6. If approved, system posts the reversing journal.
7. Original invoice is marked as reversed.
8. System preserves the original invoice and its history.

**Alternative flows:**
- Requester attempts self-approval: system denies the action.
- Allocations remain: reversal is blocked until controlled unallocation is completed.
- Request rejected: reason is recorded and invoice remains issued.
- Closed accounting period: applicable period-correction rules apply.

**Postconditions:**
- Reversal is independently approved and auditable.
- Original invoice is preserved.
- A replacement invoice, if needed, is issued as a separate invoice.

### UC-013 — Create Manual Journal

**Primary actor:** Accountant

**Preconditions:**
- User has manual-journal creation permission.
- Accounting period is eligible for posting.

**Main flow:**
1. Accountant creates a journal.
2. Selects debit and credit accounts.
3. Enters amounts, date, description and supporting information.
4. System validates the journal.
5. System checks that total debits equal total credits.
6. Accountant submits the journal for approval.
7. System records the journal as pending approval.

**Alternative flows:**
- Unbalanced journal: submission is prevented.
- Closed period: posting is prevented or handled through authorised correction rules.
- Submitted journal changed: previous approval, if any, becomes invalid.

**Postconditions:**
- Journal is stored as pending approval.
- It has not yet affected posted ledger balances.

### UC-014 — Approve or Reject Journal

**Primary actor:** Authorised Approver

**Preconditions:**
- Journal is pending approval.
- Approver has the required permission.
- Approver is not the journal creator.

**Main flow:**
1. Approver opens the pending journal.
2. Reviews its entries and supporting details.
3. Approves the journal.
4. System revalidates the journal.
5. System posts the journal.
6. System records the approval and posting events.

**Alternative flows:**
- Approver rejects: mandatory rejection reason is recorded.
- Creator attempts approval: system denies the action.
- Journal changed after submission: approval is invalidated and resubmission is required.

**Postconditions:**
- Approved journal is posted.
- Rejected journal remains unposted.
- Approval and rejection history is retained.

### UC-015 — View Financial Reports

**Primary actor:** Business Owner

**Preconditions:**
- User has permission to view the requested reports.

**Main flow:**
1. User opens reports.
2. Selects a report and date range.
3. System retrieves relevant posted accounting records.
4. System calculates and displays the report.
5. User optionally exports the report.

**Supported R1 reports:**
- Profit and Loss
- Balance Sheet
- Trial Balance
- General Ledger
- Customer Statements
- Accounts Receivable Ageing
- Payment Register
- Unallocated Payments
- Credit Notes and Refunds
- Journal Register
- Audit Log

**Alternative flows:**
- No records: system displays an empty-state message.
- Closed or invalid date range: system validates the request.
- Export failure: system reports the failure without changing financial records.

**Postconditions:**
- User views or exports a tenant-scoped report.
- Financial reports are derived from posted accounting records.

### UC-016 — Manage Business Permissions

**Primary actor:** Business Administrator

**Preconditions:**
- User has permission to manage business memberships.

**Main flow:**
1. Administrator opens membership management.
2. Selects a member.
3. Assigns or changes business permissions.
4. System validates the requested changes.
5. System saves the membership permissions.
6. System records the change in the audit log.

**Alternative flows:**
- Administrator attempts to remove their own last administrative access: system prevents an unsafe configuration.
- User is removed: historical transactions remain intact.
- Permission change affects MFA requirements: system enforces the applicable MFA policy.

**Postconditions:**
- Membership permissions are updated.
- Historical records remain unchanged.

## 5. Cross-Cutting Business Rules

1. All business data operations must be scoped to the active tenant.
2. A user may belong to multiple businesses with different permissions.
3. Issued financial records are not directly edited or deleted.
4. Corrections use controlled, auditable workflows.
5. Financial postings must be balanced.
6. Financial transaction and journal posting must be atomic where they form one business operation.
7. Approval workflows must enforce separation of duties.
8. Payment receipt, verification, allocation and refund are distinct operations.
9. Unallocated payments and credit-note balances must remain distinguishable.
10. Every important financial and security operation must generate an audit event.
11. Closed accounting periods must not accept ordinary backdated postings.
12. Platform support access must be explicitly authorised, time-limited and audited.

## 6. Scope and Outstanding Refinement

This document establishes the primary R1 use cases. Detailed alternative flows, validation rules, permission matrices, state transitions and exception handling will be refined during domain modelling and technical design.

The eTIMS integration, live M-Pesa integration, automated bank integrations, supplier management and full accounts payable remain outside the initial release.

## 7. Document Status

**Status:** Draft — Ready for Review  
**Next document:** `docs/03-domain-model.md`

