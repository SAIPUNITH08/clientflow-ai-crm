# ClientFlow — AI CRM (Phase 2)

Multi-tenant AI CRM for agencies and freelancers, built by Sai Punith K R.
Live demo: https://clientflow-ai-crm-nine.vercel.app/

## Features

- **Phase 1** — Leads with AI scoring, drag-and-drop pipeline, clients, invoices, AI follow-up drafts (email + WhatsApp), two seeded workspaces with role labels.
- **AI Knowledge** — RAG-style Q&A over leads, clients, invoices, notes and activity, with cited sources (retrieval + answer composition run client-side in this demo).
- **Automations** — Follow-up and overdue-invoice reminders queue with run/retry (simulated BullMQ-style worker, labelled).
- **Billing** — Razorpay-style demo checkout (UPI / Card / Netbanking, simulated — no real payment), Free-plan limits enforced (15 leads, 5 members, 10 invoices, 5 AI drafts/month), simulated webhook events.
- **Analytics** — Win rate, collection rate, conversion funnel, leads by source, revenue by client, invoice health, CSV export (leads / invoices / clients).
- **Settings** — Plan usage, roles & permissions matrix, API keys (shown once, revocable), webhook log, architecture overview, downloadable README.
- **Audit Log** — Actor, action and timestamp for workspace activity.

## Run it

Open `index.html` in a browser — it is a single self-contained file with no build step.
Demo data persists in `localStorage` per browser; use Settings → Reset demo data to restore the seed.

## Demo notes

Billing, email delivery, webhooks and the job worker are simulated and labelled as such.
Real auth, real Razorpay payments and real email need provider accounts/keys in a production deployment.

## Production architecture

Next.js + TypeScript frontend, Node.js REST APIs, PostgreSQL via Prisma (workspace_id tenant scoping),
Auth.js + RBAC, Redis + BullMQ queues, signed Razorpay/Stripe webhooks, LLM APIs with pgvector RAG,
Playwright/Jest tests, GitHub Actions CI, Vercel deploys.
