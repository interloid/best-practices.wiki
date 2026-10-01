# Ruby on Rails Development Standards

## Purpose

This document defines the coding standards and development practices to follow when building and maintaining Ruby on Rails applications.

The purpose of these standards is to keep the codebase:

- Readable
- Consistent
- Maintainable
- Secure
- Testable
- Performant
- Easy to review

These guidelines are intended for all developers working on the project, including developers who are new to Ruby on Rails.

---

## How to Use This Guide

These standards are organized from basic Ruby coding practices to Rails-specific development practices.

Recommended learning order:

```text
Ruby Coding Standards
        ↓
Rails Naming Conventions
        ↓
Rails Project Structure
        ↓
Routes and Controllers
        ↓
Models and ActiveRecord
        ↓
Database and Migrations
        ↓
Business Logic
        ↓
Views and Presentation
        ↓
Background Jobs
        ↓
Error Handling and Logging
        ↓
Security
        ↓
Performance
        ↓
Testing
        ↓
Code Quality Tools
        ↓
Pull Request Standards
```

---

## Guideline Levels

The following terms are used throughout this document.

| Level | Meaning |
|---|---|
| **MUST** | Required project standard |
| **SHOULD** | Recommended practice |
| **AVOID** | Pattern that should generally not be used |
| **WHEN APPROPRIATE** | Use when the situation justifies it |

---

# 1. Ruby Coding Standards

## 1.1 Indentation

**MUST:** Use two spaces for indentation.

### Good

```ruby
class Employee
  def active?
    status == "active"
  end
end
```

### Bad

```ruby
class Employee
    def active?
        status == "active"
    end
end
```

Do not use tabs for Ruby indentation.

Consistent indentation makes nested code easier to understand and keeps the entire codebase visually consistent.

---

## 1.2 Blank Lines Between Methods

**MUST:** Leave one blank line between methods.

### Good

```ruby
class Employee
  def full_name
    "#{first_name} #{last_name}"
  end

  def active?
    status == "active"
  end

  def terminated?
    status == "terminated"
  end
end
```

### Bad

```ruby
class Employee
  def full_name
    "#{first_name} #{last_name}"
  end
  def active?
    status == "active"
  end
  def terminated?
    status == "terminated"
  end
end
```

The blank line makes each method visually distinct.

---

## 1.3 Blank Lines Inside Methods

**SHOULD:** Use one blank line to separate logically different sections of a method.

### Good

```ruby
def create_employee
  validate_employee

  employee = Employee.new(employee_params)

  employee.save!

  send_welcome_email(employee)
end
```

The blank lines make the workflow easier to understand:

```text
Validate
   ↓
Build employee
   ↓
Save employee
   ↓
Send email
```

### Avoid

```ruby
def create_employee


  employee = Employee.new(employee_params)


  employee.save!


end
```

Do not use multiple consecutive blank lines.

---

## 1.4 Blank Line Before `private`

**MUST:** Leave a blank line before `private`, `protected`, or `public` when separating visibility sections.

```ruby
class EmployeesController < ApplicationController
  def show
    @employee = Employee.find(params[:id])
  end

  private

  def set_employee
    @employee = Employee.find(params[:id])
  end
end
```

---

## 1.5 Spaces Around Operators

**MUST:** Use spaces around operators.

### Good

```ruby
total = price * quantity

if employee.age >= 18
  employee.activate
end
```

### Bad

```ruby
total=price*quantity

if employee.age>=18
  employee.activate
end
```

This applies to operators such as:

```ruby
+
-
*
/
=
==
!=
>
<
>=
<=
&&
||
```

---

## 1.6 Spaces After Commas

**MUST:** Use a space after commas.

### Good

```ruby
Employee.create(
  name: "John",
  email: "john@example.com"
)
```

### Bad

```ruby
Employee.create(name: "John",email: "john@example.com")
```

---

## 1.7 Parentheses

Use parentheses when they improve clarity, especially when method calls contain multiple arguments or complex expressions.

### Good

```ruby
employee.update(name: "John", status: "active")
```

For method calls with no arguments, Ruby commonly omits parentheses:

```ruby
employee.save
employee.active?
```

Follow the formatting enforced by the project's RuboCop configuration.

---

## 1.8 Line Length

**SHOULD:** Keep lines reasonably short and readable.

Avoid turning one statement into an extremely long line.

### Avoid

```ruby
employee = Employee.find_by(email: params[:email], organization_id: current_user.organization_id, status: :active)
```

Prefer:

```ruby
employee = Employee.find_by(
  email: params[:email],
  organization_id: current_user.organization_id,
  status: :active
)
```

The project's RuboCop configuration should define the exact line-length standard.

---

## 1.9 Meaningful Variable Names

**MUST:** Use names that clearly communicate the purpose of the variable.

### Good

```ruby
employee_count = employees.count
active_employee = employees.find_by(status: :active)
```

### Bad

```ruby
ec = employees.count
ae = employees.find_by(status: :active)
```

Avoid single-letter variables unless the context is extremely clear, such as a simple block variable in a small expression.

---

## 1.10 Method Naming

**MUST:** Use `snake_case` for methods.

```ruby
def calculate_salary
end

def send_welcome_email
end

def employee_details
end
```

Avoid:

```ruby
def calculateSalary
end

def SendWelcomeEmail
end
```

---

## 1.11 Boolean Method Naming

**SHOULD:** Methods that return a boolean should normally end with `?`.

```ruby
employee.active?
employee.admin?
employee.terminated?
employee.valid?
```

Avoid:

```ruby
employee.is_active
employee.is_admin
```

unless there is a specific project convention requiring it.

---

## 1.12 Bang Methods

Use `!` when a method has a meaningful distinction from its non-bang version, especially when it raises an exception or performs a more forceful operation.

```ruby
employee.save!
employee.update!
employee.destroy!
```

Do not add `!` simply because the method name looks stronger.

---

## 1.13 Constants

**MUST:** Constants use `SCREAMING_SNAKE_CASE`.

```ruby
MAX_RETRY_COUNT = 3
DEFAULT_PAGE_SIZE = 25
```

Use constants for fixed values that have a meaningful name.

Avoid magic values:

```ruby
if retry_count > 3
```

Prefer:

```ruby
MAX_RETRY_COUNT = 3

if retry_count > MAX_RETRY_COUNT
```

---

## 1.14 Comments

Comments should explain **why** something is done when the reason is not obvious from the code.

### Avoid obvious comments

```ruby
# Find the employee
employee = Employee.find(params[:id])
```

The code already explains what it does.

### Good comment

```ruby
# Pre-joining employees can be edited before their joining date.
# Use joining_date instead of created_at for attendance setup.
start_date = employee.joining_date
```

The comment explains the business reason.

---

## 1.15 Commented-Out Code

**AVOID:** Leaving old code commented out.

### Bad

```ruby
# employee.update(status: "active")
# send_welcome_email(employee)
```

Git already keeps the previous version of the code.

Remove unused code instead of keeping it commented out.

---

## 1.16 TODO and FIXME

