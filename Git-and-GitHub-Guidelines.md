# Git & GitHub Guidelines

> **Status:** ✅ Ready · **Owner:** Aravindhan · **Updated:** 2026-10-01

How we use Git and GitHub as a team — day-to-day workflow, and especially **how we raise, follow up on, review, and merge Pull Requests**. This is a *process* guide: it describes how we collaborate, so the structure is the collaboration flow rather than code layers.

The golden rule: **raising a PR is the start of a conversation, not the end of your task.** A PR is only "done" when it is reviewed, verified, and merged — and keeping it moving is *your* responsibility, not the reviewer's.

---

## 1. The Big Picture — The PR Lifecycle

Every change flows through the same path. Each step has an owner (👩‍💻 Author or 👀 Reviewer). Keep this picture in mind — the rest of the guide is just detail on each step.

```text
👩‍💻  1. Branch off an up-to-date base branch
👩‍💻  2. Commit small, focused, meaningful changes
👩‍💻  3. Pre-flight: self-review, only valid files, CI green, branch up to date
👩‍💻  4. Raise the PR  → full description + task link + screenshots + deployed URL
👩‍💻  5. Assign reviewer → then PING them (and in Teams for internal projects)
        ↓
👀  6. Reviewer: read code → check standards → verify on deployed URL → ask questions
👀  7. Reviewer: Approve  OR  Request changes (with detailed comments)
        ↓
👩‍💻  8. Author: reply to every comment ASAP; fix → reply "fixed/updated: <what>"
👩‍💻  9. Re-request review → repeat until approved
        ↓
👩‍💻/👀 10. Merge (CI green + approved + branch up to date) → delete branch
```

The two most common failures we want to kill: **a PR raised and then left sitting** (step 5), and **comments left unanswered** (step 8). Both are the author's job to prevent.

---

## 2. Git Basics & Daily Workflow

### 2.1 Branch Off an Up-to-Date Base

Always start from the latest base branch (usually `main`/`develop`).

```bash
git checkout main
git pull origin main
git checkout -b feature/employee-attendance
```

### 2.2 Branch Naming

Use a type prefix and a short, descriptive, kebab-case name.

✅ Good

```text
feature/employee-attendance
fix/payslip-rounding-error
chore/upgrade-rails-8
hotfix/login-500
```

❌ Bad

```text
mybranch
test
aravindhan-work
fix
```

Common prefixes: `feature/`, `fix/`, `hotfix/`, `chore/`, `refactor/`, `docs/`.

### 2.3 Commit Small and Often, With Meaningful Messages

One commit = one logical change. Write in the imperative mood; we follow **Conventional Commits**.

✅ Good

```text
feat: add attendance setup on employee creation
fix: correct payslip rounding for mid-month joiners
refactor: extract salary calculation into a service
```

❌ Bad

```text
update
fixed stuff
wip
asdf
changes as per review
```

Keep the subject under ~72 characters; add a body to explain *why* when it isn't obvious.

### 2.4 Keep Your Branch Up to Date With the Base

Before raising a PR (and again before merging), sync with the base branch so your PR reflects the real, current state and CI runs against the latest code.

```bash
git fetch origin
git rebase origin/main      # or: git merge origin/main (follow team convention)
```

A stale branch hides conflicts and can make a reviewer approve code that no longer integrates cleanly.

### 2.5 Never Force-Push Shared Branches Carelessly

If you must rewrite history on your own branch, use the safe form:

```bash
git push --force-with-lease
```

Never force-push `main` or a branch someone else is working on.

### 2.6 What NOT to Commit

❌ Never commit:

- Secrets, API keys, `.env`, credentials, tokens
- Large binaries, build artifacts, `node_modules/`, logs, `.DS_Store`
- Debug code (`binding.pry`, `console.log`, `byebug`, commented-out blocks)
- Unrelated or accidental files

Use `.gitignore`, and if a secret is ever committed, **rotate it immediately** and remove it from history — deleting it in a later commit is not enough.

---

## 3. Before You Raise a PR — Pre-Flight Checklist

Do this **before** asking anyone to review. A reviewer's time is expensive; don't spend it on things you could have caught yourself.

