# NestJS Best Practices

> **Status:** 📋 Planned · **Owner:** _Unassigned_ · **Updated:** —

> This is a **stub**. Owning mentor: fill it in using the house style in **[How to Contribute](How-to-Contribute)**. Keep the principles — *explain the flow, show where each thing belongs, use ✅ good / ❌ bad examples*. The **[Ruby on Rails Development Standards](Ruby_on_Rails_Development_Standards)** page is the reference for a layered "where does code belong" guide.

Builds on [Node.js Best Practices](Node-js-Best-Practices) and the [JavaScript Coding Standards](JavaScript-Coding-Standards).

## 1. Purpose & Audience
What idiomatic NestJS applications look like on our team.

## 2. Where Does This Code Belong?
The Nest layering: **controllers** → **services/providers** → **repositories** → **modules**, with **DTOs**, **pipes**, **guards**, **interceptors**, and **filters**. A decision table for which cross-cutting concern goes where.

## 3. Naming & Formatting
Module/provider naming, file structure, dependency injection conventions.

## 4. Core Practices
DI over manual instantiation, DTOs + validation pipes, guards for auth, interceptors for cross-cutting concerns, exception filters, config module. For each "avoid X": ✅ / ❌ + where it should go instead.

## 5. Anti-Patterns & Code Smells
Business logic in controllers, fat services, bypassing DI, validation in the wrong layer, circular dependencies — each with a before → after fix.

## 6. Tooling
ESLint, Prettier.

## 7. Testing
Unit tests with the Nest testing module, e2e tests.

## 8. Code Review / PR Checklist
- [ ] Thin controllers; logic in services
- [ ] DTOs validated via pipes
- [ ] Auth handled by guards
- [ ] Dependencies injected, not instantiated

---
_See [How to Contribute](How-to-Contribute) for the full house style._
