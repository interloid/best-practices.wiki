# React Best Practices

> **Status:** 📋 Planned · **Owner:** _Unassigned_ · **Updated:** —

> This is a **stub**. Owning mentor: fill it in using the house style in **[How to Contribute](How-to-Contribute)**. Keep the principles — *explain the flow, show where each thing belongs, use ✅ good / ❌ bad examples*. The **[Ruby on Rails Development Standards](Ruby_on_Rails_Development_Standards)** page is the reference for a layered "where does code belong" guide.

Builds on the [JavaScript Coding Standards](JavaScript-Coding-Standards).

## 1. Purpose & Audience
What maintainable React looks like on our team.

## 2. Where Does This Code Belong?
The layering: **components (UI)** → **hooks (reusable logic)** → **services/API layer (data)** → **state management**. A decision table for "this code is X → it belongs in Y" (e.g. business logic out of components, data fetching into hooks/services).

## 3. Naming & Formatting
Component/file naming, folder structure, props naming.

## 4. Core Practices
Function components + hooks, lifting state, composition over prop drilling, keys in lists, controlled inputs, memoization when justified. For each "avoid X": ✅ / ❌ + where it should go instead.

## 5. Anti-Patterns & Code Smells
Business logic in components, prop drilling, giant components, misusing `useEffect`, derived state in state, inline functions causing re-renders — each with a before → after fix.

## 6. Tooling
ESLint (`eslint-plugin-react`, `react-hooks`), Prettier.

## 7. Testing
React Testing Library, behavior over implementation.

## 8. Code Review / PR Checklist
- [ ] Components focused; logic extracted to hooks/services
- [ ] `useEffect` dependencies correct and justified
- [ ] No business logic in the view layer

---
_See [How to Contribute](How-to-Contribute) for the full house style._
