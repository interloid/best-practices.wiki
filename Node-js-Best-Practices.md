# Node.js Best Practices

## Purpose

This document defines the coding standards and development practices to follow when building and maintaining Node.js backend applications (REST APIs built with Express and **TypeScript**, organized into feature modules).

The purpose of these standards is to keep the codebase:

- Readable
- Consistent
- Maintainable
- Secure
- Testable
- Performant
- Easy to review

These guidelines are intended for all developers working on the project, including developers who are new to Node.js and TypeScript.

> **Stack assumed in examples:** Node.js LTS, **TypeScript (strict mode)**, Express 5, ES Modules, Prisma (database), Zod (validation), Pino (logging), BullMQ (background jobs), Vitest + Supertest (testing). If your project uses a different library (Sequelize, Joi, Winston, Jest…), the **rules and the layering stay the same** — only the syntax changes.

---

## How to Use This Guide

These standards are organized from basic TypeScript practices to Node-specific application practices.

Recommended learning order:

```text
Where Does This Code Belong?  (read this first)
        ↓
Modular Project Structure
        ↓
TypeScript Rules
        ↓
Naming & Formatting
        ↓
Routes and Controllers
        ↓
Validation
        ↓
Services (Business Logic)
        ↓
Repositories and Database
        ↓
Async Code and the Event Loop
        ↓
Error Handling and Logging
        ↓
Background Jobs
        ↓
Configuration and Secrets
        ↓
Security
        ↓
API Response Structure
        ↓
Tooling
        ↓
Testing
        ↓
Pull Request Checklist
```

---

## Guideline Levels

| Level                | Meaning                                   |
| -------------------- | ----------------------------------------- |
| **MUST**             | Required project standard                 |
| **SHOULD**           | Recommended practice                      |
| **AVOID**            | Pattern that should generally not be used |
| **WHEN APPROPRIATE** | Use when the situation justifies it       |

---

# 1. Purpose & Audience

This guide is for freshers and new joiners writing backend code in Node.js.

"Good" Node.js code on our team means:

- All code is written in **TypeScript** with strict type checking (Section 3.1).
- Every feature lives in its own **module**, and every piece of code lives in a **predictable layer** inside it (Section 2), so you always know where to look.
- Async code is **readable** (`async`/`await`) and **never blocks the event loop** (Sections 4.6, 4.7).
- Errors are **never swallowed** — they flow to one central error handler (Section 4.8).
- Input is **validated at the edge** and **never trusted** (Sections 4.3, 4.13).
- Every API returns the **same response structure** for success and failure (Section 4.14).
- Behavior is **covered by tests** that run offline (Section 7).

---

# 2. Where Does This Code Belong? (The Golden Rule)

Most rules in this document answer one question:

> **"I have some code — where should it live?"**

Express does **not** enforce a project structure — it lets you put code anywhere. If we don't agree on one, every developer invents their own, and the codebase becomes impossible to navigate. We use a **modular, feature-based structure** (similar to NestJS modules): each business feature gets its own folder containing all of its layers. This section is the map. Every "keep X out of Y" rule later in this guide points back here.

## 2.1 The Request Flow

Inside a module, each layer has **one job**:

```text
Route            →  Maps an HTTP method + URL to middleware and a controller   (Section 4.1)
   ↓
Middleware       →  Cross-cutting checks: auth, validation, rate limiting      (Sections 4.3, 4.13)
   ↓
Controller       →  Reads req, calls ONE service function, sends res.          (Section 4.2)
   ↓                 NO business rules. NO database calls.
Service          →  The business workflow and decision logic                   (Section 4.4)
   ↓
Repository       →  All database access for this module's entity               (Section 4.5)
   ↓
Database (Prisma)
```

Going back out to the client:

```text
Service result   →  Serializer → sendSuccess()   (shape the JSON, hide private fields)  (Section 4.14)
Any thrown error →  Central error-handling middleware → error response                (Sections 4.8, 4.14)
```

Slow work (emails, PDFs, external APIs, large imports) branches off into **Background Jobs** (Section 4.10).

## 2.2 Decision Table — "What kind of code is this?"

`<name>` is the module name, e.g. `employee`.

| If the code...                                           | It belongs in a...             | Location                                             | Section   |
| -------------------------------------------------------- | ------------------------------ | ---------------------------------------------------- | --------- |
| Maps a URL to a handler                                  | **Route**                      | `modules/<name>/<name>.routes.ts`                    | 4.1       |
| Reads `req`, calls a service, sends `res`                | **Controller**                 | `modules/<name>/<name>.controller.ts`                | 4.2       |
| Defines the shape of valid input (and its inferred type) | **Validation schema**          | `modules/<name>/<name>.validator.ts`                 | 4.3       |
| Is a business rule or multi-step workflow                | **Service**                    | `modules/<name>/<name>.service.ts`                   | 4.4       |
| Talks to the database                                    | **Repository**                 | `modules/<name>/<name>.repository.ts`                | 4.5       |
| Decides which fields go into the JSON response           | **Serializer**                 | `modules/<name>/<name>.serializer.ts`                | 4.14      |
| Is a TypeScript type used only by this module            | **Types**                      | `modules/<name>/<name>.types.ts`                     | 3.1       |
| Is a fixed set of values (statuses, types)               | **Constants**                  | `modules/<name>/<name>.constants.ts`                 | 3.8       |
| Is slow or can happen after the response                 | **Queue + worker**             | `modules/<name>/<name>.queue.ts`, `<name>.worker.ts` | 4.10      |
| Checks auth, validates, rate-limits — for many modules   | **Shared middleware**          | `common/middlewares/`                                | 4.3, 4.13 |
| Builds the success response                              | **Response helper**            | `common/utils/response.ts`                           | 4.14      |
| Is a type shared by all modules (API response shapes)    | **Shared types**               | `common/types/`                                      | 4.14      |
| Represents a known failure (not found, conflict)         | **Error class**                | `common/errors/`                                     | 4.8       |
| Is a small, pure helper with no business meaning         | **Utility**                    | `common/utils/`                                      | 3.12      |
| Reads environment variables                              | **Config module**              | `config/`                                            | 4.11      |
| Parses a multipart file upload                           | **Upload middleware (Multer)** | `common/middlewares/upload.ts`                       | 4.16      |
| Talks to cloud storage (upload, signed URL, delete)      | **Storage service**            | `common/storage/`                                    | 4.16      |
| Signs and verifies JWTs                                  | **Token service**              | `modules/auth/token.service.ts`                      | 4.13      |
| Limits how often a route can be called                   | **Rate limiter**               | `common/middlewares/rate-limit.ts`                   | 4.8       |
| Documents a module's endpoints (OpenAPI / Swagger)       | **API docs**                   | `modules/<name>/<name>.docs.ts`                      | 4.17      |
| Builds and serves the OpenAPI document                   | **Docs setup**                 | `docs/`                                              | 4.17      |

## 2.3 The Mental Test

Before writing a line, ask: _"What is this line's job?"_ and _"Which feature does it belong to?"_

- **"Decide something about the business"** → that module's service, never a controller or route.
- **"Read or write the database"** → that module's repository.
- **"Check the request is allowed / well-formed"** → shared middleware + the module's validation schema.
- **"Decide what the client sees"** → that module's serializer + `sendSuccess`.
- **"Something slow the user shouldn't wait for"** → that module's queue and worker.
- **"Used by several modules and has no business meaning"** → `common/`.

## 2.4 Modular Project Structure

```text
src/
├── app.ts                       # Builds the Express app, registers module routes (no listen)
├── server.ts                    # Starts the HTTP server, handles shutdown
├── worker.ts                    # Starts background job workers (separate process)
├── types/
│   └── express.d.ts             # Adds req.user to Express's Request type
├── config/
│   ├── index.ts                 # Validated configuration (Section 4.11)
│   └── redis.ts
├── db/
│   └── client.ts                # Prisma client
├── common/                      # Shared code with NO business meaning
│   ├── errors/
│   │   └── app-error.ts
│   ├── middlewares/
│   │   ├── authenticate.ts
│   │   ├── authorize.ts
│   │   ├── validate.ts
│   │   ├── not-found.ts
│   │   └── error-handler.ts
│   ├── storage/
│   │   ├── storage.service.ts       # Cloud storage calls (Section 4.16)
│   │   └── storage.types.ts
│   ├── types/
│   │   └── api-response.ts      # Success / error response shapes (Section 4.14)
│   ├── validators/
│   │   ├── pagination.validator.ts
│   │   └── params.validator.ts
│   └── utils/
│       ├── logger.ts
│       └── response.ts          # sendSuccess / sendError (Section 4.14)
└── modules/
    ├── employee/
    │   ├── index.ts             # Public API of the module
    │   ├── employee.routes.ts
    │   ├── employee.controller.ts
    │   ├── employee.validator.ts
    │   ├── employee.service.ts
    │   ├── employee.repository.ts
    │   ├── employee.serializer.ts
    │   ├── employee.types.ts
    │   ├── employee.constants.ts
    │   ├── employee.queue.ts
    │   ├── employee.worker.ts
    │   ├── employee.docs.ts
    │   └── employee.service.test.ts
    ├── salary/
    ├── department/
    └── auth/
tests/
├── factories/                   # Test data builders (Section 7.2)
├── helpers/
├── integration/                 # API tests through the Express app (Section 7.5)
├── e2e/                         # Full user journeys against the running system (Section 7.6)
└── performance/                 # k6 load tests (Section 7.7)
vitest.config.ts                 # Unit + integration tests
vitest.e2e.config.ts             # E2E tests
docker-compose.e2e.yml           # Full stack for E2E tests

```

**MUST:** Keep `app.ts` (builds the app) separate from `server.ts` (starts listening). This lets tests import the app without opening a port (Section 7.3).

**MUST:** Every file inside a module is named `<module>.<layer>.ts`, so you can tell what a file is from its name alone.

> **Why do imports end in `.js` when the files are `.ts`?** We use Node's native ES Modules (`"module": "NodeNext"`). TypeScript compiles `employee.service.ts` to `employee.service.js`, and Node needs the real runtime filename in the import. So you write `import { x } from './employee.service.js'` even though the source file is `.ts`. This is correct and required.

## 2.5 Module Rules

### One Module = One Business Feature

A module owns **everything** for one feature: its routes, rules, queries, types, responses, and jobs. To understand "how employees work", a developer opens one folder.

❌ Bad — one feature spread across the whole project:

```text
src/controllers/employee.controller.ts
src/services/employee.service.ts
src/repositories/employee.repository.ts
src/validators/employee.validator.ts
```

✅ Good — one feature, one folder:

```text
src/modules/employee/employee.controller.ts
src/modules/employee/employee.service.ts
src/modules/employee/employee.repository.ts
src/modules/employee/employee.validator.ts
```

### Each Module Has a Public API (`index.ts`)

`index.ts` exports only what other parts of the app are allowed to use — usually the router, the service, and public types.

```ts
// src/modules/employee/index.ts
export { default as employeeRoutes } from "./employee.routes.js";
export * as employeeService from "./employee.service.js";
export type { EmployeeResponse } from "./employee.types.js";
```

```ts
// src/app.ts
import { employeeRoutes } from "./modules/employee/index.js";
import { salaryRoutes } from "./modules/salary/index.js";

app.use("/api/v1/employees", employeeRoutes);
app.use("/api/v1/salaries", salaryRoutes);
```

### Never Reach Into Another Module's Internals

❌ Bad — the employee module uses the salary module's repository directly:

```ts
// src/modules/employee/employee.service.ts
import * as salaryRepository from "../salary/salary.repository.js";

await salaryRepository.create({ employeeId: employee.id });
```

Why it hurts: the salary module's business rules (default pay structure, validations) are skipped, and the salary team can't change their repository without breaking the employee module.

Where does it go instead? Call the other module's **service** through its **public `index.ts`**:

✅ Good

```ts
// src/modules/employee/employee.service.ts
import { salaryService } from "../salary/index.js";

await salaryService.createForEmployee(employee.id, tx);
```

**Rule:** A module may import another module **only from its `index.ts`** — never its repository, controller, or internal files.

### Avoid Circular Dependencies

If `employee` imports `salary` and `salary` imports `employee`, the modules are too tangled. Fix it by one of:

- Moving the shared logic into the module that **owns** that data.
- Triggering the second step with a **background job** or event (Section 4.10) instead of a direct call.

### What Goes in `common/`

Only code that is **used by several modules** and has **no business meaning**: middlewares, error classes, response helpers, logger, pagination schema. If code mentions employees, salaries, or any business concept, it belongs in a module — not `common/`.

---

# 3. TypeScript, Naming & Formatting

Formatting rules are enforced automatically by **Prettier** and **ESLint**, and types by the **TypeScript compiler** (Section 6). Don't argue about formatting in code review — run the tools.

## 3.1 Use TypeScript, Not JavaScript

**MUST:** All backend code is written in **TypeScript** with `"strict": true` (Section 6.1). New `.js` files are not accepted in `src/`.

Why: TypeScript catches mistakes — misspelled fields, missing arguments, possibly-`undefined` values — **while you type**, instead of in production.

❌ Bad — JavaScript: the typo `allowance` silently produces `NaN` at runtime.

```js
export const calculateNetSalary = (salary) =>
  salary.basicSalaryCents + salary.allowanceCents - salary.deductionsCents;
```

✅ Good — TypeScript: the same typo is a compile error.

```ts
interface SalaryComponents {
  basicSalaryCents: number;
  allowancesCents: number;
  deductionsCents: number;
}

export const calculateNetSalary = (salary: SalaryComponents): number =>
  salary.basicSalaryCents + salary.allowancesCents - salary.deductionsCents;
```

### Never Use `any`

**MUST NOT:** Use `any`. It turns off type checking for everything it touches.

❌ Bad

```ts
const parseWebhook = (payload: any) => payload.data.employee.id;
```

Where does it go instead? Use `unknown` and **check** the value — usually with a Zod schema (Section 4.3):

✅ Good

```ts
const webhookSchema = z.object({
  data: z.object({ employee: z.object({ id: z.number() }) }),
});

const parseWebhook = (payload: unknown): number =>
  webhookSchema.parse(payload).data.employee.id;
```

In `catch` blocks, the error is `unknown` — check it before using it:

```ts
try {
  await paymentClient.charge(order);
} catch (err: unknown) {
  if (err instanceof PaymentTimeoutError) {
    throw new ServiceUnavailableError("Payment provider is not responding");
  }

  throw err;
}
```

### Type Exported Functions Explicitly

**MUST:** Exported functions declare their **parameter types and return type**. Local variables can be inferred.

✅ Good

```ts
export const getEmployee = async (id: number, currentUser: AuthUser): Promise<Employee> => {
  const employee = await employeeRepository.findById(id, currentUser.organizationId);   // inferred
  ...
};
```

The signature is the contract other modules rely on — making it explicit stops accidental changes.

### Never Write the Same Type Twice

❌ Bad — a hand-written interface that must be kept in sync with the schema and the database:

```ts
interface CreateEmployeeInput {
  name: string;
  email: string;
  departmentId: number;
}
```

Where does it go instead? **Derive** types from their source of truth:

