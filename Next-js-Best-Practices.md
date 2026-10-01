# Next.js Best Practices

> **Status:** 📋 Planned · **Owner:** _Unassigned_ · **Updated:** —

> This is a **stub**. Owning mentor: fill it in using the house style in **[How to Contribute](How-to-Contribute)**. Keep the principles — *explain the flow, show where each thing belongs, use ✅ good / ❌ bad examples*. The **[Ruby on Rails Development Standards](Ruby_on_Rails_Development_Standards)** page is the reference for a layered "where does code belong" guide.

Builds on [React Best Practices](React-Best-Practices) and the [JavaScript Coding Standards](JavaScript-Coding-Standards).

## 1. Purpose & Audience
What maintainable Next.js applications look like on our team.

## 2. Where Does This Code Belong?
Server vs client: **Server Components / Client Components**, **server actions**, **route handlers / API routes**, **data fetching**, **middleware**. A decision table for where rendering, data access, and auth logic live.

## 3. Naming & Formatting
App Router conventions, file/folder structure, route organization.

## 4. Core Practices
Server-first data fetching, caching/revalidation, metadata/SEO, image/font optimization, environment variables, loading/error boundaries. For each "avoid X": ✅ / ❌ + where it should go instead.

## 5. Anti-Patterns & Code Smells
Client Components where server would do, leaking secrets to the client, fetching in the wrong layer, unbounded revalidation — each with a before → after fix.

## 6. Tooling
ESLint (`next/core-web-vitals`), Prettier.

## 7. Testing
Component, integration, and end-to-end (Playwright/Cypress).

## 8. Code Review / PR Checklist
- [ ] Correct Server/Client Component boundary
- [ ] No secrets exposed to the client
- [ ] Caching/revalidation is intentional

---
_See [How to Contribute](How-to-Contribute) for the full house style._