- [ ] **Self-review your own diff** on GitHub, line by line, as if you were the reviewer.
- [ ] **Only valid, intended files are committed** — no stray files, no debug code, no secrets. (`git status`, `git diff --staged`.)
- [ ] **All CI checks pass** (tests, linters, builds) — don't raise a PR with red CI expecting the reviewer to wait.
- [ ] **Branch is up to date** with the base branch (see §2.4).
- [ ] **Tests added/updated** for the change, and the full suite passes locally.
- [ ] **Linter/formatter clean** (e.g. RuboCop, ESLint, Prettier).
- [ ] The change actually **works on the deployed/staging environment**, not just on your machine.

> If CI is red or the branch is stale, it is **not ready for review**. Fix it first.

---

## 4. Raising a Pull Request

### 4.1 Title

Use a clear, Conventional-Commit-style title that says what the PR does.

✅ `feat: employee attendance setup on creation`
❌ `changes` / `PR for review` / `task done`

### 4.2 PR Description — Required Sections

A PR without a proper description wastes everyone's time. **Every PR must include:**

| Section | What goes here |
|---|---|
| **What is the issue / context** | The problem or requirement, and *why* this change is needed. |
| **What we fixed / did** | A plain-language summary of the fix or feature. |
| **What the changes contain** | The key changes — notable files, new objects, migrations, config. |
| **Task link** | Link to the task on the board (e.g. **ClickUp**: `Ref: <task_link>`). |
| **Screenshots / recording** | **Mandatory for any UI change** — screenshots, or a short screen recording showing the functionality/workflow. |
| **Deployed URL** | **Mandatory** — the deployed/staging URL where the reviewer can test the change. |
| **How to test** | Steps for the reviewer to reproduce/verify, including any data/credentials needed. |

> UI change with no screenshot, or any PR with no deployed URL, is incomplete — the reviewer should ask for it before reviewing.

### 4.3 PR Template (copy into `.github/pull_request_template.md`)

Dropping this file in the repo auto-fills every new PR with the required structure:

```markdown
## 🧩 Issue / Context
<!-- What problem does this solve? Why is it needed? -->

## ✅ What this PR does
<!-- Summary of the fix/feature in plain language -->

## 📝 Changes
<!-- Key changes: files, objects, migrations, config -->
-

## 🔗 Task
Ref: <clickup-task-link>

## 🖼️ Screenshots / Recording (required for UI changes)
<!-- Before/after images or a short screen recording of the workflow -->

## 🌐 Deployed URL (required)
<!-- Staging/preview URL for the reviewer to test -->

## 🧪 How to test
1.

## ☑️ Checklist
- [ ] Self-reviewed the diff
- [ ] Only intended files committed (no secrets/debug)
- [ ] CI is green
- [ ] Branch is up to date with the base
- [ ] Tests added/updated
```

### 4.4 Assign the Right Reviewer and Metadata

- Assign a reviewer (and yourself as assignee).
- Add labels and link the task/issue.
- Use a **Draft PR** if the work is still in progress and not yet ready for review.
- Keep PRs **small and focused** — a 2000-line PR cannot be reviewed well. Split large work into reviewable pieces.

---

## 5. After You Raise — Author Follow-Up Responsibilities

**This is where most PRs stall. Raising the PR is step one, not the finish line.**

### 5.1 Make Sure the Review Actually Happens

- Assigning a reviewer is **not enough**. If there's no response in a reasonable time, **ping them** to get the review moving.
- For **internal projects within the organisation**, after raising the PR, **ping the reviewer on Teams** asking them to review it. Don't assume they saw the GitHub notification.
- Follow up politely but persistently — a blocked PR blocks the task, the release, and sometimes other people.

### 5.2 Respond to Every Comment — ASAP

When comments come in, **you own the response**:

- **A question / request for clarification** → reply **as soon as possible** with the explanation. Don't leave reviewers waiting.
- **A requested change** → once you've applied the fix, **reply to that specific comment** saying what you did:

  ✅ `Fixed — extracted this into CreateEmployee service and added a spec.`
  ✅ `Updated — now scoping the query to current_organization.`
  ❌ *(silently pushing a commit with no reply)*

  Replying "fixed/updated" with *what* you changed lets the reviewer verify quickly instead of re-reading everything.