| Type of data             | Source of truth                             | How to get the type                              |
| ------------------------ | ------------------------------------------- | ------------------------------------------------ |
| Request input            | Zod schema in `<name>.validator.ts`         | `z.infer<typeof createEmployeeSchema>`           |
| Database records         | Prisma schema                               | `import type { Employee } from '@prisma/client'` |
| API response             | Serializer return type in `<name>.types.ts` | `EmployeeResponse` interface                     |
| Shared response envelope | `common/types/api-response.ts`              | `SuccessResponse<T>`, `ErrorResponse`            |

✅ Good

```ts
// src/modules/employee/employee.validator.ts
export const createEmployeeSchema = z.object({ ... });

export type CreateEmployeeInput = z.infer<typeof createEmployeeSchema>;
```

### Avoid `as` and `!`

`as` (type assertion) and `!` (non-null assertion) tell the compiler "trust me" — and hide real bugs.

❌ Bad

```ts
const employee = await employeeRepository.findById(id, orgId);

return employee!.name; // crashes if not found

const input = req.body as CreateEmployeeInput; // nothing actually checked it
```

✅ Good — **prove** the type with a check or validation instead:

```ts
const employee = await employeeRepository.findById(id, orgId);

if (!employee) {
  throw new NotFoundError("Employee not found");
}

return employee.name; // TypeScript now knows it's not null
```

Request bodies are proven by the `validate` middleware (Section 4.3). `as` is acceptable only in test data and in rare, commented cases.

### Other TypeScript Rules

- **SHOULD:** Use `interface` for object shapes and `type` for unions and derived types (`type EmployeeStatus = 'active' | 'terminated'`).
- **MUST:** Type names are `PascalCase` with no `I` prefix — `EmployeeResponse`, not `IEmployeeResponse`.
- **MUST:** Use `import type { ... }` for imports used only as types (enforced by ESLint).
- **SHOULD:** Put types used only inside a module in `<name>.types.ts`; types shared across modules in `common/types/`.

### Typing `req.user`

The `authenticate` middleware adds `req.user`. Tell TypeScript about it once:

```ts
// src/types/express.d.ts
import type { AuthUser } from "../modules/auth/auth.types.js";

declare global {
  namespace Express {
    interface Request {
      user: AuthUser; // set by authenticate middleware on protected routes
    }
  }
}

export {};
```

```ts
// src/modules/auth/auth.types.ts
export type UserRole = "admin" | "hr_manager" | "employee";

export interface AuthUser {
  id: number;
  organizationId: number;
  role: UserRole;
}
```

---

## 3.2 Indentation and Style

**MUST:** Two spaces, single quotes, semicolons, trailing commas in multi-line literals.

✅ Good

```ts
const employee = {
  name: "Asha",
  status: "active",
};
```

❌ Bad

```ts
const employee = {
  name: "Asha",
  status: "active",
};
```

These are set in `.prettierrc` (Section 6.3), so Prettier fixes them for you on save.

---

## 3.3 `const` and `let`, Never `var`

**MUST:** Use `const` by default. Use `let` only when the variable is reassigned. Never use `var`.

❌ Bad

```ts
var total = 0;
var employees = await employeeRepository.findAll();
```

✅ Good

```ts
const employees = await employeeRepository.findAll();
let totalCents = 0;

for (const employee of employees) {
  totalCents += employee.salaryCents;
}
```

`var` is function-scoped and hoisted, which causes subtle bugs. `const` tells the reader "this never changes".

---

## 3.4 Strict Equality

**MUST:** Use `===` and `!==`. Never `==` or `!=`.

❌ Bad

```ts
if (status == 0) {
} // '0' == 0 is true, '' == 0 is true
```

✅ Good

```ts
if (status === 0) {
}
```

Better still: let the validation schema convert and check types before the controller runs (Section 4.3).

---

## 3.5 Naming Conventions

| Thing                            | Convention                                                          | Example                                                 |
| -------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------- |
| Variables, functions             | `camelCase`                                                         | `employeeCount`, `createEmployee`                       |
| Classes, error types             | `PascalCase`                                                        | `NotFoundError`, `ConflictError`                        |
| Interfaces, types                | `PascalCase`, no `I` prefix                                         | `EmployeeResponse`, `AuthUser`                          |
| Constants                        | `UPPER_SNAKE_CASE`                                                  | `MAX_PAGE_SIZE`                                         |
| Module folders                   | singular `kebab-case`                                               | `employee/`, `leave-request/`                           |
| Files inside a module            | `<module>.<layer>.ts`                                               | `employee.controller.ts`, `leave-request.service.ts`    |
| Files in `common/`               | `kebab-case`                                                        | `error-handler.ts`, `app-error.ts`                      |
| Booleans                         | `is` / `has` / `can` prefix                                         | `isActive`, `hasAccess`, `canEdit`                      |
| Database columns (Prisma models) | `camelCase` in code                                                 | `joiningDate`                                           |
| Test files                       | `<file>.test.ts` **or** `<file>.spec.ts` — one style per repository | `employee.service.test.ts` / `employee.service.spec.ts` |

✅ Good

```ts
const activeEmployeeCount =
  await employeeRepository.countActive(organizationId);
const isEligible = employee.status === EMPLOYEE_STATUS.ACTIVE;
```

❌ Bad

```ts
const aec = await employeeRepository.countActive(organizationId);
const flag = employee.status === "active";
```

---

## 3.6 Function Naming

**SHOULD:** Functions start with a verb that says what they do.

✅ Good: `createEmployee`, `calculateNetSalary`, `findByEmail`, `sendWelcomeEmail`

❌ Bad: `employee`, `data`, `handle`, `process`, `doStuff`

---

## 3.7 Avoid Magic Values

❌ Bad

```ts
if (retryCount > 3) {
}
```

Where does the value go instead? Into a **named constant** in the module that owns it (`<module>.constants.ts` or the top of the file), or in `config/` if it varies by environment (Section 4.11).

✅ Good

```ts
// src/modules/payment/payment.service.ts
const MAX_RETRY_COUNT = 3;

if (retryCount > MAX_RETRY_COUNT) {
}
```

---

## 3.8 Constants for Fixed Sets of Values

**SHOULD:** Define fixed sets of values once with `as const`, derive the type from them, and import both.

❌ Bad — the string `'active'` is typed by hand in 20 files.

```ts
if (employee.status === "actve") {
} // typo
```

✅ Good

```ts
// src/modules/employee/employee.constants.ts
export const EMPLOYEE_STATUS = {
  PRE_JOINING: "pre_joining",
  ACTIVE: "active",
  TERMINATED: "terminated",
} as const;

export type EmployeeStatus =
  (typeof EMPLOYEE_STATUS)[keyof typeof EMPLOYEE_STATUS];
```

```ts
if (employee.status === EMPLOYEE_STATUS.ACTIVE) {
}
```

If you use Prisma, prefer a Prisma `enum` in the schema — the database enforces it and Prisma generates the TypeScript type for you.

---

## 3.9 Blank Lines and Function Size

**SHOULD:** Separate logical steps inside a function with one blank line. Never use multiple consecutive blank lines.

```ts
export const createEmployee = async (
  input: CreateEmployeeInput,
  currentUser: AuthUser,
): Promise<Employee> => {
  await ensureEmailIsUnique(input.email, currentUser.organizationId);

  const employee = await employeeRepository.create({
    ...input,
    organizationId: currentUser.organizationId,
  });

  await welcomeEmailQueue.add("send", { employeeId: employee.id });

  return employee;
};
```

The reader sees the workflow: **check → create → queue email → return**.

If a function needs scrolling, it is doing too much — split it into smaller named functions.

---

## 3.10 Comments

Comments explain **why**, not **what**. Types already explain _what_ a value is — don't repeat them in comments.

❌ Bad

```ts
// Find the employee
const employee = await employeeRepository.findById(id, orgId);
```

✅ Good

```ts
// Pre-joining employees may be edited until their joining date,
// so attendance setup uses joiningDate instead of createdAt.
const attendanceStartDate = employee.joiningDate;
```

---

## 3.11 No Commented-Out Code, No Leftover `console.log`

**AVOID:** Commented-out code and debug `console.log` in committed code.

❌ Bad

```ts
// await sendSms(employee.phone);
console.log("here", employee);
```

Where does it go instead? Old code lives in **Git history**. Diagnostic output goes through the **logger** (Section 4.9). ESLint's `no-console` rule (Section 6.2) catches leftovers.

Use `TODO` / `FIXME` only with a reason or ticket:

```ts
// TODO(HR-142): Move PDF generation to a background job.
```

---

## 3.12 Utilities Must Be Small and Pure

`common/utils/` is for small, generic helpers with **no business meaning** (e.g. `toCents`, `sleep`, `chunk`).

❌ Bad — business logic hidden in a "util":

```ts
// src/common/utils/helpers.ts
export const processEmployee = async (employee: Employee) => {
  /* 200 lines of payroll rules */
};
```

Where does it go instead? Business logic belongs in the **service of the module that owns it** (Sections 2.5, 4.4). Avoid generic files like `helpers.ts`, `common.ts`, or `misc.ts` — they become dumping grounds.

---

# 4. Core Practices

## 4.1 Routes

### Prefer RESTful, Versioned Routes

✅ Good

```ts
// src/modules/employee/employee.routes.ts
import { Router } from "express";
import * as employeeController from "./employee.controller.js";
import {
  createEmployeeSchema,
  updateEmployeeSchema,
} from "./employee.validator.js";
import { authenticate } from "../../common/middlewares/authenticate.js";
import { validate } from "../../common/middlewares/validate.js";

const router = Router();

router.use(authenticate);

router.get("/", employeeController.list);
router.get("/:id", employeeController.show);
router.post("/", validate(createEmployeeSchema), employeeController.create);
router.patch("/:id", validate(updateEmployeeSchema), employeeController.update);
router.delete("/:id", employeeController.remove);

export default router;
```

The module's router is registered in `app.ts` through the module's `index.ts` (Section 2.5).

❌ Bad

```ts
app.get('/getAllEmployees', ...);
app.post('/createEmployee', ...);
app.post('/updateEmployee', ...);
```

**MUST:** Routes only wire things together. No logic, no database calls, no inline handlers longer than one line. The logic goes to the **controller** (Section 4.2) and **service** (Section 4.4).

**MUST:** Prefix APIs with a version (`/api/v1`) so breaking changes can ship as `/api/v2` without breaking existing clients.

---

## 4.2 Controllers — Keep Them Thin

A controller has exactly three jobs: **read the request → call one service function → send the response.**

❌ Bad — the controller does everything:

```ts
export const create = async (req: Request, res: Response) => {
  const { name, email, salary } = req.body;

  if (!email || !email.includes("@")) {
    return res.status(400).json({ message: "Invalid email" });
  }

  const existing = await prisma.employee.findFirst({ where: { email } });

  if (existing) {
    return res.status(409).json({ msg: "Email exists" });
  }

  const employee = await prisma.employee.create({
    data: { name, email, salary },
  });
  await prisma.salary.create({ data: { employeeId: employee.id } });
  await sendWelcomeEmail(employee.email);

  res.status(201).json(employee);
};
```

Why it hurts: validation, business rules, database access, email sending, and response shaping are all tangled together. It can't be reused (e.g. from a CSV import), and it can't be tested without HTTP and a database. It writes directly to another module's table (`salary`), leaks every database column to the client, and every response has a different shape (`message` vs `msg`).

Where does each piece go instead? (see Section 2.2)

| Piece                                  | Destination                                                      |
| -------------------------------------- | ---------------------------------------------------------------- |
| Email format check                     | `employee.validator.ts` + `validate` middleware (Section 4.3)    |
| "Email must be unique" rule + workflow | `employee.service.ts` (Section 4.4)                              |
| `prisma.employee.*` calls              | `employee.repository.ts` (Section 4.5)                           |
| Creating the salary record             | The salary module's service, via `salary/index.ts` (Section 2.5) |
| Sending the email                      | `employee.queue.ts` + `employee.worker.ts` (Section 4.10)        |
| Choosing response fields               | `employee.serializer.ts` (Section 4.14)                          |
| Building the response body             | `sendSuccess` helper (Section 4.14)                              |
| 400 / 404 / 409 responses              | Error class + error middleware (Section 4.8)                     |

✅ Good — the controller after the move:

```ts
// src/modules/employee/employee.controller.ts
import type { Request, Response } from "express";
import { sendSuccess } from "../../common/utils/response.js";
import { idParamSchema } from "../../common/validators/params.validator.js";
import * as employeeService from "./employee.service.js";
import { toEmployeeResponse } from "./employee.serializer.js";
import type { CreateEmployeeInput } from "./employee.validator.js";

export const create = async (
  req: Request<object, unknown, CreateEmployeeInput>,
  res: Response,
): Promise<void> => {
  const employee = await employeeService.createEmployee(req.body, req.user);

  sendSuccess(res, {
    statusCode: 201,
    message: "Employee created successfully",
    data: toEmployeeResponse(employee),
  });
};

export const show = async (req: Request, res: Response): Promise<void> => {
  const { id } = idParamSchema.parse(req.params);

  const employee = await employeeService.getEmployee(id, req.user);

  sendSuccess(res, {
    message: "Employee fetched successfully",
    data: toEmployeeResponse(employee),
  });
};
```

No `try/catch` is needed: Express 5 forwards rejected promises to the error middleware automatically (Section 4.8).

---

## 4.3 Validate Input at the Edge

**MUST:** Validate every `req.body`, `req.params`, and `req.query` **before** using it.

❌ Bad — hand-written checks scattered inside controllers and services:

```ts
if (!req.body.name || typeof req.body.name !== 'string' || req.body.name.length > 100) { ... }
```

Where does it go instead? A **Zod schema** in the module's `<module>.validator.ts`. Request bodies are checked by the shared **`validate` middleware** on the route (Section 4.1).

✅ Good

```ts
// src/modules/employee/employee.validator.ts
import { z } from "zod";

export const createEmployeeSchema = z.object({
  name: z
    .string()
    .trim()
    .min(1, "Name is required")
    .max(100, "Name must be at most 100 characters"),
  email: z.string().trim().toLowerCase().email("Invalid email address"),
  departmentId: z.coerce.number().int().positive("Department is required"),
  joiningDate: z.coerce.date(),
});

export const updateEmployeeSchema = createEmployeeSchema.partial();

export type CreateEmployeeInput = z.infer<typeof createEmployeeSchema>;
export type UpdateEmployeeInput = z.infer<typeof updateEmployeeSchema>;
```

```ts
// src/common/middlewares/validate.ts
import type { RequestHandler } from "express";
import type { ZodType } from "zod";

export const validate =
  (schema: ZodType): RequestHandler =>
  (req, _res, next) => {
    req.body = schema.parse(req.body); // throws ZodError → error handler returns 400 (Section 4.8)
    next();
  };
```

The messages in the schema (`'Invalid email address'`) are exactly what the client sees in the `errors` array (Section 4.14), so write them for humans.

For **`req.params` and `req.query`** (read-only in Express 5), parse them at the top of the controller with a schema — e.g. `idParamSchema.parse(req.params)` (Section 4.2) or `paginationSchema.parse(req.query)` (Section 4.12). Invalid values produce the same 400 response.

```ts
// src/common/validators/params.validator.ts
import { z } from "zod";

export const idParamSchema = z.object({
  id: z.coerce.number().int().positive("Invalid id"),
});
```

After validation, the controller and service receive **clean, typed, trimmed data**. Unknown fields (like `role: 'admin'`) are stripped, so a client can never set a field we didn't explicitly allow (see also Section 4.13).