Use `TODO` when a known improvement is intentionally postponed.

```ruby
# TODO: Move report generation to a background job.
```

Use `FIXME` when existing code has a known problem that needs correction.

```ruby
# FIXME: Handle timezone conversion for remote employees.
```

Do not leave permanent TODOs without a reason or tracking issue.

---

# 2. Rails Naming Conventions

Rails relies heavily on naming conventions. Following them allows Rails to automatically connect models, tables, controllers, routes, and files.

## 2.1 Models

Models use singular `PascalCase`.

```ruby
class User < ApplicationRecord
end

class Employee < ApplicationRecord
end

class EmployeeProfile < ApplicationRecord
end
```

Files:

```text
user.rb
employee.rb
employee_profile.rb
```

Tables:

```text
users
employees
employee_profiles
```

---

## 2.2 Controllers

Controllers normally use plural resource names.

```ruby
class UsersController < ApplicationController
end

class EmployeesController < ApplicationController
end
```

Files:

```text
users_controller.rb
employees_controller.rb
```

---

## 2.3 Service Objects

Service classes should clearly describe the operation they perform.

```ruby
CreateEmployee
UpdateEmployee
ProcessAttendance
CalculateSalary
GenerateSalarySlip
```

Files:

```text
create_employee.rb
update_employee.rb
process_attendance.rb
calculate_salary.rb
generate_salary_slip.rb
```

Avoid generic names such as:

```text
EmployeeManager
CommonService
HelperService
UtilityService
```

when they do not communicate a specific responsibility.

---

# 3. Rails Project Structure

A Rails application follows conventions for where different responsibilities should live.

```text
app/
├── controllers/
├── models/
├── views/
├── jobs/
├── mailers/
├── helpers/
└── services/

config/
db/
lib/
test/
```

The exact project structure can vary, but new folders or architectural patterns should have a clear purpose.

---

## 3.1 MVC Responsibility

### Controller

Handles the HTTP request and response.

```text
Request
   ↓
Controller
   ↓
Application / Model
   ↓
Response
```

### Model

Represents domain data and behavior.

### View

Responsible for presentation.

Do not move business logic randomly between these layers.

---

## 3.2 Where Does This Code Belong? (The Golden Rule)

Most of the rules in this document are really answers to a single question:

> **"I have some code — where should it live?"**

Rails gives you a place for everything. The problem beginners run into is that when they learn "don't put logic *here*", nobody tells them where it should go *instead*. This section is the map. Every "keep X out of Y" rule later in this guide points back here.

### The request flow

A typical request travels through these layers, and each layer has one job:

```text
Route            →  Decides which controller action handles the URL       (§4)
   ↓
Controller       →  Coordinates: authenticate, authorize, call the        (§5)
   ↓                 business layer, choose a response. NO business rules.
Service / PORO   →  The actual business workflow / decision logic         (§8)
   ↓
Model            →  Persistence, associations, validations, simple         (§6)
   ↓                 domain methods, scopes
Query Object     →  Complex or reusable database queries                  (§8.3)
   ↓
View             →  Presentation only — display prepared data             (§9)
   ↓
Helper /         →  Formatting & view-specific logic (dates, labels,      (§9)
Presenter           badges, "should this button show?")
```

Background work (email, PDFs, external APIs) branches off into **Jobs** (§10).

### Decision table — "what kind of code is this?"

| If the code... | It belongs in a... | Section |
|---|---|---|
| Reads params, checks auth, picks a response | **Controller** | §5 |
| Is a business rule or multi-step workflow | **Service object / PORO** | §8.1, §8.4 |
| Belongs to one record (validation, association, simple state) | **Model** | §6 |
| Is a complex or reused query | **Query object / scope** | §8.3, §6.5 |
| Formats data for display (currency, dates, labels) | **Helper** | §9.1 |
| Is view logic tied to one object (badges, "show if…") | **Presenter / ViewComponent** | §9.1, §34.2 |
| Just displays already-prepared data | **View** | §9 |
| Is slow or can happen after the response | **Background job** | §10 |
| Is shared, identical behavior across models | **Concern** | §8.5 |

### The mental test

When you are about to write a line of code, ask: *"What is this line's job?"*

- If the answer is **"decide something about the business"** → it is not view or controller code.
- If the answer is **"make something look right on screen"** → it is a helper/presenter, not a model.
- If the answer is **"talk to the database in a complicated way"** → it is a query object or scope.

Keeping each layer focused is what makes the codebase easy for a new developer to read: you always know *where to look*.

---

# 4. Routes

## 4.1 Prefer RESTful Routes

For standard CRUD resources:

```ruby
resources :employees
```

This provides conventional routes for:

```text
GET    /employees
GET    /employees/:id
POST   /employees
PATCH  /employees/:id
DELETE /employees/:id
```

Use RESTful routing where it naturally represents the resource.

---

## 4.2 Avoid Unnecessary Custom Routes

Avoid creating custom routes for standard CRUD operations.

### Avoid

```ruby
get "/get_all_employees"
post "/create_employee"
post "/update_employee"
```

Prefer:

```ruby
resources :employees
```

Custom routes are appropriate when the operation does not map naturally to standard CRUD.

---

## 4.3 Namespaces

Use namespaces to separate application areas.

```ruby
namespace :admin do
  resources :users
end
```

This results in an organized controller structure:

```ruby
Admin::UsersController
```

---

# 5. Controllers

## 5.1 Keep Controllers Thin

Controllers should primarily coordinate:

```text
Request
   ↓
Parameters
   ↓
Authorization
   ↓
Business operation
   ↓
Response
```

### Avoid

```ruby
def create
  @employee = Employee.new(employee_params)

  if @employee.save
    Salary.create!(employee: @employee)
    AttendanceSetting.create!(employee: @employee)
    EmployeeMailer.welcome(@employee).deliver_now
    Notification.create!(employee: @employee)

    redirect_to @employee
  else
    render :new
  end
end
```

The controller is handling too many responsibilities — creating related records, sending mail, and building notifications. Its only jobs are to coordinate and to choose a response (see §3.2).

Where does this workflow go instead? Into a **service object** (§8.1) that owns the "create an employee" workflow:

```ruby
# app/services/create_employee.rb
class CreateEmployee
  def self.call(params)
    new(params).call
  end

  def initialize(params)
    @params = params
  end

  def call
    Employee.create!(@params).tap do |employee|
      Salary.create!(employee: employee)
      AttendanceSetting.create!(employee: employee)
      Notification.create!(employee: employee)
      EmployeeMailer.welcome(employee.id).deliver_later
    end
  end
end
```

The controller then shrinks to coordination only:

```ruby
def create
  @employee = CreateEmployee.call(employee_params)

  redirect_to @employee
rescue ActiveRecord::RecordInvalid
  render :new
end
```

Now the controller reads top-to-bottom as "do the thing, then respond", and the workflow is testable on its own. (See §8.1 for the full service-object pattern.)

---

## 5.2 Use Strong Parameters

Explicitly permit fields that can be changed.

