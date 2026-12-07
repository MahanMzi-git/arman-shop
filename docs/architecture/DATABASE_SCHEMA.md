# Arman Shop — Database Schema Blueprint
Version: 1.0-reconciled-draft | Date: 2026-12-07

This is a logical schema blueprint, not a final migration specification. Exact fields, indexes and constraints are finalized during implementation and reviewed through migrations.

## 1. Core conventions
- PostgreSQL is the source of truth.
- Use explicit foreign keys, unique constraints, check constraints and indexes for business invariants.
- Use UTC timestamps in storage; localize for display.
- Use integer-safe money. Canonical stored currency/unit: IRR (Rial) as integer amounts. Display Toman by explicit conversion at presentation boundaries. Gateway adapters convert to provider-required units. Never use floating point for money.
- Store currency code with financial records where multi-currency extensibility is needed; V1 checkout currency is IRR.
- Historical snapshots are immutable except through controlled correction records.
- Soft archive where history/dependencies matter; do not cascade-delete financial records.

## 2. Main entities by owner
The following ownership labels follow the single proposed mapping in [ADR-0001](../decisions/ADR-0001-module-ownership.md), status **Proposed**. Inventory, returns and audit allocations are not approved. Entities are logical requirements, not new tables or Django apps created by this reconciliation. Do not create duplicate entities for the former Accounts, Inventory, Shipping, Returns or Core draft headings.

### Identity (`identity`)
- User (custom Django user)
- Address
- Role
- Permission (code-defined permission catalogue with role assignments)
- StaffInvitation
- Session/security records as needed by Django session infrastructure

### Catalog (`catalog`)
- Product
- ProductVariant (sellable combination; unique SKU)
- Category (hierarchical; cycle prevention)
- ProductCategory (many-to-many assignment plus primary-category invariant)
- Brand
- AttributeDefinition / AttributeValue (controlled typed descriptive attributes)
- ProductImage (ordering, primary image, optional variant association)

A Product has one shared regular price across its variants in V1. Only actual sellable variant combinations are created. Product URLs remain stable across category changes.

### Inventory capability (proposed owner: `catalog`)
- InventoryBalance (variant, on_hand, reserved)
- StockReservation (variant, quantity, order reference, expiry, state)
- InventoryMovement (immutable physical stock change, reason, actor, reference, timestamp)

Available stock = on_hand - reserved. Reservation events are not physical stock movements. Successful payment converts reservation to sale exactly once; do not decrement stock twice.

### Cart (`cart`)
- Cart (account or secure guest identifier, expiry/state)
- CartItem (variant, quantity)

Guest cart uses a secure, unguessable server-managed cookie. Do not put sensitive cart ownership data in local storage.

### Orders (`orders`)
- Order
- OrderItem (product/variant/SKU/name/selected attributes/price/quantity/discount/line total snapshots)
- OrderHistory (important lifecycle events)
- OrderAddressSnapshot
- OrderPrice/discount/shipping snapshots as needed to make the final calculation auditable

Order statuses and payment statuses are separate. Proposed order states: Pending, Confirmed, Processing, Shipped, Delivered, Cancelled. Payment states include Unpaid, Pending, Paid, Failed, Refunded, with Unknown represented explicitly for uncertain gateway outcomes. Partial refund state may require derived totals rather than a single simplistic status.

### Payments (`payments`)
- Payment (one order may have multiple attempts)
- PaymentTransaction / GatewayEvent (initiation, callback, verification, query, errors)
- Refund (full or partial; immutable lifecycle/history)

Never store PAN, CVV2, PIN or bank credentials. Keep gateway references and only necessary metadata.

### Shipping capability (`fulfillment`)
- ShippingMethod
- ShippingCoverage (country/province/city)
- ShippingRate (area/method pricing and free-shipping thresholds)
- Shipment (one normal V1 shipment per order; schema allows multiple)
- ShipmentHistory

### Returns capability (proposed owner: `fulfillment`)
- ReturnRequest
- ReturnItem
- ReturnHistory
- Inspection result and restock decision

### Promotions (`promotions`)
- Promotion (fixed or percentage; active window; product targeting)
- Coupon (public/general code; active window; minimum order, global and per-customer limits)
- CouponUsage / CouponReservation

### Loyalty (`loyalty`)
- LoyaltyAccount
- LoyaltyTransaction (immutable earn/redeem/reversal/expiry/admin-adjustment ledger)
- Points are not cash and cannot be transferred or cashed out.

### Notifications (`notifications`)
- Notification
- NotificationTemplate
- NotificationDelivery (channel, provider reference, attempts, delivery state)

### Content (`content`)
- Page
- Banner / HomepageSection
- Article (optional if business requires blog in V1)

### Business audit (proposed owner: `operations`)
- AuditLog for security and administrative changes. Keep this separate from domain histories and immutable ledgers.

## 3. Key constraints and invariants
- SKU unique globally per ProductVariant.
- Barcode optional and unique when present; support validated formats.
- One primary category among categories assigned to a product.
- Category tree cannot contain cycles.
- No duplicate variant membership in a Cart; enforce quantity limits.
- InventoryBalance and reservations updated transactionally with row-level locking.
- Order creation is idempotent; prevent duplicate orders on client retries.
- Payment gateway references unique within the appropriate provider scope.
- Total refunds cannot exceed captured/paid amount.
- Coupon global/per-customer limits cannot be exceeded under concurrency.
- Loyalty balance cannot be overspent under concurrency; ledger is authoritative.
- Order item and address snapshots preserve historical purchase facts.
- Financial and order history must survive account deletion where retention is legally required.

## 4. Money and discount calculation
Canonical storage is integer Rial. Display Toman. Gateway conversion occurs only in the adapter.