**Validation vs. business rules:** the schema checks _shape_ ("is this a valid email?"). The service checks _business rules_ ("is this email already used in our organization?"). Don't mix them.

---

## 4.4 Services — Where Business Logic Lives

A service function owns a business operation from start to finish. It doesn't know about `req` or `res`, so it can be called from a controller, a worker, a script, a test, or another module.

✅ Good

```ts
// src/modules/employee/employee.service.ts
import type { Employee } from "@prisma/client";
import { prisma } from "../../db/client.js";
import { ConflictError, NotFoundError } from "../../common/errors/app-error.js";
import type { AuthUser } from "../auth/index.js";
import { salaryService } from "../salary/index.js";
import * as employeeRepository from "./employee.repository.js";
import { welcomeEmailQueue } from "./employee.queue.js";
import type { CreateEmployeeInput } from "./employee.validator.js";

export const createEmployee = async (
  input: CreateEmployeeInput,
  currentUser: AuthUser,
): Promise<Employee> => {
  const existing = await employeeRepository.findByEmail(
    input.email,
    currentUser.organizationId,
  );

  if (existing) {
    throw new ConflictError("An employee with this email already exists");
  }

  const employee = await prisma.$transaction(async (tx) => {
    const created = await employeeRepository.create(
      { ...input, organizationId: currentUser.organizationId },
      tx,
    );

    await salaryService.createForEmployee(created.id, tx);

    return created;
  });

  await welcomeEmailQueue.add("send", { employeeId: employee.id });

  return employee;
};
```

Notice:

- It **throws** typed errors instead of sending responses (Section 4.8).
- It uses a **transaction** so the employee and salary are created together or not at all (Section 4.12).
- It uses the **salary module's public service**, not its repository (Section 2.5).
- It **queues** the email instead of sending it inline (Section 4.10).
- It takes `organizationId` from the **authenticated user**, never from `req.body` (Section 4.13).
- Its input type comes from the **Zod schema** and its return type from **Prisma** (Section 3.1).

**MUST NOT:** Import `express`, or accept `req`/`res`, inside a service.

### Don't Create Services for Everything

❌ Unnecessary

```ts
export const getEmployeeById = (id: number) => employeeRepository.findById(id);
```

If a function only passes a call straight through with no rules, question whether it needs to exist. Add abstractions when they remove real complexity.

---

## 4.5 Repositories — All Database Access in One Place

❌ Bad — Prisma queries scattered across controllers and services:

```ts
// in a controller
const employees = await prisma.employee.findMany({
  where: { status: "active", organizationId },
});
```

Why it hurts: the same query is rewritten in many places, tenant filtering is easy to forget, and optimizing queries means hunting through the whole codebase.

Where does it go instead? The module's **repository**. Each module's repository only queries **that module's own tables**.

✅ Good

```ts
// src/db/client.ts
import { PrismaClient, type Prisma } from "@prisma/client";

export const prisma = new PrismaClient();

// Accepts both the normal client and a transaction client (tx)
export type DbClient = Prisma.TransactionClient;
```

```ts
// src/modules/employee/employee.repository.ts
import type { Employee, Prisma } from "@prisma/client";
import { prisma, type DbClient } from "../../db/client.js";
import { EMPLOYEE_STATUS } from "./employee.constants.js";
import type { EmployeeWithDepartment } from "./employee.types.js";

export const findById = (
  id: number,
  organizationId: number,
  db: DbClient = prisma,
): Promise<Employee | null> =>
  db.employee.findFirst({ where: { id, organizationId } });

export const findByEmail = (
  email: string,
  organizationId: number,
  db: DbClient = prisma,
): Promise<Employee | null> =>
  db.employee.findFirst({ where: { email, organizationId } });

export const findActive = (
  organizationId: number,
  { skip, take }: { skip: number; take: number },
  db: DbClient = prisma,
): Promise<EmployeeWithDepartment[]> =>
  db.employee.findMany({
    where: { organizationId, status: EMPLOYEE_STATUS.ACTIVE },
    include: { department: true },
    orderBy: { createdAt: "desc" },
    skip,
    take,
  });

export const countActive = (
  organizationId: number,
  db: DbClient = prisma,
): Promise<number> =>
  db.employee.count({
    where: { organizationId, status: EMPLOYEE_STATUS.ACTIVE },
  });

export const create = (
  data: Prisma.EmployeeUncheckedCreateInput,
  db: DbClient = prisma,
): Promise<Employee> => db.employee.create({ data });
```

The optional `db` parameter lets a service pass in a transaction client (`tx`), see Section 4.4.

**Rule:** Repositories contain **queries, not business rules**. "Find active employees" is a query. "Decide whether an employee is eligible for a bonus" is a service.

---

## 4.6 Async Code — `async`/`await` Done Right

### Use `async`/`await`, Not Callbacks or Mixed `.then()`

❌ Bad — callback nesting and mixed styles:

```ts
fs.readFile(path, (err, file) => {
  parseCsv(file, (err, rows) => {
    saveRows(rows).then(() => { ... });
  });
});
```

✅ Good

```ts
import { readFile } from "node:fs/promises";

const file = await readFile(path, "utf8");
const rows = parseCsv(file);

await saveRows(rows);
```

### Run Independent Work in Parallel

❌ Bad — each call waits for the previous one for no reason:

```ts
const employee = await employeeService.getEmployee(id, currentUser);
const leaves = await leaveService.listForEmployee(id, currentUser);
const payslips = await payslipService.listForEmployee(id, currentUser);
```

✅ Good

```ts
const [employee, leaves, payslips] = await Promise.all([
  employeeService.getEmployee(id, currentUser),
  leaveService.listForEmployee(id, currentUser),
  payslipService.listForEmployee(id, currentUser),
]);
```

Use sequential `await` only when one step **depends on** the previous one.

**SHOULD:** For large lists (hundreds of items), don't fire everything at once — limit concurrency with a library such as `p-limit`, or move the work to a background job (Section 4.10).

### Never Leave a Promise Floating

❌ Bad — if this rejects, nobody handles it:

```ts
sendWelcomeEmail(employee.email); // missing await
```

Where does it go instead? If the work must happen, `await` it. If it can happen later, put it on the module's **queue** (Section 4.10). The `@typescript-eslint/no-floating-promises` rule (Section 6.2) catches this automatically.

---

## 4.7 Never Block the Event Loop

Node runs your JavaScript on **one thread**. While one request does heavy synchronous work, **every other user waits**.

❌ Bad

```ts
export const exportReport = async (
  req: Request,
  res: Response,
): Promise<void> => {
  const template = fs.readFileSync("./templates/report.html", "utf8"); // sync I/O
  const hash = bcrypt.hashSync(req.body.password, 12); // sync CPU work
  const pdf = generateHugePdf(rows); // seconds of CPU

  res.send(pdf);
};
```

Where does each piece go instead?

| Blocking code                                          | Move it to...                                                                               |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| `readFileSync`, `writeFileSync` in a request           | `node:fs/promises` (`await readFile`)                                                       |
| `bcrypt.hashSync`, `crypto.pbkdf2Sync`                 | The async version (`await bcrypt.hash`)                                                     |
| Big CPU work (PDFs, image resizing, large CSV parsing) | The module's **queue + worker** (Section 4.10), or `worker_threads` for in-process CPU work |
| `JSON.parse` of huge payloads                          | Stream processing, or limit body size (`express.json({ limit: '1mb' })`)                    |

Sync file reads are acceptable **once at startup** (e.g. loading a config file), never inside a request handler.

---

## 4.8 Error Handling — One Central Handler

### Use Typed Error Classes

✅ Good

```ts
// src/common/errors/app-error.ts
import type { FieldError } from "../types/api-response.js";

export class AppError extends Error {
  readonly statusCode: number;
  readonly errors?: FieldError[];

  constructor(message: string, statusCode = 500, errors?: FieldError[]) {
    super(message);
    this.name = new.target.name;
    this.statusCode = statusCode;
    this.errors = errors;
  }
}

export class ValidationError extends AppError {
  constructor(errors: FieldError[], message = "Validation failed") {
    super(message, 400, errors);
  }
}

export class UnauthorizedError extends AppError {
  constructor(message = "Authentication required") {
    super(message, 401);
  }
}

export class TooManyRequestsError extends AppError {
  constructor(message = "Too many requests, please try again later") {
    super(message, 429);
  }
}

export class ForbiddenError extends AppError {
  constructor(message = "You are not allowed to perform this action") {
    super(message, 403);
  }
}

export class NotFoundError extends AppError {
  constructor(message = "Resource not found") {
    super(message, 404);
  }
}

export class ConflictError extends AppError {
  constructor(message: string) {
    super(message, 409);
  }
}
```

Use `ValidationError` in a service when a **business rule** fails on a specific field:

```ts
if (input.joiningDate < organization.foundedOn) {
  throw new ValidationError([
    {
      field: "joiningDate",
      message: "Joining date cannot be before the organization was founded",
    },
  ]);
}
```

Use `TooManyRequestsError` for **business limits** that a generic rate limiter can't know about:

```ts
// src/modules/auth/auth.service.ts
const MAX_OTP_REQUESTS_PER_HOUR = 5;

export const requestOtp = async (phone: string): Promise<void> => {
  const recentRequestCount = await otpRepository.countSince(phone, subHours(new Date(), 1));

  if (recentRequestCount >= MAX_OTP_REQUESTS_PER_HOUR) {
    throw new TooManyRequestsError('Too many OTP requests, please try again in an hour');
  }

  ...
};
```

### Rate Limiters Must Return the Standard Error

❌ Bad — `express-rate-limit`'s default reply is a plain-text body, which breaks the response structure the frontend relies on:

```ts
app.use(
  "/api/v1/auth/login",
  rateLimit({ windowMs: 15 * 60 * 1000, limit: 10 }),
);
```

Where does it go instead? One shared **rate-limiter factory** that passes a `TooManyRequestsError` to the error handler, so a `429` looks like every other error.

✅ Good

```ts
// src/common/middlewares/rate-limit.ts
import type { RequestHandler } from "express";
import rateLimit from "express-rate-limit";
import { TooManyRequestsError } from "../errors/app-error.js";

interface RateLimitOptions {
  windowMs: number;
  limit: number;
  message?: string;
}

export const createRateLimiter = ({
  windowMs,
  limit,
  message,
}: RateLimitOptions): RequestHandler =>
  rateLimit({
    windowMs,
    limit,
    standardHeaders: "draft-7", // sends RateLimit headers so clients know when to retry
    legacyHeaders: false,
    handler: (_req, _res, next) => next(new TooManyRequestsError(message)),
  });
```

```ts
// src/app.ts
app.use("/api/v1", createRateLimiter({ windowMs: 60 * 1000, limit: 100 })); // general API limit
app.use(
  "/api/v1/auth/login",
  createRateLimiter({
    windowMs: 15 * 60 * 1000,
    limit: 10,
    message: "Too many login attempts, please try again later",
  }),
);
```

```json
{
  "success": false,
  "statusCode": 429,
  "message": "Too many login attempts, please try again later"
}
```

**MUST:** With multiple instances (Section 4.15), use a **Redis store** for the rate limiter (e.g. `rate-limit-redis`). The default in-memory store counts per instance, so the real limit becomes `limit × number of instances`.

### Throw in Services, Respond in One Place

❌ Bad — every controller builds its own error responses, each slightly different:

```ts
try {
  const employee = await employeeService.getEmployee(id, req.user);
} catch (e) {
  res.status(500).json({ msg: (e as Error).message }); // leaks internal error messages
}
```

Where does it go instead? Services **throw** an `AppError`. A single **error-handling middleware**, registered last in `app.ts`, turns every error into the standard error response (Section 4.14).

✅ Good

```ts
// src/modules/employee/employee.service.ts
export const getEmployee = async (
  id: number,
  currentUser: AuthUser,
): Promise<Employee> => {
  const employee = await employeeRepository.findById(
    id,
    currentUser.organizationId,
  );

  if (!employee) {
    throw new NotFoundError("Employee not found");
  }

  return employee;
};
```

```ts
// src/common/middlewares/error-handler.ts
import type { ErrorRequestHandler } from "express";
import { ZodError } from "zod";
import { AppError } from "../errors/app-error.js";
import type { FieldError } from "../types/api-response.js";
import { logger } from "../utils/logger.js";
import { sendError } from "../utils/response.js";
import multer from "multer";

const toFieldErrors = (error: ZodError): FieldError[] =>
  error.issues.map((issue) => ({
    field: issue.path.join("."),
    message: issue.message,
  }));

export const errorHandler: ErrorRequestHandler = (err, req, res, _next) => {
  if (err instanceof ZodError) {
    return sendError(res, {
      statusCode: 400,
      message: "Validation failed",
      errors: toFieldErrors(err),
    });
  }

  if (err instanceof multer.MulterError) {
    const message =
      err.code === "LIMIT_FILE_SIZE" ? "File is too large" : err.message;

    return sendError(res, {
      statusCode: 400,
      message: "File upload failed",
      errors: [{ field: err.field ?? "file", message }],
    });
  }

  if (err instanceof AppError) {
    return sendError(res, {
      statusCode: err.statusCode,
      message: err.message,
      errors: err.errors,
    });
  }

  logger.error({ err, requestId: req.id }, "Unhandled error");

  sendError(res, { statusCode: 500, message: "Internal server error" });
};
```

```ts
// src/common/middlewares/not-found.ts
import type { RequestHandler } from "express";
import { NotFoundError } from "../errors/app-error.js";

export const notFoundHandler: RequestHandler = (req, _res, next) => {
  next(new NotFoundError(`Route ${req.method} ${req.path} not found`));
};
```

```ts
// src/app.ts — registered AFTER all module routes
app.use(notFoundHandler);
app.use(errorHandler);
```

Known errors return a clear message. Unknown errors are **logged in full** but return a **generic message** — never send stack traces or database errors to the client.

> **Express 4 note:** Express 4 does not forward rejected promises automatically. If the project is still on Express 4, wrap async handlers with an `asyncHandler` helper or use the `express-async-errors` package.

### Never Swallow Errors

❌ Bad

```ts
try {
  await payrollService.run(month);
} catch {
  // ignore
}
```

If you catch an error, you must do something meaningful: retry, convert it into an `AppError`, or log it **and** rethrow. Otherwise, let it propagate to the error handler.

### Process-Level Safety Net

```ts
// src/server.ts
process.on("unhandledRejection", (reason: unknown) => {
  logger.fatal({ reason }, "Unhandled promise rejection");
  process.exit(1);
});

process.on("uncaughtException", (err: Error) => {
  logger.fatal({ err }, "Uncaught exception");
  process.exit(1);
});
```

After an uncaught error the process is in an unknown state — log it, exit, and let the process manager (Docker, PM2, Kubernetes) restart it. These handlers are a last resort, not a replacement for the error middleware.

---

## 4.9 Logging

**MUST:** Use the project logger (Pino), not `console.log`.

❌ Bad

```ts
console.log("employee created", employee);
```

✅ Good

```ts
// src/common/utils/logger.ts
import pino from "pino";
import { config } from "../../config/index.js";

export const logger = pino({
  level: config.LOG_LEVEL,
  redact: ["req.headers.authorization", "*.password", "*.token"],
});
```

```ts
logger.info({ employeeId: employee.id, organizationId }, "Employee created");
```

