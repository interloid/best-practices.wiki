# NestJS Best Practices

## Purpose

This document defines the coding standards and development practices to follow when building and maintaining **NestJS** backend applications (REST APIs written in **TypeScript**, organized into feature modules).

The purpose of these standards is to keep the codebase:

- Readable
- Consistent
- Maintainable
- Secure
- Testable
- Performant
- Easy to review

These guidelines are intended for all developers working on the project, including developers who are new to NestJS.

> **Stack assumed in examples:** Node.js LTS, NestJS 11, **TypeScript (strict mode)**, Express platform, **TypeORM** with PostgreSQL (database — default), **class-validator + class-transformer** (validation — default), nestjs-pino (logging), BullMQ via `@nestjs/bullmq` (background jobs), `@nestjs/config` (configuration), `@nestjs/swagger` (API docs), Jest + Supertest (testing). Projects may choose another ORM (Prisma, MikroORM, Drizzle) or Zod for validation when the requirements call for it — see Section 1.1. The **rules and the layering stay the same** whichever library you use; only the syntax changes.

---

## How to Use This Guide

These standards are organized from NestJS fundamentals to production practices.

Recommended learning order:

```text
Where Does This Code Belong?  (read this first)
        ↓
The Request Lifecycle
        ↓
Modular Project Structure
        ↓
TypeScript Rules
        ↓
Naming & Formatting
        ↓
Modules and Dependency Injection
        ↓
Controllers
        ↓
Validation (DTOs)
        ↓
Services (Business Logic)
        ↓
Repositories and Database
        ↓
Guards (Auth)
        ↓
Error Handling
        ↓
API Response Structure
        ↓
Logging, Jobs, Configuration
        ↓
Security and File Uploads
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

This guide is for freshers and new joiners writing backend code in NestJS.

"Good" NestJS code on our team means:

- All code is written in **strict TypeScript** (Section 3.1).
- Every feature lives in its own **module**, and every piece of code uses the **right NestJS building block** — controller, service, guard, pipe, interceptor, or filter (Section 2), so you always know where to look.
- Dependencies are provided through **dependency injection**, never created with `new` (Section 4.1).
- Input is **validated by DTOs** before it reaches your code, and **never trusted** (Sections 4.3, 4.14).
- Errors are **thrown**, never swallowed, and turned into responses by **one global filter** (Section 4.7).
- Every API returns the **same response structure** for success and failure (Section 4.8).
- Behavior is **covered by tests** that run offline (Section 7).

## 1.1 Default Libraries — and When to Choose Others

Every project starts with the **defaults** below. A project may choose an alternative when its requirements justify it. The decision is made **once, at project start**, and recorded in the project's `README.md`.

**MUST:** Use **one** ORM and **one** request-validation library per project. Never mix two ORMs, or class-validator and Zod, for the same job in one codebase.

### ORM (Database Access)

| Library      | Status         | Choose it when                                                                                                                                                     |
| ------------ | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **TypeORM**  | ✅ **Default** | Most projects. It has official NestJS integration (`@nestjs/typeorm`), its decorator-based entities match the NestJS style, and most of the team already knows it. |
| **Prisma**   | Allowed        | The team wants a schema-first workflow with a generated, fully typed query client, and the strongest type safety on queries.                                       |
| **MikroORM** | Allowed        | The domain is complex and benefits from Unit of Work and identity-map patterns.                                                                                    |
| **Drizzle**  | Allowed        | The team wants lightweight, SQL-like, fully typed queries — for example for serverless deployments.                                                                |

The examples in this guide use TypeORM. The **rules** apply to every ORM: repositories own all queries (Section 4.5), transactions start in services (Section 4.4), every query is scoped to the organization (Section 4.14), and schema changes go only through migrations (Section 4.13).

If your project uses **Prisma**, translate the examples with this table:

| Concept                 | TypeORM (default)                                | Prisma                                                       |
| ----------------------- | ------------------------------------------------ | ------------------------------------------------------------ |
| Table definition        | `@Entity()` class in `entities/<name>.entity.ts` | `model` in `prisma/schema.prisma`                            |
| Record type             | The entity class (`Employee`)                    | Generated type (`import { Employee } from '@prisma/client'`) |
| Inject the database     | `@InjectRepository(Employee)` / `DataSource`     | `PrismaService` (extends `PrismaClient`)                     |
| Register per module     | `TypeOrmModule.forFeature([Employee])`           | Global `PrismaModule`                                        |
| Transaction             | `dataSource.transaction(async (manager) => ...)` | `prisma.$transaction(async (tx) => ...)`                     |
| Load a relation         | `relations: { department: true }`                | `include: { department: true }`                              |
| Unique-constraint error | `QueryFailedError`, Postgres code `23505`        | `PrismaClientKnownRequestError`, code `P2002`                |
| Create a migration      | `npm run migration:generate -- <path>`           | `npx prisma migrate dev --name <name>`                       |
| Health check            | `TypeOrmHealthIndicator`                         | `PrismaHealthIndicator`                                      |

### Request Validation

| Library                                 | Status         | Choose it when                                                                                                                                                                                                                                                       |
| --------------------------------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **class-validator + class-transformer** | ✅ **Default** | Most projects. NestJS's built-in `ValidationPipe` uses them, and the Swagger CLI plugin reads their decorators automatically. One DTO class gives you the type, the validation, **and** the API docs.                                                                |
| **Zod**                                 | Allowed        | Schemas are **shared with a TypeScript frontend** (for example, in a monorepo); validation rules are complex (conditional fields, discriminated unions, cross-field rules); or the same tool should also validate non-HTTP data such as webhooks and queue payloads. |

**Trade-off:** with Zod, the Swagger CLI plugin can't document your request bodies automatically. Use a library such as `nestjs-zod` to generate DTO classes from Zod schemas, or document bodies with `@ApiBody()` by hand (Section 4.16).

Using Zod is shown in Section 4.3.

> **Configuration is different:** environment variables are always validated with Zod (Section 4.12), whichever request-validation library the project uses. That is a startup check, not request validation, so it doesn't break the "one library" rule.

---

# 2. Where Does This Code Belong? (The Golden Rule)

Most rules in this document answer one question:

> **"I have some code — where should it live?"**

NestJS gives you a specific building block for almost every kind of code: controllers, services, guards, pipes, interceptors, filters, and modules. Beginners often put everything into controllers and services because they don't know the other blocks exist. This section is the map. Every "keep X out of Y" rule later in this guide points back here.

## 2.1 The Request Lifecycle

Every request passes through the building blocks **in this order**. Each block has **one job**:

```text
Incoming request
   ↓
Middleware            →  Raw request handling: request ID, HTTP logging              (Section 4.10)
   ↓
Guards                →  Is the user logged in? Is this role allowed here?             (Section 4.6)
   ↓
Interceptors (before) →  Runs before the handler (timing, caching)                     (Section 4.8)
   ↓
Pipes                 →  Validate and transform params, query, and body (DTOs)        (Section 4.3)
   ↓
Controller            →  Calls ONE service method and returns the result              (Section 4.2)
   ↓                      NO business rules. NO database calls.
Service               →  The business workflow and decision logic                     (Section 4.4)
   ↓
Repository            →  All database access for this module's entity                 (Section 4.5)
   ↓
Interceptors (after)  →  Wrap the result in the standard success response            (Section 4.8)
   ↓
Response

Any exception thrown anywhere above  →  Global exception filter  →  standard error response   (Section 4.7)
```

Slow work (emails, PDFs, external APIs, large imports) branches off into **Background Jobs** (Section 4.11).

Once you know this order, many questions answer themselves. Guards run **before** pipes, so a guard cannot rely on a validated body. Interceptors run **after** the controller returns, so the controller never builds the response envelope itself.

## 2.2 Decision Table — "What kind of code is this?"

`<name>` is the module name, e.g. `employee`.

| If the code...                                                         | It belongs in a...             | Location                                                                        | Section   |
| ---------------------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------- | --------- |
| Groups a feature's controllers, providers, imports, and exports        | **Module**                     | `modules/<name>/<name>.module.ts`                                               | 4.1       |
| Maps an HTTP method + URL, takes validated input, returns a result     | **Controller**                 | `modules/<name>/<name>.controller.ts`                                           | 4.2       |
| Defines a database table and its relations                             | **Entity**                     | `modules/<name>/entities/<name>.entity.ts`                                      | 4.5       |
| Configures the database connection and migrations                      | **Database module**            | `database/`                                                                     | 4.5, 4.13 |
| Converts or validates a single value (`ParseIntPipe`, `ParseFilePipe`) | **Pipe**                       | Built-in, or `common/pipes/`                                                    | 4.3       |
| Is a business rule or multi-step workflow                              | **Service**                    | `modules/<name>/<name>.service.ts`                                              | 4.4       |
| Talks to the database                                                  | **Repository**                 | `modules/<name>/<name>.repository.ts`                                           | 4.5       |
| Decides which fields go into the response                              | **Response DTO**               | `modules/<name>/dto/<name>-response.dto.ts`                                     | 4.8       |
| Decides whether a request is allowed (login, roles)                    | **Guard**                      | `common/guards/`                                                                | 4.6       |
| Reads `req.user` or attaches metadata to a route                       | **Custom decorator**           | `common/decorators/`                                                            | 4.6, 4.8  |
| Wraps every successful response                                        | **Interceptor**                | `common/interceptors/`                                                          | 4.8       |
| Turns exceptions into error responses                                  | **Exception filter**           | `common/filters/`                                                               | 4.7       |
| Processes a background job                                             | **Processor**                  | `modules/<name>/<name>.processor.ts`                                            | 4.11      |
| Is a fixed set of values (statuses, queue names)                       | **Constants**                  | `modules/<name>/<name>.constants.ts`                                            | 3.4       |
| Is a TypeScript type used only by this module                          | **Types**                      | `modules/<name>/<name>.types.ts`                                                | 3.1       |
| Reads environment variables                                            | **Config**                     | `config/` + `ConfigService`                                                     | 4.12      |
| Wraps the database client                                              | **PrismaService**              | `prisma/`                                                                       | 4.5       |
| Talks to cloud storage                                                 | **Storage service**            | `common/storage/`                                                               | 4.15      |
| Is a custom HTTP exception (e.g. `TooManyRequestsException`)           | **Exception**                  | `common/exceptions/`                                                            | 4.7       |
| Signs and verifies JWTs                                                | **Token service**              | `modules/auth/token.service.ts`                                                 | 4.6       |
| Documents the response envelope in Swagger                             | **API docs decorators + DTOs** | `common/decorators/api-response.decorator.ts`, `common/dto/api-response.dto.ts` | 4.16      |

## 2.3 The Mental Test

Before writing a line, ask: _"What is this line's job?"_ and _"Which feature does it belong to?"_

- **"Decide something about the business"** → that module's service, never a controller.
- **"Read or write the database"** → that module's repository.
- **"Check the input is well-formed"** → a DTO + the global `ValidationPipe`.
- **"Check the user is allowed"** → a guard (roles) or the service (rules that depend on the record).
- **"Decide what the client sees"** → a response DTO; the interceptor adds the envelope.
- **"Turn a failure into a response"** → throw an exception; the global filter handles it.
- **"Something slow the user shouldn't wait for"** → that module's queue and processor.
- **"Used by every module and has no business meaning"** → `common/`.

## 2.4 Modular Project Structure

```text
src/
├── main.ts                          # Bootstraps the app and starts listening
├── app.module.ts                    # Root module: imports + global guards/pipes/interceptors/filters
├── app.setup.ts                     # Shared app setup used by main.ts AND integration tests (Section 4.17)
├── types/
│   └── express.d.ts                 # Adds req.user to Express's Request type
├── config/
│   └── env.validation.ts            # Validated environment variables (Section 4.12)
├── database/
│   ├── database.module.ts           # TypeORM connection (Section 4.5)
│   ├── data-source.ts               # Used by the TypeORM CLI for migrations (Section 4.13)
│   └── migrations/
├── common/                          # Shared code with NO business meaning
│   ├── decorators/
│   │   ├── api-response.decorator.ts     # Swagger docs for the response envelope (Section 4.16)
│   │   ├── current-user.decorator.ts
│   │   ├── public.decorator.ts
│   │   ├── roles.decorator.ts
│   │   └── response-message.decorator.ts
│   ├── dto/
│   │   ├── api-response.dto.ts           # Envelope classes for Swagger (Section 4.16)
│   │   └── pagination-query.dto.ts
│   ├── exceptions/
│   │   ├── field-validation.exception.ts
│   │   └── too-many-requests.exception.ts
│   ├── filters/
│   │   └── all-exceptions.filter.ts
│   ├── guards/
│   │   ├── jwt-auth.guard.ts
│   │   └── roles.guard.ts
│   ├── interceptors/
│   │   └── transform-response.interceptor.ts
│   ├── pipes/
│   │   └── validation.pipe.ts
│   ├── storage/
│   │   ├── storage.module.ts
│   │   ├── storage.service.ts
│   │   └── storage.types.ts
│   └── types/
│       ├── api-response.ts
│       └── paginated-result.ts
└── modules/
    ├── employee/
    |   │   ├── entities/
    │   │   └── employee.entity.ts
    │   ├── dto/
    │   │   ├── create-employee.dto.ts
    │   │   ├── update-employee.dto.ts
    │   │   └── employee-response.dto.ts
    │   ├── employee.module.ts
    │   ├── employee.controller.ts
    │   ├── employee.service.ts
    │   ├── employee.repository.ts
    │   ├── employee.processor.ts
    │   ├── employee.constants.ts
    │   ├── employee.types.ts
    │   └── employee.service.spec.ts      # or employee.service.test.ts (Section 7.2)
    ├── auth/
    │   ├── auth.module.ts
    │   ├── auth.constants.ts
    │   ├── auth.types.ts
    │   ├── token.service.ts              # Signs / verifies JWTs (Section 4.6)
    │   └── ...
    ├── employee-document/
    ├── salary/
    └── health/
test/
├── factories/                       # Test data builders (Section 7.4)
├── helpers/
├── integration/                     # API tests through AppModule, in-process (Section 7.5)
├── e2e/                             # Full user journeys against the running system (Section 7.6)
├── performance/                     # k6 load tests (Section 7.7)
├── jest-integration.json
└── jest-e2e.json
docker-compose.e2e.yml               # Full stack for E2E tests
```

**MUST:** Every file is named `<name>.<type>.ts` (`employee.service.ts`, `jwt-auth.guard.ts`, `create-employee.dto.ts`), so you can tell what a file is from its name alone.

**SHOULD:** Use the Nest CLI to generate files so names and wiring stay consistent (Section 6.1).

## 2.5 Module Rules

### One Module = One Business Feature

A module owns **everything** for one feature: its controller, service, repository, DTOs, jobs, and types. To understand "how employees work", a developer opens one folder.

❌ Bad — one feature spread across type-based folders:

```text
src/controllers/employee.controller.ts
src/services/employee.service.ts
src/dto/create-employee.dto.ts
```

✅ Good — one feature, one folder:

```text
src/modules/employee/employee.controller.ts
src/modules/employee/employee.service.ts
src/modules/employee/dto/create-employee.dto.ts
```

### Export Only the Service

A module's `exports` array is its **public API**. Other modules can inject only what is exported.

❌ Bad — the repository is exported, so other modules can bypass the business rules:

```ts
@Module({
  providers: [SalaryService, SalaryRepository],
  exports: [SalaryService, SalaryRepository],
})
export class SalaryModule {}
```

✅ Good

```ts
@Module({
  providers: [SalaryService, SalaryRepository],
  exports: [SalaryService],
})
export class SalaryModule {}
```

### Use Another Module by Importing It

❌ Bad — adding another module's provider to your own `providers` array:

```ts
@Module({
  providers: [EmployeeService, SalaryRepository], // creates a second, separate SalaryRepository
})
export class EmployeeModule {}
```

Why it hurts: it creates a **second instance** of the provider, skips the salary module's business rules, and couples the two modules tightly.

Where does it go instead? **Import the module** and inject its **exported service**:

✅ Good

```ts
@Module({
  imports: [SalaryModule],
  controllers: [EmployeeController],
  providers: [EmployeeService, EmployeeRepository],
  exports: [EmployeeService],
})
export class EmployeeModule {}
```

```ts
@Injectable()
export class EmployeeService {
  constructor(private readonly salaryService: SalaryService) {}
}
```

**Entities and relations:** an entity may reference another module's entity for a **relation** (for example, `Employee` → `Department`), and a repository may **read** that relation with `relations: { department: true }`. **Writing** to another module's table still goes through that module's exported service.

**Rule:** A module only uses another module's **exported service** — never its repository, controller, or internal files.

### Avoid Circular Dependencies and `forwardRef`

If `EmployeeModule` imports `SalaryModule` and `SalaryModule` imports `EmployeeModule`, NestJS fails to start unless you use `forwardRef()`. **Treat `forwardRef` as a warning sign, not a fix.** Instead:

- Move the shared logic into the module that **owns** that data.
- Trigger the second step with a **background job** (Section 4.11) instead of a direct call.

### Global Modules Are for Infrastructure Only

**MUST:** Only infrastructure modules may be `@Global()` — `ConfigModule`, `PrismaModule`, `StorageModule`, `LoggerModule`. **Never** make a feature module global; it hides which modules depend on it.

### What Goes in `common/`

Only code that is **used by many modules** and has **no business meaning**: guards, filters, interceptors, decorators, the pagination DTO, response types. If code mentions employees, salaries, or any business concept, it belongs in a module — not `common/`.

---

# 3. TypeScript, Naming & Formatting

Formatting is enforced automatically by **Prettier** and **ESLint**, and types by the **TypeScript compiler** (Section 6). Don't argue about formatting in code review — run the tools.

## 3.1 TypeScript Rules

**MUST:** All code uses TypeScript with `"strict": true` (Section 6.2). The Nest CLI starter turns several strict options **off** — turn them on in every project.

### Never Use `any`

❌ Bad

```ts
async handleWebhook(@Body() payload: any) {
  return this.paymentService.process(payload.data.id);
}
```

Where does it go instead? Every `@Body()`, `@Query()`, and `@Param()` gets a **DTO class** or a **pipe** (Section 4.3). For values from outside the request (webhook payloads, third-party responses), use `unknown` and check them.

✅ Good

```ts
async handleWebhook(@Body() dto: PaymentWebhookDto): Promise<void> {
  await this.paymentService.process(dto.data.id);
}
```

In `catch` blocks, the error is `unknown` — check it before using it:

```ts
try {
  await this.paymentClient.charge(order);
} catch (err: unknown) {
  if (err instanceof PaymentTimeoutError) {
    throw new ServiceUnavailableException("Payment provider is not responding");
  }

  throw err;
}
```

### Type Public Methods Explicitly

**MUST:** Public methods of controllers, services, and repositories declare **parameter types and a return type**. Local variables can be inferred.

```ts
async getEmployee(id: number, currentUser: AuthUser): Promise<Employee> {
  const employee = await this.employeeRepository.findById(id, currentUser.organizationId);   // inferred
  ...
}
```

### Never Write the Same Type Twice

| Type of data         | Source of truth                                                        | How to use it                                           |
| -------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------- |
| Request input        | DTO class (`CreateEmployeeDto`) — or `z.infer<typeof schema>` with Zod | Use it as the parameter type                            |
| Partial update input | `PartialType(CreateEmployeeDto)` — or `schema.partial()` with Zod      | Derived — never copy the fields                         |
| Database records     | Entity class (`Employee`)                                              | `import { Employee } from './entities/employee.entity'` |
| API response data    | Response DTO (`EmployeeResponseDto`)                                   | Returned by the controller                              |
| Response envelope    | `common/types/api-response.ts`                                         | `SuccessResponse<T>`, `ErrorResponse`                   |

**One allowed exception:** DTO and entity properties use the **definite assignment** `!` (`name!: string;`), because the `ValidationPipe` or TypeORM fills them, not a constructor. This is not the non-null assertion operator and is not flagged by ESLint.

### Avoid `as` and `!`

`as` and `!` tell the compiler "trust me" — and hide real bugs.

❌ Bad

```ts
const employee = await this.employeeRepository.findById(id, orgId);

