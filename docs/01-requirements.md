# FinLedger
## Business Requirements Document (BRD)

**Version:** 1.0  
**Status:** Draft — Ready for Review  
**Product:** FinLedger  
**Product Type:** Multi-tenant Financial Management and Payment Reconciliation SaaS  
**Initial Market:** Kenya  
**Base Currency:** Kenyan Shilling (KES)

---

# 1. Executive Summary

FinLedger is a web-based financial management and payment reconciliation platform designed for small and medium-sized enterprises (SMEs).

The platform will help businesses manage customer accounts, invoices, incoming payments, payment reconciliation and accounting records through a centralised application.

Its primary objective is to ensure that financial transactions are accurately recorded, traceable and reflected consistently across customer accounts and the general ledger.

FinLedger will support simulated M-Pesa payment notifications, manual payment recording, manual payment allocation, automated accounting postings and controlled financial adjustments.

The platform will use a multi-tenant SaaS architecture, allowing multiple independent businesses to operate within the same application while maintaining strict separation of their financial information.

Release 1 will be a simulated financial environment. It will not hold, transfer or process real customer funds.

# 2. Business Background and Problem Statement

SMEs frequently receive customer payments through different channels, including M-Pesa, bank transfers and cash.

Managing these payments can create operational challenges:

- Payments may not be correctly associated with customer invoices.
- Customers may make partial payments against outstanding invoices.
- Payment notifications may be received more than once.
- Some payments may arrive without sufficient invoice references.
- Incorrect allocations can result in inaccurate customer balances.
- Financial corrections may overwrite historical information.
- Businesses may struggle to trace transactions across different records.

FinLedger aims to address these challenges by providing a centralised system for recording financial events, reconciling payments and maintaining reliable accounting records.

# 3. Business Objectives

The objectives of FinLedger Release 1 are:

1. Centralise customer, invoice and payment records.
2. Improve visibility into outstanding customer balances.
3. Support accurate payment reconciliation.
4. Prevent duplicate financial transaction processing.
5. Maintain accurate double-entry accounting records.
6. Provide controlled financial corrections and approvals.
7. Maintain an auditable history of financial activities.
8. Provide secure financial data isolation between businesses.
9. Demonstrate reliable financial-system engineering through a working SaaS application.

# 4. Target Market and Reference Business

## 4.1 Target Market

Small and medium-sized businesses operating in Kenya.

## 4.2 Reference Business

A wholesale and distribution business supplying goods to other businesses, such as hardware shops and retailers.

The reference business:

- Maintains multiple customer accounts.
- Issues invoices for goods supplied.
- Allows customers to pay partially or in full.
- Receives M-Pesa, bank and cash payments.
- Tracks outstanding customer balances.
- Needs to reconcile incoming payments.
- Requires reliable financial reporting.

The reference business provides a realistic scenario for developing and testing FinLedger without restricting the product to the distribution industry.

# 5. Product Scope

## 5.1 Functional Scope — Release 1

FinLedger will include the following modules:

### Customer Management
- Create and maintain customer profiles.
- Assign unique customer codes.
- View customer invoice histories.
- View payment and allocation histories.
- View outstanding customer balances.
- Deactivate customers without deleting financial history.

### Invoice Management
- Create draft invoices.
- Issue invoices.
- Define invoice dates and due dates.
- Add invoice line descriptions, quantities and prices.
- Track full and partial payments.
- Track outstanding balances.
- Support credit notes.
- Support invoice reversals and reissuance.

Inventory management is not included. Invoice line items will be entered manually.

### Payment Management
- Record manual payments.
- Receive simulated M-Pesa payment notifications.
- Store external transaction references.
- Preserve payment notification details.
- Track received, pending reconciliation and allocated payments.
- Support partial and full payment allocation.
- Support payment reversals.

### Payment Reconciliation
- Identify received payments.
- Associate payments with customers.
- Manually allocate payments across multiple invoices.
- Identify unmatched and unallocated payments.
- Prevent duplicate payment processing.
- Preserve allocation and correction histories.

### Accounting Engine
- Maintain a chart of accounts.
- Generate automatic journal entries for supported business events.
- Support manual adjustment journals.
- Enforce balanced journal entries.
- Support accounting reversals.
- Maintain account balances and transaction histories.
- Link journals to originating business events.

### Financial Controls
- Role-based access control.
- Maker-checker approval for manual adjustment journals.
- Controlled financial corrections.
- Audit logging.
- Protection of posted accounting records.

### Reporting
- Customer balances.
- Outstanding invoices.
- Overdue invoices.
- Payment register.
- Unallocated payments.
- Reconciliation reports.
- General ledger activity.
- Journal and reversal reports.
- Audit reports.

## 5.2 Out of Scope

The following are excluded from Release 1:

- Inventory and warehouse management.
- Payroll.
- Tax filing and statutory reporting.
- Lending and loan management.
- Real M-Pesa payment processing.
- Live Safaricom Daraja integration.
- Automated bank integrations.
- Multi-currency accounting.
- Multi-company consolidation.
- Foreign exchange calculations.