- Log **structured data** (an object) plus a short message — logs become searchable.
- Include IDs (`requestId`, `employeeId`) so an issue can be traced (use `pino-http` to attach a request ID automatically).
- **MUST NOT** log passwords, tokens, OTPs, full card numbers, or personal documents. Use `redact` as a safety net, but don't rely on it.

---

## 4.10 Background Jobs

### Move Slow Work Out of the Request

Anything the user doesn't need to wait for goes on a queue: emails, SMS, PDF/payslip generation, reports, bulk imports, webhook delivery, slow third-party APIs.

❌ Bad — the user waits 4 seconds for an email provider:

```ts
await emailClient.send({ to: employee.email, template: "welcome" });
```

✅ Good — the queue and worker live inside the module that owns the job, and the job data is typed:

```ts
// src/modules/employee/employee.queue.ts
import { Queue } from "bullmq";
import { redisConnection } from "../../config/redis.js";

export interface WelcomeEmailJobData {
  employeeId: number;
}

export const WELCOME_EMAIL_QUEUE = "employee-welcome-email";

export const welcomeEmailQueue = new Queue<WelcomeEmailJobData>(
  WELCOME_EMAIL_QUEUE,
  {
    connection: redisConnection,
    defaultJobOptions: {
      attempts: 3,
      backoff: { type: "exponential", delay: 5000 },
    },
  },
);
```

```ts
// src/modules/employee/employee.worker.ts
import { Worker } from "bullmq";
import { redisConnection } from "../../config/redis.js";
import * as employeeService from "./employee.service.js";
import {
  WELCOME_EMAIL_QUEUE,
  type WelcomeEmailJobData,
} from "./employee.queue.js";

export const welcomeEmailWorker = new Worker<WelcomeEmailJobData>(
  WELCOME_EMAIL_QUEUE,
  async (job) => {
    await employeeService.sendWelcomeEmail(job.data.employeeId);
  },
  { connection: redisConnection },
);
```

```ts
// src/modules/employee/employee.service.ts
export const sendWelcomeEmail = async (employeeId: number): Promise<void> => {
  const employee = await employeeRepository.findByIdUnscoped(employeeId);

  if (!employee || employee.welcomeEmailSentAt) {
    return; // already handled — safe to retry
  }

  await emailClient.send({ to: employee.email, template: "welcome" });
  await employeeRepository.markWelcomeEmailSent(employee.id);
};
```

```ts
// src/worker.ts — runs as a separate process from the API
import "./modules/employee/employee.worker.js";
import "./modules/payslip/payslip.worker.js";
```

### Rules for Jobs

- **Pass IDs, not whole objects.** The record may change before the job runs; load fresh data inside the job.
- **Type the job data** with an interface so the producer and the worker agree on its shape.
- **Make jobs idempotent.** Jobs can run more than once (retries, crashes). Check whether the work is already done (as above), especially for payments, emails, and webhooks.
- **Set retries and backoff** explicitly.
- **Workers only call services.** The worker file is thin, like a controller; the logic stays in the module's service so it's testable (Section 4.4).
- **Prefix queue names with the module name** (`employee-welcome-email`) so queues are easy to identify in monitoring.

---

## 4.11 Configuration and Secrets

❌ Bad — `process.env` read all over the codebase, with no validation:

```ts
const token = sign(payload, process.env.JWT_SECRET!); // undefined in prod? crashes later
const pageSize = process.env.PAGE_SIZE || 20; // string '20', not a number
```

Where does it go instead? One **config module** that reads and validates every variable **at startup**. Every module imports the typed `config`.

✅ Good

```ts
// src/config/index.ts
import "dotenv/config";
import { z } from "zod";

const envSchema = z.object({
  NODE_ENV: z
    .enum(["development", "test", "production"])
    .default("development"),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  ALLOWED_ORIGINS: z
    .string()
    .transform((value) => value.split(",").map((origin) => origin.trim())),
  LOG_LEVEL: z.enum(["debug", "info", "warn", "error"]).default("info"),
  STORAGE_BUCKET: z.string().min(1),
  STORAGE_REGION: z.string().min(1),
  JWT_SECRET: z.string().min(32), // HS256 secret — at least 32 random characters
  JWT_ISSUER: z.string().default("interloid-hrms-api"),
  JWT_AUDIENCE: z.string().default("interloid-hrms-web"),
});

const parsed = envSchema.safeParse(process.env);

if (!parsed.success) {
  // The logger depends on config, so console is acceptable here only.
  console.error("Invalid environment configuration:", parsed.error.issues);
  process.exit(1);
}

export type Config = z.infer<typeof envSchema>;

export const config: Readonly<Config> = Object.freeze(parsed.data);
```

```ts
// src/modules/auth/auth.service.ts
import { config } from "../../config/index.js";

const token = sign(payload, config.JWT_SECRET); // typed as string, guaranteed to exist
```

If a variable is missing, the app **refuses to start** instead of failing randomly in production.

**MUST:**

- Never hard-code secrets (`const API_KEY = 'sk_live_...'`).
- Commit `.env.example` with variable **names** only. Add `.env` to `.gitignore`.
- If a secret is ever committed, **rotate it** — deleting the commit is not enough.

---

## 4.12 Database Practices

### Never Build SQL from User Input

❌ Bad — SQL injection:

```ts
await prisma.$queryRawUnsafe(`SELECT * FROM employees WHERE name = '${name}'`);
```

✅ Good

```ts
await prisma.employee.findMany({ where: { name } });

// If raw SQL is truly needed, use the tagged template (parameterized):
await prisma.$queryRaw<
  Employee[]
>`SELECT * FROM employees WHERE name = ${name}`;
```

Raw queries belong only in the module's **repository** (Section 4.5).

### Avoid N+1 Queries

❌ Bad — 1 query for employees + N queries for departments:

```ts
const employees = await prisma.employee.findMany();

for (const employee of employees) {
  const department = await prisma.department.findUnique({
    where: { id: employee.departmentId },
  });
}
```

✅ Good — one query with the relation:

```ts
const employees = await prisma.employee.findMany({
  include: { department: true },
});
```

Reading a related table with `include` inside a repository is fine. **Writing** to another module's table must go through that module's service (Section 2.5).

### Select Only What You Need

```ts
await prisma.employee.findMany({
  select: { id: true, name: true, email: true },
});
```

Useful for large tables and lists. Prisma infers the narrower return type automatically. Don't over-engineer every query.

### Use Transactions for Multi-Step Writes

When several writes must succeed or fail together, use `prisma.$transaction` in the **service** and pass `tx` to repositories and other modules' services (example in Section 4.4).

### Always Paginate Lists

❌ Bad — returns 50,000 rows:

```ts
router.get("/", async (_req, res) => {
  res.json(await prisma.employee.findMany());
});
```

✅ Good

```ts
// src/common/validators/pagination.validator.ts
import { z } from "zod";

export const MAX_PAGE_SIZE = 100;

export const paginationSchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(MAX_PAGE_SIZE).default(20),
});

export type PaginationInput = z.infer<typeof paginationSchema>;
```

```ts
// src/modules/employee/employee.service.ts
export const listActiveEmployees = async (
  { page, limit }: PaginationInput,
  currentUser: AuthUser,
): Promise<{ items: EmployeeWithDepartment[]; total: number }> => {
  const [items, total] = await Promise.all([
    employeeRepository.findActive(currentUser.organizationId, {
      skip: (page - 1) * limit,
      take: limit,
    }),
    employeeRepository.countActive(currentUser.organizationId),
  ]);

  return { items, total };
};
```

The controller returns the items with pagination `meta` (see the list example in Section 4.14). For very large or fast-changing tables, prefer **cursor-based** pagination.

### Migrations

- **MUST:** Every schema change goes through a migration (`npx prisma migrate dev --name add_phone_to_employees`). Never change the production database by hand.
- **MUST NOT:** Edit a migration that has already been shared or deployed. Create a new one.
- Keep each migration focused on one change. Keep large **data backfills** out of schema migrations — run them as a script or job.
- Add **indexes** for columns you filter or join on frequently, and **unique constraints** for rules like "email is unique per organization" — validation in the service is not enough on its own, because two requests can race.

### Money and Dates

- **MUST:** Never store money as a float (`0.1 + 0.2 !== 0.3`). Store **integer paise/cents** (`salaryCents`) or use a `Decimal` column.
- **SHOULD:** Store timestamps in **UTC**. Convert to the user's or organization's timezone only when displaying or when the business rule depends on local dates (attendance, payroll cut-offs). Use a library such as `date-fns` / `date-fns-tz` or `Luxon` rather than manual date math.

---

## 4.13 Security

### Authentication vs. Authorization

- **Authentication** — _who is this user?_ → the shared `authenticate` middleware verifies the token, sets `req.user`, and throws `UnauthorizedError` (401) if the token is missing or invalid.
- **Authorization** — _is this user allowed to do this?_ → checked in the shared `authorize` middleware for role rules, or in the module's **service** for rules that depend on the record.

```ts
// src/common/middlewares/authorize.ts
import type { RequestHandler } from "express";
import type { UserRole } from "../../modules/auth/index.js";
import { ForbiddenError } from "../errors/app-error.js";

export const authorize =
  (...allowedRoles: UserRole[]): RequestHandler =>
  (req, _res, next) => {
    if (!allowedRoles.includes(req.user.role)) {
      return next(new ForbiddenError());
    }

    next();
  };
```

```ts
// src/modules/employee/employee.routes.ts
router.delete(
  "/:id",
  authorize("admin", "hr_manager"),
  employeeController.remove,
);
```

Because `UserRole` is a union type, a typo like `authorize('hr_manger')` is a compile error. Hiding a button in the frontend is **not** authorization.

### Scope Every Query to the Tenant

❌ Bad — any logged-in user can read any organization's employee by guessing IDs:

```ts
await prisma.employee.findUnique({ where: { id } });
```

✅ Good — the repository always filters by the authenticated user's organization (Section 4.5):

```ts
await employeeRepository.findById(id, req.user.organizationId);
```

### Never Trust the Client

Values like `organizationId`, `role`, `salary`, or `isAdmin` sent in `req.body` must never be trusted. Take identity and tenant from `req.user` (set by `authenticate`), and let the module's **validation schema** (Section 4.3) strip fields the client isn't allowed to set.

### Secure Defaults in `app.ts`

```ts
// src/app.ts
import express from "express";
import helmet from "helmet";
import cors from "cors";
import swaggerUi from "swagger-ui-express";
import { config } from "./config/index.js";
import { generateOpenApiDocument } from "./docs/openapi.js";
import { errorHandler } from "./common/middlewares/error-handler.js";
import { notFoundHandler } from "./common/middlewares/not-found.js";
import { createRateLimiter } from "./common/middlewares/rate-limit.js";
import { authRoutes } from "./modules/auth/index.js";
import { employeeRoutes } from "./modules/employee/index.js";

export const app = express();

app.disable("x-powered-by");
app.use(helmet()); // security headers
app.use(cors({ origin: config.ALLOWED_ORIGINS })); // never origin: '*' with credentials
app.use(express.json({ limit: "1mb" })); // limit body size

app.use("/api/v1", createRateLimiter({ windowMs: 60 * 1000, limit: 100 })); // Section 4.8
app.use(
  "/api/v1/auth/login",
  createRateLimiter({
    windowMs: 15 * 60 * 1000,
    limit: 10,
    message: "Too many login attempts, please try again later",
  }),
);

app.use("/api/v1/auth", authRoutes);
app.use("/api/v1/employees", employeeRoutes);

if (config.NODE_ENV !== "production") {
  const openApiDocument = generateOpenApiDocument(); // Section 4.17

  app.get("/docs/openapi.json", (_req, res) => {
    res.json(openApiDocument);
  });
  app.use("/docs", swaggerUi.serve, swaggerUi.setup(openApiDocument));
}

app.use(notFoundHandler);
app.use(errorHandler);
```

### Passwords

- Hash passwords with **bcrypt** or **argon2**, using the async API (Section 4.7). Never store plaintext or reversibly encrypted passwords.

### JSON Web Tokens (JWT)

A JWT is a **signed** (not encrypted) token that says "this user is X, with role Y, until time Z". Anyone can read its contents; only the holder of the signing key can create a valid one.

#### Where to Use JWT — and Where Not To

| Use case                                                   | Use                                                                                | Why                                                                                      |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Web / mobile app calling our API                           | ✅ **JWT access token**, short-lived (15 minutes)                                  | Stateless — the API verifies it without a database lookup                                |
| One backend service calling another                        | ✅ **JWT**, signed with **RS256/ES256**, with `audience` set to the target service | The receiving service verifies with a public key and can't mint tokens                   |
| Staying logged in (refresh token)                          | ❌ Not a JWT — use an **opaque random token** stored hashed in the database        | Must be revocable on logout or password change                                           |
| Password reset / email verification link                   | ❌ Not a JWT — use an **opaque, single-use token** stored hashed with an expiry    | A JWT can't be "used up"; it stays valid until it expires                                |
| Sessions that need instant logout or "log out all devices" | ❌ JWT alone can't do this                                                         | A JWT is valid until `exp`; pair short-lived access tokens with revocable refresh tokens |

#### Which Algorithm to Use

| Algorithm | Type                                                 | Use it when                                                                                         | Key                                         |
| --------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **HS256** | Symmetric — one shared secret signs **and** verifies | **Default for our API**: the same service issues and verifies tokens                                | `JWT_SECRET`, at least 32 random characters |
| **RS256** | Asymmetric — private key signs, public key verifies  | Other services or third parties must verify our tokens; only the auth service holds the private key | RSA key pair (2048-bit or more)             |
| **ES256** | Asymmetric (elliptic curve)                          | Same as RS256, with smaller keys and tokens — use when every consumer's library supports it         | EC P-256 key pair                           |
| `none`    | No signature                                         | **Never**                                                                                           | —                                           |

- **MUST NOT:** Share the HS256 secret with another service. Anyone with the secret can **create** tokens, not just verify them. If another service needs to verify our tokens, switch to RS256 and give it only the public key.
- **MUST:** Store secrets and private keys in environment variables or a secret manager, validated by the config module (Section 4.11) — never in code.

#### Always Pin the Algorithm When Verifying

❌ Bad — accepts whatever algorithm the token's header claims:

```ts
const payload = jwt.verify(token, config.JWT_SECRET);
```

Why it hurts: in an **algorithm confusion** attack, the attacker edits the token header (for example, to `none`, or from RS256 to HS256 signed with your _public_ key). If the server doesn't pin the algorithm, it may accept a forged token.

✅ Good — pin the algorithm, issuer, and audience, and validate the payload's shape:

```bash
npm install jsonwebtoken
npm install --save-dev @types/jsonwebtoken
```

```ts
// src/modules/auth/auth.constants.ts
export const USER_ROLES = ["admin", "hr_manager", "employee"] as const;

// src/modules/auth/auth.types.ts
import type { USER_ROLES } from "./auth.constants.js";

export type UserRole = (typeof USER_ROLES)[number]; // derived, not written twice (Section 3.1)

export interface AuthUser {
  id: number;
  organizationId: number;
  role: UserRole;
}
```

