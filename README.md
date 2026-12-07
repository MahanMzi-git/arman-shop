# Arman Shop

**A Modular E-commerce Platform for Children's Clothing**

Arman Shop is a full-stack e-commerce platform for the children's clothing market, initially targeting Iran. The project is designed around clear business boundaries, reliable commerce workflows, and a maintainable development process.

## Technology Stack

| Area | Technology |
|---|---|
| Storefront and admin UI | React, Vite, TypeScript, Tailwind CSS |
| Backend | Python, Django, Django REST Framework |
| Database | PostgreSQL, Django ORM |
| Background jobs and cache | Celery, Redis |
| Local/deployment environment | Docker, Docker Compose |
| API documentation | OpenAPI |

Public storefront routes are planned to use React/Vite server-side rendering (SSR) for SEO. The admin interface will remain part of the same frontend application with isolated routes and layouts.

## Architecture

The repository uses a **Monorepo** structure and the backend follows a **Modular Monolith** architecture.

- Each business module owns its domain models, application services, API boundary, and module-level tests.
- Cross-module writes use explicit public interfaces/application services; modules must not reach into another module's internals.
- `shared/` is reserved for genuinely generic cross-cutting code and must remain small.
- Django apps represent cohesive business capabilities, not individual models or endpoints.
- Modules run in one Django deployment and use one PostgreSQL database with clear ownership boundaries.
- Microservices, Kubernetes, and other operational complexity are deferred until measurable needs justify them.

## Repository Structure

```text
arman-shop/
├── apps/
│   └── storefront/          # React storefront and admin application
├── backend/
│   ├── config/               # Django project and environment settings
│   ├── modules/              # Business-capability modules
│   ├── shared/               # Small cross-cutting backend primitives
│   └── tests/                # Cross-module and integration tests
├── infra/                    # Docker and reverse-proxy configuration
├── docs/
│   ├── architecture/         # Approved architecture and implementation docs
│   └── decisions/            # Architecture Decision Records (ADRs)
└── scripts/                  # Maintainer and development scripts
```

## Business Modules

The initial backend boundaries are identity, catalog, cart, orders, payments, fulfillment, promotions, loyalty, notifications, content, and operations. A module is added or split only when it owns a coherent business capability.

## Project Status

**Architecture approved · Repository initialization in progress**

The initial architecture and implementation roadmap have been approved. Application features have not yet been implemented. Development will proceed in small, reviewable increments, beginning with the project foundation and development environment.

## Documentation

Architecture specifications and the implementation roadmap are maintained in [`docs/architecture/`](docs/architecture/). Material architectural changes should be recorded as ADRs in [`docs/decisions/`](docs/decisions/).

## Security

Never commit `.env` files, credentials, private keys, production/customer data, or payment secrets. Use environment variables and ignored local configuration files. Public repository visibility does not grant permission to reuse the code.

## License

No license has been selected. Unless a license is added, all rights are reserved by default.
