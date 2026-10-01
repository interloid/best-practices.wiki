# CSS Coding Standards

> **Status:** 📋 Planned · **Owner:** _Unassigned_ · **Updated:** —

> This is a **stub**. Owning mentor: fill it in using the house style in **[How to Contribute](How-to-Contribute)**. Keep the principles — *explain the flow, show where each thing belongs, use ✅ good / ❌ bad examples*. The **[Ruby Coding Standards](Ruby-Coding-Standards)** page is the reference for depth and tone.

## 1. Purpose & Audience
What maintainable, scalable CSS looks like on our team.

## 2. Where Does This Code Belong?
Methodology and layering — global vs component styles, tokens/variables vs values, utility vs semantic classes. What belongs in CSS vs inline in [HTML](HTML-Coding-Standards).

## 3. Naming & Formatting
Class naming methodology (BEM / utility-first), property order, nesting depth, indentation.

## 4. Core Practices
Variables/custom properties, responsive design, avoiding `!important`, specificity management, layout (flex/grid). For each "avoid X": ✅ / ❌ + where it should go instead.

## 5. Anti-Patterns & Code Smells
Magic numbers, deep specificity, `!important` overuse, duplicated values, dead styles — each with a before → after fix.

## 6. Tooling
Stylelint, Prettier. How to run them and where config lives.

## 7. Testing
Visual regression and responsive checks.

## 8. Code Review / PR Checklist
- [ ] Consistent naming methodology
- [ ] No unexplained magic numbers or `!important`
- [ ] Reuses tokens/variables

---
_See [How to Contribute](How-to-Contribute) for the full house style._