```ts
// src/modules/auth/token.service.ts
import jwt from "jsonwebtoken";
import { z } from "zod";
import { config } from "../../config/index.js";
import { USER_ROLES } from "./auth.constants.js";
import type { AuthUser } from "./auth.types.js";

const JWT_ALGORITHM = "HS256";
const ACCESS_TOKEN_TTL_SECONDS = 15 * 60; // 15 minutes

const accessTokenPayloadSchema = z.object({
  sub: z.coerce.number().int().positive(), // user id
  org: z.number().int().positive(), // organization id
  role: z.enum(USER_ROLES),
});

export const signAccessToken = (user: AuthUser): string =>
  jwt.sign({ org: user.organizationId, role: user.role }, config.JWT_SECRET, {
    algorithm: JWT_ALGORITHM,
    subject: String(user.id),
    expiresIn: ACCESS_TOKEN_TTL_SECONDS,
    issuer: config.JWT_ISSUER,
    audience: config.JWT_AUDIENCE,
  });

export const verifyAccessToken = (token: string): AuthUser => {
  const payload = jwt.verify(token, config.JWT_SECRET, {
    algorithms: [JWT_ALGORITHM], // MUST: never accept another algorithm
    issuer: config.JWT_ISSUER,
    audience: config.JWT_AUDIENCE,
  });

  const { sub, org, role } = accessTokenPayloadSchema.parse(payload);

  return { id: sub, organizationId: org, role };
};
```

```ts
// src/modules/auth/index.ts
export * as tokenService from "./token.service.js";
```

```ts
// src/common/middlewares/authenticate.ts
import type { RequestHandler } from "express";
import { tokenService } from "../../modules/auth/index.js";
import { UnauthorizedError } from "../errors/app-error.js";

export const authenticate: RequestHandler = (req, _res, next) => {
  const [type, token] = req.headers.authorization?.split(" ") ?? [];

  if (type !== "Bearer" || !token) {
    return next(new UnauthorizedError());
  }

  try {
    req.user = tokenService.verifyAccessToken(token);
  } catch {
    return next(new UnauthorizedError("Invalid or expired token"));
  }

  next();
};
```

Switching to **RS256** changes only the keys and the algorithm in `token.service.ts`:

```ts
jwt.sign(payload, config.JWT_PRIVATE_KEY, { algorithm: 'RS256', ... });                 // auth service only
jwt.verify(token, config.JWT_PUBLIC_KEY, { algorithms: ['RS256'], ... });               // any service
```

#### JWT Rules

- **MUST:** Keep access tokens short-lived (**15 minutes**). Use a refresh token to get a new one.
- **MUST:** Put only what the API needs in the payload — user id (`sub`), organization, role. **Never** put passwords, salary, personal documents, or anything secret: the payload is only Base64-encoded and anyone can read it.
- **MUST:** Always set and check `exp`, `iss`, and `aud`.
- **MUST:** Refresh tokens are **opaque random values** (`crypto.randomBytes(32)`), stored **hashed** in the database with an expiry, **rotated** on every use, and **revoked** on logout or password change.
- **MUST:** On the web, keep the access token **in memory** and the refresh token in an **`httpOnly`, `Secure`, `SameSite`** cookie. **Never** store tokens in `localStorage` — any XSS bug could steal them. Mobile apps use the platform's secure storage (Keychain / Keystore).

---

## 4.14 API Response Structure

**MUST:** Every endpoint, in every module, returns the **same response structure**. The frontend can then handle every API the same way — check `success`, show `message`, read `data` or `errors`.

### Success Response

```json
{
  "success": true,
  "statusCode": 200,
  "message": "User fetched successfully",
  "data": {
    "id": "123",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

### Success Response — List with Pagination

```json
{
  "success": true,
  "statusCode": 200,
  "message": "Employees fetched successfully",
  "data": [
    { "id": 1, "name": "Asha", "email": "asha@example.com" },
    { "id": 2, "name": "Ravi", "email": "ravi@example.com" }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 134,
    "totalPages": 7
  }
}
```

### Error Response — Validation Failure

```json
{
  "success": false,
  "statusCode": 400,
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "Invalid email address"
    },
    {
      "field": "name",
      "message": "Name is required"
    }
  ]
}
```

### Error Response — Other Failures

`errors` is included only when there are field-level errors. Other failures return just the message:

```json
{
  "success": false,
  "statusCode": 404,
  "message": "Employee not found"
}
```

```json
{
  "success": false,
  "statusCode": 500,
  "message": "Internal server error"
}
```

### Field Reference

| Field        | Present in              | Meaning                                                  |
| ------------ | ----------------------- | -------------------------------------------------------- |
| `success`    | Always                  | `true` for success, `false` for any error                |
| `statusCode` | Always                  | Same value as the HTTP status code                       |
| `message`    | Always                  | Short, human-readable summary — safe to show to the user |
| `data`       | Success only            | The response payload: an object, an array, or `null`     |
| `meta`       | Paginated lists only    | `page`, `limit`, `total`, `totalPages`                   |
| `errors`     | Field-level errors only | Array of `{ field, message }`                            |

### Shared Types

```ts
// src/common/types/api-response.ts
export interface FieldError {
  field: string;
  message: string;
}

export interface PaginationMeta {
  page: number;
  limit: number;
  total: number;
  totalPages: number;
}

export interface SuccessResponse<T> {
  success: true;
  statusCode: number;
  message: string;
  data: T;
  meta?: PaginationMeta;
}

export interface ErrorResponse {
  success: false;
  statusCode: number;
  message: string;
  errors?: FieldError[];
}
```

### Never Build Response Bodies by Hand

❌ Bad — every developer invents a slightly different shape:

```ts
res.json(employee);
res.status(201).json({ status: "ok", result: employee });
res.status(404).json({ error: "not found" });
```

Where does it go instead? **Success** responses go through `sendSuccess`. **Error** responses come only from the error middleware (Section 4.8), which uses `sendError`. Controllers never call `sendError` — they let services **throw**.

✅ Good

```ts
// src/common/utils/response.ts
import type { Response } from "express";
import type { PaginationInput } from "../validators/pagination.validator.js";
import type {
  ErrorResponse,
  FieldError,
  PaginationMeta,
  SuccessResponse,
} from "../types/api-response.js";

interface SuccessOptions<T> {
  statusCode?: number;
  message: string;
  data: T;
  meta?: PaginationMeta;
}

interface ErrorOptions {
  statusCode: number;
  message: string;
  errors?: FieldError[];
}

export const sendSuccess = <T>(
  res: Response,
  { statusCode = 200, message, data, meta }: SuccessOptions<T>,
): void => {
  const body: SuccessResponse<T> = {
    success: true,
    statusCode,
    message,
    data,
    ...(meta && { meta }),
  };

  res.status(statusCode).json(body);
};

export const sendError = (
  res: Response,
  { statusCode, message, errors }: ErrorOptions,
): void => {
  const body: ErrorResponse = {
    success: false,
    statusCode,
    message,
    ...(errors?.length && { errors }),
  };

  res.status(statusCode).json(body);
};

export const buildPaginationMeta = (
  { page, limit }: PaginationInput,
  total: number,
): PaginationMeta => ({
  page,
  limit,
  total,
  totalPages: Math.ceil(total / limit),
});
```

```ts
// src/modules/employee/employee.controller.ts — list with pagination
export const list = async (req: Request, res: Response): Promise<void> => {
  const pagination = paginationSchema.parse(req.query);

  const { items, total } = await employeeService.listActiveEmployees(
    pagination,
    req.user,
  );

  sendSuccess(res, {
    message: "Employees fetched successfully",
    data: items.map(toEmployeeResponse),
    meta: buildPaginationMeta(pagination, total),
  });
};

// delete — data is null, so the shape stays the same
export const remove = async (req: Request, res: Response): Promise<void> => {
  const { id } = idParamSchema.parse(req.params);

  await employeeService.deleteEmployee(id, req.user);

  sendSuccess(res, { message: "Employee deleted successfully", data: null });
};
```

### Never Send Raw Database Records in `data`

❌ Bad — leaks `passwordHash`, internal flags, and every future column:

```ts
sendSuccess(res, { message: "User fetched successfully", data: user });
```

Where does it go instead? The module's **serializer**, which explicitly picks the fields the client may see. Its return type is the module's response type.

✅ Good

```ts
// src/modules/employee/employee.types.ts
import type { Department, Employee } from "@prisma/client";
import { z } from "zod";

export type EmployeeWithDepartment = Employee & {
  department?: Department | null;
};

// Used by the serializer's return type AND the API docs (Section 4.17), so they can never disagree
export const employeeResponseSchema = z.object({
  id: z.number().int(),
  name: z.string(),
  email: z.string(),
  status: z.string(),
  joiningDate: z.string(),
  department: z.object({ id: z.number().int(), name: z.string() }).nullable(),
});

export type EmployeeResponse = z.infer<typeof employeeResponseSchema>;
```

```ts
// src/modules/employee/employee.serializer.ts
import type {
  EmployeeResponse,
  EmployeeWithDepartment,
} from "./employee.types.js";

export const toEmployeeResponse = (
  employee: EmployeeWithDepartment,
): EmployeeResponse => ({
  id: employee.id,
  name: employee.name,
  email: employee.email,
  status: employee.status,
  joiningDate: employee.joiningDate.toISOString(),
  department: employee.department
    ? { id: employee.department.id, name: employee.department.name }
    : null,
});
```

If someone later adds a field to `EmployeeResponse` but forgets the serializer, TypeScript reports an error.

### Status Codes

`statusCode` in the body must always match the HTTP status.

| Situation                         | Status | Message example                              |
| --------------------------------- | ------ | -------------------------------------------- |
| Successful read / update / delete | `200`  | `Employee fetched successfully`              |
| Created                           | `201`  | `Employee created successfully`              |
| Invalid input (with `errors`)     | `400`  | `Validation failed`                          |
| Not logged in                     | `401`  | `Authentication required`                    |
| Logged in but not allowed         | `403`  | `You are not allowed to perform this action` |
| Not found                         | `404`  | `Employee not found`                         |
| Duplicate / conflicting state     | `409`  | `An employee with this email already exists` |
| Too many requests                 | `429`  | `Too many requests, please try again later`  |
| Unexpected server error           | `500`  | `Internal server error`                      |

Deletes return `200` with `data: null` instead of `204`, because a `204` response cannot have a body and would break the consistent structure.

### Message Rules

- **MUST:** Messages are short, human-readable, and safe to show to an end user.
- **MUST NOT:** Put stack traces, SQL errors, or internal details in `message` (the error handler hides them for unknown errors — Section 4.8).
- **SHOULD:** Use the pattern `<Resource> <past-tense action> successfully` for success messages.

---

## 4.15 Process Lifecycle

### Graceful Shutdown

When the server is stopped during a deploy, finish in-flight requests and close connections cleanly.

```ts
// src/server.ts
import { app } from "./app.js";
import { prisma } from "./db/client.js";
import { config } from "./config/index.js";
import { logger } from "./common/utils/logger.js";

const server = app.listen(config.PORT, () => {
  logger.info({ port: config.PORT }, "Server started");
});

const shutdown = (signal: NodeJS.Signals): void => {
  logger.info({ signal }, "Shutting down");

  server.close(() => {
    void prisma.$disconnect().finally(() => process.exit(0));
  });

  setTimeout(() => process.exit(1), 10_000).unref(); // force exit if stuck
};

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
```

Apply the same pattern in `worker.ts`: on `SIGTERM`, call `worker.close()` so running jobs finish before the process exits.

### Don't Keep State in Memory

❌ Bad

```ts
const sessions: Record<string, AuthUser> = {}; // lost on restart, not shared between instances
const otpStore = new Map<string, string>();
```

Where does it go instead? **Redis** (sessions, OTPs, rate-limit counters, cache) or the **database**. We run multiple instances behind a load balancer — memory is not shared between them.

### Health Check

Expose `GET /health` that returns `200` (and optionally checks the database) for load balancers and uptime monitoring.

---

## 4.16 File Uploads

### Never Store Files in the Database

❌ Bad — file bytes saved in a database column:

```ts
await prisma.employeeDocument.create({
  data: { employeeId, fileData: req.file.buffer }, // BYTEA / BLOB column
});
```

Why it hurts: the database grows huge, backups and queries slow down, every read loads the whole file into memory, and you can't use a CDN.

❌ Also bad — files saved on the server's local disk:

```ts
multer({ dest: "uploads/" });
```

We run multiple instances (Section 4.15), and containers lose their disk on every deploy. A file uploaded to one instance is missing on the others.

Where does it go instead? File **bytes** go to **cloud object storage** (AWS S3, Google Cloud Storage, Azure Blob). The **database stores only metadata**: the storage key, original name, type, size, and who uploaded it.

```text
Client ──multipart/form-data──► Multer (memory, with limits)
                                   ↓
                                Service: authorize, check real file type, build key
                                   ↓
                     ┌─────────────┴─────────────┐
                     ↓                           ↓
            Cloud storage (file bytes)    Database (metadata + storageKey)
```

### Store the Storage Key, Not the URL

**MUST:** Save the object's **key** in the database, and generate a URL when the client needs one.

❌ Bad

```ts
fileUrl: "https://my-bucket.s3.ap-south-1.amazonaws.com/payslip.pdf";
```

✅ Good

```ts
storageKey: "organizations/1/employees/42/documents/3f9c2a7e-6b1d-4c8e-9a0f-2d5b7e1c4a90.pdf";
```

Why: URLs change if the bucket, region, or CDN changes, and **private files** (payslips, ID proofs, contracts) must be shared through **short-lived signed URLs**, never a permanent link.

```prisma
// prisma/schema.prisma
model EmployeeDocument {
  id             Int      @id @default(autoincrement())
  organizationId Int
  employeeId     Int
  storageKey     String   @unique
  originalName   String
  mimeType       String
  sizeBytes      Int
  uploadedById   Int
  createdAt      DateTime @default(now())

  employee Employee @relation(fields: [employeeId], references: [id])

  @@index([organizationId, employeeId])
}
```

### Use Multer, with Memory Storage and Strict Limits

**SHOULD:** Use **Multer** to parse `multipart/form-data` uploads. Configure it once as a shared middleware.

```bash
npm install multer @aws-sdk/client-s3 @aws-sdk/s3-request-presigner file-type
npm install --save-dev @types/multer
```

```ts
// src/common/middlewares/upload.ts
import type { RequestHandler } from "express";
import multer from "multer";
import { ValidationError } from "../errors/app-error.js";

const DEFAULT_MAX_FILE_SIZE_BYTES = 5 * 1024 * 1024; // 5 MB

interface UploadOptions {
  fieldName: string;
  allowedMimeTypes: readonly string[];
  maxSizeBytes?: number;
}

export const uploadSingle = ({
  fieldName,
  allowedMimeTypes,
  maxSizeBytes = DEFAULT_MAX_FILE_SIZE_BYTES,
}: UploadOptions): RequestHandler =>
  multer({
    storage: multer.memoryStorage(),
    limits: { fileSize: maxSizeBytes, files: 1 },
    fileFilter: (_req, file, callback) => {
      if (!allowedMimeTypes.includes(file.mimetype)) {
        return callback(
          new ValidationError([
            { field: fieldName, message: "File type is not allowed" },
          ]),
        );
      }

      callback(null, true);
    },
  }).single(fieldName);
