# Arman Shop — API Design
Version: 1.0-draft | Date: 2026-12-07

## 1. API baseline
- Prefix: `/api/v1/`
- Backend: Django REST Framework.
- Authentication in V1 browser application: Django server-side session cookies + CSRF.
- OpenAPI contract generated with drf-spectacular or equivalent.
- Use JSON request/response bodies unless a file upload requires multipart.
- All business calculations and authorization happen server-side.

## 2. Response conventions
Use a consistent success envelope, for example:
```json
{
  "success": true,
  "data": {},
  "meta": {}
}
```

Use a consistent error envelope:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The submitted data is invalid.",
    "details": {
      "quantity": ["This value exceeds available stock."]
    }
  },
  "meta": {
    "request_id": "..."
  }
}
```
Exact field names and status-code mapping must be centralized and documented. Never expose stack traces, SQL, secrets or internal provider credentials. Error codes are stable API contracts; human-readable messages may be localized.

## 3. API design rules
- Use resource-oriented endpoints and appropriate HTTP methods/status codes.
- Validate input at serializer/service boundaries.
- Enforce object-level permissions and tenant/ownership checks server-side.
- Paginate collection endpoints; define stable ordering.
- Filtering/sorting parameters must be allowlisted.
- Use idempotency keys for order creation, payment initiation where applicable, refund commands and other retry-sensitive operations.
- Use optimistic revision/version checks for mutable shared resources where needed.
- Do not expose internal database model names as a promise of permanent public API shape.

## 4. Important resource groups
- `/auth/`, `/accounts/`, `/addresses/`
- `/products/`, `/categories/`, `/brands/`
- `/cart/`
- `/checkout/`, `/orders/`
- `/payments/`, `/refunds/`
- `/shipments/`, `/returns/`
- `/promotions/`, `/coupons/`, `/loyalty/`
- `/notifications/`
- `/content/`
- `/admin/` or permission-protected operational endpoints

## 5. Checkout contract
The client submits chosen variant quantities, address/shipping selection and optional coupon or points redemption intent. The server reloads authoritative product, price, promotion, stock and shipping data, validates eligibility, creates the order and reservations atomically, and returns a server-calculated summary and payment next step.

If price/discount/shipping changes since the customer's last review, return a structured response requiring explicit confirmation rather than silently charging a different amount.

## 6. Payment contract
- Create Payment attempt before gateway redirect.
- Browser return is informational only.
- Verify payment server-to-server with the provider.
- Store callback/query/verification events.
- Represent Unknown explicitly.
- Idempotently finalize payment and convert stock reservation to sale once.
- Reconcile unresolved attempts asynchronously.

## 7. Security
- CSRF protection for cookie-authenticated unsafe methods.
- Strict CORS allowlist.
- Rate limits for authentication, OTP, coupon validation and checkout.
- Avoid leaking whether an email/mobile exists where that creates account-enumeration risk.
- Mask PII in logs and admin lists where practical.