```ruby
def employee_params
  params.require(:employee).permit(
    :name,
    :email,
    :phone,
    :department_id
  )
end
```

Avoid:

```ruby
params.require(:employee).permit!
```

Strong parameters protect the application from unintended mass assignment.

---

## 5.3 Use `before_action` for Repeated Setup

When multiple actions need the same simple setup:

```ruby
class EmployeesController < ApplicationController
  before_action :set_employee, only: %i[show edit update destroy]

  def show
  end

  def update
    @employee.update!(employee_params)
  end

  private

  def set_employee
    @employee = Employee.find(params[:id])
  end

  def employee_params
    params.require(:employee).permit(:name, :email)
  end
end
```

Do not place complicated business workflows inside `before_action` callbacks. A `before_action` is for *simple, repeated setup* — finding a record, requiring login — not for business logic.

Where does a workflow go instead? Into a **service object** (§8.1), called explicitly from the action, so the behavior is visible where it runs rather than hidden in a callback:

```ruby
# Smell — a business workflow hidden in a callback
before_action :provision_account, only: :create

# Better — explicit in the action
def create
  @account = ProvisionAccount.call(account_params)

  redirect_to @account
end
```

This keeps the request flow (§3.2) easy to follow: you can tell what an action does by reading the action.

---

## 5.4 Avoid Business Logic in Controllers

Avoid:

```ruby
def update
  if @employee.joining_date <= Date.current
    @employee.status = "active"
    @employee.attendance_enabled = true
    @employee.salary_status = "started"
  else
    @employee.status = "pre_joining"
  end

  @employee.save!
end
```

The controller should not become the place where business rules accumulate. The rule here — "what happens when an employee's joining date arrives" — is domain logic.

Where does it go instead? Because it concerns a single record, it fits naturally as a method on the **model** (§6.1):

```ruby
class Employee < ApplicationRecord
  def activate_if_joined!
    if joining_date <= Date.current
      update!(status: "active", attendance_enabled: true, salary_status: "started")
    else
      update!(status: "pre_joining")
    end
  end
end
```

The controller just calls it:

```ruby
def update
  @employee.activate_if_joined!
end
```

If this logic grew to touch several models or external systems, it would instead move to a **service object** (§8.1). Use the decision guide in §3.2 to choose: single record → model; multi-step workflow → service.

---

# 6. Models

## 6.1 Model Responsibilities

Models commonly contain:

- Associations
- Validations
- Simple scopes
- Domain-related methods
- Appropriate callbacks

Example:

```ruby
class Employee < ApplicationRecord
  belongs_to :department

  validates :name, presence: true
  validates :email, presence: true

  scope :active, -> { where(status: :active) }

  def active?
    status == "active"
  end
end
```

---

## 6.2 Associations

Use Rails associations instead of repeatedly writing manual queries.

```ruby
class Organization < ApplicationRecord
  has_many :employees
end

class Employee < ApplicationRecord
  belongs_to :organization
end
```

Then:

```ruby
organization.employees
employee.organization
```

instead of repeatedly doing:

```ruby
Employee.where(organization_id: organization.id)
```

---

## 6.3 Validations

Keep application-level validation rules in the model when they belong to that domain object.

```ruby
class Employee < ApplicationRecord
  validates :name, presence: true
  validates :email, presence: true
end
```

---

## 6.4 Database Constraints

Important data integrity rules should also be enforced at the database level.

For example:

```ruby
validates :email, uniqueness: true
```

should normally be supported by:

```ruby
add_index :employees, :email, unique: true
```

Rails validation provides application-level feedback, while the database constraint provides final data integrity protection.

---

## 6.5 Scopes

Use scopes for simple, reusable queries.

```ruby
class Employee < ApplicationRecord
  scope :active, -> { where(status: :active) }
  scope :terminated, -> { where(status: :terminated) }
end
```

Usage:

```ruby
Employee.active
Employee.terminated
```

Do not turn scopes into large pieces of complicated business logic.

Where does a complex query go instead? Into a **query object** (§8.3). Keep scopes as short, composable fragments and move multi-condition or multi-join logic out:

```ruby
# Smell — a scope carrying heavy, hard-to-reuse logic
scope :reportable, lambda {
  joins(:department)
    .where(status: :active)
    .where("joining_date <= ?", Date.current)
    .where.not(departments: { archived: true })
}

# Better — a named query object (§8.3)
class ReportableEmployees
  def self.call
    Employee.active
            .joins(:department)
            .where("joining_date <= ?", Date.current)
            .where.not(departments: { archived: true })
  end
end
```

Simple, single-purpose scopes (`active`, `terminated`) stay in the model.

---

## 6.6 Callbacks

Callbacks are useful for *simple* model lifecycle behavior — normalizing a field, setting a default, touching a timestamp.

```ruby
class Employee < ApplicationRecord
  before_save :normalize_email

  private

  def normalize_email
    self.email = email.to_s.downcase.strip
  end
end
```

Avoid putting large workflows into callbacks. Side effects hidden in `after_save` / `after_create` — sending email, calling external APIs, creating related records — run invisibly on *every* save and make behavior hard to follow and test.

Where does that go instead? Into a **service object** (§8.1) that runs the steps explicitly, so the workflow is visible at the call site rather than triggered as a side effect of `save`:

```ruby
# Smell — welcome email fires on every create, even in imports and tests
after_create :send_welcome_email

# Better — the workflow is explicit (see §5.1, §8.1)
CreateEmployee.call(employee_params)
```

Rule of thumb: **callbacks for data, services for workflows.**

---

## 6.7 Avoid Fat Models

Do not move every piece of application logic into a model simply because controllers should be thin.

A model should not become responsible for unrelated concerns such as:

- Complex payment workflows
- Large external API integrations
- Report generation
- Multiple unrelated business processes
- Large application workflows

Where does each of these go instead? This is the other half of "keep controllers thin" (§5.1) — logic pushed out of the controller should not simply pile up in the model. Route it to the right home:

| If the model is doing... | Move it to a... | Section |
|---|---|---|
| A multi-step business workflow | Service object | §8.1 |
| A complex or reused query | Query object | §8.3 |
| A calculation that doesn't need the database | PORO | §8.4 |
| Something slow (email, PDF, external API) | Background job | §10 |
| Behavior shared identically by several models | Concern | §8.5 |

Example — a salary calculation does not need to live on the `Employee` record; extract it to a PORO (§8.4):

```ruby
# app/services/salary_calculator.rb
class SalaryCalculator
  def initialize(employee)
    @employee = employee
  end

  def call
    @employee.basic_salary + @employee.allowances - @employee.deductions
  end
end
```

Keep the model focused on persistence, associations, validations, scopes, and *simple* domain methods (§6.1).

---

# 7. ActiveRecord and Database Practices

## 7.1 Prefer ActiveRecord for Normal Queries

Use Rails' query interface when it clearly expresses the operation.

```ruby
Employee.where(status: :active)
```

```ruby
Employee.find_by(email: email)
```

Avoid raw SQL when ActiveRecord can express the query clearly.