return employee!.name; // crashes if not found
```

✅ Good

```ts
const employee = await this.employeeRepository.findById(id, orgId);

if (!employee) {
  throw new NotFoundException("Employee not found");
}

return employee.name; // TypeScript now knows it's not null
```

**One allowed exception:** DTO properties use the **definite assignment** `!` (`name!: string;`) because the `ValidationPipe` fills them, not a constructor. This is not the non-null assertion operator and is not flagged by ESLint.

### Don't Use `import type` for Injected Classes

❌ Bad — DI breaks at runtime with "Nest can't resolve dependencies":

```ts
import type { SalaryService } from '../salary/salary.service';

constructor(private readonly salaryService: SalaryService) {}
```

✅ Good

```ts
import { SalaryService } from "../salary/salary.service";
```

NestJS reads constructor parameter types **at runtime** (via `emitDecoratorMetadata`) to know what to inject. A type-only import is erased during compilation, so the class is gone. Use `import type` only for interfaces and types that are never injected.

### Other TypeScript Rules

- **SHOULD:** Use `interface` for object shapes and `type` for unions and derived types.
- **MUST:** Type names are `PascalCase` with no `I` prefix — `AuthUser`, not `IAuthUser`.
- **SHOULD:** Put types used only inside a module in `<name>.types.ts`; shared types in `common/types/`.

### Typing `req.user`

The JWT guard (Section 4.6) adds `req.user`. Tell TypeScript about it once:

```ts
// src/types/express.d.ts
import type { AuthUser } from "../modules/auth/auth.types";

declare global {
  namespace Express {
    interface Request {
      user: AuthUser; // set by JwtAuthGuard on protected routes
    }
  }
}

export {};
```

```ts
// src/modules/auth/auth.constants.ts
export const USER_ROLES = ["admin", "hr_manager", "employee"] as const;
export const JWT_ALGORITHM = "HS256";
```

```ts
// src/modules/auth/auth.types.ts
import type { USER_ROLES } from "./auth.constants";

export type UserRole = (typeof USER_ROLES)[number]; // derived, not written twice

export interface AuthUser {
  id: number;
  organizationId: number;
  role: UserRole;
}
```

In controllers, never read `req.user` directly — use the `@CurrentUser()` decorator (Section 4.6).

---

## 3.2 Naming Conventions

| Thing                       | Convention                                                                       | Example                                                              |
| --------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Module folders              | singular `kebab-case`                                                            | `employee/`, `leave-request/`                                        |
| Files                       | `kebab-case.<type>.ts`                                                           | `employee.service.ts`, `jwt-auth.guard.ts`, `create-employee.dto.ts` |
| Classes                     | `PascalCase` + type suffix                                                       | `EmployeeService`, `EmployeeController`, `RolesGuard`                |
| DTOs                        | `<Action><Entity>Dto`, `<Entity>ResponseDto`                                     | `CreateEmployeeDto`, `EmployeeResponseDto`                           |
| Methods, variables          | `camelCase`, methods start with a verb                                           | `createEmployee`, `findByEmail`                                      |
| Booleans                    | `is` / `has` / `can` prefix                                                      | `isActive`, `hasAccess`                                              |
| Constants, injection tokens | `UPPER_SNAKE_CASE`                                                               | `MAX_PAGE_SIZE`, `WELCOME_EMAIL_QUEUE`                               |
| Interfaces, types           | `PascalCase`, no `I` prefix                                                      | `AuthUser`, `EmployeeWithDepartment`                                 |
| Test files                  | `*.spec.ts` **or** `*.test.ts` — one style per repository; E2E files add `.e2e-` | `employee.service.spec.ts`, `employee-onboarding.e2e-spec.ts`        |

❌ Bad

```ts
export class employeeSvc {}
const ec = await this.employeeRepository.countActive(orgId);
async handle() {}
```

✅ Good

```ts
export class EmployeeService {}
const activeEmployeeCount = await this.employeeRepository.countActive(orgId);
async terminateEmployee() {}
```

---

## 3.3 Code Style

**MUST:** Two spaces, single quotes, semicolons, trailing commas — set in `.prettierrc` (Section 6.4).

**MUST:** Use `const` by default, `let` only when reassigning, never `var`.

**MUST:** Use `===` and `!==`, never `==` or `!=`.

**SHOULD:** Separate logical steps inside a method with one blank line. If a method needs scrolling, split it into smaller, named private methods.

```ts
async createEmployee(dto: CreateEmployeeDto, currentUser: AuthUser): Promise<Employee> {
  await this.ensureEmailIsUnique(dto.email, currentUser.organizationId);

  const employee = await this.employeeRepository.create({ ...dto, organizationId: currentUser.organizationId });

  await this.welcomeEmailQueue.add('send', { employeeId: employee.id });

  return employee;
}
```

The reader sees the workflow: **check → create → queue email → return**.

**MUST:** Inject dependencies as `private readonly` constructor parameters (Section 4.1).

---

## 3.4 Constants and Magic Values

❌ Bad

```ts
if (retryCount > 3) {
}
if (employee.status === "actve") {
} // typo, silently false
```

Where does it go instead? A **named constant** in `<name>.constants.ts`, or a **Prisma enum** for values stored in the database. Values that vary by environment go in **config** (Section 4.12).

✅ Good

```ts
// src/modules/employee/employee.constants.ts
export enum EmployeeStatus {
  PRE_JOINING = "pre_joining",
  ACTIVE = "active",
  TERMINATED = "terminated",
}
```

```ts
// src/modules/employee/entities/employee.entity.ts — the database enforces it too
@Column({ type: 'enum', enum: EmployeeStatus, default: EmployeeStatus.PRE_JOINING })
status!: EmployeeStatus;
```

```ts
if (employee.status === EmployeeStatus.ACTIVE) {
}
```

---

## 3.5 Comments and Leftover Code

- Comments explain **why**, not **what**. Types and names already explain _what_.
- **AVOID:** Commented-out code — Git keeps history.
- **MUST NOT:** Leave `console.log` in code — use the `Logger` (Section 4.10). ESLint's `no-console` rule catches it.
- Use `TODO` / `FIXME` only with a reason or ticket: `// TODO(HR-142): Move PDF generation to a background job.`

❌ Bad

```ts
// Find the employee
const employee = await this.employeeRepository.findById(id, orgId);
// await this.smsService.send(employee.phone);
console.log("here", employee);
```

✅ Good

```ts
// Pre-joining employees may be edited until their joining date,
// so attendance setup uses joiningDate instead of createdAt.
const attendanceStartDate = employee.joiningDate;
```

---

# 4. Core Practices

## 4.1 Modules and Dependency Injection

### Inject, Never `new`

❌ Bad

```ts
@Injectable()
export class EmployeeService {
  private readonly salaryService = new SalaryService(
    new SalaryRepository(new DataSource(options)),
  );
}
```

Why it hurts: this creates extra database connections, skips NestJS lifecycle hooks, and makes the class impossible to test with mocks.

Where does it go instead? Declare the dependency in the **constructor**; NestJS creates and shares one instance.

✅ Good

```ts
@Injectable()
export class EmployeeService {
  constructor(
    private readonly employeeRepository: EmployeeRepository,
    private readonly salaryService: SalaryService,
  ) {}
}
```

### Providers Are Singletons — Never Store Request Data in Fields

By default, every provider has **one instance shared by all requests**.

❌ Bad — one user's data leaks into another user's request:

```ts
@Injectable()
export class EmployeeService {
  private currentUser?: AuthUser;

  setUser(user: AuthUser): void {
    this.currentUser = user;
  }
}
```

✅ Good — pass request data as **method parameters**:

```ts
async getEmployee(id: number, currentUser: AuthUser): Promise<Employee> { ... }
```

**AVOID:** `Scope.REQUEST` providers just to access the current user. They are recreated on every request, slow the app down, and make every provider that depends on them request-scoped too. Use `@CurrentUser()` in the controller and pass the user down (Section 4.6).

### Wrap External Clients in Providers

Third-party clients (S3, payment gateways, email providers) are wrapped in an `@Injectable()` service, so they can be configured from `ConfigService` and replaced with mocks in tests (Sections 4.15, 7.2).

---

## 4.2 Controllers — Keep Them Thin

A controller has exactly three jobs: **receive validated input → call one service method → return the result.** The response envelope is added by the interceptor (Section 4.8); errors are handled by the filter (Section 4.7).

❌ Bad — the controller does everything:

```ts
@Controller("employees")
export class EmployeeController {
  constructor(
    @InjectRepository(Employee)
    private readonly employees: Repository<Employee>,
    @InjectRepository(Salary) private readonly salaries: Repository<Salary>,
  ) {}

  @Post()
  async create(@Body() body: any, @Res() res: Response) {
    if (!body.email || !body.email.includes("@")) {
      return res.status(400).json({ message: "Invalid email" });
    }

    try {
      const existing = await this.employees.findOneBy({ email: body.email });

      if (existing) {
        return res.status(409).json({ msg: "Email exists" });
      }

      const employee = await this.employees.save(this.employees.create(body));
      await this.salaries.save(
        this.salaries.create({ employeeId: employee.id }),
      );
      await this.emailClient.send(employee.email);

      return res.status(201).json(employee);
    } catch (e) {
      return res.status(500).json({ error: (e as Error).message });
    }
  }
}
```

Why it hurts: validation, business rules, database access, email sending, error handling, and response shaping are all tangled together. `body: any` lets anything through, including `organizationId` and `role`. `@Res()` bypasses the interceptor and filter, so every response has a different shape. It writes to another module's table and leaks every database column.

Where does each piece go instead? (see Section 2.2)

| Piece                                  | Destination                                                      |
| -------------------------------------- | ---------------------------------------------------------------- |
| Email format check, allowed fields     | `CreateEmployeeDto` + global `ValidationPipe` (Section 4.3)      |
| "Email must be unique" rule + workflow | `EmployeeService` (Section 4.4)                                  |
| `this.employees.*` queries             | `EmployeeRepository` (Section 4.5)                               |
| Creating the salary record             | `SalaryService`, via `SalaryModule` (Section 2.5)                |
| Sending the email                      | Queue + processor (Section 4.11)                                 |
| Choosing response fields               | `EmployeeResponseDto` (Section 4.8)                              |
| Response envelope                      | `TransformResponseInterceptor` (Section 4.8)                     |
| 400 / 409 / 500 responses              | Throw an exception; `AllExceptionsFilter` responds (Section 4.7) |
| Who may call this endpoint             | `@Roles()` + `RolesGuard` (Section 4.6)                          |

✅ Good — the controller after the move:

```ts
// src/modules/employee/employee.controller.ts
import {
  Body,
  Controller,
  Delete,
  Get,
  Param,
  ParseIntPipe,
  Patch,
  Post,
  Query,
} from "@nestjs/common";
import { ApiBearerAuth, ApiTags } from "@nestjs/swagger";
import { CurrentUser } from "../../common/decorators/current-user.decorator";
import { ResponseMessage } from "../../common/decorators/response-message.decorator";
import { Roles } from "../../common/decorators/roles.decorator";
import { PaginationQueryDto } from "../../common/dto/pagination-query.dto";
import { PaginatedResult } from "../../common/types/paginated-result";
import { AuthUser } from "../auth/auth.types";
import { CreateEmployeeDto } from "./dto/create-employee.dto";
import { EmployeeResponseDto } from "./dto/employee-response.dto";
import { UpdateEmployeeDto } from "./dto/update-employee.dto";
import { EmployeeService } from "./employee.service";

@ApiTags("Employees")
@ApiBearerAuth()
@Controller("employees")
export class EmployeeController {
  constructor(private readonly employeeService: EmployeeService) {}

  @Post()
  @Roles("admin", "hr_manager")
  @ResponseMessage("Employee created successfully")
  async create(
    @Body() dto: CreateEmployeeDto,
    @CurrentUser() currentUser: AuthUser,
  ): Promise<EmployeeResponseDto> {
    const employee = await this.employeeService.createEmployee(
      dto,
      currentUser,
    );

    return EmployeeResponseDto.fromEntity(employee);
  }

  @Get()
  @ResponseMessage("Employees fetched successfully")
  async list(
    @Query() query: PaginationQueryDto,
    @CurrentUser() currentUser: AuthUser,
  ): Promise<PaginatedResult<EmployeeResponseDto>> {
    const { items, total } = await this.employeeService.listActiveEmployees(
      query,
      currentUser,
    );

    return new PaginatedResult(
      items.map((employee) => EmployeeResponseDto.fromEntity(employee)),
      query,
      total,
    );
  }

  @Get(":id")
  @ResponseMessage("Employee fetched successfully")
  async show(
    @Param("id", ParseIntPipe) id: number,
    @CurrentUser() currentUser: AuthUser,
  ): Promise<EmployeeResponseDto> {
    const employee = await this.employeeService.getEmployee(id, currentUser);

    return EmployeeResponseDto.fromEntity(employee);
  }

  @Patch(":id")
  @Roles("admin", "hr_manager")
  @ResponseMessage("Employee updated successfully")
  async update(
    @Param("id", ParseIntPipe) id: number,
    @Body() dto: UpdateEmployeeDto,
    @CurrentUser() currentUser: AuthUser,
  ): Promise<EmployeeResponseDto> {
    const employee = await this.employeeService.updateEmployee(
      id,
      dto,
      currentUser,
    );

    return EmployeeResponseDto.fromEntity(employee);
  }

  @Delete(":id")
  @Roles("admin", "hr_manager")
  @ResponseMessage("Employee deleted successfully")
  async remove(
    @Param("id", ParseIntPipe) id: number,
    @CurrentUser() currentUser: AuthUser,
  ): Promise<null> {
    await this.employeeService.deleteEmployee(id, currentUser);

    return null;
  }
}
```

### Controller Rules

- **MUST NOT:** Inject a TypeORM `Repository`, the `DataSource`, or a module repository into a controller.
- **MUST NOT:** Use `try/catch` in controllers to build error responses — let exceptions reach the filter.
- **MUST NOT:** Use `@Res()` / `@Req()` to send responses. It turns off interceptors and the standard response structure. The only exception is streaming a file, and then use `@Res({ passthrough: true })`.
- **SHOULD:** Use `@HttpCode(HttpStatus.OK)` when a `POST` action does not create anything (e.g. `login`), because NestJS returns `201` for `POST` by default.

---

## 4.3 Validation — DTOs and the ValidationPipe

**MUST:** Every `@Body()` and `@Query()` is a **DTO class** with class-validator decorators. Every `@Param()` uses a pipe (`ParseIntPipe`, `ParseUUIDPipe`) or a DTO.

❌ Bad — manual checks inside the controller or service:

```ts
if (!dto.name || typeof dto.name !== "string" || dto.name.length > 100) {
  throw new BadRequestException("Invalid name");
}
```

Where does it go instead? Rules about the **shape** of input go on the **DTO**. The global **`ValidationPipe`** checks them before the controller runs.

✅ Good

```ts
// src/modules/employee/dto/create-employee.dto.ts
import { Transform, Type } from "class-transformer";
import {
  IsDate,
  IsEmail,
  IsInt,
  IsNotEmpty,
  IsPositive,
  IsString,
  MaxLength,
} from "class-validator";

const trim = ({ value }: { value: unknown }): unknown =>
  typeof value === "string" ? value.trim() : value;

export class CreateEmployeeDto {
  @Transform(trim)
  @IsString({ message: "Name is required" })
  @IsNotEmpty({ message: "Name is required" })
  @MaxLength(100, { message: "Name must be at most 100 characters" })
  name!: string;

  @Transform(({ value }: { value: unknown }) =>
    typeof value === "string" ? value.trim().toLowerCase() : value,
  )
  @IsEmail({}, { message: "Invalid email address" })
  email!: string;

  @Type(() => Number)
  @IsInt({ message: "Department is required" })
  @IsPositive({ message: "Department is required" })
  departmentId!: number;

  @Type(() => Date)
  @IsDate({ message: "Joining date must be a valid date" })
  joiningDate!: Date;
}
```

```ts
// src/modules/employee/dto/update-employee.dto.ts
import { PartialType } from "@nestjs/swagger";
import { CreateEmployeeDto } from "./create-employee.dto";

export class UpdateEmployeeDto extends PartialType(CreateEmployeeDto) {}
```

