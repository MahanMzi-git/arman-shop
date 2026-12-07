# Arman Shop — Business Flows and State Rules
Version: 1.0-draft | Date: 2026-12-07

## Ownership and delivery scope
This is the complete V1 target flow, not implemented functionality. `orders` owns checkout/order lifecycle; `payments` owns attempts, verification, refunds and reconciliation; `promotions` owns discounts/coupon capacity; `loyalty` owns points; `identity` owns customers/addresses. [ADR-0001](../decisions/ADR-0001-module-ownership.md), status Proposed, assigns inventory to `catalog`, shipping/returns to `fulfillment` and audit to `operations`. Treat these disputed allocations as OPEN ARCHITECTURAL DECISION, not approval. Orders coordinates one database transaction through owner contracts.

Basic checkout precedes discount integration in the [roadmap](IMPLEMENTATION_ROADMAP.md). It uses base prices and shipping and rejects coupon/points intent until supported. Promotion-enabled and loyalty-enabled checkout are later increments; complete V1 includes all applicable reservations and lifecycle reversals below.

## 1. Purchase flow
1. Customer adds ProductVariant to cart; no stock reservation occurs at this stage.
2. Cart prices are live. Backend validates price, promotion, stock and quantity limits.
3. Customer provides account/guest contact and address, then selects shipping method.
4. Backend calculates merchandise, discounts, shipping and final payable amount.
5. Customer reviews final summary. Any changed amount requires renewed confirmation.
6. Client submits an idempotency key.
7. In one database transaction, backend creates order/items/snapshots and reserves stock, coupon capacity and/or loyalty points. If any required reservation fails, roll back.
8. Commit transaction; create Payment attempt and initiate gateway interaction.
9. Customer is redirected to gateway.
10. Backend verifies outcome server-to-server.
11. On confirmed success, finalize payment, consume reservations and convert reserved stock to sale exactly once.
12. On confirmed failure/cancellation, release reservations safely.
13. On Unknown, keep resources held under controlled expiry/extension and reconciliation policy; never release based only on browser redirect or timeout.

Do not keep a database transaction open while the customer is interacting with the gateway.

## 2. Payment states
Keep order and payment state machines separate. At minimum distinguish Pending, Paid, Failed and Unknown. Refund state is tracked independently, including partial refunds. A late success after an apparent timeout must be reconciled before any conflicting inventory/coupon/points release.

## 3. Order cancellation
- Before payment: cancel and release reservations only after payment state is known.
- Paid but not yet processed: accept cancellation request subject to store policy and admin authorization; initiate refund separately.
- Processing: manual decision according to fulfillment progress.
- Shipped: use return/failed-delivery process, not ordinary pre-shipment cancellation.
- Delivered: use return workflow.
Cancellation is not equivalent to a successful refund.

## 4. Shipping
- Shipping coverage and rates are admin-configured by area and method.
- Backend computes fees; order stores a snapshot.
- One normal shipment per order in V1; schema supports multiple shipments.
- Shipment has its own status/history. Order status and shipment status are not the same state machine.
- Tracking details are manually entered in V1.
- Delivery confirmation advances order to Delivered.

## 5. Returns and refunds
- Return request eligibility is based on delivered state and configured policy.
- Proposed 7-day default is provisional only; verify current Iranian legal requirements and product-specific exceptions before launch.
- Return inspection determines whether item is restockable.
- Inventory is increased only through an InventoryMovement after inspection and only if resalable.
- Refund amount is based on actual paid amounts and item-level allocations, not current catalog price.
- Partial return produces proportional refund and proportional loyalty reversal/restoration.
- Refund execution and status belong to `payments`; return eligibility, approval, inspection, restock decisions and refund entitlement requests belong to the proposed returns capability in `fulfillment` (ADR-0001). Catalog performs authorized physical restock movements; Payments alone executes/reconciles refunds.
- Unknown refund result is reconciled; do not mark as successful prematurely.

## 6. Promotions, coupons and loyalty
- Automatic Promotion: fixed or percentage, explicit activation and start/end dates, product targeting; separate from Catalog base prices. Category targeting and richer campaign rules may be staged later.
- If several automatic promotions qualify, choose greatest customer benefit; stable ID breaks ties.
- One public/general Coupon per order; minimum order, global and per-customer usage limits.
- Coupon and automatic product promotion do not stack.
- Coupon and Loyalty redemption do not stack.
- Loyalty can combine with automatic product promotion.
- Loyalty points awarded only after Delivered, based on eligible net product amount after discounts, excluding shipping and refunded portions.
- One point equals one Toman of store credit for display/redemption.
- Default maximum redemption: 20% of eligible merchandise total after automatic promotions.
- Points expire 12 months after earning; oldest-expiring points are consumed first.
- Coupon/points reservations are finalized only on confirmed payment and released only after confirmed cancellation/expiry plus payment-state checks.
- Coupon and automatic pricing are exclusive calculation branches, never sequentially stacked. Exact coupon basis/selection, caps, minimum basis and rounding/allocation remain **OPEN ARCHITECTURAL DECISION — ADR-0002 (Proposed)**; see [the proposed ADR](../decisions/ADR-0002-checkout-pricing.md) and [Database Schema](DATABASE_SCHEMA.md). Order snapshots retain the chosen branch and actual paid line allocations; no recommendation is approved by this flow.

## 7. Guest checkout and account linking
- Guest cart uses a secure server-managed identifier and initially expires after 30 days.
- Guest order has secure ownership verification.
- Order number alone is never sufficient to view or claim an order.
- Linking guest orders to an account requires verified ownership, not mere email/mobile equality.
- On successful link, coupon per-customer usage history is reconciled to prevent limit circumvention.

## 8. Notifications
Notifications are asynchronous and must not be part of the critical order/payment database transaction. Use an outbox or equivalent reliable event handoff where needed so committed business events are not lost between database commit and queue publication. Provider failures retry with limits/backoff and are visible to admins. OTP values and secrets are never logged.

## 9. Inventory
- Available = on_hand - reserved.
- Reserve at checkout/order creation, not add-to-cart.
- PostgreSQL transaction and row-level locking are authoritative.
- Successful payment converts reservation to sale exactly once.
- Reservation expiry is configurable; initial default 15 minutes.
- Unknown payment must prevent premature release; reconcile or extend/hold and raise an exception.
- Every physical stock adjustment is an immutable InventoryMovement; reservations are not physical movements.