### 5.3 Re-Request Review and Keep It Moving

- After addressing comments, **re-request review** so the reviewer knows it's ready again.
- Keep the branch up to date with the base while the PR is open.
- Don't resolve a reviewer's conversation unless your team's convention allows it — usually the **reviewer** resolves once satisfied.

---

## 6. Reviewing a Pull Request — Reviewer Responsibilities

Reviewing is not a rubber stamp. Before you approve, you are vouching for this change. Work through these steps:

### 6.1 The Review Steps

1. **Read the code.** Understand what it does and whether it's correct.
2. **Check the coding-standard flow.** Does it follow our standards for that stack (naming, layering, "where does code belong", error handling)? Link the relevant guide if it doesn't.
3. **Verify the actual behaviour on the deployed URL.** Don't approve from the diff alone — test it. **If there are UI changes, verify them visually** against the screenshots/recording.
4. **Ask what they did.** Have the author walk through the approach where it isn't obvious.
5. **Ask the author to explain specific code.** If a piece isn't clear, ask them to explain it — this catches misunderstandings and spreads knowledge.
6. **Then, and only then, Approve.**

### 6.2 Use the Right Action: Comment vs Approve vs Request Changes

- **Approve** — you've verified it and it's good to merge.
- **Request changes** — use this (not a bare comment) when something **must** change before merge. Leaving blocking feedback as a plain comment lets the PR get merged with the issue unresolved.
- **Comment** — for non-blocking notes/questions.

### 6.3 Write Comments That Actually Help

Be **detailed and constructive** — don't just say something is wrong, explain *what* and *why*, and ideally *how*.

❌ Bad

```text
This is wrong.
Don't do this.
```

✅ Good

```text
This N+1 queries the departments table once per employee. Prefer
`Employee.includes(:department)` here — see the Rails guide §7.3.
```

Prefix the intent so the author knows what's blocking vs optional:

```text
blocking: this bypasses org scoping — security issue.
question: why do we need this extra callback?
nit: tiny naming suggestion, non-blocking.
```

Use GitHub's **suggestion** blocks for small concrete fixes, and **re-review promptly** after the author pushes changes.

---

## 7. Merging & After Merge

Before merging, confirm:

- [ ] Required **approval(s)** received.
- [ ] **CI is green.**
- [ ] Branch is **up to date** with the base.
- [ ] All review conversations are resolved.

Then:

- Follow the team's **merge strategy** (squash / merge commit / rebase — be consistent per repo).
- **Delete the branch** after merge.
- Don't merge your own PR without approval, and don't merge someone else's work-in-progress.

---

## 8. Tooling & Automation

Automate the rules so they don't rely on memory:

- **`.github/pull_request_template.md`** — the PR template from §4.3.
- **Branch protection** — require approvals + green CI before merge; block direct pushes to `main`.
- **`CODEOWNERS`** — auto-request the right reviewers.
- **CI** — run tests, linters, and builds on every PR.
- **commitlint + husky / pre-commit hooks** — enforce Conventional Commits and run linters before commit.
- **`.gitignore`** — keep secrets and junk out of the repo.

---

## 9. Quick Reference

### 👩‍💻 Author checklist
- [ ] Branched off an up-to-date base; branch named by convention
- [ ] Small, focused commits with Conventional-Commit messages
- [ ] Self-reviewed; only valid files; no secrets/debug
- [ ] CI green; branch up to date
- [ ] PR description complete: issue, what/why, changes, **task link**, **screenshots (UI)**, **deployed URL**, how to test
- [ ] Reviewer assigned **and pinged** (Teams for internal projects)
- [ ] Replied to every comment ASAP; "fixed/updated: <what>" on each change
- [ ] Re-requested review after changes

### 👀 Reviewer checklist
- [ ] Read and understood the code
- [ ] Checked coding-standard flow for the stack
- [ ] Verified behaviour on the **deployed URL** (and UI visually)
- [ ] Asked the author what/why where unclear
- [ ] Left **detailed** comments; used **Request changes** for blocking issues
- [ ] Re-reviewed promptly after updates, then Approved

---
_See [How to Contribute](How-to-Contribute) for the wiki house style._
