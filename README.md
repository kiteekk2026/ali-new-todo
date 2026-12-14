# Dashboard App

An invoice dashboard built with Next.js for the programming course at Kiteen Evankelinen Kansanopisto. A signed-in business user can manage invoices and customers, see revenue, and use a REST API. The project was built in 11 two-week sprints with branches, pull requests, peer review, automated tests and CI.

## Live Demo

[Open the Dashboard App](https://ali-new-todo.vercel.app/)

## Features

- Sign in and sign out with Supabase Auth; dashboard routes are protected.
- Create, edit, delete, search and paginate invoices (amounts stored in cents, status pending or paid).
- List, search, create, edit and delete customers; a customer with linked invoices cannot be deleted and gets a clear error.
- Revenue chart and latest invoices on the dashboard.
- Form validation with Zod, with errors shown under the fields.
- REST API v1 for invoices and customers, protected by an x-api-key header. See [API usage](docs/api.md) and the [OpenAPI contract](docs/openapi.yaml).

## Technology Stack

- **Framework:** Next.js (App Router), TypeScript
- **Styling:** Tailwind CSS
- **Authentication and database:** Supabase Auth, PostgreSQL
- **Validation:** Zod
- **Tests:** Vitest (unit and API handler tests), Playwright (browser tests)
- **CI:** GitHub Actions (lint, type check, tests, coverage, build, browser tests)
- **Deployment:** Vercel

## Getting Started

Install Node.js and pnpm, then:

```bash
git clone https://github.com/kiteekk2026/ali-new-todo.git
cd ali-new-todo
pnpm install
pnpm dev
```

Configure environment variables using `.env.example` as a reference. Never commit passwords, API keys or other secrets to GitHub.

## Testing

```bash
pnpm test           # unit and API handler tests (Vitest)
pnpm test:coverage  # coverage for the utility and invoice-schema modules
pnpm test:e2e       # browser tests (Playwright, isolated test database)
```

See the [test plan](docs/test-plan.md) and [test report](docs/test-report.md).

## Documentation

- [Architecture](docs/architecture.md)
- [API usage](docs/api.md) and [OpenAPI contract](docs/openapi.yaml)
- [Test plan](docs/test-plan.md) and [test report](docs/test-report.md)
- [CI](docs/ci.md)
- [Security review](docs/security-review.md)
- [Database migrations](docs/database-migrations.md)
- [Contributing](CONTRIBUTING.md)

## Team

- **Developer:** Ali Nawaz — [@alinawz0](https://github.com/alinawz0)
- **Review partner:** Mohsin Ali — [@Mohsinalyy](https://github.com/Mohsinalyy)

## License

This project was created for learning and course work. No separate license has been specified.