`PartialType` makes every field optional **without copying** them (Section 3.1). Import it from `@nestjs/swagger` so the API docs stay correct.

### One Global ValidationPipe

```ts
// src/common/pipes/validation.pipe.ts
import { ValidationPipe, type ValidationError } from "@nestjs/common";
import { FieldValidationException } from "../exceptions/field-validation.exception";
import type { FieldError } from "../types/api-response";

const toFieldErrors = (
  errors: ValidationError[],
  parentPath = "",
): FieldError[] =>
  errors.flatMap((error) => {
    const field = parentPath
      ? `${parentPath}.${error.property}`
      : error.property;
    const ownErrors = Object.values(error.constraints ?? {}).map((message) => ({
      field,
      message,
    }));

    return [...ownErrors, ...toFieldErrors(error.children ?? [], field)];
  });

export const createValidationPipe = (): ValidationPipe =>
  new ValidationPipe({
    whitelist: true, // strips properties that have no decorator
    transform: true, // turns the plain body into a DTO instance, converts types
    stopAtFirstError: true, // one message per field
    exceptionFactory: (errors) =>
      new FieldValidationException(toFieldErrors(errors)),
  });
```

```ts
// src/app.module.ts — registered as a global provider (Section 4.17)
{ provide: APP_PIPE, useFactory: createValidationPipe },
```

- **`whitelist: true`** strips unknown fields, so a client can never set `organizationId`, `role`, or `salary` unless the DTO allows it (Section 4.14).
- The messages in the decorators (`'Invalid email address'`) are exactly what the client sees in the `errors` array (Section 4.8), so write them for humans.

### Params and Query

```ts
@Get(':id')
async show(@Param('id', ParseIntPipe) id: number): Promise<EmployeeResponseDto> { ... }
```

```ts
// src/common/dto/pagination-query.dto.ts
import { Type } from "class-transformer";
import { IsInt, IsOptional, Max, Min } from "class-validator";

export const MAX_PAGE_SIZE = 100;

export class PaginationQueryDto {
  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  page: number = 1;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(MAX_PAGE_SIZE, { message: `Limit must be at most ${MAX_PAGE_SIZE}` })
  limit: number = 20;
}
```

### Nested Objects

Nested DTOs need **both** `@ValidateNested()` and `@Type()`, or they are not validated at all:

```ts
@ValidateNested()
@Type(() => AddressDto)
address!: AddressDto;
```

**Validation vs. business rules:** the DTO checks _shape_ ("is this a valid email?"). The service checks _business rules_ ("is this email already used in our organization?"). Don't mix them.

### Using Zod Instead (When the Project Chooses It)

If the project chose Zod (Section 1.1), Zod schemas replace the DTO classes and a small pipe replaces the global `ValidationPipe`. The **rules don't change**: validate before the controller runs, strip unknown fields, and return the same `400` field errors (Section 4.8).

```ts
// src/modules/employee/dto/create-employee.schema.ts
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
// src/common/pipes/zod-validation.pipe.ts
import type { PipeTransform } from "@nestjs/common";
import type { ZodType } from "zod";
import { FieldValidationException } from "../exceptions/field-validation.exception";

export class ZodValidationPipe<T> implements PipeTransform<unknown, T> {
  constructor(private readonly schema: ZodType<T>) {}

  transform(value: unknown): T {
    const result = this.schema.safeParse(value);

    if (!result.success) {
      throw new FieldValidationException(
        result.error.issues.map((issue) => ({
          field: issue.path.join("."),
          message: issue.message,
        })),
      );
    }

    return result.data;
  }
}
```

```ts
// src/modules/employee/employee.controller.ts
@Post()
@Roles('admin', 'hr_manager')
@ResponseMessage('Employee created successfully')
async create(
  @Body(new ZodValidationPipe(createEmployeeSchema)) dto: CreateEmployeeInput,
  @CurrentUser() currentUser: AuthUser,
): Promise<EmployeeResponseDto> { ... }
```