```

**MUST:** Always set `limits.fileSize` and `limits.files`. Without limits, one request can exhaust the server's memory. (`express.json({ limit })` does **not** apply to multipart uploads.)

### Put All Cloud Storage Calls Behind One Service

❌ Bad — the AWS SDK is imported in every module that handles files.

Where does it go instead? One **storage service** in `common/storage/`. Modules call `storageService.uploadFile(...)` and never touch the SDK, so switching from S3 to another provider changes **one file**.

```ts
// src/common/storage/storage.types.ts
export interface UploadedFile {
  buffer: Buffer;
  originalName: string;
  mimeType: string;
  sizeBytes: number;
}
```

```ts
// src/common/storage/storage.service.ts
import {
  DeleteObjectCommand,
  GetObjectCommand,
  PutObjectCommand,
  S3Client,
} from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import { config } from "../../config/index.js";

const s3 = new S3Client({ region: config.STORAGE_REGION }); // credentials come from the IAM role / environment

export const SIGNED_URL_EXPIRY_SECONDS = 15 * 60;

export const uploadFile = async ({
  key,
  body,
  contentType,
}: {
  key: string;
  body: Buffer;
  contentType: string;
}): Promise<void> => {
  await s3.send(
    new PutObjectCommand({
      Bucket: config.STORAGE_BUCKET,
      Key: key,
      Body: body,
      ContentType: contentType,
    }),
  );
};

export const getDownloadUrl = (key: string): Promise<string> =>
  getSignedUrl(
    s3,
    new GetObjectCommand({ Bucket: config.STORAGE_BUCKET, Key: key }),
    {
      expiresIn: SIGNED_URL_EXPIRY_SECONDS,
    },
  );

export const deleteFile = async (key: string): Promise<void> => {
  await s3.send(
    new DeleteObjectCommand({ Bucket: config.STORAGE_BUCKET, Key: key }),
  );
};
```

### The Full Flow: Route → Controller → Service

```ts
// src/modules/employee-document/employee-document.constants.ts
export const ALLOWED_DOCUMENT_TYPES: readonly string[] = [
  "application/pdf",
  "image/png",
  "image/jpeg",
];
```

```ts
// src/modules/employee-document/employee-document.routes.ts
import { Router } from "express";
import { authenticate } from "../../common/middlewares/authenticate.js";
import { authorize } from "../../common/middlewares/authorize.js";
import { uploadSingle } from "../../common/middlewares/upload.js";
import * as employeeDocumentController from "./employee-document.controller.js";
import { ALLOWED_DOCUMENT_TYPES } from "./employee-document.constants.js";

const router = Router({ mergeParams: true }); // mounted at /api/v1/employees/:employeeId/documents

router.use(authenticate);

router.post(
  "/",
  authorize("admin", "hr_manager"),
  uploadSingle({ fieldName: "file", allowedMimeTypes: ALLOWED_DOCUMENT_TYPES }),
  employeeDocumentController.upload,
);

router.get("/:documentId/download-url", employeeDocumentController.downloadUrl);

export default router;
```

The controller converts Multer's file into our own `UploadedFile` type, so the **service never depends on Express or Multer** (Section 4.4):

```ts
// src/modules/employee-document/employee-document.controller.ts
import type { Request, Response } from "express";
import { ValidationError } from "../../common/errors/app-error.js";
import { sendSuccess } from "../../common/utils/response.js";
import * as employeeDocumentService from "./employee-document.service.js";
import { toEmployeeDocumentResponse } from "./employee-document.serializer.js";
import {
  documentParamsSchema,
  employeeParamsSchema,
} from "./employee-document.validator.js";

export const upload = async (req: Request, res: Response): Promise<void> => {
  const { employeeId } = employeeParamsSchema.parse(req.params);

  if (!req.file) {
    throw new ValidationError([{ field: "file", message: "File is required" }]);
  }

  const document = await employeeDocumentService.uploadDocument(
    employeeId,
    {
      buffer: req.file.buffer,
      originalName: req.file.originalname,
      mimeType: req.file.mimetype,
      sizeBytes: req.file.size,
    },
    req.user,
  );

  sendSuccess(res, {
    statusCode: 201,
    message: "Document uploaded successfully",
    data: toEmployeeDocumentResponse(document),
  });
};

export const downloadUrl = async (
  req: Request,
  res: Response,
): Promise<void> => {
  const { documentId } = documentParamsSchema.parse(req.params);

  const result = await employeeDocumentService.getDownloadUrl(
    documentId,
    req.user,
  );

  sendSuccess(res, {
    message: "Download URL generated successfully",
    data: result,
  });
};
```

```ts
// src/modules/employee-document/employee-document.service.ts
import { randomUUID } from "node:crypto";
import type { EmployeeDocument } from "@prisma/client";
import { fileTypeFromBuffer } from "file-type";
import {
  NotFoundError,
  ValidationError,
} from "../../common/errors/app-error.js";
import * as storageService from "../../common/storage/storage.service.js";
import type { UploadedFile } from "../../common/storage/storage.types.js";
import type { AuthUser } from "../auth/index.js";
import { employeeService } from "../employee/index.js";
import * as employeeDocumentRepository from "./employee-document.repository.js";
import { ALLOWED_DOCUMENT_TYPES } from "./employee-document.constants.js";

export const uploadDocument = async (
  employeeId: number,
  file: UploadedFile,
  currentUser: AuthUser,
): Promise<EmployeeDocument> => {
  // Confirms the employee exists in the user's organization (throws NotFoundError otherwise)
  await employeeService.getEmployee(employeeId, currentUser);

  // The client-sent mimetype can be faked — check the file's real content
  const detectedType = await fileTypeFromBuffer(file.buffer);

  if (!detectedType || !ALLOWED_DOCUMENT_TYPES.includes(detectedType.mime)) {
    throw new ValidationError([
      { field: "file", message: "File content does not match an allowed type" },
    ]);
  }

  const storageKey = `organizations/${currentUser.organizationId}/employees/${employeeId}/documents/${randomUUID()}.${detectedType.ext}`;

  await storageService.uploadFile({
    key: storageKey,
    body: file.buffer,
    contentType: detectedType.mime,
  });

  try {
    return await employeeDocumentRepository.create({
      organizationId: currentUser.organizationId,
      employeeId,
      storageKey,
      originalName: file.originalName,
      mimeType: detectedType.mime,
      sizeBytes: file.sizeBytes,
      uploadedById: currentUser.id,
    });
  } catch (err: unknown) {
    // Don't leave an orphan file in storage if the database write fails
    await storageService.deleteFile(storageKey);

    throw err;
  }
};

export const getDownloadUrl = async (
  documentId: number,
  currentUser: AuthUser,
): Promise<{ url: string; expiresInSeconds: number }> => {
  const document = await employeeDocumentRepository.findById(
    documentId,
    currentUser.organizationId,
  );

  if (!document) {
    throw new NotFoundError("Document not found");
  }

  return {
    url: await storageService.getDownloadUrl(document.storageKey),
    expiresInSeconds: storageService.SIGNED_URL_EXPIRY_SECONDS,
  };
};
```

The response follows the standard structure (Section 4.14):

```json
{
  "success": true,
  "statusCode": 200,
  "message": "Download URL generated successfully",
  "data": {
    "url": "https://my-bucket.s3.ap-south-1.amazonaws.com/organizations/1/employees/42/documents/3f9c...pdf?X-Amz-Signature=...",
    "expiresInSeconds": 900
  }
}
```

### Upload Rules

- **MUST:** Never use the user's original filename as the storage key. It can contain `../` (path traversal), clash with another file, or leak personal data. Generate a key with `randomUUID()` and keep `originalName` only as metadata.
- **MUST:** Check the file's **real content** with `file-type`, not just `file.mimetype`. The client controls `mimetype`, so a script renamed to `photo.png` would pass a mimetype-only check.
- **MUST:** Keep buckets **private** by default. Share private files only through short-lived signed URLs, issued **after** an authorization check (as in `getDownloadUrl` above).
- **MUST:** Include the organization in the storage key (`organizations/<id>/...`) so files are separated by tenant (Section 4.13).
- **MUST:** When a record is deleted, delete its file from storage too — otherwise you pay to store files nobody can reach.
- **SHOULD:** Move slow processing — thumbnails, image resizing, PDF conversion, virus scanning — to a **background job** after the upload (Section 4.10). Pass the `documentId`, not the file.
- **MUST NOT:** Hard-code cloud credentials. Use the IAM role of the server, or environment variables validated in the config module (Section 4.11).

### Large Files: Upload Directly to Cloud Storage

For large files (videos, big imports, anything over about **10 MB**), don't route the file through our server at all. The client uploads **directly** to cloud storage with a **presigned upload URL**:

```text
1. Client  → POST /documents/upload-url  { fileName, mimeType, sizeBytes }
2. Server  → validates type + size, builds the storage key, returns a presigned PUT URL (valid ~5 min)
3. Client  → PUT file bytes directly to cloud storage using that URL
4. Client  → POST /documents/confirm  { storageKey }
5. Server  → checks the object exists in storage (HeadObject), saves the metadata row
```

This keeps large files off our servers' memory and bandwidth, so Node's event loop stays free (Section 4.7).

---

## 4.17 API Documentation (Swagger / OpenAPI)

**MUST:** Every endpoint is documented in **OpenAPI** and browsable in **Swagger UI**. The frontend team, QA, and new developers use it to see every route, its input, and every response it can return.

### Generate the Docs From the Code — Never Write Them by Hand

❌ Bad — a hand-written `swagger.yaml` or JSDoc comments that nobody updates:

```ts
/**
 * @openapi
 * /employees:
 *   post:
 *     requestBody: { name: string, email: string }   ← already out of date
 */
```

Where does it go instead? Each module registers its endpoints in its own **`<name>.docs.ts`** file, **reusing the Zod schemas** from `<name>.validator.ts` and `<name>.types.ts`. If a validator changes, the docs change with it.

```bash
npm install swagger-ui-express @asteasolutions/zod-to-openapi
npm install --save-dev @types/swagger-ui-express
```

> Check that your `@asteasolutions/zod-to-openapi` version supports your Zod major version.

### Setup

```ts
// src/docs/openapi.ts
import {
  extendZodWithOpenApi,
  OpenAPIRegistry,
  OpenApiGeneratorV3,
} from "@asteasolutions/zod-to-openapi";
import { z } from "zod";

extendZodWithOpenApi(z); // enables .openapi() — runs before any *.docs.ts file, because they import this file

export const registry = new OpenAPIRegistry();

export const bearerAuth = registry.registerComponent(
  "securitySchemes",
  "bearerAuth",
  {
    type: "http",
    scheme: "bearer",
    bearerFormat: "JWT",
  },
);

export const generateOpenApiDocument = (): ReturnType<
  OpenApiGeneratorV3["generateDocument"]
> =>
  new OpenApiGeneratorV3(registry.definitions).generateDocument({
    openapi: "3.0.0",
    info: { title: "Interloid HRMS API", version: "1.0.0" },
    servers: [{ url: "/api/v1" }],
  });
```

```ts
// src/docs/schemas.ts — the response envelope from Section 4.14, described for the docs
import { z } from "zod";

const fieldErrorSchema = z.object({ field: z.string(), message: z.string() });

export const errorResponseSchema = z.object({
  success: z.literal(false),
  statusCode: z.number().int(),
  message: z.string(),
  errors: z.array(fieldErrorSchema).optional(),
});

const paginationMetaSchema = z.object({
  page: z.number().int(),
  limit: z.number().int(),
  total: z.number().int(),
  totalPages: z.number().int(),
});

export const successResponseSchema = <T extends z.ZodType>(data: T) =>
  z.object({
    success: z.literal(true),
    statusCode: z.number().int(),
    message: z.string(),
    data,
  });

export const paginatedResponseSchema = <T extends z.ZodType>(item: T) =>
  successResponseSchema(z.array(item)).extend({ meta: paginationMetaSchema });

export const jsonResponse = (description: string, schema: z.ZodType) => ({
  description,
  content: { "application/json": { schema } },
});
```

### Documenting a Module

```ts
// src/modules/employee/employee.docs.ts
import { bearerAuth, registry } from "../../docs/openapi.js";
import {
  errorResponseSchema,
  jsonResponse,
  paginatedResponseSchema,
  successResponseSchema,
} from "../../docs/schemas.js";
import { paginationSchema } from "../../common/validators/pagination.validator.js";
import { idParamSchema } from "../../common/validators/params.validator.js";
import { employeeResponseSchema } from "./employee.types.js";
import { createEmployeeSchema } from "./employee.validator.js";

const security = [{ [bearerAuth.name]: [] }];

registry.registerPath({
  method: "post",
  path: "/employees",
  tags: ["Employees"],
  summary: "Create an employee",
  description: "Roles: admin, hr_manager. Queues a welcome email.",
  security,
  request: {
    body: { content: { "application/json": { schema: createEmployeeSchema } } },
  },
  responses: {
    201: jsonResponse(
      "Employee created successfully",
      successResponseSchema(employeeResponseSchema),
    ),
    400: jsonResponse("Validation failed", errorResponseSchema),
    401: jsonResponse("Authentication required", errorResponseSchema),
    403: jsonResponse("Not allowed", errorResponseSchema),
    409: jsonResponse(
      "An employee with this email already exists",
      errorResponseSchema,
    ),
    429: jsonResponse("Too many requests", errorResponseSchema),
  },
});

registry.registerPath({
  method: "get",
  path: "/employees",
  tags: ["Employees"],
  summary: "List active employees",
  security,
  request: { query: paginationSchema },
  responses: {
    200: jsonResponse(
      "Employees fetched successfully",
      paginatedResponseSchema(employeeResponseSchema),
    ),
    401: jsonResponse("Authentication required", errorResponseSchema),
  },
});

registry.registerPath({
  method: "get",
  path: "/employees/{id}",
  tags: ["Employees"],
  summary: "Get one employee",
  security,
  request: { params: idParamSchema },
  responses: {
    200: jsonResponse(
      "Employee fetched successfully",
      successResponseSchema(employeeResponseSchema),
    ),
    401: jsonResponse("Authentication required", errorResponseSchema),
    404: jsonResponse("Employee not found", errorResponseSchema),
  },
});
```

```ts
// src/modules/employee/index.ts — loading the module also registers its docs
import "./employee.docs.js";

