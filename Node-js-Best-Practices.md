# Node.js Best Practices

> **Status:** 📋 Planned · **Owner:** _Unassigned_ · **Updated:** —

> This is a **stub**. Owning mentor: fill it in using the house style in **[How to Contribute](How-to-Contribute)**. Keep the principles — *explain the flow, show where each thing belongs, use ✅ good / ❌ bad examples*. The **[Ruby on Rails Development Standards](Ruby_on_Rails_Development_Standards)** page is the reference for a layered "where does code belong" guide.

Builds on the [JavaScript Coding Standards](JavaScript-Coding-Standards).

## 1. Purpose & Audience
What robust Node.js services look like on our team.

## 2. Where Does This Code Belong?
Layering: **routes/controllers** → **services (business logic)** → **data access** → **config**. Keeping controllers thin and business logic out of route handlers — the same flow as the Rails guide §3.2.

## 3. Naming & Formatting
Project structure, module layout, file naming.

## 4. Core Practices
async/await + error propagation, environment config, graceful shutdown, streaming large data, input validation, structured logging. For each "avoid X": ✅ / ❌ + where it should go instead.

## 5. Anti-Patterns & Code Smells
Business logic in route handlers, unhandled promise rejections, blocking the event loop, secrets in code, callback hell — each with a before → after fix.

## 6. Tooling
ESLint, Prettier. How to run them and where config lives.

## 7. Testing
Unit + integration tests, mocking external services.

## 8. Code Review / PR Checklist
- [ ] Thin handlers; logic in services
- [ ] Errors handled and logged
- [ ] No blocking operations on the event loop
- [ ] Secrets from environment/config

---
_See [How to Contribute](How-to-Contribute) for the full house style._