---

## 7.2 Parameterize SQL

Never build SQL using untrusted string interpolation.

### Bad

```ruby
Employee.where("name = '#{params[:name]}'")
```

### Good

```ruby
Employee.where(name: params[:name])
```

or:

```ruby
Employee.where("name = ?", params[:name])
```

This protects against SQL injection.

---

## 7.3 Avoid N+1 Queries

An N+1 query happens when the application executes one query to load records and then additional queries for each associated record.

### Potentially bad

```ruby
employees = Employee.all

employees.each do |employee|
  puts employee.department.name
end
```

This can result in:

```text
1 query → employees
N queries → departments
```

Use eager loading when the association is known to be needed:

```ruby
employees = Employee.includes(:department)
```

---

## 7.4 Use `find_each` for Large Datasets

Avoid loading a very large table into memory:

```ruby
Employee.all.each do |employee|
  process(employee)
end
```

For large datasets:

```ruby
Employee.find_each do |employee|
  process(employee)
end
```

`find_each` processes records in batches.

---

## 7.5 Select Only Required Columns When Appropriate

If an operation only requires specific fields:

```ruby
Employee.select(:id, :name)
```

This can reduce the amount of data loaded.

Use this when it provides a real benefit; don't make every query unnecessarily complicated.

---

## 7.6 Database Indexes

Add indexes for columns that are frequently queried or required to be unique.

```ruby
add_index :employees, :email
add_index :employees, :department_id
```

For uniqueness:

```ruby
add_index :employees, :email, unique: true
```

Do not add indexes blindly. Indexes improve read performance but also add storage and write/update overhead.

---

## 7.7 Foreign Keys

Use database foreign keys when relationships require database-level integrity.

```ruby
add_foreign_key :employees, :organizations
```

This prevents records from referencing non-existent parent records.

---

## 7.8 Migrations

Keep migrations focused on a specific database change.

### Good

```ruby
class AddPhoneToEmployees < ActiveRecord::Migration[8.0]
  def change
    add_column :employees, :phone, :string
  end
end
```

Avoid putting unrelated database changes into one migration.

---

## 7.9 Do Not Modify Shared Migrations

Once a migration has been applied/shared, do not normally edit it to change the historical operation.

Create a new migration instead.

For example:

```text
20260901000000_create_employees.rb
20260925000000_add_phone_to_employees.rb
```

This keeps the database history reliable.

---

## 7.10 Transactions

Use transactions when multiple database changes must succeed or fail together.

```ruby
Employee.transaction do
  employee.save!
  Salary.create!(employee: employee)
  AttendanceSetting.create!(employee: employee)
end
```

If an operation fails, the database changes within the transaction can be rolled back.

---

# 8. Business Logic

## 8.1 Service Objects

Use service objects when a business operation contains a meaningful workflow that does not fit cleanly into one model or controller.

Example:

```ruby
class CreateEmployee
  def self.call(params)
    new(params).call
  end

  def initialize(params)
    @params = params
  end

  def call
    create_employee
    setup_attendance
    setup_salary
  end

  private

  def create_employee
    @employee = Employee.create!(@params)
  end

  def setup_attendance
    # Attendance setup
  end

  def setup_salary
    # Salary setup
  end
end
```

The controller can then remain simple:

```ruby
def create
  @employee = CreateEmployee.call(employee_params)

  redirect_to @employee
end
```

---

## 8.2 Do Not Create Service Objects for Everything

Do not create a service merely to wrap a simple ActiveRecord call.

Unnecessary:

```ruby
class FindUser
  def self.call(id)
    User.find(id)
  end
end
```

For a simple operation, use:

```ruby
User.find(id)
```

Use abstractions when they solve a real complexity or reuse problem.

---

## 8.3 Query Objects

Use a query object when a database query becomes complex, reusable, or difficult to understand in a model/controller.

```ruby
class ActiveEmployees
  def self.call
    Employee
      .where(status: :active)
      .where("joining_date <= ?", Date.current)
  end
end
```

Do not create query objects for every simple query.

---

## 8.4 POROs

A Plain Old Ruby Object can be used when a piece of application logic does not need to belong to a Rails model.

Example:

```ruby
class SalaryCalculator
  def initialize(employee)
    @employee = employee
  end

  def call
    @employee.basic_salary + @employee.allowances - @employee.deductions
  end
end
```

Use a PORO when it makes the responsibility clearer and easier to test.

---

## 8.5 Concerns

Use concerns when behavior is genuinely shared by multiple models or classes.

A concern should represent a meaningful shared behavior.

Avoid creating generic concerns that become a dumping ground for unrelated methods.

---

# 9. Views and Presentation

## 9.1 Keep Business Logic Out of Views — and Know Where It Goes Instead

A view's only job is to **display data that is already prepared**. When you find logic creeping into an `.erb` file, that is a signal it belongs in another layer. The important question is *which* one — and the answer depends on what kind of logic it is (see the decision guide in §3.2).

### The problem

```erb
<% if employee.salary > 50000 && employee.status == "active" %>
  <span class="badge">Senior Active Employee</span>
<% end %>
```

Two different concerns are tangled here: a **business rule** (what makes someone a "senior active employee") and **presentation** (showing a badge). Neither belongs in the view. Here is where each piece should go.

### Step 1 — Move the business rule into the model (or a service)

Whether an employee qualifies is a rule about the domain, so it belongs on the object that owns the data (see §6.1). If the rule spans multiple objects or is a multi-step workflow, use a service object instead (see §8.1).

```ruby
class Employee < ApplicationRecord
  SENIOR_SALARY_THRESHOLD = 50_000

  def senior_active?
    active? && salary > SENIOR_SALARY_THRESHOLD
  end
end
```

Now the rule has a name, lives in one place, and is unit-testable (see §14).

### Step 2 — Move the presentation into a helper (or presenter)

Deciding *how* to display something — the badge markup, a label, a CSS class — is presentation logic. Small formatting like this belongs in a **helper**:

```ruby
# app/helpers/employees_helper.rb
module EmployeesHelper
  def employee_badge(employee)
    return unless employee.senior_active?

    tag.span("Senior Active Employee", class: "badge")
  end
end
```

### Step 3 — The view just calls it

```erb
<%= employee_badge(employee) %>
```

The view is now readable at a glance, the business rule is testable, and the formatting is reusable.

### Helper vs. Presenter vs. ViewComponent — which to use?

| Situation | Use | Why |
|---|---|---|
| A small, stateless formatting method (currency, a date label, a single badge) | **Helper** (§9.1) | Simplest tool; global but fine for tiny formatting |
| Several display methods that all revolve around one object | **Presenter / decorator** | Keeps related view logic together, avoids a bloated helper |
| A reusable UI element with markup *and* logic you want to test in isolation | **ViewComponent** (§34.2) | Encapsulated, testable, composable |

Rule of thumb: if the code **decides something about the business**, it is a model/service concern. If it **decides how something looks**, it is a helper/presenter/component concern. It is never a view concern.

---