export { default as employeeRoutes } from "./employee.routes.js";
export * as employeeService from "./employee.service.js";
export type { EmployeeResponse } from "./employee.types.js";
```

The docs are served at **`/docs`** (Swagger UI) and **`/docs/openapi.json`** (raw spec) — see the `app.ts` example in Section 4.13.

### Documentation Rules

- **MUST:** A PR that adds or changes an endpoint updates its `<name>.docs.ts` in the **same PR**.
- **MUST:** Document the request (body, params, query), the success response, and **every error status** the endpoint can return (`400`, `401`, `403`, `404`, `409`, `429`).
- **MUST:** Reuse the validator and response schemas — never redefine a request or response shape in a docs file.
- **MUST:** Mark protected endpoints with `security`, and list the allowed roles in `description`.
- **MUST:** Call `.openapi()` (for examples or descriptions) only inside `*.docs.ts` files, never in validators, so the app and its tests don't depend on the docs setup.
- **MUST NOT:** Expose `/docs` in production unless it is protected by authentication.
- **SHOULD:** The frontend generates a typed API client from `/docs/openapi.json` (e.g. with `openapi-typescript`), so frontend and backend types stay in sync.

# 5. Anti-Patterns & Code Smells

Each smell below links back to where the fix is explained.

| ❌ Smell                                                               | Why it hurts                                     | ✅ Fix — where it goes instead                    | Section   |
| ---------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------- | --------- |
| New `.js` files in `src/`                                              | No type checking, bugs reach production          | Write TypeScript                                  | 3.1       |
| `any` types                                                            | Turns off type checking                          | `unknown` + Zod / type checks                     | 3.1       |
| `!` and `as` to silence errors                                         | Hides real `null` / shape bugs                   | Check the value or validate it                    | 3.1       |
| Hand-written types that copy a schema                                  | Types drift out of sync                          | `z.infer`, Prisma types                           | 3.1       |
| One feature spread across `controllers/`, `services/`, `repositories/` | Hard to find everything for a feature            | One module folder per feature                     | 2.5       |
| Importing another module's repository or internal file                 | Skips its business rules, creates tight coupling | Use the other module's service via its `index.ts` | 2.5       |
| Two modules importing each other                                       | Circular dependency, fragile startup             | Move logic to the owning module, or use a job     | 2.5       |
| Business code inside `common/`                                         | `common/` becomes a dumping ground               | The module that owns that business concept        | 2.5, 3.12 |
| Business logic in a route file                                         | Untestable, duplicated                           | The module's service                              | 4.1, 4.4  |
| `prisma.*` calls in controllers                                        | Queries scattered, tenant filters forgotten      | The module's repository                           | 4.5       |
| `res.status(...)` inside services                                      | Service tied to HTTP, can't reuse in workers     | Throw `AppError`; error middleware responds       | 4.8       |
| `try/catch` in every controller                                        | Inconsistent errors, boilerplate                 | Central error middleware                          | 4.8       |
| Empty `catch {}`                                                       | Bugs disappear silently                          | Handle, convert, or rethrow                       | 4.8       |
| Hand-built `res.json({...})` bodies                                    | Every API returns a different shape              | `sendSuccess` + error middleware                  | 4.14      |
| `res.json(user)`                                                       | Leaks password hashes and internal fields        | The module's serializer                           | 4.14      |
| `process.env.X` everywhere                                             | Missing vars fail late, wrong types              | Validated config module                           | 4.11      |
| `readFileSync` / `hashSync` in a handler                               | Blocks every user                                | Async APIs, queue + worker                        | 4.7       |
| Sending email inside the request                                       | Slow responses, lost emails on crash             | The module's queue + worker                       | 4.10      |
| Business logic inside a worker file                                    | Untestable, duplicated                           | Worker calls the module's service                 | 4.10      |
| Sequential `await` for independent calls                               | Slow endpoints                                   | `Promise.all`                                     | 4.6       |
| Missing `await`                                                        | Unhandled rejections                             | `await`, or queue it                              | 4.6       |
| Query inside a loop                                                    | N+1 queries                                      | `include` / batch query                           | 4.12      |
| Unbounded `findMany()`                                                 | Memory blow-ups, slow APIs                       | Pagination with max limit                         | 4.12      |
| Money as float                                                         | Rounding errors in payroll                       | Integer paise/cents or Decimal                    | 4.12      |
| Trusting `req.body.organizationId`                                     | Cross-tenant data leaks                          | `req.user.organizationId`                         | 4.13      |
| In-memory sessions / caches                                            | Broken with multiple instances                   | Redis / database                                  | 4.15      |
| File bytes stored in the database                                      | Huge DB, slow backups and queries                | Cloud storage + metadata row                      | 4.16      |
| Files saved on the server's local disk                                 | Lost on deploy, missing on other instances       | Cloud storage                                     | 4.16      |
| Full public URL saved in the DB                                        | Breaks on bucket/CDN change, can't expire        | Store the key, generate signed URLs               | 4.16      |
| Original filename used as the storage key                              | Path traversal, collisions, leaks data           | `randomUUID()` key                                | 4.16      |
| Multer without `limits`                                                | One request can exhaust memory                   | Shared `uploadSingle` middleware                  | 4.16      |
| Rate limiter's default plain-text reply                                | Breaks the response structure                    | `createRateLimiter` → `TooManyRequestsError`      | 4.8       |
| In-memory rate-limit store with many instances                         | Real limit multiplies by instance count          | Redis store                                       | 4.8       |
| `jwt.verify` without `algorithms`                                      | Algorithm confusion → forged tokens              | Pin `algorithms`, `issuer`, `audience`            | 4.13      |
| Sharing the HS256 secret with another service                          | That service can mint tokens                     | RS256 + public key                                | 4.13      |
| Long-lived access tokens                                               | Stolen token works for days                      | 15-minute access + revocable refresh token        | 4.13      |
| JWT for password-reset links                                           | Can't be single-use                              | Opaque single-use token, stored hashed            | 4.13      |
| Tokens in `localStorage`                                               | Stolen by any XSS bug                            | Memory + `httpOnly` cookie                        | 4.13      |
| Sensitive data in the JWT payload                                      | Anyone can decode it                             | Only `sub`, organization, role                    | 4.13      |
| Hand-written Swagger / JSDoc docs                                      | Out of date within weeks                         | `<name>.docs.ts` reusing Zod schemas              | 4.17      |
| Mixing `.test.ts` and `.spec.ts` in one repo                           | Confusing, easy to miss in configs               | One style per repository                          | 7.2       |
| Load testing production                                                | Real users get slow or failed requests           | Staging with production-like data                 | 7.7       |

Example before → after for the most common smell:

❌ Before

```ts
router.post("/employees/:id/terminate", async (req: any, res: any) => {
  const employee = await prisma.employee.findUnique({
    where: { id: Number(req.params.id) },
  });
  if (!employee) return res.status(404).send("not found");
  await prisma.employee.update({
    where: { id: employee.id },
    data: { status: "terminated" },
  });
  await sendEmail(employee.email, "You have been terminated");
  res.json(employee);
});
```

✅ After

```ts
// src/modules/employee/employee.routes.ts — wiring only
router.post(
  "/:id/terminate",
  authorize("hr_manager"),
  validate(terminateEmployeeSchema),
  employeeController.terminate,
);

// src/modules/employee/employee.controller.ts — HTTP only
export const terminate = async (
  req: Request<object, unknown, TerminateEmployeeInput>,
  res: Response,
): Promise<void> => {
  const { id } = idParamSchema.parse(req.params);

  const employee = await employeeService.terminateEmployee(
    id,
    req.body,
    req.user,
  );

  sendSuccess(res, {
    message: "Employee terminated successfully",
    data: toEmployeeResponse(employee),
  });
};

// src/modules/employee/employee.service.ts — the business rule
export const terminateEmployee = async (
  id: number,
  { lastWorkingDay, reason }: TerminateEmployeeInput,
  currentUser: AuthUser,
): Promise<Employee> => {
  const employee = await getEmployee(id, currentUser);

  if (employee.status === EMPLOYEE_STATUS.TERMINATED) {
    throw new ConflictError("Employee is already terminated");
  }

  const updated = await employeeRepository.update(id, {
    status: EMPLOYEE_STATUS.TERMINATED,
    lastWorkingDay,
    terminationReason: reason,
  });

  await terminationNoticeQueue.add("send", { employeeId: id });

  return updated;
};
```

---

# 6. Tooling

## 6.1 TypeScript Compiler

```bash
npm install --save-dev typescript tsx @types/node @types/express
```

```json
// tsconfig.json — used by the editor, ESLint, and type checking (includes tests)
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "sourceMap": true,
    "outDir": "dist"
  },
  "include": ["src", "tests"]
}
```

```json
// tsconfig.build.json — used to compile production code only
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "rootDir": "src"
  },
  "include": ["src"],
  "exclude": ["**/*.test.ts", "**/*.spec.ts"]
}
```

- **`tsx`** runs TypeScript directly during development (no build step).
- **`tsc`** compiles to `dist/` for production. Production runs the compiled JavaScript, never `tsx`.
- **MUST NOT:** Turn off `strict`, or add `// @ts-ignore`. If a type error is genuinely wrong, use `// @ts-expect-error` with a comment explaining why.

## 6.2 ESLint

Catches bugs and enforces code rules, using type information.

```bash
npm install --save-dev eslint @eslint/js typescript-eslint eslint-config-prettier eslint-plugin-import eslint-import-resolver-typescript @types/k6
```

```js
// eslint.config.js
import js from "@eslint/js";
import tseslint from "typescript-eslint";
import importPlugin from "eslint-plugin-import";
import prettier from "eslint-config-prettier";

export default tseslint.config(
  { ignores: ["dist", "coverage"] },
  js.configs.recommended,
  ...tseslint.configs.recommendedTypeChecked,
  prettier,
  {
    languageOptions: {
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    plugins: { import: importPlugin },
    settings: { "import/resolver": { typescript: true } },
    rules: {
      "no-console": "error",
      "no-var": "error",
      "prefer-const": "error",
      eqeqeq: ["error", "always"],
      "@typescript-eslint/no-explicit-any": "error",
      "@typescript-eslint/no-non-null-assertion": "error",
      "@typescript-eslint/no-floating-promises": "error",
      "@typescript-eslint/explicit-module-boundary-types": "error",
      "@typescript-eslint/consistent-type-imports": "error",
      "@typescript-eslint/no-unused-vars": [
        "error",
        { argsIgnorePattern: "^_" },
      ],
      "import/no-cycle": "error",
      "no-restricted-imports": [
        "error",
        {
          patterns: [
            {
              group: [
                "../*/*.repository.js",
                "../*/*.controller.js",
                "../*/*.routes.js",
              ],
              message:
                "Import other modules only through their index.ts (see Section 2.5).",
            },
          ],
        },
      ],
    },
  },
  {
    files: ["**/*.{test,spec}.ts", "tests/**/*.ts"],
    rules: { "@typescript-eslint/no-non-null-assertion": "off" },
  },
  {
    files: ["src/docs/**/*.ts", "**/*.docs.ts"],
    rules: { "@typescript-eslint/explicit-module-boundary-types": "off" }, // Zod schema builders have very long inferred types
  },
);
```

`import/no-cycle` catches circular dependencies between modules, and `no-restricted-imports` blocks reaching into another module's internals (Section 2.5).

## 6.3 Prettier

Formats code automatically — formatting is never discussed in review.

```json
// .prettierrc
{
  "singleQuote": true,
  "semi": true,
  "trailingComma": "all",
  "printWidth": 100
}
```

Enable **format on save** in your editor.

## 6.4 npm Scripts

```json
{
  "type": "module",
  "engines": { "node": ">=22" },
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "dev:worker": "tsx watch src/worker.ts",
    "build": "tsc -p tsconfig.build.json",
    "start": "node dist/server.js",
    "start:worker": "node dist/worker.js",
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "audit": "npm audit --audit-level=high",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "test:e2e": "vitest run --config vitest.e2e.config.ts",
    "test:perf": "k6 run tests/performance/list-employees.k6.ts"
  }
}
```

## 6.5 Node Version

Commit a `.nvmrc` with the project's Node LTS version so everyone runs the same runtime:

```bash
nvm use
```

## 6.6 Pre-Commit Hooks

Use **Husky** + **lint-staged** so lint and format run on changed files before every commit:

```json
// package.json
"lint-staged": {
  "*.ts": ["eslint --fix", "prettier --write"]
}
```

## 6.7 CI Quality Gate

Every pull request runs:

```bash
npm ci
npm run typecheck
npm run lint
npm run format:check
npm test
npm run build
npm run audit
```

**On merge to `main` and before every release**, CI also runs the E2E tests against the full stack (Section 7.6):

```bash
docker compose -f docker-compose.e2e.yml up -d --build
npm run test:e2e
docker compose -f docker-compose.e2e.yml down -v
```

**Before every release, and on a weekly schedule**, CI runs the performance tests against **staging** (Section 7.7).

Merging is blocked when the pull request checks fail.

---

# 7. Testing

## 7.1 Types of Tests

We use four kinds of tests. Each catches a different kind of bug, and each has its own folder and tool.

| Type | What it checks | Where it lives | Tools | When it runs |
|---|---|---|---|---|
| **Unit** | One service or function, with every dependency mocked | Next to the file, in `src/` | Vitest | Every PR |
| **Integration** | One endpoint through the Express app, with a real test database and external services stubbed | `tests/integration/` | Vitest + Supertest | Every PR |
| **End-to-end (E2E)** | A complete user journey against the **fully running system** (API + worker + database + Redis), with **no mocks** | `tests/e2e/` | Vitest + `fetch`, Docker Compose | Merge to `main`, before release |
| **Performance** | Response times and error rates **under load** | `tests/performance/` | k6 | Before release, weekly, after changing a busy endpoint |

```text
            ▲  Few, slow, broad
           ╱ ╲        Performance
          ╱   ╲       E2E
         ╱     ╲      Integration
        ╱_______╲     Unit
  Many, fast, focused
```

Write **many unit tests**, a good number of **integration tests**, and only a **few E2E tests** for the most important journeys.

## 7.2 Test File Naming

**MUST:** Unit and integration test files end in **`.test.ts`** or **`.spec.ts`**. Our tooling supports both, but each repository uses **one** style — follow what the existing files use, and don't mix them.

| Test type | `.test` style | `.spec` style |
|---|---|---|
| Unit | `src/modules/employee/employee.service.test.ts` | `src/modules/employee/employee.service.spec.ts` |
| Integration | `tests/integration/employees.test.ts` | `tests/integration/employees.spec.ts` |
| E2E | `tests/e2e/employee-onboarding.e2e.test.ts` | `tests/e2e/employee-onboarding.e2e.spec.ts` |
| Performance | `tests/performance/list-employees.k6.ts` | *(same)* |

```ts
// vitest.config.ts — unit + integration tests (npm test)
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    include: ['src/**/*.{test,spec}.ts', 'tests/integration/**/*.{test,spec}.ts'],
    exclude: ['tests/e2e/**', 'tests/performance/**', 'node_modules/**', 'dist/**'],
    coverage: {
      provider: 'v8',
      include: ['src/**/*.ts'],
      exclude: ['src/**/*.{test,spec}.ts', 'src/**/*.docs.ts'],
    },
  },
});
```

```ts
// vitest.e2e.config.ts — E2E tests only (npm run test:e2e)
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    include: ['tests/e2e/**/*.e2e.{test,spec}.ts'],
    testTimeout: 30_000,
  },
});
```

## 7.3 What to Test

Test **behavior**, including failures — not just the happy path. For "create employee":

```text
✅ Valid employee is created (201, success: true)
✅ Invalid email is rejected (400, errors contains the email field)
✅ Duplicate email in the same organization is rejected (409)
✅ Same email in a different organization is allowed
✅ Unauthenticated request is rejected (401)
✅ User without permission is rejected (403)
✅ Too many requests are rejected (429)
✅ Welcome email job is queued
```

## 7.4 Unit Tests — Services (Inside the Module)

Services contain the business rules, so they get the most tests. Unit tests live **next to the file they test**. Mock the repository, queue, and other modules so the test is fast and focused.

```bash
npm install --save-dev vitest @vitest/coverage-v8 supertest @types/supertest
```