- `z.object()` **strips unknown fields** by default, so it protects you the same way `whitelist: true` does.
- The global `ValidationPipe` ignores parameters whose type isn't a DTO class, so a Zod-typed parameter is never validated twice. Still, new code in a project uses **only one** approach (Section 1.1).
- For Swagger, generate DTO classes from the schemas (for example with `nestjs-zod`'s `createZodDto`), or describe bodies with `@ApiBody()` (Section 4.16).

---

## 4.4 Services — Where Business Logic Lives

A service owns a business operation from start to finish. It does not know about `Request` or `Response`, so it can be called from a controller, a processor, a script, a test, or another module.

✅ Good

```ts
// src/modules/employee/employee.service.ts
import { InjectQueue } from "@nestjs/bullmq";
import {
  ConflictException,
  Injectable,
  NotFoundException,
} from "@nestjs/common";
import { Queue } from "bullmq";
import { DataSource } from "typeorm";
import { PaginationQueryDto } from "../../common/dto/pagination-query.dto";
import { AuthUser } from "../auth/auth.types";
import { SalaryService } from "../salary/salary.service";
import { CreateEmployeeDto } from "./dto/create-employee.dto";
import { WELCOME_EMAIL_QUEUE } from "./employee.constants";
import { EmployeeRepository } from "./employee.repository";
import { WelcomeEmailJobData } from "./employee.types";
import { Employee } from "./entities/employee.entity";

@Injectable()
export class EmployeeService {
  constructor(
    private readonly dataSource: DataSource,
    private readonly employeeRepository: EmployeeRepository,
    private readonly salaryService: SalaryService,
    @InjectQueue(WELCOME_EMAIL_QUEUE)
    private readonly welcomeEmailQueue: Queue<WelcomeEmailJobData>,
  ) {}

  async createEmployee(
    dto: CreateEmployeeDto,
    currentUser: AuthUser,
  ): Promise<Employee> {
    const existing = await this.employeeRepository.findByEmail(
      dto.email,
      currentUser.organizationId,
    );

    if (existing) {
      throw new ConflictException("An employee with this email already exists");
    }

    const employee = await this.dataSource.transaction(async (manager) => {
      const created = await this.employeeRepository.create(
        { ...dto, organizationId: currentUser.organizationId },
        manager,
      );

      await this.salaryService.createForEmployee(created.id, manager);

      return created;
    });

    await this.welcomeEmailQueue.add("send", { employeeId: employee.id });

    return employee;
  }

  async getEmployee(id: number, currentUser: AuthUser): Promise<Employee> {
    const employee = await this.employeeRepository.findById(
      id,
      currentUser.organizationId,
    );

    if (!employee) {
      throw new NotFoundException("Employee not found");
    }

    return employee;
  }

  async listActiveEmployees(
    { page, limit }: PaginationQueryDto,
    currentUser: AuthUser,
  ): Promise<{ items: Employee[]; total: number }> {
    const [items, total] = await this.employeeRepository.findActiveAndCount(
      currentUser.organizationId,
      {
        skip: (page - 1) * limit,
        take: limit,
      },
    );

    return { items, total };
  }
}
```

Notice:

- It **throws** NestJS exceptions instead of building responses (Section 4.7).
- It uses a **transaction** (`dataSource.transaction`) so the employee and salary are created together or not at all, and passes the transaction's `manager` to every write (Section 4.13).
- It uses the **salary module's exported service**, not its repository (Section 2.5).
- It **queues** the email instead of sending it inline (Section 4.11).
- It takes `organizationId` from the **authenticated user**, never from the request body (Section 4.14).
- The list and its total come from **one** `findAndCount` call. When you do need several independent queries, run them in parallel with `Promise.all` (Section 4.9).
  Notice:

- It **throws** NestJS exceptions instead of building responses (Section 4.7).
- It uses a **transaction** so the employee and salary are created together or not at all (Section 4.13).
- It uses the **salary module's exported service**, not its repository (Section 2.5).
- It **queues** the email instead of sending it inline (Section 4.11).
- It takes `organizationId` from the **authenticated user**, never from the request body (Section 4.14).
- Independent queries run in **parallel** with `Promise.all` (Section 4.9).

**MUST NOT:** Import `Request`/`Response` from Express, or use `@Req()` data, inside a service.

> Throwing NestJS's built-in exceptions (`NotFoundException`, `ConflictException`) from services is the standard NestJS convention. They come from `@nestjs/common`, not from Express, and they work in processors too.

### Don't Create Services for Everything

If a method only passes a call straight through with no rules, question whether it needs to exist. Add abstractions when they remove real complexity.

---

## 4.5 Repositories and the Database (TypeORM)

### One Connection for the Whole App

```ts
// src/database/database.module.ts
import { Module } from "@nestjs/common";
import { ConfigService } from "@nestjs/config";
import { TypeOrmModule } from "@nestjs/typeorm";
import type { Env } from "../config/env.validation";

@Module({
  imports: [
    TypeOrmModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService<Env, true>) => ({
        type: "postgres",
        url: config.get("DATABASE_URL", { infer: true }),
        autoLoadEntities: true, // picks up every TypeOrmModule.forFeature([...])
        synchronize: false, // MUST: schema changes only through migrations (Section 4.13)
        logging: ["error"],
      }),
    }),
  ],
})
export class DatabaseModule {}
```

**MUST NOT:** Create a `new DataSource()` anywhere in the app. Each one opens its own connection pool. (The only exception is `data-source.ts`, which the migration CLI uses — Section 4.13.)

### Entities Define the Tables

```ts
// src/modules/employee/entities/employee.entity.ts
import {
  Column,
  CreateDateColumn,
  Entity,
  Index,
  JoinColumn,
  ManyToOne,
  PrimaryGeneratedColumn,
  UpdateDateColumn,
} from "typeorm";
import { Department } from "../../department/entities/department.entity";
import { EmployeeStatus } from "../employee.constants";

@Entity("employees")
@Index(["organizationId", "email"], { unique: true }) // "email is unique per organization"
export class Employee {
  @PrimaryGeneratedColumn()
  id!: number;

  @Column()
  organizationId!: number;

  @Column({ length: 100 })
  name!: string;

  @Column()
  email!: string;

  @Column({
    type: "enum",
    enum: EmployeeStatus,
    default: EmployeeStatus.PRE_JOINING,
  })
  status!: EmployeeStatus;

  @Column({ type: "timestamptz" })
  joiningDate!: Date;

  @Column({ type: "timestamptz", nullable: true })
  welcomeEmailSentAt!: Date | null;

  @Column()
  departmentId!: number;

  @ManyToOne(() => Department)
  @JoinColumn({ name: "departmentId" })
  department?: Department; // loaded only when a query asks for it

  @CreateDateColumn({ type: "timestamptz" })
  createdAt!: Date;

  @UpdateDateColumn({ type: "timestamptz" })
  updatedAt!: Date;
}
```

```ts
// src/modules/employee/employee.module.ts
@Module({
  imports: [
    TypeOrmModule.forFeature([Employee]),
    SalaryModule,
    BullModule.registerQueue({ name: WELCOME_EMAIL_QUEUE }),
  ],
  controllers: [EmployeeController],
  providers: [EmployeeService, EmployeeRepository, WelcomeEmailProcessor],
  exports: [EmployeeService],
})
export class EmployeeModule {}
```

### Repositories Hold All Queries

❌ Bad — TypeORM queries scattered across services and controllers:

```ts
const employees = await this.employees.find({
  where: { status: EmployeeStatus.ACTIVE, organizationId },
});
```

Why it hurts: the same query is rewritten in many places, tenant filtering is easy to forget, and optimizing queries means hunting through the whole codebase.

Where does it go instead? The module's **repository** class. It wraps TypeORM's `Repository<Employee>`, only queries **that module's own tables**, and is a provider of the module that is **not exported** (Section 2.5).

✅ Good

```ts
// src/modules/employee/employee.repository.ts
import { Injectable } from "@nestjs/common";
import { InjectRepository } from "@nestjs/typeorm";
import { DeepPartial, EntityManager, Repository } from "typeorm";
import { EmployeeStatus } from "./employee.constants";
import { Employee } from "./entities/employee.entity";

@Injectable()
export class EmployeeRepository {
  constructor(
    @InjectRepository(Employee)
    private readonly repository: Repository<Employee>,
  ) {}

  findById(
    id: number,
    organizationId: number,
    manager?: EntityManager,
  ): Promise<Employee | null> {
    return this.repo(manager).findOne({ where: { id, organizationId } });
  }

  findByEmail(
    email: string,
    organizationId: number,
    manager?: EntityManager,
  ): Promise<Employee | null> {
    return this.repo(manager).findOne({ where: { email, organizationId } });
  }

  findActiveAndCount(
    organizationId: number,
    { skip, take }: { skip: number; take: number },
    manager?: EntityManager,
  ): Promise<[Employee[], number]> {
    return this.repo(manager).findAndCount({
      where: { organizationId, status: EmployeeStatus.ACTIVE },
      relations: { department: true },
      order: { createdAt: "DESC" },
      skip,
      take,
    });
  }

  create(
    data: DeepPartial<Employee>,
    manager?: EntityManager,
  ): Promise<Employee> {
    const repository = this.repo(manager);

    return repository.save(repository.create(data));
  }

  // Inside a transaction, use the transaction's manager so every write is part of it
  private repo(manager?: EntityManager): Repository<Employee> {
    return manager ? manager.getRepository(Employee) : this.repository;
  }
}
```

The optional `manager` parameter lets a service pass in a transaction (Section 4.4).

**Rule:** Repositories contain **queries, not business rules**. "Find active employees" is a query. "Decide whether an employee is eligible for a bonus" is a service.

## 4.6 Authentication and Authorization — Guards

- **Authentication** — _who is this user?_ → `JwtAuthGuard` verifies the token and sets `req.user`.
- **Authorization** — _is this user allowed?_ → `RolesGuard` checks role rules from `@Roles()`. Rules that depend on the record ("can edit only their own team") belong in the **service**.

### Secure by Default

**MUST:** Register the guards **globally**, so every route requires login unless it is explicitly marked `@Public()`. Forgetting a decorator then fails safe (locked) instead of open.

```ts
// src/common/decorators/public.decorator.ts
import { SetMetadata, type CustomDecorator } from "@nestjs/common";

export const IS_PUBLIC_KEY = "isPublic";

export const Public = (): CustomDecorator => SetMetadata(IS_PUBLIC_KEY, true);
```

```ts
// src/common/guards/jwt-auth.guard.ts
import {
  CanActivate,
  ExecutionContext,
  Injectable,
  UnauthorizedException,
} from "@nestjs/common";
import { Reflector } from "@nestjs/core";
import type { Request } from "express";
import { TokenService } from "../../modules/auth/token.service";
import { IS_PUBLIC_KEY } from "../decorators/public.decorator";

const extractBearerToken = (request: Request): string | undefined => {
  const [type, token] = request.headers.authorization?.split(" ") ?? [];

  return type === "Bearer" ? token : undefined;
};

@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(
    private readonly tokenService: TokenService,
    private readonly reflector: Reflector,
  ) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (isPublic) {
      return true;
    }

    const request = context.switchToHttp().getRequest<Request>();
    const token = extractBearerToken(request);

    if (!token) {
      throw new UnauthorizedException("Authentication required");
    }

    try {
      request.user = await this.tokenService.verifyAccessToken(token);
    } catch {
      throw new UnauthorizedException("Invalid or expired token");
    }

    return true;
  }
}
```

```ts
// src/common/decorators/roles.decorator.ts
import { SetMetadata, type CustomDecorator } from "@nestjs/common";
import type { UserRole } from "../../modules/auth/auth.types";

export const ROLES_KEY = "roles";

export const Roles = (...roles: UserRole[]): CustomDecorator =>
  SetMetadata(ROLES_KEY, roles);
```

```ts
// src/common/guards/roles.guard.ts
import {
  CanActivate,
  ExecutionContext,
  ForbiddenException,
  Injectable,
} from "@nestjs/common";
import { Reflector } from "@nestjs/core";
import type { Request } from "express";
import type { UserRole } from "../../modules/auth/auth.types";
import { ROLES_KEY } from "../decorators/roles.decorator";

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<
      UserRole[] | undefined
    >(ROLES_KEY, [context.getHandler(), context.getClass()]);

    if (!requiredRoles?.length) {
      return true;
    }

    const { user } = context.switchToHttp().getRequest<Request>();

    if (!requiredRoles.includes(user.role)) {
      throw new ForbiddenException(
        "You are not allowed to perform this action",
      );
    }

    return true;
  }
}
```

```ts
// src/common/decorators/current-user.decorator.ts
import { createParamDecorator, type ExecutionContext } from "@nestjs/common";
import type { Request } from "express";
import type { AuthUser } from "../../modules/auth/auth.types";

export const CurrentUser = createParamDecorator(
  (_data: unknown, context: ExecutionContext): AuthUser =>
    context.switchToHttp().getRequest<Request>().user,
);
```

```ts
// src/app.module.ts — global guards run in this order (Section 4.17)
{ provide: APP_GUARD, useClass: ThrottlerGuard },
{ provide: APP_GUARD, useClass: JwtAuthGuard },
{ provide: APP_GUARD, useClass: RolesGuard },
```

```ts
// Usage
@Public()
@Post('login')
@HttpCode(HttpStatus.OK)
async login(@Body() dto: LoginDto): Promise<LoginResponseDto> { ... }

@Delete(':id')
@Roles('admin', 'hr_manager')
async remove(...) { ... }
```

Because `UserRole` is a union type, a typo like `@Roles('hr_manger')` is a compile error. Hiding a button in the frontend is **not** authorization.

### JSON Web Tokens (JWT)

A JWT is a **signed** (not encrypted) token that says "this user is X, with role Y, until time Z". Anyone can read its contents; only the holder of the signing key can create a valid one.

#### Where to Use JWT — and Where Not To

| Use case                                                   | Use                                                                                | Why                                                                    |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Web / mobile app calling our API                           | ✅ **JWT access token**, short-lived (15 minutes)                                  | Stateless — the guard verifies it without a database lookup            |
| One backend service calling another                        | ✅ **JWT**, signed with **RS256/ES256**, with `audience` set to the target service | The receiving service verifies with a public key and can't mint tokens |
| Staying logged in (refresh token)                          | ❌ Not a JWT — use an **opaque random token** stored hashed in the database        | Must be revocable on logout or password change                         |
| Password reset / email verification link                   | ❌ Not a JWT — use an **opaque, single-use token** stored hashed with an expiry    | A JWT can't be "used up"; it stays valid until it expires              |
| Sessions that need instant logout or "log out all devices" | ❌ JWT alone can't do this                                                         | Pair short-lived access tokens with revocable refresh tokens           |

#### Which Algorithm to Use

| Algorithm | Type                                                 | Use it when                                                                                         | Key                                         |
| --------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **HS256** | Symmetric — one shared secret signs **and** verifies | **Default for our API**: the same app issues and verifies tokens                                    | `JWT_SECRET`, at least 32 random characters |
| **RS256** | Asymmetric — private key signs, public key verifies  | Other services or third parties must verify our tokens; only the auth service holds the private key | RSA key pair (2048-bit or more)             |
| **ES256** | Asymmetric (elliptic curve)                          | Same as RS256, with smaller keys and tokens — when every consumer's library supports it             | EC P-256 key pair                           |
| `none`    | No signature                                         | **Never**                                                                                           | —                                           |

- **MUST NOT:** Share the HS256 secret with another service — anyone with the secret can **create** tokens, not just verify them. If another service needs to verify our tokens, switch to RS256 and give it only the public key.
- **MUST:** Keep secrets and private keys in environment variables or a secret manager, validated at startup (Section 4.12).

#### Pin the Algorithm Once, in `JwtModule`

❌ Bad — no algorithm, issuer, or audience pinned for verification:

```ts
JwtModule.register({ secret: process.env.JWT_SECRET });
```

Why it hurts: in an **algorithm confusion** attack, the attacker edits the token header (to `none`, or from RS256 to HS256 signed with your _public_ key). If verification doesn't pin the algorithm, a forged token may be accepted.

✅ Good — `signOptions` and `verifyOptions` pin everything, so every `sign` and `verify` call uses the same rules:

```ts
// src/modules/auth/auth.module.ts
import { Module } from "@nestjs/common";
import { ConfigService } from "@nestjs/config";
import { JwtModule } from "@nestjs/jwt";
import type { Env } from "../../config/env.validation";
import { JWT_ALGORITHM } from "./auth.constants";
import { AuthController } from "./auth.controller";
import { AuthService } from "./auth.service";
import { TokenService } from "./token.service";

@Module({
  imports: [
    JwtModule.registerAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService<Env, true>) => ({
        secret: config.get("JWT_SECRET", { infer: true }),
        signOptions: {
          algorithm: JWT_ALGORITHM,
          expiresIn: config.get("JWT_EXPIRES_IN_SECONDS", { infer: true }),
          issuer: config.get("JWT_ISSUER", { infer: true }),
          audience: config.get("JWT_AUDIENCE", { infer: true }),
        },
        verifyOptions: {
          algorithms: [JWT_ALGORITHM], // MUST: never accept another algorithm
          issuer: config.get("JWT_ISSUER", { infer: true }),
          audience: config.get("JWT_AUDIENCE", { infer: true }),
        },
      }),
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, TokenService],
  exports: [TokenService], // the global JwtAuthGuard injects it (AppModule imports AuthModule)
})
export class AuthModule {}
```

#### Validate the Payload — Don't Trust It

❌ Bad — `verifyAsync<AuthUser>()` only _tells_ TypeScript the shape; nothing checks it:

```ts
request.user = await this.jwtService.verifyAsync<AuthUser>(token);
```

✅ Good — a `TokenService` owns the token format and validates every payload:

```ts
// src/modules/auth/token.service.ts
import { Injectable } from "@nestjs/common";
import { JwtService } from "@nestjs/jwt";
import { z } from "zod";
import { USER_ROLES } from "./auth.constants";
import type { AuthUser } from "./auth.types";

const accessTokenPayloadSchema = z.object({
  sub: z.coerce.number().int().positive(), // user id
  org: z.number().int().positive(), // organization id
  role: z.enum(USER_ROLES),
});

@Injectable()
export class TokenService {
  constructor(private readonly jwtService: JwtService) {}

  signAccessToken(user: AuthUser): Promise<string> {
    return this.jwtService.signAsync(
      { org: user.organizationId, role: user.role },
      { subject: String(user.id) },
    );
  }

  async verifyAccessToken(token: string): Promise<AuthUser> {
    const payload: unknown = await this.jwtService.verifyAsync(token); // uses the pinned verifyOptions
    const { sub, org, role } = accessTokenPayloadSchema.parse(payload);

    return { id: sub, organizationId: org, role };
  }
}
```

Switching to **RS256** changes only the `JwtModule` options:

```ts
useFactory: (config: ConfigService<Env, true>) => ({
  privateKey: config.get('JWT_PRIVATE_KEY', { infer: true }),   // auth service only
  publicKey: config.get('JWT_PUBLIC_KEY', { infer: true }),
  signOptions: { algorithm: 'RS256', ... },
  verifyOptions: { algorithms: ['RS256'], ... },
}),
```

#### JWT Rules

- **MUST:** Keep access tokens short-lived (**15 minutes**, `JWT_EXPIRES_IN_SECONDS=900`). Use a refresh token to get a new one.
- **MUST:** Put only what the API needs in the payload — user id (`sub`), organization, role. **Never** put passwords, salary, personal documents, or anything secret: the payload is only Base64-encoded and anyone can read it.
- **MUST:** Always set and check `exp`, `iss`, and `aud`.
- **MUST:** Refresh tokens are **opaque random values** (`crypto.randomBytes(32)`), stored **hashed** in the database with an expiry, **rotated** on every use, and **revoked** on logout or password change.
- **MUST:** On the web, keep the access token **in memory** and the refresh token in an **`httpOnly`, `Secure`, `SameSite`** cookie. **Never** store tokens in `localStorage` — any XSS bug could steal them. Mobile apps use the platform's secure storage (Keychain / Keystore).

---

## 4.7 Error Handling — Exceptions and One Global Filter

### Throw the Matching Exception

Every known failure has a matching exception. Services and guards **throw** them; the global filter turns them into the standard error response (Section 4.8).

| Exception                           | Status | Throw it when...                                                            | Example message                                      |
| ----------------------------------- | ------ | --------------------------------------------------------------------------- | ---------------------------------------------------- |
| `FieldValidationException`          | `400`  | Input or a business rule fails on a specific field                          | `Validation failed`                                  |
| `BadRequestException`               | `400`  | The request is invalid but not tied to one field                            | `Payroll month is already closed`                    |
| `UnauthorizedException`             | `401`  | No token, or the token is invalid or expired                                | `Authentication required`                            |
| `ForbiddenException`                | `403`  | The user is logged in but not allowed to do this                            | `You are not allowed to perform this action`         |
| `NotFoundException`                 | `404`  | The record doesn't exist, or belongs to another organization                | `Employee not found`                                 |
| `ConflictException`                 | `409`  | The action conflicts with the current state (duplicate, already done)       | `An employee with this email already exists`         |
| `PayloadTooLargeException`          | `413`  | An upload is too large (thrown by Multer limits)                            | `File too large`                                     |
| `TooManyRequestsException` _(ours)_ | `429`  | A business attempt limit is exceeded (OTP, password reset)                  | `Too many OTP requests, please try again in an hour` |
| `ThrottlerException` _(automatic)_  | `429`  | A request-rate limit is exceeded — thrown by `ThrottlerGuard`, never by you | `Too many requests, please try again later`          |
| `ServiceUnavailableException`       | `503`  | A dependency (payment gateway, email provider) is down                      | `Payment provider is not responding`                 |

**MUST:** Always pass a message. Without one, NestJS uses a generic message like `Not Found`, which is less helpful to the user.

### Too Many Requests

NestJS has no built-in `TooManyRequestsException`, so we add one for **business limits** that the rate limiter can't know about:

```ts
// src/common/exceptions/too-many-requests.exception.ts
import { HttpException, HttpStatus } from "@nestjs/common";

export class TooManyRequestsException extends HttpException {
  constructor(message = "Too many requests, please try again later") {
    super(message, HttpStatus.TOO_MANY_REQUESTS);
  }
}
```

```ts
// src/modules/auth/auth.service.ts
const MAX_OTP_REQUESTS_PER_HOUR = 5;

async requestOtp(phone: string): Promise<void> {
  const recentRequestCount = await this.otpRepository.countSince(phone, subHours(new Date(), 1));

  if (recentRequestCount >= MAX_OTP_REQUESTS_PER_HOUR) {
    throw new TooManyRequestsException('Too many OTP requests, please try again in an hour');
  }

  ...
}
```

**Request-rate limits** come from `@nestjs/throttler` (Section 4.14). Its `ThrottlerException` is an `HttpException`, so the global filter already returns the standard structure. Set a readable `errorMessage`, or the user sees `ThrottlerException: Too Many Requests`:

```json
{
  "success": false,
  "statusCode": 429,
  "message": "Too many requests, please try again later"
}
```

### Field-Level Errors

```ts
// src/common/exceptions/field-validation.exception.ts
import { BadRequestException } from "@nestjs/common";
import type { FieldError } from "../types/api-response";

export class FieldValidationException extends BadRequestException {
  constructor(
    readonly errors: FieldError[],
    message = "Validation failed",
  ) {
    super(message);
  }
}
```

The `ValidationPipe` throws it automatically (Section 4.3). Throw it yourself in a service when a **business rule** fails on a specific field:

```ts
if (dto.joiningDate < organization.foundedOn) {
  throw new FieldValidationException([
    {
      field: "joiningDate",
      message: "Joining date cannot be before the organization was founded",
    },
  ]);
}
```

### Catch in One Place

❌ Bad — `try/catch` in every controller, each building a different error shape:

```ts
try {
  return await this.employeeService.getEmployee(id, currentUser);
} catch (e) {
  throw new HttpException({ msg: (e as Error).message }, 500); // leaks internal messages
}
```

Where does it go instead? Services **throw**. One **global exception filter** turns every exception into the standard error response (Section 4.8).

✅ Good

```ts
// src/common/filters/all-exceptions.filter.ts
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpException,
  HttpStatus,
  Logger,
} from "@nestjs/common";
import { QueryFailedError } from "typeorm";
import type { Response } from "express";
import { FieldValidationException } from "../exceptions/field-validation.exception";
import type { ErrorResponse, FieldError } from "../types/api-response";

interface ErrorDetails {
  statusCode: number;
  message: string;
  errors?: FieldError[];
}

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  catch(exception: unknown, host: ArgumentsHost): void {
    const POSTGRES_UNIQUE_VIOLATION = "23505"; // MySQL uses 'ER_DUP_ENTRY'

    const isUniqueViolation = (exception: unknown): boolean =>
      exception instanceof QueryFailedError &&
      typeof exception.driverError === "object" &&
      exception.driverError !== null &&
      "code" in exception.driverError &&
      exception.driverError.code === POSTGRES_UNIQUE_VIOLATION;
    const response = host.switchToHttp().getResponse<Response>();
    const { statusCode, message, errors } = this.toErrorDetails(exception);

    if (statusCode >= HttpStatus.INTERNAL_SERVER_ERROR) {
      this.logger.error(exception);
    }

    const body: ErrorResponse = {
      success: false,
      statusCode,
      message,
      ...(errors?.length && { errors }),
    };

    response.status(statusCode).json(body);
  }

  private toErrorDetails(exception: unknown): ErrorDetails {
    if (exception instanceof FieldValidationException) {
      return {
        statusCode: HttpStatus.BAD_REQUEST,
        message: exception.message,
        errors: exception.errors,
      };
    }

    if (exception instanceof HttpException) {
      return { statusCode: exception.getStatus(), message: exception.message };
    }

    // Unique constraint violation — e.g. two requests creating the same email at once
    // Unique constraint violation — e.g. two requests creating the same email at once
    if (isUniqueViolation(exception)) {
      return {
        statusCode: HttpStatus.CONFLICT,
        message: "A record with this value already exists",
      };
    }

    return {
      statusCode: HttpStatus.INTERNAL_SERVER_ERROR,
      message: "Internal server error",
    };
  }
}
```

```ts
// src/app.module.ts (Section 4.17)
{ provide: APP_FILTER, useClass: AllExceptionsFilter },
```

Known errors return a clear message. Unknown errors are **logged in full** but return a **generic message** — never send stack traces or database errors to the client.

### Never Swallow Errors

❌ Bad

```ts
try {
  await this.payrollService.run(month);
} catch {
  // ignore
}
```

If you catch an error, do something meaningful: retry, convert it into a NestJS exception, or log it **and** rethrow. Otherwise, let it reach the filter.

---

## 4.8 API Response Structure — The Interceptor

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

`errors` is included only when there are field-level errors:

```json
{
  "success": false,
  "statusCode": 404,
  "message": "Employee not found"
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

### How It Works

```text
Controller returns a Response DTO / PaginatedResult / null
        ↓
TransformResponseInterceptor adds success, statusCode, message (from @ResponseMessage), meta
        ↓
{ success: true, statusCode, message, data, meta? }

Any exception  →  AllExceptionsFilter  →  { success: false, statusCode, message, errors? }
```

Controllers **only return data**. They never build the envelope themselves.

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

```ts
// src/common/types/paginated-result.ts
import type { PaginationQueryDto } from "../dto/pagination-query.dto";
import type { PaginationMeta } from "./api-response";

export class PaginatedResult<T> {
  readonly meta: PaginationMeta;

  constructor(
    readonly items: T[],
    { page, limit }: PaginationQueryDto,
    total: number,
  ) {
    this.meta = { page, limit, total, totalPages: Math.ceil(total / limit) };
  }
}
```

### The Success Message Decorator

```ts
// src/common/decorators/response-message.decorator.ts
import { SetMetadata, type CustomDecorator } from "@nestjs/common";

export const RESPONSE_MESSAGE_KEY = "responseMessage";

export const ResponseMessage = (message: string): CustomDecorator =>
  SetMetadata(RESPONSE_MESSAGE_KEY, message);
```

### The Interceptor

```ts
// src/common/interceptors/transform-response.interceptor.ts
import {
  CallHandler,
  ExecutionContext,
  Injectable,
  NestInterceptor,
} from "@nestjs/common";
import { Reflector } from "@nestjs/core";
import type { Response } from "express";
import { map, type Observable } from "rxjs";
import { RESPONSE_MESSAGE_KEY } from "../decorators/response-message.decorator";
import type { SuccessResponse } from "../types/api-response";
import { PaginatedResult } from "../types/paginated-result";

const DEFAULT_SUCCESS_MESSAGE = "Request completed successfully";

@Injectable()
export class TransformResponseInterceptor implements NestInterceptor {
  constructor(private readonly reflector: Reflector) {}

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ): Observable<SuccessResponse<unknown>> {
    const message =
      this.reflector.getAllAndOverride<string | undefined>(
        RESPONSE_MESSAGE_KEY,
        [context.getHandler(), context.getClass()],
      ) ?? DEFAULT_SUCCESS_MESSAGE;

    const response = context.switchToHttp().getResponse<Response>();

    return next.handle().pipe(
      map((result: unknown): SuccessResponse<unknown> => {
        if (result instanceof PaginatedResult) {
          return {
            success: true,
            statusCode: response.statusCode,
            message,
            data: result.items,
            meta: result.meta,
          };
        }

        return {
          success: true,
          statusCode: response.statusCode,
          message,
          data: result ?? null,
        };
      }),
    );
  }
}
```

```ts
// src/app.module.ts (Section 4.17)
{ provide: APP_INTERCEPTOR, useClass: TransformResponseInterceptor },
```

### Never Return Raw Database Records

❌ Bad — leaks `passwordHash`, internal flags, and every future column:

```ts
@Get(':id')
async show(@Param('id', ParseIntPipe) id: number): Promise<User> {
  return this.userService.getUser(id);
}
```

Where does it go instead? A **response DTO** that explicitly picks the fields the client may see.

✅ Good

```ts
// src/modules/employee/employee.types.ts
export interface WelcomeEmailJobData {
  employeeId: number;
}
```

```ts
// src/modules/employee/dto/employee-response.dto.ts
import { EmployeeStatus } from "../employee.constants";
import type { Employee } from "../entities/employee.entity";

class DepartmentSummaryDto {
  id!: number;
  name!: string;
}

export class EmployeeResponseDto {
  id!: number;
  name!: string;
  email!: string;
  status!: EmployeeStatus;
  joiningDate!: string;
  department!: DepartmentSummaryDto | null;