## 9.2 Avoid Database Queries in Views

Avoid:

```erb
<%= User.where(active: true).count %>
```

Where does the query go instead? **The controller prepares the data, the view displays it.** This is the same flow described in §3.2 — data is fetched *before* rendering begins.

Prepare the required data in the controller:

```ruby
# app/controllers/dashboards_controller.rb
def show
  @active_user_count = User.active.count
end
```

Then the view simply displays the prepared value:

```erb
<%= @active_user_count %>
```

If the query is complex or reused across actions, push it further down into a **scope** (§6.5) or a **query object** (§8.3) and have the controller call that. This makes the data flow clear and avoids hidden database operations firing inside templates.

---

## 9.3 Use Partials for Repeated UI

If the same UI structure is repeated, extract it into a partial.

```erb
<%= render "employee", employee: employee %>
```

File:

```text
_employee.html.erb
```

---

## 9.4 Keep Views Readable

Avoid very large ERB files containing large amounts of conditional logic and application behavior. When a view grows tangled, where each piece goes depends on *what kind* of code is cluttering it (the same routing as §9.1):

| What's cluttering the view | Move it to a... | Section |
|---|---|---|
| Repeated markup | Partial | §9.3 |
| Small formatting (dates, currency, labels) | Helper | §9.1 |
| Display logic tied to one object | Presenter / ViewComponent | §34.2 |
| A business rule | Model or service | §6, §8.1 |
| A database query | Controller / scope / query object | §9.2, §8.3 |

Use the simplest solution that keeps the view readable — reach for a partial before a component, and a helper before a presenter.

---

# 10. Background Jobs

## 10.1 Use Background Jobs for Slow Operations

Operations that do not need to block the web request can be moved to background jobs.

Examples:

- Email delivery
- PDF generation
- Large file processing
- Reports
- Notifications
- Long-running external API operations

Example:

```ruby
WelcomeEmailJob.perform_later(employee.id)
```

---

## 10.2 Pass IDs to Jobs

Prefer passing record IDs:

```ruby
WelcomeEmailJob.perform_later(employee.id)
```

Then load the record inside the job:

```ruby
class WelcomeEmailJob < ApplicationJob
  def perform(employee_id)
    employee = Employee.find(employee_id)

    EmployeeMailer.welcome(employee).deliver_now
  end
end
```

This makes job arguments simple and easier to retry.

---

## 10.3 Make Jobs Safe to Retry

Background jobs may be retried.

Operations involving external systems must be designed carefully so that a retry does not unintentionally perform an operation twice.

This is especially important for:

- Payments
- External API calls
- Webhooks
- Notifications
- Financial operations

Use idempotency where required.

---

# 11. Error Handling and Logging

## 11.1 Rescue Specific Exceptions

Avoid:

```ruby
begin
  process_employee
rescue
  nil
end
```

This can hide real application errors.

Prefer handling known failures explicitly:

```ruby
begin
  process_employee
rescue ExternalApi::TimeoutError => e
  Rails.logger.error(e.message)
end
```

---

## 11.2 Avoid `rescue Exception`

Do not normally use:

```ruby
rescue Exception
```

Catch the specific exception that the application is expected to handle.

---

## 11.3 Do Not Silently Ignore Errors

Avoid:

```ruby
rescue StandardError
  nil
end
```

unless there is a deliberate reason and the failure is handled appropriately.

Unexpected errors should remain visible through application error reporting/logging.

---

## 11.4 Meaningful Logging

Good:

```ruby
Rails.logger.info(
  "Employee created: employee_id=#{employee.id}"
)
```

Logs should provide enough context to investigate an issue.

---

## 11.5 Never Log Sensitive Information

Never log:

- Passwords
- Authentication tokens
- API secrets
- Credit card information
- Private keys
- Other sensitive credentials

Bad:

```ruby
Rails.logger.info("password=#{password}")
```

---

# 12. Security Standards

## 12.1 Never Hard-Code Secrets

Do not commit:

```ruby
API_KEY = "secret-value"
```

or:

```ruby
STRIPE_SECRET_KEY = "sk_live_..."
```

Use the application's secret/configuration mechanism and deployment environment.

---

## 12.2 Authentication vs Authorization

Authentication answers:

> Who is the user?

Authorization answers:

> Is this user allowed to perform this action?

Both must be handled.

---

## 12.3 Scope Records Correctly

In a multi-tenant application, avoid retrieving records without checking the user's organization or authorization context.

Potentially unsafe:

```ruby
Employee.find(params[:id])
```

when users should only access employees belonging to their organization.

Prefer appropriately scoped access:

```ruby
current_organization.employees.find(params[:id])
```

The exact implementation depends on the application's authorization architecture.

---

## 12.4 Never Trust Client Parameters

Do not assume values from the frontend are trustworthy.

For example:

```ruby
params[:organization_id]
params[:role]
params[:salary]
```

must not automatically be trusted just because the frontend sent them.

Validate and authorize sensitive operations on the server.

---

## 12.5 SQL Injection

Never build SQL by interpolating user input.

Bad:

```ruby
Employee.where("name = '#{params[:name]}'")
```

Good:

```ruby
Employee.where(name: params[:name])
```

or:

```ruby
Employee.where("name = ?", params[:name])
```

---

# 13. Date and Time

## 13.1 Use Rails Time Helpers

Prefer:

```ruby
Time.current
```

instead of:

```ruby
Time.now
```

Prefer:

```ruby
Date.current
```

instead of:

```ruby
Date.today
```

These methods respect Rails' configured application timezone.

---

## 13.2 Be Explicit About Timezones

Do not casually mix:

```text
Date
Time
Time.zone
DateTime
```

Understand whether the business rule is based on:

- Application timezone
- User timezone
- UTC
- A specific organization's timezone

Date/time behavior should be intentional, especially in attendance, payroll, scheduling, and reporting systems.

---

# 14. Testing Standards

## 14.1 Test Behavior

Tests should verify what the application is expected to do.

Important cases include:

- Successful operations
- Invalid input
- Authorization failures
- Missing records
- Duplicate records
- Business rule failures
- External API failures
- Transaction behavior
- Boundary conditions

---

## 14.2 Test Failure Cases

Do not test only successful scenarios.

For example, if testing employee creation:

```text
Valid employee
Invalid employee
Duplicate email
Missing required field
Unauthorized user
```

should be considered where applicable.

---

## 14.3 Keep Tests Readable

A developer should be able to understand what a test is checking without reading the implementation first.

Use clear test descriptions and setup.

---

## 14.4 Avoid Testing Implementation Details

Prefer testing observable behavior rather than tightly coupling tests to private implementation details.

Tests should allow internal implementation to change while the expected application behavior remains protected.

---

# 15. Performance Standards

## 15.1 Avoid N+1 Queries

Use eager loading when associated data is required.

```ruby
employees = Employee.includes(:department)
```

Use Bullet during development to identify potential query problems.

---

## 15.2 Use Database Indexes Appropriately

Review query patterns before adding indexes.

Common examples include:

