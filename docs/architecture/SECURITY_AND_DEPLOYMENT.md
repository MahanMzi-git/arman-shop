# Arman Shop — Security, Deployment and Operations
Version: 1.0-draft | Date: 2026-12-07

## 1. Deployment topology
Initial V1 may run on one appropriately sized host using Docker Compose:
- Reverse proxy with TLS
- React SSR runtime
- Django/DRF application
- PostgreSQL
- Redis
- Celery worker and scheduler
- Object storage as a managed or separate service

One host is an initial cost choice, not a permanent architectural dependency. Keep encrypted backups off-host. No Kubernetes or multi-region active-active in V1.

## 2. Environment separation
Maintain independent Development, Staging and Production settings, credentials, databases, storage buckets and provider credentials. Never copy production customer data into development. Review migrations and take backups before production schema changes.

## 3. Security controls
- TLS everywhere; secure headers and a carefully tested CSP.
- Secure HttpOnly session cookies, SameSite policy and CSRF.
- Strict CORS allowlist.
- Django password hashing defaults or stronger supported settings.
- Least privilege and server-side RBAC.
- MFA for Super Admin and high-privilege staff.
- Rate limits for login, OTP, coupon validation and checkout.
- Secrets outside source control and container images; restrict and rotate access.
- Never store card number, CVV2, PIN or bank credentials.
- Do not log passwords, OTPs, tokens, payment secrets or unnecessary PII.
- Encrypt backups; assess at-rest encryption for database and object storage.
- Audit sensitive role, refund, gateway, inventory and settings operations.

## 4. Iran market readiness
Prefer domestic hosting and services when they provide adequate reliability, support, security and contractual terms. Validate actual:
- Merchant onboarding and current eNAMAD requirements, where applicable.
- PSP/payment gateway contract and Shaparak requirements.
- Tax registration and electronic invoicing obligations.
- Consumer protection, return/refund disclosures and privacy/terms.
- Product-specific permits, if applicable.
- Data retention and accounting record obligations.
These are launch checks, not legal conclusions. Obtain current advice from qualified Iranian legal/accounting professionals and verify official requirements.

## 5. Provider adapters
Keep payment and SMS/email integrations behind provider-neutral interfaces. Select vendors only after evaluating API documentation, sandbox, callback verification, reconciliation, refund support, delivery reports, support, contracts, pricing and service availability from Iran.

## 6. Backups and recovery
- Daily encrypted PostgreSQL backups; initial retention target 30 days.
- Off-host backup copy.
- Object storage versioning/backup and metadata consistency checks.
- Periodic restore drills with documented recovery steps.
- Consider WAL/PITR only if provider capability and operational maturity justify the added cost.

## 7. Monitoring and operations
Monitor uptime, application errors, database health, queue depth, disk, backup success, payment Unknown/reconciliation exceptions, SMS delivery failures and object-storage access errors. Use structured logs with PII masking and actionable alerts. Avoid a heavy observability stack initially.

## 8. Deployment process
- CI: lint, format, type-check, tests, migration checks, dependency/security scan and builds.
- Deploy to staging first; run smoke tests.
- Review migrations and backup state before production.
- Health checks and rollback plan required.
- Do not automatically roll back a database migration if doing so risks data loss; use forward-compatible migration practices.