```ts
// src/modules/employee/employee.service.test.ts   (or employee.service.spec.ts)
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { ConflictError } from '../../common/errors/app-error.js';
import type { AuthUser } from '../auth/index.js';
import { buildEmployee } from '../../../tests/factories/employee.factory.js';
import * as employeeRepository from './employee.repository.js';
import { createEmployee } from './employee.service.js';

vi.mock('./employee.repository.js');
vi.mock('./employee.queue.js', () => ({ welcomeEmailQueue: { add: vi.fn() } }));
vi.mock('../salary/index.js', () => ({ salaryService: { createForEmployee: vi.fn() } }));

describe('createEmployee', () => {
  const currentUser: AuthUser = { id: 1, organizationId: 1, role: 'hr_manager' };

  const input = {
    name: 'Asha',
    email: 'asha@example.com',
    departmentId: 1,
    joiningDate: new Date('2026-01-01'),
  };

  beforeEach(() => {
    vi.clearAllMocks();
  });

  it('throws ConflictError when the email already exists', async () => {
    vi.mocked(employeeRepository.findByEmail).mockResolvedValue(buildEmployee({ id: 99 }));

    await expect(createEmployee(input, currentUser)).rejects.toBeInstanceOf(ConflictError);
  });
});
```

```ts
// tests/factories/employee.factory.ts
import type { Employee } from '@prisma/client';

export const buildEmployee = (overrides: Partial<Employee> = {}): Employee => ({
  id: 1,
  organizationId: 1,
  departmentId: 1,
  name: 'Asha',
  email: 'asha@example.com',
  status: 'active',
  joiningDate: new Date('2026-01-01'),
  createdAt: new Date('2026-01-01'),
  updatedAt: new Date('2026-01-01'),
  ...overrides,
});
```

Factories give tests complete, correctly typed data without `as` casts. Because modules talk to each other only through `index.ts` (Section 2.5), mocking another module means mocking just one file.

## 7.5 Integration Tests — API Endpoints

Integration tests send real HTTP requests to `app` with **Supertest** — this is why Section 2.4 separates `app.ts` from `server.ts`. They run against a dedicated **test database**, reset between tests, with external services (email, S3, payment) stubbed. They also check the **response structure** (Section 4.14).

```ts
// tests/integration/employees.test.ts   (or employees.spec.ts)
import request from 'supertest';
import { describe, expect, it } from 'vitest';
import { app } from '../../src/app.js';
import { createTestToken } from '../helpers/auth.js';

describe('POST /api/v1/employees', () => {
  it('returns 400 with field errors for an invalid email', async () => {
    const response = await request(app)
      .post('/api/v1/employees')
      .set('Authorization', `Bearer ${createTestToken({ role: 'hr_manager' })}`)
      .send({ name: 'Asha', email: 'not-an-email', departmentId: 1, joiningDate: '2026-01-01' });

    expect(response.status).toBe(400);
    expect(response.body).toMatchObject({
      success: false,
      statusCode: 400,
      message: 'Validation failed',
    });
    expect(response.body.errors).toContainEqual({ field: 'email', message: 'Invalid email address' });
  });

  it('returns 201 with the created employee', async () => {
    const response = await request(app)
      .post('/api/v1/employees')
      .set('Authorization', `Bearer ${createTestToken({ role: 'hr_manager' })}`)
      .send({ name: 'Asha', email: 'asha@example.com', departmentId: 1, joiningDate: '2026-01-01' });

    expect(response.status).toBe(201);
    expect(response.body).toMatchObject({
      success: true,
      statusCode: 201,
      message: 'Employee created successfully',
      data: { name: 'Asha', email: 'asha@example.com' },
    });
  });
});
```

## 7.6 End-to-End (E2E) Tests — Full User Journeys

Integration tests check **one endpoint** with some parts stubbed. E2E tests check that **the whole system works together** — the API, the worker, the database, Redis, and the real login flow — exactly as a user would use it.

| | Integration test | E2E test |
|---|---|---|
| Scope | One endpoint | A journey across several endpoints |
| How it calls the API | Supertest, in the same process | Real HTTP to a running server |
| Mocks | External services stubbed | **None** (local stand-ins like a mail catcher are fine) |
| Auth | Test token helper | Real login |
| Speed | Fast | Slow |

The full stack is started with Docker Compose (`docker-compose.e2e.yml`: API, worker, Postgres, Redis, and a mail catcher such as Mailpit), seeded with a known HR user.

```ts
// tests/e2e/helpers/api.ts
// The test harness reads its own env vars; application code still uses the config module (Section 4.11).
const BASE_URL = process.env.E2E_BASE_URL ?? 'http://localhost:3000';

interface ApiRequest {
  method?: string;
  body?: unknown;
  token?: string;
}

export const callApi = async <T>(
  path: string,
  { method = 'GET', body, token }: ApiRequest = {},
): Promise<{ status: number; body: T }> => {
  const response = await fetch(`${BASE_URL}/api/v1${path}`, {
    method,
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
    },
    body: body === undefined ? undefined : JSON.stringify(body),
  });

  return { status: response.status, body: (await response.json()) as T };
};
```

```ts
// tests/e2e/employee-onboarding.e2e.test.ts
import { describe, expect, it } from 'vitest';
import type { SuccessResponse } from '../../src/common/types/api-response.js';
import type { EmployeeResponse } from '../../src/modules/employee/index.js';
import { callApi } from './helpers/api.js';

describe('Employee onboarding journey', () => {
  it('HR logs in, creates an employee, and finds them in the list', async () => {
    const login = await callApi<SuccessResponse<{ accessToken: string }>>('/auth/login', {
      method: 'POST',
      body: { email: process.env.E2E_HR_EMAIL, password: process.env.E2E_HR_PASSWORD },
    });

    expect(login.status).toBe(200);

    const token = login.body.data.accessToken;
    const email = `e2e-${Date.now()}@example.com`;   // unique per run, so the test can be re-run

    const created = await callApi<SuccessResponse<EmployeeResponse>>('/employees', {
      method: 'POST',
      token,
      body: { name: 'E2E Employee', email, departmentId: 1, joiningDate: '2026-01-01' },
    });

    expect(created.status).toBe(201);

    const fetched = await callApi<SuccessResponse<EmployeeResponse>>(`/employees/${created.body.data.id}`, { token });

    expect(fetched.body).toMatchObject({ success: true, data: { email } });
  });
});
```

### E2E Rules

- **MUST:** Cover only the **critical journeys** — login, employee onboarding, payroll run, document upload. Everything else belongs in unit and integration tests.
- **MUST:** Use **unique data per run** (timestamps, UUIDs) so tests can run again without cleanup.
- **MUST:** Never run E2E tests against production.
- **SHOULD:** Check background effects (like the welcome email) by **polling** the mail catcher's API until the email arrives, with a timeout — never with a fixed `sleep`.

## 7.7 Performance Tests — Behavior Under Load

Performance tests answer: *"Does this endpoint stay fast and error-free when many users hit it at once?"* We use **k6**.

```ts
// tests/performance/list-employees.k6.ts
import { check, sleep } from 'k6';
import http from 'k6/http';
import type { Options } from 'k6/options';

export const options: Options = {
  stages: [
    { duration: '30s', target: 20 },   // ramp up to 20 virtual users
    { duration: '1m', target: 50 },    // hold at 50 virtual users
    { duration: '30s', target: 0 },    // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<300'],   // 95% of requests faster than 300 ms
    http_req_failed: ['rate<0.01'],     // fewer than 1% errors
  },
};

const BASE_URL = __ENV.BASE_URL ?? 'http://localhost:3000';
const TOKEN = __ENV.TOKEN ?? '';

export default function (): void {
  const response = http.get(`${BASE_URL}/api/v1/employees?page=1&limit=20`, {
    headers: { Authorization: `Bearer ${TOKEN}` },
  });

  check(response, { 'status is 200': (r) => r.status === 200 });

  sleep(1);
}
```

```bash
k6 run -e BASE_URL=https://staging.example.com -e TOKEN=<staging-token> tests/performance/list-employees.k6.ts
```

Recent k6 versions run TypeScript files directly; on older versions, use a `.js` file.

### Performance Rules

- **MUST NOT:** Run load tests against **production**. Use **staging** with production-like data volumes.
- **MUST:** Every performance test has **thresholds** (response time and error rate). A test without thresholds can't fail, so it proves nothing.
- **MUST:** Raise the rate limits on staging for the load-test user, or the test will only measure `429` responses. Test the rate limiter itself separately: a quick burst that **expects** `429`.
- **SHOULD:** Load-test the busiest and heaviest endpoints first — login, employee list, payslip download, report generation.
- **SHOULD:** When a threshold fails, find the cause (slow query, missing index, N+1 — Section 4.12) before adding caching or more servers.

## 7.8 Rules for All Tests

- **MUST:** Unit and integration tests never call real external services. Stub HTTP with **nock** or **MSW**, or mock the client module.
- **MUST:** Tests are independent — no test relies on another test's data or order.
- **MUST:** Unit and integration tests pass in every PR; E2E tests pass before every release.
- **SHOULD:** Test names describe behavior: `'rejects duplicate email'`, not `'test 3'`.
- **SHOULD:** Use factories for test data instead of casting partial objects with `as`.
- **AVOID:** Testing private implementation details. Test what a function returns or throws, so internals can be refactored safely.

# 8. Code Review / PR Checklist

Before opening a pull request, verify:

### TypeScript (Section 3.1)

- [ ] All new code is TypeScript; `npm run typecheck` passes.
- [ ] No `any`, no `!`, no unexplained `as`, no `@ts-ignore`.
- [ ] Exported functions have explicit parameter and return types.
- [ ] Input types come from Zod (`z.infer`), database types from Prisma — not written by hand.

### Modules (Section 2.5)

- [ ] New code is inside the module that owns the feature.
- [ ] Files follow the `<module>.<layer>.ts` naming.
- [ ] Other modules are imported only through their `index.ts`.
- [ ] No circular dependencies between modules.
- [ ] Nothing with business meaning was added to `common/`.

### Layers (Section 2)

- [ ] Each piece of code is in the correct layer (route → middleware → controller → service → repository).
- [ ] Controllers and workers contain no business logic and no database calls.
- [ ] Services don't use `req` / `res`.
- [ ] No unnecessary abstractions were introduced.

### Code (Section 3)

- [ ] Prettier and ESLint pass with no warnings.
- [ ] Names are clear; no magic values.
- [ ] No `var`, no `==`, no `console.log`, no commented-out code.

### Async & Errors (Sections 4.6–4.8)

- [ ] No blocking sync calls in request handlers.
- [ ] Independent calls run with `Promise.all`; no missing `await`.
- [ ] Errors are thrown as `AppError` subclasses; nothing is silently swallowed.
- [ ] Error responses don't leak stack traces or internal messages.
- [ ] Each failure throws the matching error class (`ConflictError`, `ForbiddenError`, `TooManyRequestsError`, …).
- [ ] Rate limiters use `createRateLimiter`, so `429` responses follow the standard structure.

### API Responses (Section 4.14)

- [ ] Success responses use `sendSuccess`; no hand-built `res.json({...})`.
- [ ] Responses follow the standard structure (`success`, `statusCode`, `message`, `data` / `errors`).
- [ ] `data` goes through the module's serializer.
- [ ] Lists include pagination `meta`.
- [ ] Messages are human-readable and the status code is correct.

### Data (Section 4.12)

- [ ] All input (body, params, query) is validated with a schema.
- [ ] No N+1 queries; lists are paginated with a max limit.
- [ ] Multi-step writes use a transaction.
- [ ] Schema changes have a new migration; indexes/unique constraints added where needed.
- [ ] Money is stored as integer/Decimal; dates are handled in UTC.

### Security (Sections 4.11, 4.13)

- [ ] Every endpoint is authenticated and authorized.
- [ ] Every query is scoped to the user's organization.
- [ ] Identity and tenant come from `req.user`, never from `req.body`.
- [ ] No secrets in code; new env vars added to the config schema and `.env.example`.
- [ ] No sensitive data in logs or API responses.
- [ ] `npm audit` shows no high/critical issues.
- [ ] `jwt.verify` pins `algorithms`, `issuer`, and `audience`.
- [ ] The JWT algorithm matches the use case (HS256 for our API alone, RS256/ES256 when other services verify).
- [ ] Access tokens expire in 15 minutes; refresh and reset tokens are opaque, hashed, and revocable.
- [ ] The JWT payload contains no sensitive data.

### Jobs & Ops (Sections 4.10, 4.15)

- [ ] Slow work is queued, not done inside the request.
- [ ] Job data is typed; jobs receive IDs, are safe to retry, and call services.
- [ ] No in-memory state that breaks with multiple instances.

### File Uploads (Section 4.16)

- [ ] Files go to cloud storage; only metadata and the storage key are saved in the database.
- [ ] Multer uses memory storage with `fileSize` and `files` limits.
- [ ] The real file type is checked with `file-type`, not just the mimetype.
- [ ] Storage keys are generated with `randomUUID()` and include the organization.
- [ ] Private files are shared only through signed URLs after an authorization check.
- [ ] Deleting a record also deletes its file from storage.
  
### API Documentation (Section 4.17)

- [ ] New or changed endpoints are documented in the module's `<name>.docs.ts`.
- [ ] Docs reuse the validator and response schemas.
- [ ] Every possible error status is listed.

### Testing (Section 7)

- [ ] Test files follow the repository's style (`.test.ts` **or** `.spec.ts`, not both).
- [ ] New behavior has unit tests, including failure cases.
- [ ] Integration tests check the response structure.
- [ ] Critical journeys changed by this PR are covered by an E2E test.
- [ ] Busy endpoints changed by this PR have a performance test with thresholds.
- [ ] Tests don't call real external services.
- [ ] All tests pass locally and in CI.

---

# Quick Reference

```text
1.  Is this written in TypeScript with no any, !, or unexplained as? (Section 3.1)
2.  Which module owns this feature? (Section 2.5)
3.  Is this code in the right layer inside that module? (Section 2)
4.  Am I importing other modules only through their index.ts?
5.  Is the controller only reading req, calling a service, and sending res?
6.  Is all database access inside the module's repository?
7.  Is input validated by a schema before it is used?
8.  Are errors thrown as AppError and handled centrally?
9.  Does every response use the standard structure (sendSuccess / error handler)?
10. Could anything here block the event loop?
11. Are independent awaits running in parallel?
12. Could this query cause N+1, or return an unbounded list?
13. Is the query scoped to the current organization?
14. Is anything trusted from the client that shouldn't be?
15. Does the response data go through the module's serializer?
16. Should this work happen in a background job instead?
17. Are config values read from the config module?
18. Are secrets and personal data kept out of logs?
19. Are failure cases tested?
20. Do typecheck, lint, format, tests, build, and audit all pass?
21. Are uploaded files stored in cloud storage, with only the key in the database? (Section 4.16)
22. Does each failure throw the right error class, including 429 for limits? (Section 4.8)
23. Is the JWT algorithm pinned, and is JWT the right tool for this token? (Section 4.13)
24. Is the endpoint documented in Swagger with all its error responses? (Section 4.17)
25. Do the tests cover unit, integration, and — for critical flows — E2E and performance? (Section 7)
```

---

# Conclusion

These standards are not meant to make Node.js code complicated. They exist so that any developer can open any module and immediately know **what each file is responsible for**, **where related code lives**, and **what every API will return**.

When there is a valid reason to deviate from a guideline, prefer the clear, maintainable solution and document the reason in the PR.

---

_See [How to Contribute](How-to-Contribute) for the full house style._
