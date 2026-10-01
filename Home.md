# Best Practices Wiki

A living reference of coding standards, conventions, and best practices for our projects.

## Contents

### Ruby

- **[Ruby Coding Standards](Ruby-Coding-Standards)** — naming, formatting, language idioms, OO design, code smells, refactoring, and tooling for plain Ruby.

### Ruby on Rails

- **[Ruby on Rails Development Standards](Ruby_on_Rails_Development_Standards)** — Rails conventions, MVC responsibilities, ActiveRecord, security, performance, caching, testing, background jobs, and operations.

## Start Here — "Where Does My Code Belong?"

New to the codebase? These two flow guides explain *where each kind of code should live* and tie all the individual rules together:

- **Ruby:** [Where Does This Logic Belong?](Ruby-Coding-Standards#where-does-this-logic-belong-ruby) — method vs class vs module vs value object vs service.
- **Rails:** [Where Does This Code Belong? (The Golden Rule)](Ruby_on_Rails_Development_Standards#32-where-does-this-code-belong-the-golden-rule) — Controller → Service → Model → View → Helper/Presenter, with a decision table.

Every "keep X out of Y" rule in the pages points back to these guides and shows *where the code should go instead*, with a corrected example.

## How to Use

- Start with the **Ruby Coding Standards** for language-level style and design.
- Move to the **Rails Development Standards** for framework-specific practices.
- When a rule says "don't put this here," follow its link to see **where it belongs** and the fixed example.
- Each page ends with a **code review / pull request checklist** — use it before opening a PR.

## Contributing

- Keep guidance practical and backed by a short rationale.
- Prefer showing a ✅ good and ❌ bad example over prose.
- When a rule has exceptions, say so — these are guidelines, not absolute laws.
