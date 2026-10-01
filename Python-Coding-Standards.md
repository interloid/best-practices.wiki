# Python Coding Standards

> **Status:** 📋 Planned · **Owner:** _Unassigned_ · **Updated:** —

> This is a **stub**. Owning mentor: fill it in using the house style in **[How to Contribute](How-to-Contribute)**. Keep the principles — *explain the flow, show where each thing belongs, use ✅ good / ❌ bad examples*. The **[Ruby Coding Standards](Ruby-Coding-Standards)** page is the reference for depth and tone.

## 1. Purpose & Audience
What clean, idiomatic (PEP 8) Python looks like on our team.

## 2. Where Does This Code Belong?
Module/package structure — where functions, classes, constants, and entry points live. When to use a function vs class vs module vs dataclass. Keeping business logic out of scripts and framework glue.

## 3. Naming & Formatting
PEP 8 naming (`snake_case`, `PascalCase`, `UPPER_SNAKE`), imports order, line length, docstrings.

## 4. Core Practices
Type hints, f-strings, comprehensions, context managers, dataclasses, virtual environments, dependency pinning, `pathlib` over `os.path`. For each "avoid X": ✅ / ❌ + where it should go instead.

## 5. Anti-Patterns & Code Smells
Mutable default arguments, bare `except:`, wildcard imports, god modules, primitive obsession — each with a before → after fix.

## 6. Tooling
Ruff (lint), Black (format), mypy (types). How to run them and where config lives.

## 7. Testing
pytest, fixtures, coverage.

## 8. Code Review / PR Checklist
- [ ] Type hints on public functions
- [ ] No mutable default arguments
- [ ] Specific exceptions, not bare `except`
- [ ] Ruff/Black/mypy pass

---
_See [How to Contribute](How-to-Contribute) for the full house style._