  static fromEntity(employee: Employee): EmployeeResponseDto {
    return {
      id: employee.id,
      name: employee.name,
      email: employee.email,
      status: employee.status,
      joiningDate: employee.joiningDate.toISOString(),
      department: employee.department
        ? { id: employee.department.id, name: employee.department.name }
        : null,
    };
  }
}
```

The response DTO is also what Swagger uses to document the response (Section 4.16). If someone adds a field to the DTO but forgets `fromEntity`, TypeScript reports an error.

### Status Codes

`statusCode` in the body always matches the HTTP status.

| Situation                          | Status                               | Message example                              |
| ---------------------------------- | ------------------------------------ | -------------------------------------------- |
| Successful read / update / delete  | `200`                                | `Employee fetched successfully`              |
| Created (`POST`, NestJS default)   | `201`                                | `Employee created successfully`              |
| `POST` that doesn't create (login) | `200` via `@HttpCode(HttpStatus.OK)` | `Logged in successfully`                     |
| Invalid input (with `errors`)      | `400`                                | `Validation failed`                          |
| Not logged in                      | `401`                                | `Authentication required`                    |
| Logged in but not allowed          | `403`                                | `You are not allowed to perform this action` |
| Not found                          | `404`                                | `Employee not found`                         |
| Duplicate / conflicting state      | `409`                                | `An employee with this email already exists` |
| Too many requests                  | `429`                                | `Too many requests, please try again later`  |
| Unexpected server error            | `500`                                | `Internal server error`                      |

Deletes return `200` with `data: null` instead of `204`, because a `204` response cannot have a body and would break the consistent structure.

### Message Rules

- **MUST:** Every endpoint has a `@ResponseMessage()` with a short, human-readable message.
- **SHOULD:** Use the pattern `<Resource> <past-tense action> successfully`.
- **MUST NOT:** Put stack traces, SQL errors, or internal details in `message`.

---

## 4.9 Async Code and the Event Loop

NestJS runs on Node.js, so every Node.js rule applies. See [Node.js Best Practices](Node-js-Best-Practices), Sections 4.6 and 4.7, for detailed examples. In short:

- **MUST:** Use `async`/`await`. Never mix callbacks or `.then()` chains.
- **MUST:** Never leave a promise floating — `await` it or queue it. ESLint's `no-floating-promises` rule catches this (Section 6.3).
- **SHOULD:** Run independent calls in parallel with `Promise.all` (example in Section 4.4).
- **MUST NOT:** Block the event loop in a request — no `readFileSync`, `bcrypt.hashSync`, or heavy CPU work (PDFs, image resizing, large CSV parsing). Use async APIs, or move the work to a queue (Section 4.11).

❌ Bad

```ts
const hash = bcrypt.hashSync(dto.password, 12); // every other request waits
```

✅ Good

```ts
const hash = await bcrypt.hash(dto.password, 12);
```

---

## 4.10 Logging

**MUST:** Use NestJS's `Logger` class, backed by **nestjs-pino** for structured JSON logs. Never use `console.log`.

```ts
// src/app.module.ts
LoggerModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (config: ConfigService<Env, true>) => ({
    pinoHttp: {
      level: config.get('LOG_LEVEL', { infer: true }),
      redact: ['req.headers.authorization', 'req.headers.cookie'],
    },
  }),
}),
```

```ts
// src/modules/employee/employee.service.ts
import { Logger } from '@nestjs/common';

@Injectable()
export class EmployeeService {
  private readonly logger = new Logger(EmployeeService.name);

  async createEmployee(dto: CreateEmployeeDto, currentUser: AuthUser): Promise<Employee> {
    ...
    this.logger.log({ employeeId: employee.id, organizationId: currentUser.organizationId }, 'Employee created');

    return employee;
  }
}
```

- Every log line includes the **class name** (context) and, through `pino-http`, a **request ID**, so one request can be traced across services.
- Log **structured data** (an object) plus a short message — logs become searchable.
- **MUST NOT** log passwords, tokens, OTPs, full card numbers, or personal documents.

---

## 4.11 Background Jobs and Scheduling

### Move Slow Work Out of the Request

Anything the user doesn't need to wait for goes on a queue: emails, SMS, PDF/payslip generation, reports, bulk imports, webhook delivery, slow third-party APIs.

```ts
// src/app.module.ts
BullModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (config: ConfigService<Env, true>) => ({
    connection: {
      host: config.get('REDIS_HOST', { infer: true }),
      port: config.get('REDIS_PORT', { infer: true }),
    },
    defaultJobOptions: { attempts: 3, backoff: { type: 'exponential', delay: 5000 } },
  }),
}),
```

```ts
// src/modules/employee/employee.module.ts
@Module({
  imports: [
    SalaryModule,
    BullModule.registerQueue({ name: WELCOME_EMAIL_QUEUE }),
  ],
  controllers: [EmployeeController],
  providers: [EmployeeService, EmployeeRepository, WelcomeEmailProcessor],
  exports: [EmployeeService],
})
export class EmployeeModule {}
```

The **service adds** the job (Section 4.4). The **processor** runs it:

```ts
// src/modules/employee/employee.processor.ts
import { Processor, WorkerHost } from "@nestjs/bullmq";
import { Job } from "bullmq";
import { WELCOME_EMAIL_QUEUE } from "./employee.constants";
import { EmployeeService } from "./employee.service";
import { WelcomeEmailJobData } from "./employee.types";

@Processor(WELCOME_EMAIL_QUEUE)
export class WelcomeEmailProcessor extends WorkerHost {
  constructor(private readonly employeeService: EmployeeService) {
    super();
  }

  async process(job: Job<WelcomeEmailJobData>): Promise<void> {
    await this.employeeService.sendWelcomeEmail(job.data.employeeId);
  }
}
```

```ts
// src/modules/employee/employee.service.ts
async sendWelcomeEmail(employeeId: number): Promise<void> {
  const employee = await this.employeeRepository.findByIdUnscoped(employeeId);

  if (!employee || employee.welcomeEmailSentAt) {
    return;   // already handled — safe to retry
  }

  await this.emailService.send({ to: employee.email, template: 'welcome' });
  await this.employeeRepository.markWelcomeEmailSent(employee.id);
}
```

### Rules for Jobs

- **Pass IDs, not whole objects.** Load fresh data inside the job.
- **Type the job data** (`Queue<WelcomeEmailJobData>`, `Job<WelcomeEmailJobData>`).
- **Make jobs idempotent.** Jobs can run more than once (retries, crashes) — check whether the work is already done.
- **Processors only call services.** Keep the processor thin, like a controller.
- **Prefix queue names with the module name** (`employee-welcome-email`).
- **SHOULD:** For heavy jobs, run processors in a **separate worker process** (a second entry point that starts only the modules with processors), so slow jobs never compete with API requests.

### Scheduled Tasks

`@nestjs/schedule` (`@Cron()`) runs on **every instance** of the app. With multiple instances, a daily payroll cron would run multiple times. Use **BullMQ repeatable jobs** (or a dedicated single worker) for scheduled business tasks.

---

## 4.12 Configuration and Secrets

❌ Bad — `process.env` read all over the codebase, with no validation:

```ts
const secret = process.env.JWT_SECRET; // undefined in production? fails much later
```

Where does it go instead? `ConfigModule` validates every variable **at startup**. Code reads values through a **typed `ConfigService`**.

✅ Good

```ts
// src/config/env.validation.ts
import { z } from "zod";

export const envSchema = z.object({
  NODE_ENV: z
    .enum(["development", "test", "production"])
    .default("development"),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  REDIS_HOST: z.string().min(1),
  REDIS_PORT: z.coerce.number().default(6379),
  JWT_SECRET: z.string().min(32),
  JWT_EXPIRES_IN_SECONDS: z.coerce.number().default(900),
  ALLOWED_ORIGINS: z
    .string()
    .transform((value) => value.split(",").map((origin) => origin.trim())),
  LOG_LEVEL: z.enum(["debug", "info", "warn", "error"]).default("info"),
  STORAGE_BUCKET: z.string().min(1),
  STORAGE_REGION: z.string().min(1),
  JWT_ISSUER: z.string().default("interloid-hrms-api"),
  JWT_AUDIENCE: z.string().default("interloid-hrms-web"),
});

export type Env = z.infer<typeof envSchema>;

export const validateEnv = (config: Record<string, unknown>): Env =>
  envSchema.parse(config);
```

```ts
// src/app.module.ts
ConfigModule.forRoot({ isGlobal: true, validate: validateEnv }),
```

```ts
// Usage — fully typed
constructor(private readonly config: ConfigService<Env, true>) {}

const bucket = this.config.get('STORAGE_BUCKET', { infer: true });   // string, guaranteed to exist
```

If a variable is missing, the app **refuses to start** instead of failing randomly in production.

**MUST:**

- Never hard-code secrets.
- Commit `.env.example` with variable **names** only. Add `.env` to `.gitignore`.
- If a secret is ever committed, **rotate it** — deleting the commit is not enough.

---

## 4.13 Database Practices

### Never Build SQL from User Input

❌ Bad — SQL injection:

```ts
await this.repository.query(`SELECT * FROM employees WHERE name = '${name}'`);

await this.repository
  .createQueryBuilder("employee")
  .where(`employee.name = '${name}'`)
  .getMany();
```

✅ Good — let TypeORM pass values as parameters:

```ts
await this.repository.find({ where: { name } });

await this.repository
  .createQueryBuilder("employee")
  .where("employee.name = :name", { name })
  .getMany();

await this.repository.query("SELECT * FROM employees WHERE name = $1", [name]);
```

Raw SQL and query builders live only in repositories (Section 4.5).

### Avoid N+1 Queries

❌ Bad — 1 query for employees + N queries for departments:

```ts
const employees = await this.repository.find();

for (const employee of employees) {
  const department = await this.departments.findOneBy({
    id: employee.departmentId,
  });
}
```

✅ Good — load the relation in the same query:

```ts
await this.repository.find({ relations: { department: true } });
```

- **AVOID:** `eager: true` on relations. It loads the relation on **every** query, even when nobody needs it.
- **AVOID:** Lazy relations (`Promise<Department>` properties). Each `await employee.department` silently runs another query, which is how N+1 problems hide.

### Paginate Every List

**MUST:** Use `findAndCount` with `skip` and `take`, limited by `PaginationQueryDto`'s maximum (Section 4.3). For very large tables, prefer cursor-based pagination.

### Load Only What You Need

**SHOULD:** On large lists, select only the columns you need:

```ts
await this.repository.find({
  select: { id: true, name: true, email: true },
  where: { organizationId },
});
```

### Transactions

**MUST:** When several writes must succeed or fail together, start a transaction in the **service** with `dataSource.transaction(async (manager) => ...)`, and pass `manager` to every repository and other module's service involved (Section 4.4). A write that uses the normal repository instead of `manager` is **not** part of the transaction.

### Migrations — Never `synchronize: true`

**MUST:** Keep `synchronize: false` in **every** shared environment (development database, staging, production). `synchronize: true` changes the schema automatically when entities change, and can **drop columns and their data** without warning.

Every schema change goes through a migration:

```ts
// src/database/data-source.ts — used only by the TypeORM CLI
import "dotenv/config";
import { DataSource } from "typeorm";
import { envSchema } from "../config/env.validation";

const { DATABASE_URL } = envSchema
  .pick({ DATABASE_URL: true })
  .parse(process.env);

export default new DataSource({
  type: "postgres",
  url: DATABASE_URL,
  entities: [`${__dirname}/../**/*.entity.{ts,js}`],
  migrations: [`${__dirname}/migrations/*.{ts,js}`],
});
```

```bash
# 1. Change the entity, then generate a migration from the difference
npm run migration:generate -- src/database/migrations/AddPhoneToEmployees

# 2. Review the generated SQL, then apply it
npm run migration:run

# Undo the last migration (local only)
npm run migration:revert
```

- **MUST:** Read every generated migration before committing it. Generators sometimes drop and re-create a column when you only meant to rename it.
- **MUST NOT:** Edit a migration that has already been shared or deployed. Create a new one.
- **MUST:** Run migrations as a **deploy step**, before the new version of the app starts.
- **SHOULD:** Keep large data backfills out of schema migrations; run them as a script or background job.

### Constraints, Money, and Dates

- **MUST:** Back business rules like "email is unique per organization" with a **unique index** (`@Index([...], { unique: true })`). Two requests can race past the service's check; the filter turns the database error into a `409` (Section 4.7).
- **MUST:** Never store money as a float. Store integer paise/cents (`@Column({ type: 'integer' }) salaryPaise`). PostgreSQL `numeric` columns come back from TypeORM as **strings**; if you use them, add a column `transformer`.
- **SHOULD:** Use `timestamptz` for date-time columns, and store times in UTC. Convert to local time only for display or for local-date business rules (attendance, payroll cut-offs).
- **MUST:** Writing to another module's table goes through that module's service (Section 2.5). Reading related data with `relations` is fine.

## 4.14 Security Hardening

### Secure Defaults

```ts
// src/app.setup.ts (Section 4.17)
app.use(helmet()); // security headers
app.enableCors({ origin: config.getOrThrow<string[]>("ALLOWED_ORIGINS") }); // never '*' with credentials
app.useBodyParser("json", { limit: "1mb" }); // limit body size
```

### Rate Limiting

```ts
// src/app.module.ts
ThrottlerModule.forRoot({
  throttlers: [{ ttl: 60_000, limit: 100 }],                    // 100 requests per minute per IP
  errorMessage: 'Too many requests, please try again later',   // readable 429 message (Section 4.7)
}),
```

```ts
// Stricter limit on sensitive endpoints
@Public()
@Throttle({ default: { limit: 5, ttl: 60_000 } })
@Post('login')
@HttpCode(HttpStatus.OK)
async login(@Body() dto: LoginDto): Promise<LoginResponseDto> { ... }
```

```ts
// No limit for load-balancer health checks
@SkipThrottle()
@Controller({ path: 'health', version: VERSION_NEUTRAL })
export class HealthController { ... }
```

**MUST:** With multiple instances (Section 4.17), use a **Redis storage** for the throttler (e.g. `@nest-lab/throttler-storage-redis`). The default in-memory storage counts per instance, so the real limit becomes `limit × number of instances`.

### Scope Every Query to the Tenant

❌ Bad — any logged-in user can read another organization's employee by guessing an ID:

```ts
await this.repository.findOneBy({ id });
```

✅ Good — the repository always filters by the user's organization (Section 4.5):

```ts
await this.employeeRepository.findById(id, currentUser.organizationId);
```

Return `404` (not `403`) for records in another organization, so attackers can't tell which IDs exist.

### Never Trust the Client

Values like `organizationId`, `role`, `salary`, or `isAdmin` sent by the client are never trusted. Take identity and tenant from `@CurrentUser()`, and let `whitelist: true` strip fields the DTO doesn't allow (Section 4.3).

### Passwords, Tokens, Dependencies

- Hash passwords with **bcrypt** or **argon2**, using the async API (Section 4.9).
- Follow the JWT rules in Section 4.6: pinned algorithm, 15-minute access tokens, revocable refresh tokens, no sensitive data in the payload.
- **MUST:** Commit `package-lock.json`, use `npm ci` in CI, and run `npm audit` before releases.

---

## 4.15 File Uploads

### Never Store Files in the Database or on Local Disk

❌ Bad

```ts
await this.documents.save({ employeeId, fileData: file.buffer }); // bytea / BLOB column
```

```ts
@UseInterceptors(FileInterceptor('file', { dest: './uploads' }))   // lost on deploy, missing on other instances
```

Where does it go instead? File **bytes** go to **cloud object storage** (AWS S3, Google Cloud Storage, Azure Blob). The **database stores only metadata** — the storage key, original name, type, size, and who uploaded it.

```text
Client ──multipart/form-data──► FileInterceptor (Multer, memory, with limits)
                                   ↓
                                ParseFilePipe (size + type)
                                   ↓
                                Service: check employee, build key
                                   ↓
                     ┌─────────────┴─────────────┐
                     ↓                           ↓
            Cloud storage (file bytes)    Database (metadata + storageKey)
```

### Store the Storage Key, Not the URL

**MUST:** Save the object's **key** in the database, and generate a **short-lived signed URL** when the client needs the file.

❌ Bad: `fileUrl: 'https://my-bucket.s3.ap-south-1.amazonaws.com/payslip.pdf'`

✅ Good: `storageKey: 'organizations/1/employees/42/documents/3f9c2a7e-6b1d-4c8e-9a0f-2d5b7e1c4a90.pdf'`

URLs change if the bucket, region, or CDN changes, and private files (payslips, ID proofs) must never have a permanent link.

```ts
// src/modules/employee-document/entities/employee-document.entity.ts
@Entity("employee_documents")
@Index(["organizationId", "employeeId"])
export class EmployeeDocument {
  @PrimaryGeneratedColumn()
  id!: number;

  @Column()
  organizationId!: number;

  @Column()
  employeeId!: number;

  @Column({ unique: true })
  storageKey!: string;

  @Column()
  originalName!: string;

  @Column()
  mimeType!: string;

  @Column()
  sizeBytes!: number;

  @Column()
  uploadedById!: number;

  @CreateDateColumn({ type: "timestamptz" })
  createdAt!: Date;
}
```

### One Storage Service for the Whole App

```ts
// src/common/storage/storage.service.ts
import {
  DeleteObjectCommand,
  GetObjectCommand,
  PutObjectCommand,
  S3Client,
} from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import { Injectable } from "@nestjs/common";
import { ConfigService } from "@nestjs/config";
import type { Env } from "../../config/env.validation";

export const SIGNED_URL_EXPIRY_SECONDS = 15 * 60;

@Injectable()
export class StorageService {
  private readonly s3: S3Client;
  private readonly bucket: string;

  constructor(config: ConfigService<Env, true>) {
    this.s3 = new S3Client({
      region: config.get("STORAGE_REGION", { infer: true }),
    }); // credentials from the IAM role
    this.bucket = config.get("STORAGE_BUCKET", { infer: true });
  }

  async uploadFile({
    key,
    body,
    contentType,
  }: {
    key: string;
    body: Buffer;
    contentType: string;
  }): Promise<void> {
    await this.s3.send(
      new PutObjectCommand({
        Bucket: this.bucket,
        Key: key,
        Body: body,
        ContentType: contentType,
      }),
    );
  }

  getDownloadUrl(key: string): Promise<string> {
    return getSignedUrl(
      this.s3,
      new GetObjectCommand({ Bucket: this.bucket, Key: key }),
      {
        expiresIn: SIGNED_URL_EXPIRY_SECONDS,
      },
    );
  }

  async deleteFile(key: string): Promise<void> {
    await this.s3.send(
      new DeleteObjectCommand({ Bucket: this.bucket, Key: key }),
    );
  }
}
```

```ts
// src/common/storage/storage.module.ts
@Global()
@Module({
  providers: [StorageService],
  exports: [StorageService],
})
export class StorageModule {}
```

Modules call `StorageService`, never the AWS SDK directly, so switching providers changes **one file**.

### Controller: FileInterceptor + ParseFilePipe

```ts
// src/modules/employee-document/employee-document.constants.ts
export const MAX_DOCUMENT_SIZE_BYTES = 5 * 1024 * 1024; // 5 MB
export const ALLOWED_DOCUMENT_TYPES =
  /^(application\/pdf|image\/png|image\/jpeg)$/;
```

```ts
// src/modules/employee-document/employee-document.controller.ts
@ApiTags("Employee Documents")
@ApiBearerAuth()
@Controller("employees/:employeeId/documents")
export class EmployeeDocumentController {
  constructor(
    private readonly employeeDocumentService: EmployeeDocumentService,
  ) {}

