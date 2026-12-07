# Architecture Decision Records

Add one concise ADR per material decision. Use sequential filenames such as `ADR-0001-short-title.md`.

Each ADR should include: status, context, decision, alternatives considered, consequences, and date.

## Decision register
This register records current proposals only; it does not reconstruct the 14 historical architecture packages. Those packages were not available in this checkout. Baseline decisions remain documented in the root README and architecture documents; a proposal is not proof of approval.

| ID | Topic | Status | Implementation gate |
|---|---|---|---|
| [ADR-0001](ADR-0001-module-ownership.md) | Inventory, returns and audit allocation within the 11-module scaffold | Proposed / Pending Approval | Before implementing disputed ownership or migrations |
| [ADR-0002](ADR-0002-checkout-pricing.md) | Coupon branch, caps, minimum basis and rounding/allocation | Proposed / Pending Approval | Before promotion/coupon-enabled checkout |

Use `OPEN ARCHITECTURAL DECISION` and the stable ADR ID in related documents. Record actual approval evidence before changing status to Accepted. Provider selection, exact SSR/router integration and launch/legal validation remain pending implementation/procurement checks in the handoff, not fabricated accepted ADRs.
