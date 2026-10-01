# HTML Coding Standards

> **Status:** 📋 Planned · **Owner:** _Unassigned_ · **Updated:** —

> This is a **stub**. Owning mentor: fill it in using the house style in **[How to Contribute](How-to-Contribute)**. Keep the principles — *explain the flow, show where each thing belongs, use ✅ good / ❌ bad examples*. The **[Ruby Coding Standards](Ruby-Coding-Standards)** page is the reference for depth and tone.

## 1. Purpose & Audience
What good, accessible, semantic HTML looks like on our team, for new joiners.

## 2. Where Does This Code Belong?
The separation of concerns: **structure (HTML)** vs **presentation (CSS)** vs **behavior (JavaScript)**. What belongs in markup vs what should move to [CSS](CSS-Coding-Standards) or [JavaScript](JavaScript-Coding-Standards).

## 3. Naming & Formatting
Indentation, attribute order, class naming, self-closing elements, lowercase tags/attributes.

## 4. Core Practices
Semantic elements over `<div>` soup, accessibility (ARIA, alt text, labels), forms, meta/SEO basics. For each "avoid X": ✅ / ❌ + where it should go instead.

## 5. Anti-Patterns & Code Smells
Inline styles, non-semantic markup, missing accessibility attributes, deeply nested divs — each with a before → after fix.

## 6. Tooling
HTMLHint, Prettier, and accessibility linting (e.g. axe). How to run them.

## 7. Testing
Accessibility checks and markup validation (W3C validator).

## 8. Code Review / PR Checklist
- [ ] Semantic, accessible markup
- [ ] No inline styles or behavior
- [ ] Validates and passes a11y checks

---
_See [How to Contribute](How-to-Contribute) for the full house style._