# 6. User Roles

## 6.1 Business Owner
- View financial dashboards.
- Review financial reports.
- Monitor business activity.
- Oversee financial operations.

## 6.2 Accountant / Finance Officer
- Manage invoices.
- Record and reconcile payments.
- Allocate payments.
- Review financial records.
- Create manual adjustment journals.
- Participate in approval workflows.

## 6.3 Cashier / Sales Officer
- Create invoices.
- Record customer payments.
- View permitted customer information.
- Perform authorised routine operations.

## 6.4 Business Administrator
- Manage business settings.
- Invite and manage users.
- Assign business roles.
- Manage permissions.

## 6.5 Platform Administrator
- Manage the SaaS platform.
- Monitor tenant lifecycle and platform operations.
- Perform authorised platform-level support operations.

Platform administration does not automatically grant unrestricted access to business financial records.

# 7. Business Registration and Multi-Tenancy

## 7.1 Registration Model

FinLedger will support self-service registration.

The onboarding process:

1. A person creates a FinLedger user account.
2. They register a business.
3. The system creates a business tenant.
4. The registering user becomes the first business administrator.
5. The administrator can invite other users.

## 7.2 Multi-Tenancy Model

Release 1 will use a shared database and shared schema with tenant-scoped records.

Each business will have independent:

- Customer records.
- Invoice records.
- Payment records.
- Accounting records.
- Chart of accounts.
- User memberships.
- Business configuration.
- Reports.

Business-owned records must be associated with a business identifier.

All protected backend operations must validate the active business context and the user's membership and permissions.

## 7.3 User Membership

A user can belong to multiple businesses.

Each membership has an independently assigned role and status.

For example, the same user may be an administrator in one business and a finance officer in another.

Memberships can be activated, suspended or revoked without deleting historical financial activity.

# 8. Business Rules

## 8.1 General Rules

- Every financial transaction must have a unique internal identifier.
- Financial records must preserve their historical identity.
- Posted financial records cannot be silently edited or deleted.
- Financial corrections must be traceable.
- Every posted journal must have equal total debits and credits.
- Financial operations must be permission-controlled.

## 8.2 Invoice Rules

- Every invoice must have a unique invoice number within its business.
- Every invoice must belong to an existing customer.
- Draft invoices do not affect the general ledger.
- Issued invoices generate accounting entries.
- An invoice can receive multiple partial payments.
- An invoice is settled when its outstanding balance reaches zero.
- Overdue status is determined by the due date and outstanding balance.
- Issued invoice corrections must preserve the original history.
- Credit notes must reference their original invoices.
- Invoice reversals must generate corresponding accounting entries.

## 8.3 Payment Rules

- Payments may be recorded manually or through simulated M-Pesa callbacks.
- One payment can be allocated across multiple invoices belonging to the same customer.
- Payment allocation is manual in Release 1.
- Total allocations cannot exceed the payment amount.
- An allocation cannot exceed an invoice's eligible outstanding balance.
- Unallocated amounts must remain identifiable.
- Payment allocation corrections must follow authorised procedures.
- Duplicate external payment references must not create duplicate financial payments.

## 8.4 Accounting Rules

- Routine business events generate automatic accounting entries.
- Manual adjustment journals require maker-checker approval.
- A journal creator cannot approve their own journal.
- Rejected journals require a reason.
- Approved journals can be posted.
- Posted journals cannot be directly edited or deleted.
- Reversals must generate corresponding accounting entries.
- Accounting records must reference their originating business events.

## 8.5 Currency Rules

- Release 1 supports KES only.
- Monetary values use two decimal places.
- Fixed-precision monetary representations must be used.
- Foreign exchange calculations are excluded.

# 9. Payment Processing and Reconciliation

## 9.1 M-Pesa Simulation

FinLedger will expose a webhook endpoint that accepts simulated M-Pesa-style payment callback notifications.

The system must:

1. Receive the callback.
2. Validate its structure and required information.
3. Check the external transaction reference.
4. Prevent duplicate processing.
5. Record valid payments.
6. Preserve the original callback information.
7. Make successfully recorded payments available for reconciliation.

A valid payment notification does not automatically settle an invoice.

## 9.2 Payment Lifecycle

Proposed payment states:

- Received.
- Pending reconciliation.
- Partially allocated.
- Fully allocated.
- Reversed.

These states must be refined into explicit transition rules during domain modelling. Payment receipt, reconciliation and allocation are distinct business events.

## 9.3 Payment Allocation

Payments can be distributed manually across one or more invoices.

The system must validate allocation amounts and maintain accurate remaining balances.

Automatic FIFO allocation is excluded from Release 1.

# 10. Accounting Model

FinLedger will use a hybrid accounting model.

Routine transactions generate automatic accounting entries, while authorised accountants can create manual adjustment journals.

