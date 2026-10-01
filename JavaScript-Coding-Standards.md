# JavaScript Coding Standards

> **Status:** 📋 Planned · **Owner:** _Unassigned_ · **Updated:** —

> This is a **stub**. Owning mentor: fill it in using the house style in **[How to Contribute](How-to-Contribute)**. Keep the principles — *explain the flow, show where each thing belongs, use ✅ good / ❌ bad examples*. The **[Ruby Coding Standards](Ruby-Coding-Standards)** page is the reference for depth and tone.

## 1. Purpose & Audience
What clean, modern JavaScript looks like on our team.

## 2. Where Does This Code Belong?
Module structure — where logic, constants, types, and side effects live. Separating pure functions from DOM/IO. This underpins [React](React-Best-Practices), [Next.js](Next-js-Best-Practices), [Node.js](Node-js-Best-Practices), and [NestJS](NestJS-Best-Practices).

## 3. Naming & Formatting
`camelCase`/`PascalCase`/`SCREAMING_SNAKE_CASE`, file naming, module layout, semicolons/quotes (per Prettier).

## 4. Core Practices
`const`/`let` over `var`, arrow functions, destructuring, async/await over callbacks, immutability, optional chaining, modules. For each "avoid X": ✅ / ❌ + where it should go instead.

## 5. Anti-Patterns & Code Smells
Mutating shared state, callback hell, `== ` vs `===`, floating promises, deep nesting, god functions — each with a before → after fix.

## 6. Tooling
ESLint, Prettier. How to run them and where config lives.

## 7. Testing
Unit testing (Jest/Vitest), mocking, coverage.

## 8. Code Review / PR Checklist
- [ ] No `var`; prefer `const`
- [ ] Promises awaited/handled
- [ ] No mutation of shared state
- [ ] ESLint passes

---
_See [How to Contribute](How-to-Contribute) for the full house style._
