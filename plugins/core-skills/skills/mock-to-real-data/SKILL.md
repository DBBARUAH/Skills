---
name: mock-to-real-data
description: Replace mocked, hardcoded, or localStorage-driven data in a web app with a typed data model, real API, and persistence. Use when a page or component reads from mock arrays, fixtures, or localStorage and needs to become production-ready, especially in Next.js + Prisma projects.
---

# Mock → Real Data

Work in this order, verifying each step before moving on.

## 1. Inventory
- Find the mock source (`grep` for mock arrays, `localStorage`, `fixtures`, `TODO`).
- List every consumer of that data and the exact shape each one reads.

## 2. Model
- Define or extend the schema (e.g. Prisma model) to cover the shape consumers need. Use enums for fixed sets, relations instead of duplicated strings, sensible indexes for lookups and filters.
- Create a migration; never edit already-applied migrations.

## 3. API
- Add a route/handler (e.g. Next.js App Router `app/api/.../route.ts` or a server action).
- Validate input (zod or equivalent). Enforce auth and role checks server-side; never trust the client for ownership.
- Return a typed DTO; don't leak internal fields.

## 4. Client
- Replace the mock with a fetch/server-component read. Handle loading, empty, and error states explicitly.
- Share one TypeScript type between API and UI.
- Migrate any useful existing localStorage data or note that it's dropped.

## 5. Verify
- Typecheck, lint, and run tests. Seed realistic data and load the page.
- Remove the mock and dead code once nothing imports it.

Report: what was replaced, schema changes, new endpoints, and anything still mocked.
