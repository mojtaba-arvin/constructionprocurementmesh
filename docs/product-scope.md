# Product scope

## Product boundary

ConstructionProcurementMesh is intended to support construction project teams with material procurement planning, supplier and quotation comparison, delivery coordination, and consideration of cost/liquidity constraints against project schedules.

The product focus is procurement coordination and decision support. It is not a full construction project-management system, an autonomous buyer, a contract-management authority, or a replacement for procurement and commercial controls.

## Capability areas in the product concept

| Area | Intended purpose | Documentation status |
|---|---|---|
| Material requirements | Organize material specifications, quantities, locations, and required dates. | Part of the stated concept; authoritative source and revision handling remain open. |
| Procurement planning | Connect needs to lead times, required dates, and project dependencies. | Intended capability; schedule integration and policy remain open. |
| Supplier comparison | Compare supplier and quotation information against explicit criteria. | Part of the stated concept; sources and comparison method remain open. |
| Delivery coordination | Make lead-time, partial-delivery, logistics, and timing issues visible. | Intended capability; no delivery guarantee is established. |
| Cost context | Consider total cost and commercial terms beyond unit price. | Part of the stated concept; financial definitions and ownership remain open. |
| Liquidity context | Help users review payment timing and cash-flow implications. | Intended capability; no credit, payment, or financing authority is claimed. |
| Decision traceability | Preserve offers, assumptions, comparison criteria, and approvals. | Product expectation; exact record and audit contract remain open. |

## Product-level expectations

Future outputs should:
- identify the material requirement and its source/revision;
- make the supplier offer, quotation validity, and comparison basis inspectable;
- distinguish confirmed availability from supplier statements or estimates;
- expose missing, inconsistent, or non-comparable commercial terms;
- show how lead time and delivery dates relate to project needs;
- make cost and payment assumptions explicit; and
- preserve the human decision and approval record.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Human and organizational authority boundary

Project and procurement teams retain responsibility for approving requirements, evaluating quotations, negotiating commercial terms, choosing suppliers, awarding contracts, issuing purchase orders, authorizing payments, and changing project schedules.

ConstructionProcurementMesh is not documented as an autonomous purchasing or negotiation agent. Any future integration with supplier or financial systems would require explicit authorization, audit, and approval controls.

## Non-goals and boundaries

- **Not a full construction-management suite.** The product focus is procurement coordination, not every project-management workflow.
- **Not an autonomous buyer.** It does not select suppliers, place orders, or commit funds without explicit authorized human action.
- **Not supplier negotiation.** It does not independently contact or negotiate with suppliers.
- **Not a payment or credit authority.** It does not approve finance, credit, invoices, or payments.
- **Not a replacement for project controls.** Project schedules, budgets, and work plans remain owned by project teams.
- **Not guaranteed savings or delivery.** No cost reduction, on-time delivery, supplier performance, or schedule outcome is guaranteed.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, or measured commercial outcomes.

## Scope still to be resolved

Initial buyer/user workflow; project types and geographies; material categories and specification sources; bill-of-quantities and revision handling; supplier/quotation data sources and permissions; comparison criteria and review rules; logistics and partial delivery; payment terms and liquidity definitions; budget and approval controls; project schedule dependencies; commercial-data access and retention; and measurable evaluation criteria remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe supplier APIs, ERP or project-management integrations, ranking algorithms, price forecasting, schedule optimization, databases, data schemas, programming languages, or deployment topology.
