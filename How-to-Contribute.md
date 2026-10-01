# How to Contribute a Standards Guide

This page defines the **house style** every guide in this wiki should follow. The aim is that all domains — HTML, Ruby, React, Python, whatever — *read the same way*, so a developer moving between guides always knows what to expect.

Use the **[Ruby Coding Standards](Ruby-Coding-Standards)** and **[Ruby on Rails Development Standards](Ruby_on_Rails_Development_Standards)** pages as the reference example of the depth and tone we want.

---

## The Philosophy — Teach the Flow, Not a List of Rules

Our audience is **freshers and new joiners**. A rule stated in isolation ("keep business logic out of views") leaves a beginner asking *"then where does it go?"* A good guide always closes that loop.

Three principles, applied to every rule:

1. **Connect the concepts.** Explain how the pieces relate and the flow between them — don't list disconnected do's and don'ts. Cross-link related sections.
2. **Always say where the code goes.** For every *"avoid X"* / *"don't do Y"*, name the correct destination (which layer, object, file, or pattern) **and show the corrected example living there** — not just the bad example.
3. **Show, don't just tell.** Prefer a ✅ good / ❌ bad code pair over paragraphs of prose.

> Rule of thumb for any rule you write: *bad example → why it hurts → where it should go instead → corrected example.*

---

## Page Naming Convention

- Use hyphens, Title Case: `JavaScript-Coding-Standards.md`, `React-Best-Practices.md`.
- "Coding Standards" for language style guides; "Best Practices" for framework/library guides; "Guidelines" for process guides.
- The filename (without `.md`) is the wiki link target, e.g. `[React](React-Best-Practices)`.

## Register Your Guide

1. On the **[Home](Home)** page, add your name to the **Owner** column for your domain and set **Status** to 🚧 In progress (then ✅ Ready when complete).
2. Add your page to the **[_Sidebar](_Sidebar)** if it is a new domain.

---

## Standard Page Template

Every coding/best-practices guide should include these sections (adapt as needed). Copy this skeleton into your stub to start:

```markdown
# <Domain> <Coding Standards | Best Practices>

> **Status:** 🚧 In progress · **Owner:** <you> · **Updated:** <date>

## 1. Purpose & Audience
Who this is for and what "good" looks like on our team.

## 2. Where Does This Code Belong?
The flow / layering for this domain. A diagram or decision table mapping
"what kind of code is this?" → "where it lives". Later rules link back here.

## 3. Naming & Formatting
Naming conventions, indentation, file organization. Point to the
formatter/linter config in the repo.

## 4. Core Practices
The main rules. For every "avoid X": ✅ good / ❌ bad + WHERE it should go.

## 5. Anti-Patterns & Code Smells
Common mistakes, each with a before → after fix.

## 6. Tooling
The linter/formatter/analyzer for this stack and how to run it.

## 7. Testing
How we test code in this domain.

## 8. Code Review / PR Checklist
- [ ] ...
```

---

## Quality Bar Before Flipping to ✅ Ready

- [ ] Starts with a *"Where does this code belong?"* flow guide.
- [ ] Every "avoid X" rule names the destination and shows a corrected example.
- [ ] Rules are cross-linked, not isolated.
- [ ] Examples use ✅ / ❌ and are consistent (e.g. one quote style, one casing style).
- [ ] Ends with a code review / PR checklist.
- [ ] Tooling (linter/formatter) is documented.
