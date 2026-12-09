# Eshan Shikarkhane

Software engineer with about three years of experience across full-stack and backend work, mostly in payments. I'm at Ultraship now. Outside work I build small systems in public to understand how they fail, and I'm moving toward AI engineering by building applications, not only reading about them.

[LinkedIn](https://www.linkedin.com/in/eshanone/) · [X](https://twitter.com/eshan_one)

## Engineering focus

| Area | Where it shows up |
|---|---|
| Backend and API design | Day job, [payments-ledger](https://github.com/eshan-one/payments-ledger) |
| Payments and financial correctness | Day job, [payments-ledger](https://github.com/eshan-one/payments-ledger) |
| Full-stack TypeScript | Day job, [payments-ledger](https://github.com/eshan-one/payments-ledger), [ghost-ai](https://github.com/eshan-one/ghost-ai) |
| System design | [system-design-1](https://github.com/eshan-one/System-Design-1) |
| AI engineering (exploring) | [liftdrop](https://github.com/eshan-one/liftdrop), [ghost-ai](https://github.com/eshan-one/ghost-ai) |

## Featured projects

### [Payments ledger](https://github.com/eshan-one/payments-ledger)

`Node.js` `Express` `MongoDB` `React` `TypeScript`

A double-entry ledger and invoice service, built as a time-boxed fintech exercise where correct money handling mattered more than UI polish.

- **Money model:** amounts are integer cents. Account balances are derived from ledger lines and never stored.
- **Concurrency:** payments racing on one invoice are guarded by an optimistic lock with a bounded retry, and a transaction that commits the invoice update and the ledger entry together.
- **Idempotency:** a duplicate payment id is a no-op, enforced in the service and by a unique index.
- **Structure and tests:** route, controller, service, model layers with Zod validation. Jest and Supertest tests cover accounts, invoices and the ledger, running against an in-memory MongoDB.
- **Known limits, documented:** invoice creation does not post a ledger entry, so receivables are not a true outstanding balance. There is also no auth, pagination or deployment.

### [System design demos](https://github.com/eshan-one/System-Design-1)

`Node.js`

One small runnable project per chapter of *System Design Interview Vol. 1*:

- A round-robin load balancer with health checks and automatic failover.
- A back-of-the-envelope estimator for DAU, QPS and storage, checked against the book's own worked example.
- A token bucket rate limiter as Express middleware that returns the standard rate-limit headers, with tests.

### [Coding interview patterns](https://github.com/eshan-one/coding-interview-patterns)

`Python`

Solutions grouped by pattern. Each problem has a dry run, complexity analysis, edge cases and a file that runs its own tests.

## In progress

- **[LiftDrop](https://github.com/eshan-one/liftdrop):** an AI shopping assistant on Supabase (Postgres, row level security, pgvector), with Next.js and a FastAPI retrieval service planned. Early stage: the local Supabase stack is running and the repo holds a daily learning log. The application code is next.
- **[Ghost AI](https://github.com/eshan-one/ghost-ai):** a collaborative system design workspace where an AI agent turns a prompt into an architecture canvas. Built so far: Next.js app, Clerk auth, editor shell, project dialogs and a Prisma schema. The canvas and AI generation are not built yet.

## Technical skills

| | |
|---|---|
| **Professional** | Java, Spring Boot, TypeScript, Node.js, React, Next.js, PostgreSQL, MongoDB, Redis, GraphQL |
| **Personal projects** | Express, Prisma, Python, Go, Jest |
| **Learning** | LLM application architecture, RAG, AI agents, evaluations, distributed systems |

## How I work

- Correctness first for anything that touches money or shared state, then structure, then polish.
- Test the cases that can hurt: duplicates, retries, concurrent writes.
- Compare the options before picking one. The rate limiter demo documents the five common algorithms and why it uses a token bucket.
- Write down what is unfinished or wrong in a project instead of hiding it.
- Use AI tools to move faster, and review and test what they produce.

## Contact

Open to conversations about interesting backend and full-stack work. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/eshanone/).