```ruby
add_index :employees, :email
add_index :employees, :organization_id
add_index :employees, :department_id
```

Use composite indexes when the application's query patterns justify them.

---

## 15.3 Avoid Loading Unnecessary Data

For large datasets, use:

```ruby
find_each
```

and select only the required columns where appropriate.

---

## 15.4 Do Not Optimize Without Understanding the Problem

Do not introduce caching, complicated SQL, additional indexes, or background processing without a reason.

Measure or investigate the actual bottleneck first.

---

# 16. Code Quality Tools

The project uses the following tools to improve code quality, security, maintainability, and performance.

## 16.1 RuboCop

Gem:

```ruby
gem "rubocop"
```

Run:

```bash
bundle exec rubocop
```

Auto-correct offenses that are safe to correct:

```bash
bundle exec rubocop -A
```

RuboCop helps enforce:

- Formatting
- Indentation
- Naming
- Spacing
- Ruby style
- Rails style
- Code structure

RuboCop configuration should be committed to the repository so developers and CI use the same standards.

---

## 16.2 Bullet

Gem:

```ruby
gem "bullet"
```

Bullet helps detect:

- N+1 queries
- Unnecessary eager loading
- Missing eager loading

Use it primarily during development and testing to identify database query problems.

---

## 16.3 Rack Mini Profiler

Gem:

```ruby
gem "rack-mini-profiler"
```

Rack Mini Profiler helps investigate:

- Slow requests
- Database query time
- SQL queries
- Rendering time
- Request performance

Use it when investigating performance rather than trying to optimize every request unnecessarily.

---

## 16.4 Traceroute

Gem:

```ruby
gem "traceroute"
```

Traceroute can help identify routes that are not referenced by the application.

It is useful when reviewing and cleaning up older Rails applications.

---

## 16.5 RubyCritic

Gem:

```ruby
gem "rubycritic"
```

Run:

```bash
bundle exec rubycritic
```

RubyCritic helps identify:

- Code smells
- Complex code
- Duplication
- Maintainability concerns

RubyCritic results should be treated as review guidance rather than an absolute measurement of code quality.

---

## 16.6 Brakeman

Gem:

```ruby
gem "brakeman"
```

Run:

```bash
bundle exec brakeman
```

Brakeman performs static security analysis for Rails applications.

It can help identify potential problems such as:

- Unsafe SQL usage
- Dangerous user input handling
- Mass assignment issues
- Cross-site scripting risks
- Unsafe redirects
- Other Rails security concerns

Security warnings should be investigated rather than automatically ignored.

---

# 17. Recommended Gem Configuration

A typical setup may look like:

```ruby
group :development, :test do
  gem "rubocop"
  gem "bullet"
  gem "rubycritic"
  gem "brakeman"
end

group :development do
  gem "rack-mini-profiler"
  gem "traceroute"
end
```

The exact gem groups may be adjusted according to the project's CI/CD requirements.

For example, if Brakeman or RubyCritic runs in CI, they must be available in the CI environment.

---

# 18. Development Quality Check

Before opening a pull request, developers should run the checks applicable to the project.

Typical commands:

```bash
bundle exec rubocop
bundle exec brakeman
bundle exec rubycritic
bundle exec rails test
```

During development, also use:

```text
Bullet
Rack Mini Profiler
Traceroute
```

when investigating database, performance, or routing issues.

---

# 19. Pull Request Standards

Before creating a pull request, verify:

### Code

- [ ] Naming is clear and consistent.
- [ ] Indentation and spacing follow the project standard.
- [ ] Methods are reasonably focused.
- [ ] No unnecessary commented-out code exists.
- [ ] No debug code remains.
- [ ] Business logic is in the appropriate layer.
- [ ] No unnecessary abstraction was introduced.

### Rails

- [ ] Routes follow Rails conventions.
- [ ] Controllers remain focused.
- [ ] Strong parameters are used.
- [ ] Models contain appropriate domain behavior.
- [ ] Associations are used correctly.
- [ ] Database changes have appropriate migrations.
- [ ] Transactions are used where required.

### Database

- [ ] N+1 queries have been considered.
- [ ] Required indexes exist.
- [ ] Database constraints are present where required.
- [ ] Large datasets are processed appropriately.

### Security

- [ ] Authorization is checked.
- [ ] User input is handled safely.
- [ ] No secrets are committed.
- [ ] Sensitive information is not logged.
- [ ] Brakeman has been checked.

### Testing

- [ ] New behavior has appropriate tests.
- [ ] Failure cases are considered.
- [ ] Relevant existing tests still pass.

### Quality Tools

- [ ] RuboCop passes.
- [ ] Brakeman has been checked.
- [ ] Relevant RubyCritic findings have been reviewed.
- [ ] Bullet findings have been checked where applicable.

---

# 20. Quick Reference

When writing Rails code, use the following questions as a quick review:

```text
1. Is the code formatted consistently?

2. Are the names clear?

3. Are methods focused and readable?

4. Are blank lines used to separate methods and logical sections?

5. Are comments explaining why rather than what?

6. Is the code located in the correct Rails layer?

7. Is the controller becoming too complex?

8. Is the model becoming too complex?

9. Is a service/query object actually needed?

10. Are validations and database constraints both considered?

11. Could this query cause an N+1 problem?

12. Are indexes required?

13. Is authorization handled correctly?

14. Is user input treated as untrusted?

15. Are errors handled appropriately?

16. Is sensitive information protected?

17. Are important behaviors tested?

18. Have the project's quality tools been run?
```

---

# Conclusion

The goal of these standards is not to make Ruby on Rails code unnecessarily complicated.

The goal is to establish a consistent way for the team to write code so that developers can:

- Understand existing code quickly
- Make changes safely
- Find problems earlier
- Review pull requests efficiently
- Maintain the application as it grows

When there is a valid reason to deviate from a guideline, the developer should prefer a clear, maintainable solution and document the reason when necessary.

---

# 21. Enums and State

## 21.1 Use Enums for Fixed Sets of States

Prefer Rails enums over free-form strings for a known set of values.

```ruby
class Employee < ApplicationRecord
  enum status: {
    pre_joining: 0,
    active: 1,
    terminated: 2
  }
end
```

This provides helper methods and scopes:

```ruby
employee.active?
employee.terminated!
Employee.active
```

**SHOULD:** Prefer an explicit integer (or string) mapping so reordering values later does not silently change meaning.

---

## 21.2 State Machines for Complex Transitions

When a record moves through states with rules about *which* transitions are allowed, prefer a state machine gem (such as `aasm` or `state_machines`) over scattered `if` conditions.

---

# 22. ActiveRecord Query Efficiency

## 22.1 `pluck` to Fetch Raw Values

When you only need column values (not full model objects), use `pluck`.

```ruby
emails = Employee.active.pluck(:email)
ids    = Employee.where(department_id: id).pluck(:id)
```

This avoids instantiating full ActiveRecord objects.

---

## 22.2 `exists?` Instead of `present?` / `any?`

To check existence, use `exists?` — it issues an efficient `SELECT 1 ... LIMIT 1`.

