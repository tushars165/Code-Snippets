# Code Samples

A collection of code samples from production projects. They cover backend services, payment integrations, REST and GraphQL APIs, and React/Next.js frontends.

Most folders are **excerpts**: they show patterns and structure, and they import files that aren't included here, so they won't build as they are. `React.js/react-charts-custom` is a complete app you can run.

## Tech stack

**Backend:** Node.js, NestJS (microservices), ASP.NET Core 5, NATS, Protobuf, MongoDB/Mongoose, SQL Server/EF Core, Redis
**Frontend:** React, Next.js (App Router and Pages Router), TypeScript, Redux Toolkit, Redux-Saga, RTK Query, TanStack Query, Zustand, Apollo GraphQL
**UI:** shadcn/ui, Tailwind CSS, MUI, styled-components, Recharts
**Payments and auth:** Stripe (Charges, PaymentIntents, Subscriptions, Connect, Terminal, Webhooks), JWT, SSO
**Validation and forms:** Zod, Joi, React Hook Form

## Repository layout

```
├── StripeService.ts        Stripe payments microservice (NATS + Protobuf)
├── Sample/                 NestJS subscription & coach-payout platform
├── API/Dot Core/           ASP.NET Core 5 Web API (claims management)
├── Next.js/                Full-stack Next.js app + modular admin dashboard
├── Next js snippets/       Server actions, server components, URL-driven filters
└── React.js/               React patterns: state management, GraphQL, UI kits
```

## Highlights

### Stripe payments microservice: `StripeService.ts`
- A service that handles 23 operations sent over a NATS message bus, with Protobuf request and response types.
- Covers Stripe Connect OAuth, charges and refunds, customers and payment methods, SetupIntents, PaymentIntents (create, capture, cancel), and Stripe Terminal readers and locations.
- Every handler validates input with Joi, records a tracing span, and maps errors the same way.

### NestJS subscription platform: `Sample/`
- Subscription plans, upgrades with proration previews, cancellation, and per-plan appointment quotas.
- Stripe Connect payouts that split each payment between the coach and the platform, plus affiliate commission tracking with fee and currency-conversion breakdowns.
- A Redis distributed lock (`SET NX EX` with a Lua compare-and-delete release) so concurrent workers don't process the same subscription twice.
- Stripe webhooks verified by signature, Mongoose schemas with partial unique indexes, and a Stripe Elements checkout form.

### ASP.NET Core 5 Web API: `API/Dot Core/`
- Layered design: API, Core (entities, DTOs, interfaces, migrations) and Repository.
- JWT authentication, Swagger with Bearer auth, AutoMapper, and dependency-injected repositories.
- A generic repository for raw SQL and stored procedures.
- Middleware that logs every request and response body.

### Next.js: `Next.js/` and `Next js snippets/`
- **Movie catalogue (full stack):** Edge middleware for route and API protection, JWT login with bcrypt, multipart file upload, Zod validation, MongoDB, and translations through `next-intl` (EN, ES, FR).
- **Modular admin dashboard (`latest-sample/`):** 19 feature modules that share one folder layout (`api / components / hooks / schemas / types / pages`), with TanStack Query hooks and shared UI components.
- **Snippets:** server actions with `revalidatePath`, permission-checked async server components, filters and pagination that keep their state in the URL with debounced search, and drag-and-drop uploads with image compression.

### React.js: `React.js/`
| Folder | Pattern |
|---|---|
| `shadcn-sample` | Component library with about 45 shadcn/ui primitives, error boundaries (403, 404, 500, auth, chunk-load recovery), theming, feature flags |
| `modular-tanstack-query` | Feature module with a query key factory, API layer, response mappers and lazy routes |
| `code-snippets` | CRUD module using a React Router loader, a service class, a context provider, React Hook Form and Zod |
| `sso-bridge` | SSO redirect page that checks the return URL against an allowlist before creating a token |
| `stripe-connect` | RTK Query endpoints for Connect onboarding and payment splits |
| `graphql`, `graphql-2` | Apollo client with custom auth, error and upload links; dashboard metric cards; multi-step donation checkout |
| `redux-saga`, `redux-toolkit*` | Saga flows, `createAsyncThunk`, Axios interceptors with token refresh |
| `routes` | Route configuration with lazy loading and a layout per route type |
| `react-charts-custom` | **Runnable app:** Recharts visualisation of data from the public Jikan anime API |

## Running the standalone app

```bash
cd React.js/react-charts-custom
yarn install
yarn start
```

## Note

Client names, credentials and business-specific details have been removed or generalised. All configuration values are placeholders.
