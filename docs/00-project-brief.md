# FinLedger

## Project Brief

**Project:** FinLedger  
**Product Category:** Financial Management and Payment Reconciliation SaaS  
**Target Market:** Small and Medium-Sized Enterprises (SMEs)  
**Initial Market:** Kenya  
**Base Currency:** Kenyan Shilling (KES)  
**Release:** Version 1 — MVP  
**Document Status:** Baseline

---

## 1. Overview

FinLedger is a multi-tenant financial management and payment reconciliation platform designed for small and medium-sized businesses.

It provides a centralised environment for managing customers, invoices, incoming payments, payment reconciliation and double-entry accounting records.

The platform aims to improve financial accuracy, transaction traceability and visibility into business finances.

FinLedger will initially target Kenyan SMEs, using a wholesale and distribution business as its primary reference customer.

## 2. Problem Statement

Businesses collecting payments through M-Pesa, bank transfers and cash often face challenges maintaining accurate financial records.

Payments may be duplicated, incorrectly allocated, left unreconciled or difficult to trace. Customer balances can become inconsistent with actual financial activity.

Traditional record-keeping processes may also make it difficult to establish who changed a financial record and why.

FinLedger aims to address these problems through structured financial workflows, payment reconciliation, automated accounting entries and controlled financial adjustments.

## 3. Product Vision

To provide SMEs with a reliable and auditable financial management platform that makes payment reconciliation and accounting operations more accurate, transparent and manageable.

## 4. Target Users

- Business owners.
- Accountants and finance officers.
- Cashiers and sales officers.
- Business administrators.
- FinLedger platform administrators.

A user may belong to multiple businesses, with independently assigned roles and permissions in each business.

## 5. Core Product Capabilities

### Customer Management
Maintain customer profiles, account histories, invoice histories and outstanding balances.

### Invoice Management
Create and issue invoices, track partial and full payments, and manage invoice corrections.

### Payment Management
Record manual payments and receive simulated M-Pesa payment notifications.

### Payment Reconciliation
Identify incoming payments, manually allocate payments across invoices and manage unmatched or unallocated payments.

### Double-Entry Accounting
Maintain a chart of accounts, generate accounting journals automatically and support controlled manual adjustments.

### Financial Controls
Enforce role-based permissions, maker-checker approval, financial reversals and audit trails.

### Reporting
Provide visibility into customer balances, outstanding invoices, payments, reconciliation exceptions and general ledger activity.

## 6. Initial Technical Direction

The proposed technology stack is:

| Layer | Technology |
|---|---|
| Backend | Laravel / PHP |
| Frontend | React |
| Database | MySQL |
| Containerisation | Docker |
| Backend testing | PHPUnit |
| Asynchronous processing | Laravel queues, with Redis where required |
| API communication | REST API |
| Version control | Git / GitHub |

The final architecture and supporting infrastructure will be defined during system design.

## 7. Architecture Direction

FinLedger will use a multi-tenant architecture with a shared database and shared schema.

Business-owned records will be tenant-scoped, with strict backend enforcement of tenant isolation.

The application will maintain separate concepts for:

- User identity.
- Business tenant.
- Business membership.
- Business-specific roles and permissions.

Financial operations will be implemented using explicit business rules, atomic database transactions and traceable accounting events.

## 8. Release 1 Boundaries

Release 1 will support:

- KES-only financial operations.
- Manual invoice creation.
- Manual payment recording.
- Simulated M-Pesa callbacks.
- Manual payment allocation.
- Double-entry accounting.
- Manual adjustment journals with maker-checker approval.
- Credit notes and invoice reversals.
- Multi-tenant business operations.
- Financial reporting.

The following are excluded:

- Real payment processing.
- Live Safaricom Daraja integration.
- Automated bank integrations.
- Inventory management.
- Payroll.
- Lending.
- Tax filing.
- Multi-currency accounting.

## 9. Engineering Objectives

FinLedger is intended to demonstrate practical software engineering capabilities in:

1. Financial domain modelling.
2. Double-entry accounting implementation.
3. Payment reconciliation.
4. Idempotent webhook processing.
5. Multi-tenant data isolation.
6. Role-based access control.
7. Approval workflows.
8. Transactional data integrity.
9. Automated testing.
10. Containerised application deployment.

## 10. Definition of Success

The first release should demonstrate that multiple businesses can securely manage customer accounts, invoices, incoming payments and accounting records within one application.

Financial operations must be accurate, auditable and protected against duplicate processing and unauthorised modification.

Critical financial workflows must be covered by automated tests.

## 11. Project Documentation

The project documentation will be maintained in the `docs/` directory.

| Document | Purpose |
|---|---|
| 00-project-brief.md | Product overview and direction |
| 01-requirements.md | Business requirements |
| 02-use-cases.md | User interactions and business scenarios |
| 03-domain-model.md | Domain entities and business relationships |
| 04-system-architecture.md | Application architecture |
| 05-database-design.md | Database schema and constraints |
| 06-api-specification.md | API contracts |
| 07-security-design.md | Security and tenant isolation |
| 08-testing-strategy.md | Testing approach |
| 09-engineering-decisions.md | Architecture and engineering decisions |
| 10-deployment-guide.md | Deployment and operations |
| 11-progress-log.md | Project progress and checkpoints |

These documents form the engineering source of truth for FinLedger.