  @Post()
  @Roles("admin", "hr_manager")
  @ApiConsumes("multipart/form-data")
  @UseInterceptors(
    FileInterceptor("file", {
      limits: { fileSize: MAX_DOCUMENT_SIZE_BYTES, files: 1 },
    }),
  )
  @ResponseMessage("Document uploaded successfully")
  async upload(
    @Param("employeeId", ParseIntPipe) employeeId: number,
    @UploadedFile(
      new ParseFilePipe({
        validators: [
          new MaxFileSizeValidator({ maxSize: MAX_DOCUMENT_SIZE_BYTES }),
          new FileTypeValidator({ fileType: ALLOWED_DOCUMENT_TYPES }),
        ],
        exceptionFactory: (error: string) =>
          new FieldValidationException([{ field: "file", message: error }]),
      }),
    )
    file: Express.Multer.File,
    @CurrentUser() currentUser: AuthUser,
  ): Promise<EmployeeDocumentResponseDto> {
    const document = await this.employeeDocumentService.uploadDocument(
      employeeId,
      file,
      currentUser,
    );

    return EmployeeDocumentResponseDto.fromEntity(document);
  }

  @Get(":documentId/download-url")
  @ResponseMessage("Download URL generated successfully")
  getDownloadUrl(
    @Param("documentId", ParseIntPipe) documentId: number,
    @CurrentUser() currentUser: AuthUser,
  ): Promise<{ url: string; expiresInSeconds: number }> {
    return this.employeeDocumentService.getDownloadUrl(documentId, currentUser);
  }
}
```

`FileInterceptor` uses Multer with **memory storage** by default (no `dest`), so the file never touches local disk. `ParseFilePipe` errors use `FieldValidationException`, so upload errors follow the standard response structure (Section 4.8).

### Service

```ts
// src/modules/employee-document/employee-document.service.ts
@Injectable()
export class EmployeeDocumentService {
  constructor(
    private readonly employeeDocumentRepository: EmployeeDocumentRepository,
    private readonly employeeService: EmployeeService,
    private readonly storageService: StorageService,
  ) {}

  async uploadDocument(
    employeeId: number,
    file: Express.Multer.File,
    currentUser: AuthUser,
  ): Promise<EmployeeDocument> {
    // Confirms the employee exists in the user's organization (throws NotFoundException otherwise)
    await this.employeeService.getEmployee(employeeId, currentUser);

    const extension = MIME_TYPE_EXTENSIONS[file.mimetype] ?? "bin";
    const storageKey = `organizations/${currentUser.organizationId}/employees/${employeeId}/documents/${randomUUID()}.${extension}`;

    await this.storageService.uploadFile({
      key: storageKey,
      body: file.buffer,
      contentType: file.mimetype,
    });

    try {
      return await this.employeeDocumentRepository.create({
        organizationId: currentUser.organizationId,
        employeeId,
        storageKey,
        originalName: file.originalname,
        mimeType: file.mimetype,
        sizeBytes: file.size,
        uploadedById: currentUser.id,
      });
    } catch (err: unknown) {
      // Don't leave an orphan file in storage if the database write fails
      await this.storageService.deleteFile(storageKey);

      throw err;
    }
  }

  async getDownloadUrl(
    documentId: number,
    currentUser: AuthUser,
  ): Promise<{ url: string; expiresInSeconds: number }> {
    const document = await this.employeeDocumentRepository.findById(
      documentId,
      currentUser.organizationId,
    );

    if (!document) {
      throw new NotFoundException("Document not found");
    }

    return {
      url: await this.storageService.getDownloadUrl(document.storageKey),
      expiresInSeconds: SIGNED_URL_EXPIRY_SECONDS,
    };
  }
}
```

```ts
// src/modules/employee-document/employee-document.constants.ts
export const MIME_TYPE_EXTENSIONS: Record<string, string> = {
  "application/pdf": "pdf",
  "image/png": "png",
  "image/jpeg": "jpg",
};
```

### Upload Rules

- **MUST:** Always set Multer `limits` (`fileSize`, `files`) on `FileInterceptor` **and** a `MaxFileSizeValidator`. Without limits, one request can exhaust the server's memory.
- **MUST:** Verify the file's **real content**, not just the client-sent mimetype (a script renamed to `photo.png` passes a mimetype-only check). Confirm that your NestJS version's `FileTypeValidator` inspects the file's magic number; if it only checks the mimetype, add a content check before uploading.
- **MUST:** Never use the original filename as the storage key — it can contain `../`, clash with other files, or leak personal data. Use `randomUUID()` and keep `originalName` as metadata only.
- **MUST:** Include the organization in the storage key, keep buckets **private**, and share files only through signed URLs issued **after** an authorization check.
- **MUST:** When a record is deleted, delete its file from storage too.
- **SHOULD:** Move slow processing (thumbnails, virus scanning, PDF conversion) to a background job (Section 4.11). Pass the `documentId`, not the file.

### Large Files: Upload Directly to Cloud Storage

For files over about **10 MB**, don't route the bytes through the API at all:

```text
1. Client  → POST /documents/upload-url  { fileName, mimeType, sizeBytes }
2. Server  → validates type + size, builds the storage key, returns a presigned PUT URL (valid ~5 min)
3. Client  → PUT file bytes directly to cloud storage using that URL
4. Client  → POST /documents/confirm  { storageKey }
5. Server  → checks the object exists in storage (HeadObject), saves the metadata row
```

---

## 4.16 API Documentation (Swagger / OpenAPI)

**MUST:** Every endpoint is documented in **Swagger**, generated from the code with `@nestjs/swagger`. The frontend team, QA, and new developers use it to see every route, its input, and every response it can return.

### Setup

```ts
// src/main.ts — inside bootstrap(), after configureApp(app)
if (config.getOrThrow<string>("NODE_ENV") !== "production") {
  const swaggerConfig = new DocumentBuilder()
    .setTitle("Interloid HRMS API")
    .setDescription(
      "All responses use the standard structure: success, statusCode, message, data / errors.",
    )
    .setVersion("1.0")
    .addBearerAuth()
    .build();

  SwaggerModule.setup(
    "docs",
    app,
    SwaggerModule.createDocument(app, swaggerConfig),
    {
      swaggerOptions: { persistAuthorization: true }, // keeps the token after a page refresh
    },
  );
}
```

Swagger UI is served at **`/docs`** and the raw spec at **`/docs-json`**. The global prefix and versioning are included automatically (`/api/v1/...`).

**SHOULD:** Enable the **Swagger CLI plugin** (Section 6.1). It documents DTO properties automatically from their TypeScript types and class-validator decorators, so you don't need `@ApiProperty()` on every field. Add `@ApiProperty({ example })` only where an example or description helps.

### Document the Real Response Shape

❌ Bad — Swagger shows the DTO alone, but the interceptor (Section 4.8) actually wraps it in `{ success, statusCode, message, data }`:

```ts
@ApiOkResponse({ type: EmployeeResponseDto })
```

Where does it go instead? Two shared decorators in `common/decorators/` document the **envelope**, so the docs match what the API really returns.

```ts
// src/common/dto/api-response.dto.ts — envelope classes for Swagger
import { ApiProperty } from "@nestjs/swagger";

export class FieldErrorDto {
  @ApiProperty({ example: "email" })
  field!: string;

  @ApiProperty({ example: "Invalid email address" })
  message!: string;
}

export class PaginationMetaDto {
  @ApiProperty({ example: 1 })
  page!: number;

  @ApiProperty({ example: 20 })
  limit!: number;

  @ApiProperty({ example: 134 })
  total!: number;

  @ApiProperty({ example: 7 })
  totalPages!: number;
}

export class ErrorResponseDto {
  @ApiProperty({ type: Boolean, example: false })
  success!: false;

  @ApiProperty({ example: 400 })
  statusCode!: number;

  @ApiProperty({ example: "Validation failed" })
  message!: string;

  @ApiProperty({ type: [FieldErrorDto], required: false })
  errors?: FieldErrorDto[];
}
```

```ts
// src/common/decorators/api-response.decorator.ts
import { applyDecorators, HttpStatus, type Type } from "@nestjs/common";
import { ApiExtraModels, ApiResponse, getSchemaPath } from "@nestjs/swagger";
import { ErrorResponseDto, PaginationMetaDto } from "../dto/api-response.dto";

interface ApiSuccessOptions {
  status?: HttpStatus;
  description: string;
  paginated?: boolean;
}

export const ApiSuccessResponse = (
  model: Type<unknown>,
  { status = HttpStatus.OK, description, paginated = false }: ApiSuccessOptions,
): ReturnType<typeof applyDecorators> =>
  applyDecorators(
    ApiExtraModels(model, PaginationMetaDto),
    ApiResponse({
      status,
      description,
      schema: {
        type: "object",
        required: ["success", "statusCode", "message", "data"],
        properties: {
          success: { type: "boolean", example: true },
          statusCode: { type: "number", example: status },
          message: { type: "string", example: description },
          data: paginated
            ? { type: "array", items: { $ref: getSchemaPath(model) } }
            : { $ref: getSchemaPath(model) },
          ...(paginated && {
            meta: { $ref: getSchemaPath(PaginationMetaDto) },
          }),
        },
      },
    }),
  );

const ERROR_DESCRIPTIONS: Partial<Record<HttpStatus, string>> = {
  [HttpStatus.BAD_REQUEST]: "Validation failed",
  [HttpStatus.UNAUTHORIZED]: "Authentication required",
  [HttpStatus.FORBIDDEN]: "You are not allowed to perform this action",
  [HttpStatus.NOT_FOUND]: "Resource not found",
  [HttpStatus.CONFLICT]: "Conflicts with the current state",
  [HttpStatus.PAYLOAD_TOO_LARGE]: "File too large",
  [HttpStatus.TOO_MANY_REQUESTS]: "Too many requests, please try again later",
};

export const ApiErrorResponses = (
  ...statuses: HttpStatus[]
): ReturnType<typeof applyDecorators> =>
  applyDecorators(
    ApiExtraModels(ErrorResponseDto),
    ...statuses.map((status) =>
      ApiResponse({
        status,
        description: ERROR_DESCRIPTIONS[status] ?? "Error",
        type: ErrorResponseDto,
      }),
    ),
  );
```

### Documenting an Endpoint

```ts
// src/modules/employee/employee.controller.ts
@ApiTags('Employees')
@ApiBearerAuth()
@ApiErrorResponses(HttpStatus.UNAUTHORIZED, HttpStatus.TOO_MANY_REQUESTS)   // apply to every route in the controller
@Controller('employees')
export class EmployeeController {
  constructor(private readonly employeeService: EmployeeService) {}

  @Post()
  @Roles('admin', 'hr_manager')
  @ResponseMessage('Employee created successfully')
  @ApiOperation({ summary: 'Create an employee', description: 'Roles: admin, hr_manager. Queues a welcome email.' })
  @ApiSuccessResponse(EmployeeResponseDto, { status: HttpStatus.CREATED, description: 'Employee created successfully' })
  @ApiErrorResponses(HttpStatus.BAD_REQUEST, HttpStatus.FORBIDDEN, HttpStatus.CONFLICT)
  async create(
    @Body() dto: CreateEmployeeDto,
    @CurrentUser() currentUser: AuthUser,
  ): Promise<EmployeeResponseDto> { ... }

  @Get()
  @ResponseMessage('Employees fetched successfully')
  @ApiOperation({ summary: 'List active employees' })
  @ApiSuccessResponse(EmployeeResponseDto, { description: 'Employees fetched successfully', paginated: true })
  async list(...): Promise<PaginatedResult<EmployeeResponseDto>> { ... }

  @Get(':id')
  @ResponseMessage('Employee fetched successfully')
  @ApiOperation({ summary: 'Get one employee' })
  @ApiSuccessResponse(EmployeeResponseDto, { description: 'Employee fetched successfully' })
  @ApiErrorResponses(HttpStatus.NOT_FOUND)
  async show(...): Promise<EmployeeResponseDto> { ... }
}
```

For file uploads, describe the multipart body so Swagger shows a file picker:

```ts
@ApiConsumes('multipart/form-data')
@ApiBody({ schema: { type: 'object', properties: { file: { type: 'string', format: 'binary' } }, required: ['file'] } })
```

### Documentation Rules

- **MUST:** A PR that adds or changes an endpoint updates its Swagger decorators in the **same PR**.
- **MUST:** Every endpoint has `@ApiOperation`, `@ApiSuccessResponse`, and `@ApiErrorResponses` for **every error status** it can return (`400`, `401`, `403`, `404`, `409`, `413`, `429`).
- **MUST:** Tag every controller with `@ApiTags()`, mark protected controllers with `@ApiBearerAuth()`, and list the allowed roles in the `@ApiOperation` description.
- **MUST:** Controllers return **response DTO classes** (not interfaces or Prisma types), so Swagger can show the shape.
- **MUST:** Hide internal endpoints (like health checks) with `@ApiExcludeController()` or `@ApiExcludeEndpoint()`.
- **MUST NOT:** Expose `/docs` in production unless it is protected by authentication.
- **SHOULD:** The frontend generates a typed API client from `/docs-json` (e.g. with `openapi-typescript`), so frontend and backend types stay in sync.

**MUST:** Every API is documented with `@nestjs/swagger`, generated from the code so it never goes out of date.

```ts
// src/main.ts
const swaggerConfig = new DocumentBuilder()
  .setTitle("Interloid HRMS API")
  .setVersion("1.0")
  .addBearerAuth()
  .build();

SwaggerModule.setup(
  "docs",
  app,
  SwaggerModule.createDocument(app, swaggerConfig),
);
```

- **SHOULD:** Enable the **Swagger CLI plugin** (Section 6.1). It documents DTO properties automatically from their TypeScript types and class-validator decorators, so you don't need `@ApiProperty()` on every field. Add `@ApiProperty({ example })` only where an example or description helps.
- **MUST:** Tag every controller with `@ApiTags()` and mark protected controllers with `@ApiBearerAuth()`.
- **MUST:** Controllers return **response DTO classes** (not interfaces or Prisma types), so Swagger can show the response shape.
- **MUST NOT:** Expose `/docs` in production unless it is protected.

---

## 4.17 Bootstrap, Global Providers, and Lifecycle

### Register Global Building Blocks in `AppModule`

**MUST:** Register global guards, pipes, interceptors, and filters as **providers** in `AppModule` (`APP_GUARD`, `APP_PIPE`, `APP_INTERCEPTOR`, `APP_FILTER`), not with `app.useGlobal*()` in `main.ts`.

Why: providers registered in `AppModule` can use dependency injection (`Reflector`, `ConfigService`, `JwtService`), and they are **automatically active in e2e tests** that import `AppModule` (Section 7.3). `app.useGlobal*()` in `main.ts` is skipped in tests, so tests would run without validation or the response structure.

```ts
// src/app.module.ts
import { BullModule } from "@nestjs/bullmq";
import { Module } from "@nestjs/common";
import { ConfigModule, ConfigService } from "@nestjs/config";
import { APP_FILTER, APP_GUARD, APP_INTERCEPTOR, APP_PIPE } from "@nestjs/core";
import { ThrottlerGuard, ThrottlerModule } from "@nestjs/throttler";
import { LoggerModule } from "nestjs-pino";
import { AllExceptionsFilter } from "./common/filters/all-exceptions.filter";
import { JwtAuthGuard } from "./common/guards/jwt-auth.guard";
import { RolesGuard } from "./common/guards/roles.guard";
import { TransformResponseInterceptor } from "./common/interceptors/transform-response.interceptor";
import { createValidationPipe } from "./common/pipes/validation.pipe";
import { StorageModule } from "./common/storage/storage.module";
import { Env, validateEnv } from "./config/env.validation";
import { AuthModule } from "./modules/auth/auth.module";
import { EmployeeDocumentModule } from "./modules/employee-document/employee-document.module";
import { EmployeeModule } from "./modules/employee/employee.module";
import { HealthModule } from "./modules/health/health.module";
import { DatabaseModule } from "./database/database.module";

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true, validate: validateEnv }),
    LoggerModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService<Env, true>) => ({
        pinoHttp: {
          level: config.get("LOG_LEVEL", { infer: true }),
          redact: ["req.headers.authorization", "req.headers.cookie"],
        },
      }),
    }),
    ThrottlerModule.forRoot({
      throttlers: [{ ttl: 60_000, limit: 100 }],
      errorMessage: "Too many requests, please try again later",
    }),
    BullModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService<Env, true>) => ({
        connection: {
          host: config.get("REDIS_HOST", { infer: true }),
          port: config.get("REDIS_PORT", { infer: true }),
        },
      }),
    }),
    DatabaseModule,
    StorageModule,
    AuthModule,
    EmployeeModule,
    EmployeeDocumentModule,
    HealthModule,
  ],
  providers: [
    { provide: APP_GUARD, useClass: ThrottlerGuard },
    { provide: APP_GUARD, useClass: JwtAuthGuard },
    { provide: APP_GUARD, useClass: RolesGuard },
    { provide: APP_PIPE, useFactory: createValidationPipe },
    { provide: APP_INTERCEPTOR, useClass: TransformResponseInterceptor },
    { provide: APP_FILTER, useClass: AllExceptionsFilter },
  ],
})
export class AppModule {}
```

### Share App Setup Between `main.ts` and Tests

Some settings (global prefix, versioning, helmet, CORS) live on the app instance, not in a module. Put them in **one function** used by both `main.ts` and e2e tests:

```ts
// src/app.setup.ts
import { VersioningType } from "@nestjs/common";
import { ConfigService } from "@nestjs/config";
import type { NestExpressApplication } from "@nestjs/platform-express";
import helmet from "helmet";
import { Logger } from "nestjs-pino";

export const configureApp = (app: NestExpressApplication): void => {
  const config = app.get(ConfigService);

  app.useLogger(app.get(Logger));
  app.use(helmet());
  app.enableCors({ origin: config.getOrThrow<string[]>("ALLOWED_ORIGINS") });
  app.useBodyParser("json", { limit: "1mb" });
  app.setGlobalPrefix("api", { exclude: ["health"] });
  app.enableVersioning({ type: VersioningType.URI, defaultVersion: "1" }); // → /api/v1/employees
  app.enableShutdownHooks();
};
```

```ts
// src/main.ts
import { ConfigService } from "@nestjs/config";
import { NestFactory } from "@nestjs/core";
import type { NestExpressApplication } from "@nestjs/platform-express";
import { DocumentBuilder, SwaggerModule } from "@nestjs/swagger";
import { AppModule } from "./app.module";
import { configureApp } from "./app.setup";

