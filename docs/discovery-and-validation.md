# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the ConstructionProcurementMesh product concept. It is not an approved execution plan, procurement policy, commercial standard, architecture, or release gate.

## Users and project context

- Who is the primary buyer and day-to-day user?
- Which construction project types, sizes, and delivery models should be considered first?
- Which procurement workflows create the most coordination effort or schedule exposure?
- Who owns material requirements, supplier selection, commercial approval, and project scheduling?
- What decisions should the product support, and which remain outside its authority?

## Material requirements and specifications

- Which material categories and specifications are in scope?
- What is the authoritative source of quantities and bill-of-quantities revisions?
- How are units, grades, standards, substitutions, and quality requirements represented?
- How are changes to quantity, design, or schedule reflected in procurement needs?
- Which approvals are required before a requirement can be used for sourcing?

## Suppliers and quotations

- Which supplier and quotation sources are available under appropriate rights?
- What information is required to compare offers consistently?
- How are currency, taxes, delivery charges, discounts, minimum orders, and quote validity represented?
- How is stock availability confirmed and how frequently does it change?
- How are partial delivery, substitution, quality evidence, and warranty conditions handled?
- What evidence supports any statement about supplier reliability or performance?

## Delivery, logistics, and project schedules

- Which delivery locations, access constraints, and delivery windows matter?
- How are lead times and supplier estimates recorded?
- How should procurement deadlines relate to project milestones and work-package dependencies?
- What storage, staging, and partial-delivery constraints apply?
- How are uncertainty and potential schedule impacts presented without overstating certainty?

## Cost, liquidity, and commercial terms

- What constitutes total procurement cost for a given project?
- Which payment terms, deposits, credit periods, and payment milestones matter?
- How should cash timing be compared with the required delivery date?
- Which budget and approval thresholds are owned by the project or finance team?
- Which financial data is restricted and who may access it?

## Human review and approvals

- Who can confirm material requirements and compare offers?
- Who may negotiate, select a supplier, award a contract, issue a purchase order, or approve payment?
- How are conflict-of-interest, compliance, quality, and procurement-policy checks performed?
- What audit trail is required for a sourcing decision?
- Which external actions must remain impossible without explicit authorized approval?

## Privacy and commercial confidentiality

- Which quotations, supplier terms, project budgets, and contract records are confidential?
- What access and segregation rules apply across projects, contractors, subcontractors, and suppliers?
- Which personal information may appear in supplier contacts or correspondence?
- What source permissions, retention, deletion, and audit requirements apply?
- Which jurisdictional and contractual obligations should be evaluated?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Material requirements should retain source, revision, specification, quantity, unit, required date, and project context.
2. Supplier offers should be compared only on fields that are present and reasonably comparable; missing terms should be surfaced.
3. Quotation validity, availability, lead time, partial-delivery conditions, and delivery location should remain explicit.
4. Cost and liquidity views should expose their assumptions, currency, included fees, and payment timing.
5. Potential delivery or schedule risk should be traceable to lead-time and project-dependency evidence.
6. Supplier selection, negotiation, purchase approval, contract award, and payment should remain with authorized human roles.
7. Project and commercial data should remain separated according to authorization, with retention and audit expectations testable.

## Evidence required before claims are made

Do not claim procurement savings, reduced delays, supplier reliability, guaranteed availability, better commercial outcomes, project schedule improvement, privacy compliance, or production readiness without evidence appropriate to the exact claim and project context.

Useful evidence may eventually include authorized de-identified quotation examples, material requirement revisions, supplier availability changes, delivery lead-time records, partial-delivery scenarios, payment-term cases, project schedule dependencies, human-reviewed offer comparisons, and feedback from procurement users. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose ERP or project-management integrations, supplier APIs, quotation ingestion methods, scoring or ranking algorithms, schedule optimization, cost forecasting, data schemas, databases, model providers, deployment platforms, delivery forms, or release processes.

Those decisions should follow validated procurement needs, commercial-data permissions, human approval requirements, and measurable evidence criteria rather than being inferred from this discovery note.
