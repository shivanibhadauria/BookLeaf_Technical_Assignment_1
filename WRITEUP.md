# Brief Write-Up — BookLeaf Author Support Portal

## What I Built

A full-stack author management and support portal for BookLeaf Publishing, built with Next.js 16 (App Router), TypeScript, and Tailwind CSS. The system supports two roles — **admin** and **author** — with separate dashboards, a support ticketing system, royalty tracking, and an AI-powered response suggestion engine backed by NVIDIA NIM (Meta LLaMA 3.3 70B).

---

## What I Prioritised

**Correctness of the core flows first.** Auth, role-based access, and the ticket system are the backbone of the product — I made sure those worked end-to-end before investing in polish. JWT tokens in httpOnly cookies, middleware-level route protection, and role enforcement at both the proxy and API layer means the access model is solid, not just cosmetic.

**A useful AI integration, not a gimmick.** The AI suggestion feature passes the full author profile — books, royalties, sales data, payout history — as context to the model. This means the generated responses are grounded in real data, not generic templates. A graceful fallback to rule-based generation ensures the feature never hard-fails.

**Developer-friendly architecture.** The data layer (`lib/data.ts`) is fully decoupled from the API routes. Swapping in a real database requires no changes to any route handler — just replace the data access functions. Same principle applies to auth: the `lib/auth.ts` module is self-contained and replaceable.

---

## Trade-offs Made

- **In-memory data store** — Eliminated database setup complexity for the demo. Data resets on server restart and doesn't persist across instances. Acceptable for an assignment; not for production.
- **Plain-text passwords** — Credentials are stored as strings in the seed data. In any real system these would be bcrypt-hashed. Skipped here to keep the demo frictionless.
- **No tests** — Given the time constraint, I prioritised a complete, working feature set over test coverage. The architecture (pure functions in `lib/`, isolated API routes) makes it straightforward to add unit and integration tests.
- **Single-instance state** — Ticket mutations (create, reply, status update) work correctly in a single-server setup but would require a real database for any multi-instance or serverless deployment.

---

## How I'd Evolve This for Production

**Data layer** — Replace the in-memory store with PostgreSQL via Prisma or Drizzle ORM. The schema maps cleanly: `users`, `authors`, `books`, `tickets`, `messages` tables with proper foreign keys and indexes.

**Auth** — Move to a proper auth provider (Clerk or Auth0) or at minimum add bcrypt password hashing, refresh token rotation, and rate limiting on the login endpoint. The current JWT implementation is structurally correct but needs hardening.

**AI pipeline** — Add streaming responses to the suggestion endpoint so admins see the reply being generated in real time rather than waiting for the full response. Also worth adding a feedback loop — thumbs up/down on suggestions — to fine-tune prompts over time.

**Observability** — Instrument API routes with structured logging (Pino), add error tracking (Sentry), and expose a `/health` endpoint. The AI endpoint in particular needs latency monitoring and fallback alerting.

**Deployment** — The app is Vercel-ready as-is. For a production setup I'd add a CI pipeline (GitHub Actions) with lint, type-check, and test gates before any merge to main.

---

_Built with Next.js 16, TypeScript, Tailwind CSS, Framer Motion, and NVIDIA NIM (LLaMA 3.3 70B)._