## 10.1 Illustrative Invoice Posting

A KSh 50,000 invoice:

| Account | Debit | Credit |
|---|---:|---:|
| Accounts Receivable | 50,000 | |
| Sales Revenue | | 50,000 |

## 10.2 Illustrative Payment Receipt

A KSh 30,000 M-Pesa payment:

| Account | Debit | Credit |
|---|---:|---:|
| M-Pesa Clearing | 30,000 | |
| Unallocated Customer Payments | | 30,000 |

## 10.3 Illustrative Payment Allocation

| Account | Debit | Credit |
|---|---:|---:|
| Unallocated Customer Payments | 30,000 | |
| Accounts Receivable | | 30,000 |

The above entries are illustrative. Final account classifications and treatments will be established in the accounting design.

# 11. Financial Approval Controls

Manual adjustment journals follow a maker-checker workflow:

1. Accountant creates a draft journal.
2. Accountant submits it for approval.
3. An independent authorised user reviews it.
4. The approver approves or rejects it.
5. Approved journals become eligible for posting.
6. Rejected journals require a reason and can be revised and resubmitted.

The creator cannot approve their own journal.

Sensitive financial corrections and reversals must also be permission-controlled and audited.

# 12. Non-Functional Requirements

## 12.1 Security
- Authentication for protected operations.
- Role-based access control.
- Strict tenant isolation.
- Secure password hashing.
- Protected application secrets.
- Input validation.
- Controlled financial operations.
- Auditable sensitive actions.

## 12.2 Financial Integrity
- Atomic financial transactions.
- Balanced journal enforcement.
- Idempotent payment processing.
- Immutable posted journal history.
- Traceability between financial events and accounting records.

## 12.3 Reliability
- Retry-safe payment processing.
- Protection against duplicate callbacks.
- No partially committed financial postings.
- Health-check endpoints.
- Documented backup and recovery procedures.

## 12.4 Performance
Common API operations should normally complete within two seconds under the agreed MVP test load.

Exact concurrency, response-time and throughput targets will be defined in the performance test plan.

## 12.5 Maintainability
- Separation of controllers, business services and persistence responsibilities.
- Automated tests for critical business logic.
- Documented APIs.
- Version-controlled code.
- Reproducible development and deployment configuration.

# 13. Reporting Requirements

FinLedger will provide:

- Customer balance reports.
- Outstanding invoice reports.
- Overdue invoice reports.
- Payment registers.
- Unallocated payment reports.
- Reconciliation reports.
- General ledger reports.
- Journal and reversal reports.
- Audit reports.

Reports must derive their figures from authoritative financial records and respect tenant and user permissions.

# 14. Assumptions and Constraints

## Assumptions
- Target businesses operate in Kenya.
- KES is the sole supported currency.
- Businesses have their own inventory or sales processes.
- Businesses have authorised financial personnel.
- Payment notifications are simulated.
- Each business maintains independent accounting records.
- Users may belong to multiple businesses.

## Constraints
- No real customer funds.
- No live payment gateway.
- No automated bank imports.
- No tax filing.
- No inventory management.
- No foreign exchange processing.
- Shared database tenancy requires strict isolation.

# 15. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Incorrect accounting calculations | Accounting rules and automated tests |
| Duplicate payment callbacks | Idempotency and unique references |
| Cross-tenant data leakage | Tenant-aware authorisation and security tests |
| Incorrect payment allocations | Allocation validation and audit history |
| Unauthorised financial changes | Maker-checker approval and role permissions |
| Scope expansion | Enforce Release 1 boundaries |
| Inconsistent financial records | Atomic database transactions and journal validation |

# 16. Release 1 Success Criteria

FinLedger Release 1 is successful when:

1. Multiple businesses can use the application securely.
2. A user can belong to multiple businesses with different roles.
3. Businesses can create customers and invoices.
4. Businesses can record partial and full payments.
5. One payment can be allocated manually across multiple invoices.
6. Simulated M-Pesa callbacks can be processed without duplicate financial records.
7. Unallocated payments can be identified and reconciled.
8. Financial events generate balanced accounting entries.
9. Manual adjustment journals require independent approval.
10. Invoice corrections preserve historical financial information.
11. Financial reports accurately reflect the underlying records.
12. Critical financial workflows are covered by automated tests.

# 17. Future Considerations

The following capabilities may be considered for subsequent releases:

- Live Safaricom Daraja integration.
- Automated bank statement imports.
- Multi-currency accounting.
- Advanced reconciliation rules.
- Inventory integration.
- Subscription and billing management.
- Tax and statutory reporting.
- Advanced financial analytics.
- Business verification and subscription management.

These are not commitments for Release 1.

# 18. BRD Approval

This document establishes the business requirements and boundaries for FinLedger Release 1.

Approval of this document provides the baseline for subsequent domain modelling, system architecture, database design and API specification.

**Document status:** Draft — Ready for Review.

**Next deliverable:** FinLedger Domain Model and Use Case Specification.