async function bootstrap(): Promise<void> {
  const app = await NestFactory.create<NestExpressApplication>(AppModule, {
    bufferLogs: true,
  });

  configureApp(app);

  const config = app.get(ConfigService);

  if (config.getOrThrow<string>("NODE_ENV") !== "production") {
    const swaggerConfig = new DocumentBuilder()
      .setTitle("Interloid HRMS API")
      .addBearerAuth()
      .build();

    SwaggerModule.setup(
      "docs",
      app,
      SwaggerModule.createDocument(app, swaggerConfig),
    );
  }

  await app.listen(config.getOrThrow<number>("PORT"));
}

void bootstrap();
```

### Graceful Shutdown

`app.enableShutdownHooks()` makes NestJS call `onModuleDestroy` (closing Prisma, BullMQ workers, Redis) when the process receives `SIGTERM` during a deploy. Put cleanup logic in `onModuleDestroy` / `onApplicationShutdown` hooks — never in `process.on(...)` handlers scattered around the code.

### Don't Keep State in Memory

We run multiple instances behind a load balancer. Sessions, OTPs, rate-limit counters, and caches go in **Redis** or the **database**, never in a service field or a `Map` (Section 4.1).

### Health Check

Use `@nestjs/terminus` to expose `GET /health` (public, unversioned) for load balancers and uptime monitoring:

```ts
// src/modules/health/health.controller.ts
@SkipThrottle()
@ApiExcludeController()
@Controller({ path: "health", version: VERSION_NEUTRAL })
export class HealthController {
  constructor(
    private readonly health: HealthCheckService,
    private readonly database: TypeOrmHealthIndicator,
  ) {}

  @Public()
  @Get()
  @HealthCheck()
  check(): Promise<HealthCheckResult> {
    return this.health.check([() => this.database.pingCheck("database")]);
  }
}
```

---

# 5. Anti-Patterns & Code Smells

Each smell below links back to where the fix is explained.

| ❌ Smell                                                            | Why it hurts                                 | ✅ Fix — where it goes instead               | Section   |
| ------------------------------------------------------------------- | -------------------------------------------- | -------------------------------------------- | --------- |
| `@Body() body: any` / no DTO                                        | No validation, any field accepted            | DTO class + global `ValidationPipe`          | 4.3       |
| `whitelist` not enabled                                             | Client can set `organizationId`, `role`      | `whitelist: true`                            | 4.3       |
| Manual `if` checks for input shape                                  | Duplicated, inconsistent errors              | class-validator decorators on the DTO        | 4.3       |
| Business logic in a controller                                      | Untestable, not reusable                     | Service                                      | 4.2, 4.4  |
| TypeORM `Repository` or `DataSource` injected into a controller     | Queries scattered, tenant filters forgotten  | Module repository class                      | 4.5       |
| `new SomeService()`                                                 | Extra connections, untestable                | Constructor injection                        | 4.1       |
| Request data stored in a service field                              | Data leaks between users                     | Pass it as a method parameter                | 4.1       |
| `Scope.REQUEST` just to get the user                                | Slow, spreads to other providers             | `@CurrentUser()` + parameters                | 4.1, 4.6  |
| `import type` for an injected class                                 | "Nest can't resolve dependencies"            | Normal `import`                              | 3.1       |
| Exporting a repository                                              | Other modules bypass business rules          | Export only the service                      | 2.5       |
| Adding another module's provider to `providers`                     | Duplicate instance, tight coupling           | Import that module                           | 2.5       |
| `forwardRef()` between feature modules                              | Hidden circular dependency                   | Move logic to the owner, or use a job        | 2.5       |
| `@Global()` on a feature module                                     | Hidden dependencies                          | Explicit `imports`                           | 2.5       |
| `@Res()` to send responses                                          | Skips interceptor and filter, random shapes  | Return data; interceptor wraps it            | 4.2, 4.8  |
| `try/catch` in controllers                                          | Inconsistent errors, boilerplate             | Throw; global filter responds                | 4.7       |
| Empty `catch {}`                                                    | Bugs disappear silently                      | Handle, convert, or rethrow                  | 4.7       |
| Returning Prisma records from controllers                           | Leaks password hashes and internal fields    | Response DTO with `fromEntity`               | 4.8       |
| Guards per controller only                                          | A forgotten decorator leaves a route open    | Global guards + `@Public()`                  | 4.6       |
| Global pipes/filters via `app.useGlobal*()` only                    | Missing in e2e tests, no DI                  | `APP_*` providers in `AppModule`             | 4.17      |
| `process.env.X` in code                                             | Missing vars fail late, wrong types          | Validated `ConfigService`                    | 4.12      |
| `console.log`                                                       | Unstructured, no request context             | `Logger` + nestjs-pino                       | 4.10      |
| Slow work inside the request                                        | Slow responses, lost work on crash           | Queue + processor                            | 4.11      |
| `@Cron()` for business tasks with multiple instances                | Runs once per instance                       | BullMQ repeatable job                        | 4.11      |
| Query inside a loop                                                 | N+1 queries                                  | `include` / batch query                      | 4.13      |
| Unbounded `findMany()`                                              | Memory blow-ups, slow APIs                   | `PaginationQueryDto` with a max              | 4.13      |
| Trusting client-sent `organizationId`                               | Cross-tenant data leaks                      | `currentUser.organizationId`                 | 4.14      |
| Files stored in the DB or local disk                                | Huge DB / lost files                         | Cloud storage + metadata row                 | 4.15      |
| Full public URL saved in the DB                                     | Breaks on bucket change, can't expire        | Store the key, generate signed URLs          | 4.15      |
| `FileInterceptor` without `limits`                                  | One request can exhaust memory               | `limits` + `MaxFileSizeValidator`            | 4.15      |
| Default throttler message (`ThrottlerException: Too Many Requests`) | Unfriendly message for users                 | `errorMessage` in `ThrottlerModule`          | 4.7, 4.14 |
| Throwing `HttpException(..., 429)` inline for business limits       | Inconsistent messages and status codes       | `TooManyRequestsException`                   | 4.7       |
| In-memory throttler storage with many instances                     | Real limit multiplies by instance count      | Redis throttler storage                      | 4.14      |
| `JwtModule` without pinned `algorithms` / `issuer` / `audience`     | Algorithm confusion → forged tokens          | `signOptions` + `verifyOptions`              | 4.6       |
| `verifyAsync<AuthUser>()` trusted as-is                             | Malformed payload becomes `req.user`         | `TokenService` validates the payload         | 4.6       |
| Sharing the HS256 secret with another service                       | That service can mint tokens                 | RS256 + public key                           | 4.6       |
| JWT for password-reset links or long sessions                       | Can't be single-use or revoked               | Opaque, hashed, revocable tokens             | 4.6       |
| Tokens in `localStorage`                                            | Stolen by any XSS bug                        | Memory + `httpOnly` cookie                   | 4.6       |
| `@ApiOkResponse({ type: Dto })` alone                               | Docs hide the response envelope              | `@ApiSuccessResponse` + `@ApiErrorResponses` | 4.16      |
| Undocumented error statuses                                         | Frontend can't handle failures               | `@ApiErrorResponses` for every status        | 4.16      |
| Mixing `.spec.ts` and `.test.ts` in one repo                        | Confusing, easy to miss in configs           | One style per repository                     | 7.2       |
| Load testing production                                             | Real users get slow or failed requests       | Staging with production-like data            | 7.7       |
| Two ORMs, or class-validator and Zod, in one project                | Two ways to do everything, confusing reviews | One library per job, chosen at project start | 1.1       |
| `synchronize: true` outside a throwaway local database              | Can drop columns and data                    | Migrations only                              | 4.13      |
| `eager: true` or lazy relations                                     | Hidden queries, N+1                          | Load relations explicitly with `relations`   | 4.13      |
| String-interpolated `where()` / `query()`                           | SQL injection                                | Named or positional parameters               | 4.13      |
| Writes inside a transaction that skip `manager`                     | Not rolled back on failure                   | Pass `manager` to every write                | 4.4, 4.13 |

Example before → after:

❌ Before

```ts
@Post(':id/terminate')
async terminate(@Param('id') id: string, @Req() req: any, @Res() res: Response) {
  const employee = await this.prisma.employee.findUnique({ where: { id: Number(id) } });
  if (!employee) return res.status(404).send('not found');
  await this.prisma.employee.update({ where: { id: employee.id }, data: { status: 'TERMINATED' } });
  await this.emailClient.send(employee.email, 'You have been terminated');
  return res.json(employee);
}
```

✅ After

```ts
// employee.controller.ts — HTTP only
@Post(':id/terminate')
@HttpCode(HttpStatus.OK)
@Roles('hr_manager')
@ResponseMessage('Employee terminated successfully')
async terminate(
  @Param('id', ParseIntPipe) id: number,
  @Body() dto: TerminateEmployeeDto,
  @CurrentUser() currentUser: AuthUser,
): Promise<EmployeeResponseDto> {
  const employee = await this.employeeService.terminateEmployee(id, dto, currentUser);

  return EmployeeResponseDto.fromEntity(employee);
}

// employee.service.ts — the business rule
async terminateEmployee(id: number, dto: TerminateEmployeeDto, currentUser: AuthUser): Promise<Employee> {
  const employee = await this.getEmployee(id, currentUser);

  if (employee.status === EmployeeStatus.TERMINATED) {
    throw new ConflictException('Employee is already terminated');
  }

  const updated = await this.employeeRepository.update(id, {
    status: EmployeeStatus.TERMINATED,
    lastWorkingDay: dto.lastWorkingDay,
    terminationReason: dto.reason,
  });

  await this.terminationNoticeQueue.add('send', { employeeId: id });

  return updated;
}
```

---

# 6. Tooling

## 6.1 Nest CLI

Generate files with the CLI so names and module wiring stay consistent:

```bash
nest g module modules/employee
nest g controller modules/employee --no-spec
nest g service modules/employee
```

Then add the repository, DTOs, and constants by hand, following Section 2.4.

```json
// nest-cli.json
{
  "$schema": "https://json.schemastore.org/nest-cli",
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": {
    "deleteOutDir": true,
    "plugins": [
      {
        "name": "@nestjs/swagger",
        "options": { "classValidatorShim": true, "introspectComments": true }
      }
    ]
  }
}
```

## 6.2 TypeScript Config

```json
// tsconfig.json
{
  "compilerOptions": {
    "module": "commonjs",
    "target": "ES2023",
    "declaration": true,
    "removeComments": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "sourceMap": true,
    "outDir": "./dist",
    "baseUrl": "./",
    "incremental": true,
    "skipLibCheck": true,
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true
  },
  {
  "extends": "./tsconfig.json",
  "exclude": ["node_modules", "dist", "test", "**/*.spec.ts", "**/*.test.ts"]
}
}
```

- **MUST:** Keep `emitDecoratorMetadata` and `experimentalDecorators` on — dependency injection needs them.
- **MUST:** Keep `"strict": true`. The CLI starter disables `strictNullChecks` and `noImplicitAny`; don't copy that.
- **MUST NOT:** Use `// @ts-ignore`. If a type error is genuinely wrong, use `// @ts-expect-error` with a comment explaining why.

## 6.3 ESLint

```bash
npm install --save-dev eslint @eslint/js typescript-eslint eslint-config-prettier eslint-plugin-import eslint-import-resolver-typescript globals @types/k6
```

```js
// eslint.config.mjs
import eslint from "@eslint/js";
import prettier from "eslint-config-prettier";
import importPlugin from "eslint-plugin-import";
import globals from "globals";
import tseslint from "typescript-eslint";

export default tseslint.config(
  { ignores: ["dist", "coverage", "eslint.config.mjs"] },
  eslint.configs.recommended,
  ...tseslint.configs.recommendedTypeChecked,
  prettier,
  {
    languageOptions: {
      globals: { ...globals.node, ...globals.jest },
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    plugins: { import: importPlugin },
    settings: { "import/resolver": { typescript: true } },
    rules: {
      "no-console": "error",
      eqeqeq: ["error", "always"],
      "@typescript-eslint/no-explicit-any": "error",
      "@typescript-eslint/no-non-null-assertion": "error",
      "@typescript-eslint/no-floating-promises": "error",
      "@typescript-eslint/explicit-module-boundary-types": "error",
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
              group: ["../*/*.repository", "../*/*.controller"],
              message:
                "Use another module only through its exported service (see Section 2.5).",
            },
          ],
        },
      ],
    },
  },
  {
    files: ["**/*.{spec,test}.ts", "test/**/*.ts"],
    rules: {
      "@typescript-eslint/unbound-method": "off",
      "@typescript-eslint/no-non-null-assertion": "off",
    },
  },
);
```

Do **not** enable `@typescript-eslint/consistent-type-imports` with auto-fix — it can convert injected classes into type-only imports and break dependency injection (Section 3.1).

## 6.4 Prettier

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

## 6.5 npm Scripts

```json
{
  "scripts": {
    "build": "nest build",
    "start:dev": "nest start --watch",
    "start:debug": "nest start --debug --watch",
    "start:prod": "node dist/main",
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write \"src/**/*.ts\" \"test/**/*.ts\"",
    "format:check": "prettier --check \"src/**/*.ts\" \"test/**/*.ts\"",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:cov": "jest --coverage",
    "test:integration": "jest --config ./test/jest-integration.json",
    "test:e2e": "jest --config ./test/jest-e2e.json",
    "test:perf": "k6 run test/performance/list-employees.k6.ts",
    "migration:generate": "typeorm-ts-node-commonjs migration:generate -d src/database/data-source.ts",
    "migration:run": "typeorm-ts-node-commonjs migration:run -d src/database/data-source.ts",
    "migration:revert": "typeorm-ts-node-commonjs migration:revert -d src/database/data-source.ts"
  }
}
```

```json
// package.json — unit tests (npm test)
"jest": {
  "moduleFileExtensions": ["js", "json", "ts"],
  "rootDir": "src",
  "testRegex": ".*\\.(spec|test)\\.ts$",
  "transform": { "^.+\\.(t|j)s$": "ts-jest" },
  "collectCoverageFrom": ["**/*.ts", "!**/*.(spec|test).ts", "!main.ts"],
  "coverageDirectory": "../coverage",
  "testEnvironment": "node"
}
```

```bash
npm install @nestjs/typeorm typeorm pg dotenv
```

## 6.6 Node Version and Pre-Commit Hooks

- Commit a `.nvmrc` with the project's Node LTS version and run `nvm use`.
- Use **Husky** + **lint-staged** so lint and format run on changed files before every commit:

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
npm run test:integration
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

| Type                 | What it checks                                                                                                     | Where it lives              | Tools                             | When it runs                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------------------ | --------------------------- | --------------------------------- | ------------------------------------------------------ |
| **Unit**             | One service, guard, or pipe, with every dependency mocked                                                          | Next to the file, in `src/` | Jest + `Test.createTestingModule` | Every PR                                               |
| **Integration**      | Endpoints through the real `AppModule`, in-process, with a test database and external services overridden          | `test/integration/`         | Jest + Supertest                  | Every PR                                               |
| **End-to-end (E2E)** | A complete user journey against the **fully running system** (API + workers + database + Redis), with **no mocks** | `test/e2e/`                 | Jest + `fetch`, Docker Compose    | Merge to `main`, before release                        |
| **Performance**      | Response times and error rates **under load**                                                                      | `test/performance/`         | k6                                | Before release, weekly, after changing a busy endpoint |

> **Note on names:** the Nest CLI generates in-process API tests as `test/*.e2e-spec.ts`. We call those **integration** tests, because they run inside the test process and override some providers. **E2E** means real HTTP against the fully running system.

```text
            ▲  Few, slow, broad
           ╱ ╲        Performance
          ╱   ╲       E2E
         ╱     ╲      Integration
        ╱_______╲     Unit
  Many, fast, focused
```

## 7.2 Test File Naming

**MUST:** Test files end in **`.spec.ts`** (the NestJS default) or **`.test.ts`**. Our Jest configs support both, but each repository uses **one** style — follow what the existing files use, and don't mix them. E2E files add `.e2e-` before the suffix.

| Test type   | `.spec` style                                   | `.test` style                                   |
| ----------- | ----------------------------------------------- | ----------------------------------------------- |
| Unit        | `src/modules/employee/employee.service.spec.ts` | `src/modules/employee/employee.service.test.ts` |
| Integration | `test/integration/employees.spec.ts`            | `test/integration/employees.test.ts`            |
| E2E         | `test/e2e/employee-onboarding.e2e-spec.ts`      | `test/e2e/employee-onboarding.e2e-test.ts`      |
| Performance | `test/performance/list-employees.k6.ts`         | _(same)_                                        |

Unit tests use the `jest` config in `package.json` (Section 6.5). Integration and E2E tests have their own configs:

```json
// test/jest-integration.json
{
  "moduleFileExtensions": ["js", "json", "ts"],
  "rootDir": ".",
  "testEnvironment": "node",
  "testRegex": "integration/.*\\.(spec|test)\\.ts$",
  "transform": { "^.+\\.(t|j)s$": "ts-jest" }
}
```

```json
// test/jest-e2e.json
{
  "moduleFileExtensions": ["js", "json", "ts"],
  "rootDir": ".",
  "testEnvironment": "node",
  "testRegex": "e2e/.*\\.e2e-(spec|test)\\.ts$",
  "transform": { "^.+\\.(t|j)s$": "ts-jest" },
  "testTimeout": 30000
}
```

## 7.3 What to Test

Test **behavior**, including failures — not just the happy path. For "create employee":

```text
✅ Valid employee is created (201, success: true)
✅ Invalid email is rejected (400, errors contains the email field)
✅ Unknown fields like organizationId are stripped
✅ Duplicate email in the same organization is rejected (409)
✅ Same email in a different organization is allowed
✅ Request without a token is rejected (401)
✅ User without the right role is rejected (403)
✅ Too many requests are rejected (429)
✅ Welcome email job is queued
```