Established constraints from the existing business-flow documents:
- Base product regular prices remain in Catalog. Promotions are separate records owned by Promotions, with fixed/percentage types, activation, start/end dates and product targeting. Category targeting/richer campaigns are deferred unless separately approved.
- Choose the greatest eligible automatic benefit with stable Promotion ID as the tie-breaker.
- One public/general coupon per order, subject to its minimum merchandise requirement and global/per-customer limits. A coupon does not stack with automatic promotions or Loyalty redemption and does not discount shipping.
- Loyalty can combine with automatic promotions. The documented default redemption ceiling is 20% of eligible merchandise after automatic discounts; one point represents one Toman (10 Rial). These documented defaults are not new approvals in this phase.
- Orders obtains authoritative owner-calculated quotes, calculates shipping separately, requires confirmation of a changed payable amount, and persists immutable line allocations, discount references, address, shipping and payable snapshots. Refunds use paid allocations, not current catalog prices.

Deterministic calculation has exclusive branches, not a sequence that automatically stacks a coupon after a promotion: regular lines -> selected automatic-promotion OR coupon branch -> optional Loyalty only on the non-coupon branch -> shipping -> final payable -> immutable allocations/snapshots. Eligibility and all limits are rechecked by their owner when reserving at order confirmation. Feature-disabled checkout rejects coupon/points intent rather than silently dropping it.

**OPEN ARCHITECTURAL DECISION — ADR-0002 (Proposed):** the coupon pricing basis/selection when automatic discounts qualify, percentage-discount caps, minimum-purchase basis and exact integer-Rial rounding/allocation policy remain unapproved. Alternatives, recommendation and acceptance examples are in [ADR-0002](../decisions/ADR-0002-checkout-pricing.md). Do not implement the recommendation as approved policy. Use exact integer/rational arithmetic, never binary floating point; a shared money utility may implement an approved rounding primitive, while Promotions owns discount eligibility and Orders owns final order assembly/snapshots. Exact validation/capping behavior for fixed discounts exceeding eligible value is included in ADR-0002.

## 5. Reservations and concurrency
Order creation must coordinate stock, coupon capacity and points redemption using database transactions, row locks and idempotency. Each module owns its own reservation record. If any reservation fails, the order transaction must roll back all newly created reservations.

Do not hold a database transaction open while the customer is on the gateway page. Persist reservations with expiry and process asynchronous finalization/release.

Unknown payment state blocks premature release of stock, coupon capacity and points. Reconciliation checks the gateway. If provider uncertainty outlasts the normal reservation window, apply a controlled hold/extension policy and raise an admin exception rather than silently releasing resources.

## 6. Deletion and retention
- Archive products rather than ordinary hard-delete.
- Never cascade-delete order/payment/refund/ledger history.
- Account deletion/anonymization must preserve legally required financial records while removing or minimizing unnecessary personal data.
- Retention periods and lawful basis require Iranian legal/accounting review before launch.

## 7. Relationships and cross-module references
- Identity User owns reusable Address records. Orders stores an independent address snapshot; guest orders may lack a User reference. Deleting an address must not change a historical order.
- Catalog ProductVariant belongs to Product; ProductCategory joins Product and Category. Images may reference a Variant. InventoryBalance and StockReservation reference the sellable Variant; reservations reference an Order. Their proposed owner is Catalog, not Orders.
- CartItem references Cart and Variant. OrderItem references Order and retains product/variant references where appropriate, plus immutable purchase snapshots. Later product archival or account anonymization must preserve financial facts.
- Payment attempts and Refund records belong to Payments and reference the relevant Order/payment. Multiple attempts are allowed; unique provider references, idempotent outcomes and total-refund limits prevent double capture/finalization/refund.
- Fulfillment Shipment references Order; ReturnRequest/ReturnItem reference the original order/items and inspected quantities. Shipment, return, order, payment and refund state are distinct. Approval does not imply delivery, restock or refund success.
- Promotions owns CouponUsage/CouponReservation references to Coupon, Order and verified customer identity where applicable. Guest linking reconciles customer limits. Promotion targets reference Catalog facts; Orders retains applied pricing snapshots when a promotion later changes.
- Loyalty owns the redemption reservation lifecycle. A separate reservation table versus a ledger-linked representation is not specified by the available blueprint; settle its exact persistence during schema/migration review without duplicating balances or inventing an approved entity here.
- Operations' proposed AuditLog records actor identity where available, action, target reference and necessary minimized context. It is separate from OrderHistory, ShipmentHistory, ReturnHistory, payment events and the Loyalty ledger. Operational reports read owner contracts; no duplicate commerce tables are introduced.
- Use explicit foreign keys for durable relational references where applicable, with controlled delete behavior. A cross-module FK does not grant permission to mutate the referenced owner's data. Exact field nullability, constraints, indexes and any generic audit-target representation require migration review; none are implied to be final here.

## 8. Reservation and finalization ownership
Orders orchestrates one atomic order-creation transaction. Catalog owns stock reservations (proposed ADR-0001); Promotions owns coupon capacity; Loyalty owns points holds. Failed acquisition rolls back the entire transaction. Each owner's release/consume operation is idempotent and guarded by current payment state. No database transaction remains open across provider/customer interaction.

Payments persists an attempt before redirect, verifies server-to-server and reconciles Unknown. Application-level finalization applies the verified result once through owner contracts, coordinating the Order transition and all enabled reservation consumptions atomically in the shared database. Confirmed failure/cancellation permits controlled release; timeout alone does not. Return inspection may authorize Catalog restock independently of refund success; Payments alone executes/reconciles the refund. Exact provider retry/recovery mechanics must be tested before launch.