### Good

```ruby
Employee.where(status: :active).exists?
```

### Avoid

```ruby
Employee.where(status: :active).present?   # loads all records
Employee.where(status: :active).any?       # may load records
```

---

## 22.3 `size` vs `count` vs `length`

- `count` — always runs a `COUNT` SQL query.
- `length` — loads all records into memory, then counts.
- `size` — uses the loaded collection if already loaded, otherwise runs `COUNT`.

**SHOULD:** Prefer `size` when you are unsure whether the collection is loaded.

---

## 22.4 Bulk Inserts and Updates

For inserting or updating many rows, avoid saving one record at a time.

```ruby
Employee.insert_all(records)      # bulk insert, skips validations/callbacks
Employee.upsert_all(records)      # insert or update
Employee.where(status: :pending).update_all(status: :active)  # single UPDATE
```

Be aware these skip validations and callbacks — use deliberately.

---

## 22.5 `find_by` vs `where(...).first`

Prefer `find_by`, which is clearer and returns a single record or `nil`.

```ruby
Employee.find_by(email: email)      # not Employee.where(email: email).first
```

---

# 23. Caching

## 23.1 Fragment Caching

Cache expensive view fragments.

```erb
<% cache employee do %>
  <%= render employee %>
<% end %>
```

Rails uses the record's `updated_at` in the cache key, so the fragment expires automatically when the record changes (Russian-doll caching when nested).

---

## 23.2 Low-Level Caching

Cache the result of an expensive computation.

```ruby
Rails.cache.fetch("stats/employees/#{organization.id}", expires_in: 1.hour) do
  organization.employees.active.count
end
```

Use meaningful, collision-free cache keys and always set an expiry where appropriate.

---

## 23.3 Counter Caches

Avoid counting associated records repeatedly by maintaining a counter column.

```ruby
class Employee < ApplicationRecord
  belongs_to :department, counter_cache: true
end
```

With a `employees_count` column on `departments`, `department.employees.size` reads the cached count instead of querying.

---

## 23.4 Cache Invalidation

Caching introduces the risk of stale data. Prefer key-based expiration (using `updated_at`) over manual deletion, and keep cache keys derived from the data they represent.

---

# 24. Pagination

## 24.1 Always Paginate Large Collections

Never render an unbounded list. Use `pagy` (lightweight, recommended) or `kaminari`.

```ruby
@pagy, @employees = pagy(Employee.active)
```

Paginate both HTML index pages and API responses.

---

# 25. File Uploads (Active Storage)

## 25.1 Use Active Storage for Attachments

```ruby
class Employee < ApplicationRecord
  has_one_attached :avatar
  has_many_attached :documents
end
```

## 25.2 Validate Uploads

Validate content type and size to prevent abuse.

```ruby
validates :avatar,
  content_type: %w[image/png image/jpeg],
  size: { less_than: 5.megabytes }
```

## 25.3 Process Files in the Background

Generate variants, thumbnails, or virus scans in background jobs, not during the request.

---

# 26. Mailers

## 26.1 Keep Mailers Thin

A mailer should assemble and send a message — not run business logic. Prepare data beforehand and pass IDs.

```ruby
class EmployeeMailer < ApplicationMailer
  def welcome(employee_id)
    @employee = Employee.find(employee_id)

    mail(to: @employee.email, subject: "Welcome")
  end
end
```

## 26.2 Deliver Emails Asynchronously

Prefer `deliver_later` so mail sending does not block the request.

```ruby
EmployeeMailer.welcome(employee.id).deliver_later
```

---

# 27. Internationalization (I18n)

## 27.1 Avoid Hard-Coded User-Facing Strings

Even in a single-language app, using I18n keeps copy centralized and translatable.

```erb
<%= t("employees.welcome", name: @employee.name) %>
```

```yaml
en:
  employees:
    welcome: "Welcome, %{name}"
```

## 27.2 Localize Dates, Times, and Numbers

```ruby
l(employee.joining_date, format: :long)
number_to_currency(salary)
```

---

# 28. API Design

## 28.1 Version Your API

Namespace API endpoints so breaking changes can coexist.

```ruby
namespace :api do
  namespace :v1 do
    resources :employees
  end
end
```

## 28.2 Use a Serialization Layer

Do not leak model internals directly to JSON. Use a serializer (`jbuilder`, `active_model_serializers`, `blueprinter`, or Fast JSON).

```ruby
# jbuilder
json.extract! employee, :id, :name, :email
json.department employee.department.name
```

Choose explicitly which attributes are exposed — never render the whole record blindly (avoid leaking sensitive columns).

## 28.3 Consistent Response Structure and Status Codes

Return appropriate HTTP status codes (`200`, `201`, `404`, `422`) and a consistent JSON envelope for success and error responses.

## 28.4 Rate Limit Public Endpoints

See section 30.4 (Rack::Attack).

---

# 29. Authentication and Authorization

## 29.1 Authentication

Use a well-maintained solution rather than rolling your own:

- **Devise** for full-featured authentication.
- **`has_secure_password`** (built into Rails) for a lightweight approach.
- The **Rails 8 authentication generator** for a modern built-in option.

Never store plaintext passwords; always use bcrypt (which the above provide).

## 29.2 Authorization

Centralize authorization rules using a dedicated library:

- **Pundit** — policy objects per resource.
- **CanCanCan** — a central ability definition.

```ruby
# Pundit
class EmployeePolicy < ApplicationPolicy
  def update?
    user.admin? || record.organization_id == user.organization_id
  end
end
```

Authorize every action that changes or exposes data. Do not rely on hiding UI elements as a security control.

## 29.3 Scope Every Query to the Current User/Tenant

Reinforcing section 12.3: in multi-tenant apps, always start queries from the tenant.

```ruby
current_organization.employees.find(params[:id])
```

---

# 30. Web Security Hardening

## 30.1 CSRF Protection

Keep `protect_from_forgery` / the default CSRF protection enabled for session-based apps. For APIs using tokens, use token authentication instead of cookies.

## 30.2 Content Security Policy and Security Headers

Configure a Content Security Policy and secure headers (`config/initializers/content_security_policy.rb`). Consider the `secure_headers` gem for HSTS, X-Frame-Options, etc.

## 30.3 Avoid Cross-Site Scripting (XSS)

Rails escapes ERB output by default. Be extremely careful with `html_safe` and `raw` — never mark unsanitized user input as safe. Sanitize rich text with the `sanitize` helper or use Action Text.

## 30.4 Rate Limiting and Throttling

Use **Rack::Attack** to throttle logins, signups, and API requests.

```ruby
Rack::Attack.throttle("logins/ip", limit: 5, period: 20.seconds) do |req|
  req.ip if req.path == "/login" && req.post?
end
```

## 30.5 Safe Redirects

Do not redirect to a raw user-supplied URL (open redirect). Whitelist or use `redirect_to ..., allow_other_host: false`.

## 30.6 Keep Dependencies Patched