## 7.4 Unit Tests — Services

Services contain the business rules, so they get the most tests. Unit tests live **next to the file they test**. Use `Test.createTestingModule` and replace every dependency with a mock.

```ts
// src/modules/employee/employee.service.spec.ts   (or employee.service.test.ts)
import { getQueueToken } from "@nestjs/bullmq";
import { ConflictException } from "@nestjs/common";
import { Test } from "@nestjs/testing";
import { buildEmployee } from "../../../test/factories/employee.factory";
import { DataSource } from "typeorm";
import { AuthUser } from "../auth/auth.types";
import { SalaryService } from "../salary/salary.service";
import { WELCOME_EMAIL_QUEUE } from "./employee.constants";
import { EmployeeRepository } from "./employee.repository";
import { EmployeeService } from "./employee.service";

describe("EmployeeService", () => {
  let service: EmployeeService;

  const employeeRepository = { findByEmail: jest.fn(), create: jest.fn() };
  const salaryService = { createForEmployee: jest.fn() };
  const welcomeEmailQueue = { add: jest.fn() };
  const dataSource = {
    transaction: jest.fn((callback: (manager: unknown) => Promise<unknown>) =>
      callback({}),
    ),
  };

  const currentUser: AuthUser = {
    id: 1,
    organizationId: 1,
    role: "hr_manager",
  };

  const dto = {
    name: "Asha",
    email: "asha@example.com",
    departmentId: 1,
    joiningDate: new Date("2026-01-01"),
  };

  beforeEach(async () => {
    jest.clearAllMocks();

    const moduleRef = await Test.createTestingModule({
      providers: [
        EmployeeService,
        { provide: EmployeeRepository, useValue: employeeRepository },
        { provide: SalaryService, useValue: salaryService },
        { provide: DataSource, useValue: dataSource },
        {
          provide: getQueueToken(WELCOME_EMAIL_QUEUE),
          useValue: welcomeEmailQueue,
        },
      ],
    }).compile();

    service = moduleRef.get(EmployeeService);
  });

  it("throws ConflictException when the email already exists", async () => {
    employeeRepository.findByEmail.mockResolvedValue(buildEmployee({ id: 99 }));

    await expect(
      service.createEmployee(dto, currentUser),
    ).rejects.toBeInstanceOf(ConflictException);
  });

  it("creates the employee and queues the welcome email", async () => {
    employeeRepository.findByEmail.mockResolvedValue(null);
    employeeRepository.create.mockResolvedValue(buildEmployee({ id: 7 }));

    await service.createEmployee(dto, currentUser);

    expect(salaryService.createForEmployee).toHaveBeenCalledWith(7, {});
    expect(welcomeEmailQueue.add).toHaveBeenCalledWith("send", {
      employeeId: 7,
    });
  });
});
```

```ts
// test/factories/employee.factory.ts
import { Employee, EmployeeStatus } from "@prisma/client";

export const buildEmployee = (overrides: Partial<Employee> = {}): Employee => ({
  id: 1,
  organizationId: 1,
  departmentId: 1,
  name: "Asha",
  email: "asha@example.com",
  status: EmployeeStatus.ACTIVE,
  joiningDate: new Date("2026-01-01"),
  createdAt: new Date("2026-01-01"),
  updatedAt: new Date("2026-01-01"),
  ...overrides,
});
```

Because dependencies are injected (Section 4.1), replacing them with mocks takes one line each.

## 7.5 Integration Tests — API Through `AppModule`

Integration tests start the **real `AppModule`**, so global guards, the throttler, the `ValidationPipe`, the interceptor, and the filter are all active (Section 4.17). They use `configureApp()` to match production settings, and run against a dedicated **test database and Redis**. External services are replaced with `overrideProvider()`.

```ts
// test/integration/employees.spec.ts   (or employees.test.ts)
import { getQueueToken } from "@nestjs/bullmq";
import type { NestExpressApplication } from "@nestjs/platform-express";
import { Test } from "@nestjs/testing";
import request from "supertest";
import { AppModule } from "../../src/app.module";
import { configureApp } from "../../src/app.setup";
import { TokenService } from "../../src/modules/auth/token.service";
import { WELCOME_EMAIL_QUEUE } from "../../src/modules/employee/employee.constants";

describe("Employees API", () => {
  let app: NestExpressApplication;
  let hrToken: string;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({ imports: [AppModule] })
      .overrideProvider(getQueueToken(WELCOME_EMAIL_QUEUE))
      .useValue({ add: jest.fn() })
      .compile();

    app = moduleRef.createNestApplication<NestExpressApplication>();
    configureApp(app);
    await app.init();

    hrToken = await app
      .get(TokenService)
      .signAccessToken({ id: 1, organizationId: 1, role: "hr_manager" });
  });

  afterAll(async () => {
    await app.close();
  });

  it("returns 400 with field errors for an invalid email", async () => {
    const response = await request(app.getHttpServer())
      .post("/api/v1/employees")
      .set("Authorization", `Bearer ${hrToken}`)
      .send({
        name: "Asha",
        email: "not-an-email",
        departmentId: 1,
        joiningDate: "2026-01-01",
      });

    expect(response.status).toBe(400);
    expect(response.body).toMatchObject({
      success: false,
      statusCode: 400,
      message: "Validation failed",
    });
    expect(response.body.errors).toContainEqual({
      field: "email",
      message: "Invalid email address",
    });
  });

  it("returns 401 without a token", async () => {
    const response = await request(app.getHttpServer())
      .post("/api/v1/employees")
      .send({});

    expect(response.status).toBe(401);
    expect(response.body).toMatchObject({ success: false, statusCode: 401 });
  });

  it("returns 201 with the created employee", async () => {
    const response = await request(app.getHttpServer())
      .post("/api/v1/employees")
      .set("Authorization", `Bearer ${hrToken}`)
      .send({
        name: "Asha",
        email: "asha@example.com",
        departmentId: 1,
        joiningDate: "2026-01-01",
      });

    expect(response.status).toBe(201);
    expect(response.body).toMatchObject({
      success: true,
      statusCode: 201,
      message: "Employee created successfully",
      data: { name: "Asha", email: "asha@example.com" },
    });
  });

  it("returns 429 after too many login attempts", async () => {
    const attemptLogin = () =>
      request(app.getHttpServer())
        .post("/api/v1/auth/login")
        .send({ email: "x@example.com", password: "wrong" });

    for (let attempt = 0; attempt < 5; attempt += 1) {
      await attemptLogin();
    }

    const response = await attemptLogin();

    expect(response.status).toBe(429);
    expect(response.body).toMatchObject({
      success: false,
      statusCode: 429,
      message: "Too many requests, please try again later",
    });
  });
});
```

## 7.6 End-to-End (E2E) Tests — Full User Journeys

Integration tests run the app **inside the test process** with some providers overridden. E2E tests check that **the whole system works together** — the API, the workers, the database, Redis, and the real login flow — exactly as a user would use it.

|                      | Integration test                  | E2E test                                                |
| -------------------- | --------------------------------- | ------------------------------------------------------- |
| Scope                | One or a few endpoints            | A journey across several endpoints                      |
| How it calls the API | Supertest, in-process             | Real HTTP to a running server                           |
| Mocks                | External services overridden      | **None** (local stand-ins like a mail catcher are fine) |
| Auth                 | `TokenService` signs a test token | Real login                                              |
| Speed                | Fast                              | Slow                                                    |

The full stack is started with Docker Compose (`docker-compose.e2e.yml`: API, workers, Postgres, Redis, and a mail catcher such as Mailpit), seeded with a known HR user.

```ts
// test/e2e/helpers/api.ts
// The test harness reads its own env vars; application code still uses ConfigService (Section 4.12).
const BASE_URL = process.env.E2E_BASE_URL ?? "http://localhost:3000";

interface ApiRequest {
  method?: string;
  body?: unknown;
  token?: string;
}

export const callApi = async <T>(
  path: string,
  { method = "GET", body, token }: ApiRequest = {},
): Promise<{ status: number; body: T }> => {
  const response = await fetch(`${BASE_URL}/api/v1${path}`, {
    method,
    headers: {
      "Content-Type": "application/json",
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
    },
    body: body === undefined ? undefined : JSON.stringify(body),
  });

  return { status: response.status, body: (await response.json()) as T };
};
```

```ts
// test/e2e/employee-onboarding.e2e-spec.ts
import type { SuccessResponse } from "../../src/common/types/api-response";
import type { EmployeeResponseDto } from "../../src/modules/employee/dto/employee-response.dto";
import { callApi } from "./helpers/api";

describe("Employee onboarding journey", () => {
  it("HR logs in, creates an employee, and fetches them", async () => {
    const login = await callApi<SuccessResponse<{ accessToken: string }>>(
      "/auth/login",
      {
        method: "POST",
        body: {
          email: process.env.E2E_HR_EMAIL,
          password: process.env.E2E_HR_PASSWORD,
        },
      },
    );

    expect(login.status).toBe(200);

    const token = login.body.data.accessToken;
    const email = `e2e-${Date.now()}@example.com`; // unique per run, so the test can be re-run

    const created = await callApi<SuccessResponse<EmployeeResponseDto>>(
      "/employees",
      {
        method: "POST",
        token,
        body: {
          name: "E2E Employee",
          email,
          departmentId: 1,
          joiningDate: "2026-01-01",
        },
      },
    );

    expect(created.status).toBe(201);

    const fetched = await callApi<SuccessResponse<EmployeeResponseDto>>(
      `/employees/${created.body.data.id}`,
      { token },
    );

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

Performance tests answer: _"Does this endpoint stay fast and error-free when many users hit it at once?"_ We use **k6**.

```ts
// test/performance/list-employees.k6.ts
import { check, sleep } from "k6";
import http from "k6/http";
import type { Options } from "k6/options";

export const options: Options = {
  stages: [
    { duration: "30s", target: 20 }, // ramp up to 20 virtual users
    { duration: "1m", target: 50 }, // hold at 50 virtual users
    { duration: "30s", target: 0 }, // ramp down
  ],
  thresholds: {
    http_req_duration: ["p(95)<300"], // 95% of requests faster than 300 ms
    http_req_failed: ["rate<0.01"], // fewer than 1% errors
  },
};

const BASE_URL = __ENV.BASE_URL ?? "http://localhost:3000";
const TOKEN = __ENV.TOKEN ?? "";

export default function (): void {
  const response = http.get(`${BASE_URL}/api/v1/employees?page=1&limit=20`, {
    headers: { Authorization: `Bearer ${TOKEN}` },
  });

  check(response, { "status is 200": (r) => r.status === 200 });

  sleep(1);
}
```

```bash
k6 run -e BASE_URL=https://staging.example.com -e TOKEN=<staging-token> test/performance/list-employees.k6.ts
```

Recent k6 versions run TypeScript files directly; on older versions, use a `.js` file.

### Performance Rules

- **MUST NOT:** Run load tests against **production**. Use **staging** with production-like data volumes.
- **MUST:** Every performance test has **thresholds** (response time and error rate). A test without thresholds can't fail, so it proves nothing.
- **MUST:** Raise the throttler limits on staging for the load-test user, or the test will only measure `429` responses. Test the throttler itself separately (Section 7.5 shows a `429` test).
- **SHOULD:** Load-test the busiest and heaviest endpoints first — login, employee list, payslip download, report generation.
- **SHOULD:** When a threshold fails, find the cause (slow query, missing index, N+1 — Section 4.13) before adding caching or more servers.

## 7.8 Rules for All Tests

- **MUST:** Unit and integration tests never call real external services (S3, email, payment). Override their providers with mocks.
- **MUST:** Tests are independent — no test relies on another test's data or order. Reset the test database between integration test files.
- **MUST:** Unit and integration tests pass in every PR; E2E tests pass before every release.
- **SHOULD:** Test names describe behavior: `'rejects duplicate email'`, not `'test 3'`.
- **SHOULD:** Use factories for test data instead of partial objects with `as`.
- **AVOID:** Testing private methods. Test what public methods return or throw.

# 8. Code Review / PR Checklist

Before opening a pull request, verify:

### Libraries (Section 1.1)

- [ ] The PR uses the project's chosen ORM and validation library — no second library added for the same job.

### TypeScript (Section 3.1)

- [ ] `npm run typecheck` passes with `strict` on.
- [ ] No `any`, no non-null `!` (except DTO definite assignment), no unexplained `as`, no `@ts-ignore`.
- [ ] Public methods have explicit parameter and return types.
- [ ] Injected classes use normal imports, not `import type`.

### Modules & DI (Sections 2.5, 4.1)

- [ ] New code is inside the module that owns the feature.
- [ ] Only services are exported; repositories stay private.
- [ ] Other modules are used by importing their module and injecting the exported service.
- [ ] No `forwardRef()`, no new `@Global()` feature modules.
- [ ] No `new` for providers; no request data stored in provider fields.

### Building Blocks (Section 2)

- [ ] Controllers only call a service and return a response DTO.
- [ ] No TypeORM `Repository`, `DataSource`, or module repository in controllers; no business logic in controllers or processors.
- [ ] No `@Res()` / `@Req()` for sending responses.
- [ ] Every `@Body()` / `@Query()` uses a DTO (or a Zod schema with `ZodValidationPipe`); every `@Param()` uses a pipe.

### Errors & Responses (Sections 4.7, 4.8)

- [ ] Failures throw NestJS exceptions; no `try/catch` in controllers; nothing swallowed.
- [ ] Every endpoint has `@ResponseMessage()`.
- [ ] Responses follow the standard structure; lists return `PaginatedResult`.
- [ ] Controllers return response DTOs, never Prisma records.
- [ ] Status codes are correct (`@HttpCode` used where needed).
- [ ] Each failure throws the matching exception with a message (`ConflictException`, `ForbiddenException`, `TooManyRequestsException`, …).
- [ ] Throttled routes return the standard `429` response with a readable message.

### Security (Sections 4.6, 4.14)

- [ ] Routes are protected by the global guards; `@Public()` is used only where intended.
- [ ] `@Roles()` is set on actions that need it.
- [ ] Every query is scoped to `currentUser.organizationId`.
- [ ] No secrets in code; new env vars added to `env.validation.ts` and `.env.example`.
- [ ] No sensitive data in logs or responses.
- [ ] `npm audit` shows no high/critical issues.
- [ ] `JwtModule` pins the algorithm, issuer, and audience; `TokenService` validates the payload.
- [ ] The JWT algorithm matches the use case (HS256 for our API alone, RS256/ES256 when other services verify).
- [ ] Access tokens expire in 15 minutes; refresh and reset tokens are opaque, hashed, and revocable.
- [ ] Throttler storage is Redis in multi-instance environments.

### Data & Jobs (Sections 4.11, 4.13)

- [ ] No N+1 queries; lists are paginated with a max limit.
- [ ] Multi-step writes use `dataSource.transaction`, and every write inside it uses `manager`.
- [ ] Schema changes have a generated, **reviewed** migration; `synchronize` stays `false`.
- [ ] Unique indexes back uniqueness rules; no `eager` or lazy relations.
- [ ] Slow work is queued; job data is typed; jobs are idempotent.

### File Uploads (Section 4.15)

- [ ] Files go to cloud storage; only the storage key and metadata are saved in the database.
- [ ] `FileInterceptor` has `limits`, and `ParseFilePipe` checks size and type.
- [ ] Storage keys use `randomUUID()` and include the organization.
- [ ] Private files are shared only through signed URLs after an authorization check.

### API Documentation (Section 4.16)

- [ ] New or changed endpoints have `@ApiOperation`, `@ApiSuccessResponse`, and `@ApiErrorResponses`.
- [ ] Every possible error status is documented.
- [ ] Allowed roles are listed in the operation description.

### Testing (Section 7)

- [ ] Test files follow the repository's style (`.spec.ts` **or** `.test.ts`, not both).
- [ ] New behavior has unit tests, including failure cases.
- [ ] Integration tests check the response structure for success and errors.
- [ ] Critical journeys changed by this PR are covered by an E2E test.
- [ ] Busy endpoints changed by this PR have a performance test with thresholds.
- [ ] Tests don't call real external services.
- [ ] All tests pass locally and in CI.

---

# Quick Reference

```text
1.  Which module owns this feature? (Section 2.5)
2.  Which building block is this — controller, service, repository, guard, pipe, interceptor, or filter? (Section 2.2)
3.  Am I injecting dependencies instead of using new? (Section 4.1)
4.  Am I using another module only through its exported service?
5.  Is the controller only calling a service and returning a response DTO?
6.  Does every @Body / @Query have a DTO, and every @Param a pipe?
7.  Is all database access inside the module's repository?
8.  Am I throwing exceptions instead of building error responses?
9.  Does the endpoint have @ResponseMessage, and does it avoid @Res()?
10. Is the route protected, with @Roles where needed?
11. Is every query scoped to the current organization?
12. Is anything trusted from the client that shouldn't be?
13. Could this block the event loop, or should it be a background job?
14. Could this query cause N+1, or return an unbounded list?
15. Are config values read through ConfigService?
16. Are uploaded files in cloud storage, with only the key in the database?
17. Is the strict TypeScript compiler happy, with no any or !?
18. Are failure cases tested, including the response structure?
19. Do typecheck, lint, format, tests, e2e, build, and audit all pass?
20. Does each failure throw the right exception, including 429 for limits? (Section 4.7)
21. Is the JWT algorithm pinned, and is JWT the right tool for this token? (Section 4.6)
22. Is the endpoint documented in Swagger with its envelope and all error responses? (Section 4.16)
23. Do the tests cover unit, integration, and — for critical flows — E2E and performance? (Section 7)
24. Am I using the project's chosen ORM and validation library, with migrations instead of synchronize? (Sections 1.1, 4.13)
```

---

# Conclusion

These standards are not meant to make NestJS code complicated. NestJS already gives every kind of code a home — these rules make sure we all use the **same** homes, so any developer can open any module and immediately know **what each file is responsible for**, **where related code lives**, and **what every API will return**.

When there is a valid reason to deviate from a guideline, prefer the clear, maintainable solution and document the reason in the PR.

---

_See [How to Contribute](How-to-Contribute) for the full house style._
