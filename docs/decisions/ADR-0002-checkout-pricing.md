# ADR-0002: Coupon branch selection and deterministic money calculations

- Status: Proposed — Pending Approval
- Date: 2026-12-07
- Decision type: OPEN ARCHITECTURAL DECISION
- Approval evidence: None for the unresolved policies below. Existing documented constraints are retained, not newly approved here.

## Context and problem
[Business Flows](../architecture/BUSINESS_FLOWS.md) prohibits coupon/automatic-promotion stacking and coupon/Loyalty stacking. The old schema's sequential list could nevertheless suggest stacking. The schema explicitly left the coupon basis unconfirmed. Maximum-discount, minimum-purchase basis and exact rounding/allocation rules are not sufficiently established to produce a unique payable amount.

## Existing documented constraints
Promotions are separate from Catalog regular prices and support fixed/percentage discounts, activation, start/end dates and product targeting. Choose the greatest automatic benefit, with stable Promotion ID breaking ties. One public coupon per order; global/per-customer limits apply. Shipping is calculated separately and is not coupon-discounted. Loyalty may combine with automatic promotions, not coupons. Store integer Rial, display Toman and preserve actual-paid order allocations. Category targeting and richer campaign rules need not be added to V1.

## Alternatives
### Coupon basis and branch selection
A. Explicit coupon intent selects the coupon branch on eligible regular-price merchandise; automatic discounts are excluded from that branch. Show both totals if useful and require confirmation if the chosen branch costs more.
B. Compare the complete eligible coupon and automatic branches and automatically choose the lower total, clearly reporting whether the coupon was used. This needs rules for loyalty intent and coupon-use accounting.
C. Apply coupons only to non-promoted lines. This requires mixed-line eligibility rules and may differ from the existing order-level no-stacking direction; do not adopt without explicit approval.

### Discount caps and minimum purchase
A. Enforce valid nonnegative discount configuration; percentage rates up to 100%; cap each discount to its eligible merchandise. Support an explicit optional percentage-discount monetary ceiling without inventing a default. Evaluate coupon minimum purchase on eligible regular-price merchandise, excluding shipping.
B. Reject a fixed discount that exceeds eligible value instead of clamping; use a different explicitly documented minimum basis or defer optional monetary caps. Error/eligibility behavior differs and requires approval.

### Rounding and allocations
A. Use exact rational/integer arithmetic; round the branch's total discount once to nearest Rial, half-up, then allocate integer discounts proportionally using largest remainders with stable line/variant keys for ties. Bound each allocation by its eligible line amount. Partial-refund allocations must reconcile cumulatively to original paid amounts; allocate remaining residuals on the final refundable units.
B. Round each eligible line/unit first. Simpler locally, but payable totals may differ by cart composition; the exact order and tie rule still require specification.

## Recommendation (not accepted)
Recommend A for all three groups: explicit coupon branch on eligible regular prices, conservative bounds with optional configured monetary ceilings and no invented cap value, and total-first deterministic allocation. Loyalty uses only the non-coupon branch. Round the final redeemable ceiling down to whole points under the documented 20% limit; one point converts exactly to 10 Rial. Confirm whether customers may choose a more expensive coupon branch instead of receiving automatic discounts; do not silently select or stack policies.

## Consequences and acceptance examples (proposed)
- For eligible regular merchandise of 1,000 Rial, an automatic discount of 200 and coupon of 100 yield separate branch totals of 800 and 900 before shipping; never 700. Alternative A requires review of the selected 900 total.
- A 500-Rial coupon on 300 eligible Rial is clamped to 300 under cap alternative A; alternative B rejects it. Shipping remains payable.
- A 10% discount on 105 Rial is 11 Rial under half-up total rounding. Allocation totals must equal that 11, with no negative lines and stable repeated results.
- A 20% redemption ceiling on 1,049 eligible Rial is at most 20 whole points (200 Rial) under the recommendation, not 21 points.
- Orders persists exact chosen branch, eligibility inputs/references, rounding/allocation result and paid snapshots. Promotions validates eligibility/capacity; Loyalty validates points; Payments receives the server-authoritative payable amount.
- Reserve enabled resources atomically and finalize only after verified payment. Price or branch changes require customer reconfirmation.
- Refunds must never exceed the original paid order/line amounts, including repeated partial refunds.

## Approval requested
Approve or amend each recommendation before promotion/coupon-enabled checkout is implemented. Do not mark this ADR Accepted without approval evidence. Basic checkout and unrelated foundation work do not depend on selecting these policies.