Run `bundle audit` (bundler-audit) regularly to detect gems with known CVEs, and keep Rails updated.

---

# 31. Configuration and Secrets

## 31.1 Use Encrypted Credentials

Store secrets in Rails encrypted credentials, not in source or plaintext `.env` committed to Git.

```bash
bin/rails credentials:edit
```

```ruby
Rails.application.credentials.dig(:stripe, :secret_key)
```

## 31.2 Environment Variables for Deployment Config

Values that differ per environment (database URLs, external hostnames) belong in environment variables or credentials — never hard-coded.

## 31.3 Never Commit Secrets

Ensure `config/master.key`, `.env`, and other secret files are in `.gitignore`. If a secret is ever committed, rotate it.

---

# 32. Migrations (Advanced / Zero-Downtime)

## 32.1 Keep Schema and Data Migrations Separate

Schema changes belong in migrations; large data backfills should run as separate, resumable tasks or background jobs — not inside a schema migration that blocks deploys.

## 32.2 Safe Migrations on Large Tables

On production databases, some operations lock tables. Use the **`strong_migrations`** gem to catch unsafe operations and follow safe patterns:

- Add columns without a volatile default on large tables.
- Add indexes concurrently (`algorithm: :concurrently`, `disable_ddl_transaction!`).
- Add `NOT NULL` constraints in stages.

```ruby
class AddIndexToEmployeesEmail < ActiveRecord::Migration[8.0]
  disable_ddl_transaction!

  def change
    add_index :employees, :email, algorithm: :concurrently
  end
end
```

## 32.3 Make Migrations Reversible

Prefer `change` with reversible operations, or provide explicit `up`/`down` methods.

---

# 33. Advanced Modeling

## 33.1 Polymorphic Associations

Use when a model can belong to more than one type of parent.

```ruby
class Comment < ApplicationRecord
  belongs_to :commentable, polymorphic: true
end
```

## 33.2 Single Table Inheritance (STI)

Use STI when subtypes share almost all columns and behavior differs slightly. Avoid it when subtypes diverge significantly — prefer separate tables or a `type`-column-free design.

## 33.3 Handle Money with Integers or BigDecimal

Never store money as a float. Store cents as an integer or use `decimal` columns, and consider the `money-rails` gem.

```ruby
add_column :orders, :amount_cents, :integer
```

## 33.4 `delegate` to Avoid Law-of-Demeter Chains

```ruby
class Employee < ApplicationRecord
  belongs_to :department

  delegate :name, to: :department, prefix: true, allow_nil: true
end

employee.department_name
```

---

# 34. Frontend and Presentation (Modern Rails)

## 34.1 Hotwire (Turbo + Stimulus)

The Rails default for interactive UIs without a heavy JS framework. Use Turbo Frames/Streams for partial page updates and Stimulus for sprinkles of JavaScript. Keep controllers returning Turbo Streams thin.

## 34.2 View Components / Presenters

For complex, reusable UI with logic, prefer **ViewComponent** or presenter objects over stuffing logic into helpers or partials. This keeps view logic testable and encapsulated.

## 34.3 Helpers for Small Presentation Logic

Use helpers for small formatting concerns, not business rules.

---

# 35. Testing Stack

## 35.1 Choose a Framework

**RSpec** (with `rspec-rails`) or Rails' built-in **Minitest**. Be consistent across the project.

## 35.2 Recommended Testing Gems

- **FactoryBot** — test data (prefer over fixtures for complex objects).
- **Capybara** — system/integration tests through the browser.
- **shoulda-matchers** — concise model/validation specs.
- **VCR** / **WebMock** — record/stub external HTTP calls.
- **SimpleCov** — test coverage reporting.
- **DatabaseCleaner** — manage test database state when needed.

## 35.3 Test Pyramid

Favor many fast unit tests, fewer integration tests, and a small number of end-to-end system tests.

## 35.4 Do Not Hit External Services in Tests

Stub external APIs (WebMock/VCR). Tests must be deterministic and offline.

## 35.5 Test the Full Stack Where It Matters

Model validations, service objects, request specs (controllers/routing/auth), and critical user flows via system tests.

---

# 36. Background Jobs (Operational)

## 36.1 Choose an Adapter

Use **Sidekiq**, **GoodJob**, or **Solid Queue** (Rails 8 default) as the Active Job backend rather than the in-process async adapter in production.

## 36.2 Idempotency and Retries

Reinforcing section 10.3 — jobs may run more than once. Design external side effects to be idempotent and configure sensible retry/backoff limits.

## 36.3 Set Timeouts and Queues

Separate queues by priority (e.g. `critical`, `default`, `low`) and set timeouts so a slow job cannot block the queue indefinitely.

---

# 37. Observability and Operations

## 37.1 Structured Logging

Prefer structured/tagged logs with request IDs so events can be correlated. Set an appropriate log level per environment.

## 37.2 Error Tracking

Integrate an error tracker (Sentry, Honeybadger, Rollbar, or Bugsnag) so unhandled exceptions are reported with context.

## 37.3 Application Performance Monitoring (APM)

Use an APM tool (New Relic, Skylight, Scout, Datadog) to find slow requests and queries in production rather than guessing.

## 37.4 Health Checks

Expose a health endpoint (Rails 8 provides `/up`) for load balancers and uptime monitoring.

---

# 38. Rake Tasks and Seeds

## 38.1 Keep `db/seeds.rb` Idempotent

Seeds should be safe to run multiple times — use `find_or_create_by!`.

## 38.2 Put Reusable Logic in Objects, Not Rake Tasks

A rake task should call into a service/class. Avoid burying important logic inside a task where it cannot be tested easily.

---

# 39. Continuous Integration

Run the full quality gate in CI on every pull request:

```bash
bundle exec rubocop
bundle exec brakeman
bundle audit
bundle exec rspec       # or rails test
```

Block merges when CI fails. Keep CI fast enough that developers actually wait for it.

---

# 40. Extended Pull Request Checklist

In addition to the checklist in section 19, verify:

### Data & Queries

- [ ] `pluck` / `exists?` / `select` used where they reduce load.
- [ ] Enums used for fixed state sets.
- [ ] Money is stored as integer/decimal, never float.
- [ ] Bulk operations used for large writes where appropriate.

### Caching & Performance

- [ ] Large collections are paginated.
- [ ] Caching has correct keys and expiration.
- [ ] Counter caches used where counts are frequent.

### Security

- [ ] Every action is authorized (Pundit/CanCanCan or equivalent).
- [ ] Secrets are in encrypted credentials, not source.
- [ ] `html_safe` / `raw` are not applied to user input.
- [ ] Redirects cannot be pointed at arbitrary hosts.
- [ ] `bundle audit` shows no known vulnerabilities.

### Migrations

- [ ] Migration is safe for large tables (indexes added concurrently).
- [ ] Data backfills are separated from schema changes.
- [ ] Migration is reversible.

### Testing & Ops

- [ ] External services are stubbed in tests.
- [ ] Background jobs are idempotent and retry-safe.
- [ ] Errors are reported to the error tracker.
